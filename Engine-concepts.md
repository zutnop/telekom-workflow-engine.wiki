# Introduction
This document aims to explain the engine's internals, the engine's design concepts and the engine's configuration. The document is target at architects and developers who want to gain an overview on the engine, its components and a reasoning on its main functionality.

# Engine overview
### Workflow, workflow instance and work items
A workflow defines a business concern’s execution logic. Workflows are also called workflow definition, process definition, or graph. For the workflow engine at hand, workflows are defined by a Java DSL.

Example Workflow (DSL):
```java
factory
    .start()
    .variable( "delay" ).call( 1, "clientServices", "findDelay", "${maacRefNum}" )           
    .waitTimer( 2, "${delay}" )
    .callAsync( 3, "emailService", "sendEmail", "${maacRefNum}" )
    .end();
```

Internally, workflows are kept as a graph, composed of nodes and transitions. The corresponding graph for the above defined example workflow reads as follows:
```
[call("clientServices","findDelay","${maacRefNum}","delay")]--[timer("${delay}")]--[callAsync("emailService","sendEmail","${maacRefNum}")]
```

A workflow instance resembles the current state of execution for a particular workflow. The state comprises the workflow variables (e.g. "maacRefNum" and "delay" in the above workflow) and the instance's tokens with their associated work items. A token is a pointer to an executing node in the graph.

A work item describes an external influence to the workflow instance's execution. There are four types of external influences:

1. Signals: A workflow instance can be “suspended” until the arrival of a signal. This is a means of notifying workflow instance of external events. E.g. in a workflow monitoring a customer’s credit balance, a signal might be used to suspend execution until a customer paid an invoice.
2. Timers: A workflow instance can be “suspended” for a predefined amount of time. E.g., in a workflow monitoring a customer’s credit balance this is a means of modeling payment deadlines.
3. Tasks: Workflow’s can contain asynchronous calls to business logic. By design, these calls are intended for business logic that is not fully transactional such as sending an email or a web service calls. Workflow execution is continued when the asynchronous task is executed. Note, that there also is a synchronize version of bean calls that does not create work items and which is executed as part of the current workflow instance execution's transaction.
4. Human tasks: Workflow’s can assign work to a user. This is a means of handling workflow steps which require human intervention. Workflow execution is continued when the user marks the human task as executed.

A workflow instance may be assigned labels. These labels may be used to search for workflow instances. E.g., a customer id is a suitable label if you require to find workflow instances by customer number.

### Wait states
When a workflow instance’s execution reached a work item on every thread of execution, the workflow instance is said to have entered a “wait state”. That illustrates the fact, that the engine currently cannot proceed the execution. The engine needs to wait until one of the work items is notified (in case of signals), or due (in case of timers), or executed in case of tasks or human tasks. Only then, it can continue execution. Therefore, after starting a workflow instance, it may enter a series of wait states until either the execution completes or the execution is aborted.

Instances of the above example workflow enter wait states when entering the second node and when entering the third node.

### Producer, queue and consumer
The workflow engine realizes the “wait until ready” via a polling mechanism. This mechanism polls for units of work, i.e. workflow instances and work items with known statuses from a database. E.g. a workflow instance in status NEW needs to be started. Similarly, an EXECUTED task work item indicates that the workflow instance’s execution should be continued along the associated thread of execution.

We implemented a producer/consumer pattern. The polling mechanism is in the producing role. It adds work units to a queue. Consumers take work units from this queue and start, abort or continue workflow instances’ execution. The queue in-between is a distributed Hazelcast queue due to which consumers from different JVM’s on different machines may retrieve work units. This is the backbone of our load-balancing strategy.

Configuration note: The producer polls every ${workflowengine.producer.intervalSeconds} seconds and there are ${workflowengine.consumer.threads} concurrently working consumer threads. There is an extra section dedicated on the cluster configuration in the end of this document.

### Happy-path walk-through
This section illustrates how the engine starts a workflow instance by simplified SQL statements. This happens after the "implementing application" had called the "create new workflow instance for this workflow definition" service, which inserted the new workflow_instance row into the database. Now the engine starts executing it:

1. The producer polls for NEW workflow instances of its own cluster (see discussion on clusters further below) that should be started:

   ```sql
   SELECT * FROM workflow_instances WHERE status = 'NEW' AND locked = 'false' AND cluster_name = ?
   ```
2. The producer locks the workflow instance in order to prevent it from being polled again in subsequent polling queries before a consumer has finished running the starting sequence.

   ```sql
   UPDATE workflow_instances SET locked = 'true' WHERE ref_num = ?
   ```
3. The producer adds the workflow instance to the work unit queue.
4. A consumer retrieves the work unit from the queue.
5. The consumer marks which cluster node is working on this work unit. This is important for the recovery mechanism that cleans up inconsistent database state after a cluster node crashed or had an unclean shutdown.

   ```sql
   UPDATE workflow_instances SET node_name = ? where ref_num = ?
   ```
6. Executing the “starting sequence”.
  1. Change the instance status to a temporary execution state. 

     ```sql
     UPDATE workflow_instances SET status = 'STARTING' where ref_num = ?
     ```
  2. Start a transaction.
  3. Execute the workflow instance until a wait state is reached or until execution completes. Persist the new execution state to the database.
  4. Update the workflow instance’s state field (store the workflow instance environment variables).

     ```sql
     UPDATE workflow_instances SET state = 'json-data' where ref_num = ?
     ```
  5. Create/Update work items if required.

     ```sql
     INSERT INTO work_items (ref_num, woin_ref_num, status, ...) VALUES (?,?,'NEW', ...)
     ```
  6. Update the workflow instance’s status to EXECUTED if the workflow has been fully executed or EXECUTING if a wait state has been reached.

     ```sql
     UPDATE workflow_instances SET status = ? WHERE ref_num = ?
     ```
  7. Unlock the workflow instance and remove association with current node.

     ```sql
     UPDATE workflow_instances SET locked = 'false', node_name = NULL where ref_num = ?
     ```
  8. Commit the transaction.

The same steps hold in order to continue execution after a work item became ready. The three minor differences are:

1. In step 1, the poll query is slightly different depending on the work item type. E.g. for a due timer

   ```sql
   SELECT * 
     FROM workflow_instances woin, 
          work_items woit
    WHERE woin.ref_num = woit.woin_ref_num
      AND woin.status = 'EXECUTING'
      AND woin.locked = 'false'
      AND woin.cluster_name = ?
      AND woit.due_date < current_timestamp()
   ```
2. In step 6, the “complete work_item sequence” is executed.
3. In step 6a, the temporary execution state is COMPLETING:

   ```sql
   UPDATE work_items SET status = 'COMPLETING' where ref_num = ?
   ```

The long transaction from step 6a to 6h intentionally spans the updates on engine internal tables as well as all transactional business logic within the workflow execution. If your business logic is not transactional, it is advisable to use the asynchronous tasks to execute your business logic. The asynchronous execution produces a new wate state and has a particular mechanism to handle errors.

### Retry mechanism
If an error occurs while executing a workflow instance or work item sequence, the following steps are taken:

* The transaction started at step 6a is rolled back.
* The workflow instance and possible the work item are set to an error state.
* An entry in the errors table is created containing information on the occurred exception.
* The workflow instance remains locked and assigned to the executing node and set to an error state. 

There are the following four sequences.

| Sequence causing the error | Workflow instance status transition | Work item status transition |
| --- | --- | --- |
| workflow instance starting sequence | STARTING -> STARTING_ERROR | |
| workflow instance aborting sequence | ABORTING -> ABORTING_ERROR | |
| work item executing sequence (only ran for task work items) | EXECUTING -> EXECUTING_ERROR | EXECUTING -> EXECUTING_ERROR |
| work item completing sequence (ran for any work item type) | EXECUTING -> EXECUTING_ERROR | COMPLETING -> COMPLETING_ERROR |

The cause of the problem should be easily traceable with the help of the associated errors table entry. When the cause for the error has been resolved (e.g. a NullPointerException issue has been fixed in the business logic), the engine provides the facility to to retry running the last failed sequence.

NB! When handling an exception, the first step is to roll back the current transaction. The assumption here is, that all business logic calls issued previously within the same sequence is part of this transaction! If your business logic cannot participate in the engine's transaction (e.g. because it is a non-transactional activity), you should use an asynchronous business logic call ( call(...) vs. callAsync(...) ). This is because retrying the failed sequence would cause your non-transactional activity to be executed again. If you use an asynchronous call, your business logic will be executed separately in a "work item executing sequence".

### Master-slave cluster
The workflow engine’s cluster solution does not require a static set of cluster nodes. Nodes may be dynamically added or removed. This is particularly useful to address load peak. The solution is based on two components

1. The dynamic Hazelcast cluster node auto-discovery. This feature is based on a group of Hazelcast nodes with group name ${workflowengine.cluster.name} and a network multicast to the multicast group ${workflowengine.cluster.multicast.group} on port ${workflowengine.cluster.multicast.port} with a time to live of ${workflowengine.cluster.multicast.ttl}.
2. Two database tables (nodes and locks). Nodes contains an entry for every node with its name, status (e.g. ENABLED, DISABLED, FAILED) and the last heartbeat. The heartbeat field is used to determine if a node is healthy or has failed and whether automatic recovery actions should be taken. See discussion on recovery further below.

The cluster contains exactly one master and optionally also slave nodes. Indeed, a one node cluster is completely fine! A master differs from a slave in the way that is the only node producing work units. While the master produces and consumes, slaves only consume work units. In addition to that, the master also has additional rights in the automatic recovery mechanism. Again, please find the dedicated section on this mechanism further below. A node is appointed “master”, if it acquires the cluster’s lock in the locks tables. The lock expires after ${workflowengine.heartbeat.maximumPauseSeconds} seconds. A healthy master refreshes the lock expire time every ${workflowengine.heartbeat.intervalSeconds} seconds. Therefore, the latter configuration parameter must be smaller than the former.

### Cluster self recovery mechanism
The "cluster self recovery" is meant to repair inconsistent database state that results from an unclean cluster node shutdown or network hardware failure. Inconsistent database state results from non-transactional operations in the cluster, such as adding/taking work units to/from the work unit queue. Let's recall the possible states of (locked, node_name) of a work instance and how they relate to the non-transactional operations.

1. After being added to the work unit queue -> (true, null)
2. After being taken from the work unit queue -> (true, 'the consuming node's name)
3. After the work unit is successfully ran-> (false, null).

**Scenario 1**: A node takes a work unit from the queue and updates the associated workflow instance node_name field. Maybe it also updates the workflow instance's or work item's status field. Afterwards the node is found dead/failed.  
**Scenario 2**: The master node locks a workflow instance but fails before it can add the workflow instance to the work unit queue.

##### Resolution for scenario 1:
1. If the node updated the workflow instance's or the work item's status field, then this field is left in the temporary execution status and needs to be recovered. For workflow instances: STARTING->NEW or ABORTING->ABORT. For work items: EXECUTING->(is task ? NEW : ERROR) or COMPLETING->EXECUTED.
2. The fields (locked, nodeName) need to be set to (false, null).

NB! EXECUTING task work items cannot be automatically recovered, since their execution is not guaranteed to be transactional. Therefore, they need to be handled manually. To this end, their status field is set to EXECUTING_ERROR and an error message is created in the EXER table.

##### Resolution for scenario 2:
First of all, we need to make sure that the working queue is empty and that every consumer has had sufficient time to assign its most recently taken work unit to itself. To this extend, every consumer is granted the so called "maximum node assignment time" (${workflowengine.maximumNodeAssignementTimeSeconds}).

Two different kind of errors may cause the work unit queue to be empty for at least the duration of the maximum node assignment and at the same time (locked, node_name) = (true, null) exist. The first kind is that the distributed queue failed. The second kind is that the node which took the element from the queue failed between taking the element and assigning the process execution to itself.

The recovery of this scenario is expensive because we need to suspend the producer, wait for the queue to become empty, wait for the maximum node assignment grace period, do the* recovery and resume the producer. For this reason, this advanced recovery is not run on every health check. 

NB! It important to always shutdown or undeploy the engine in a clean way! Do NOT kill the JVM (e.g. by pressing CTRL-C). Otherwise, the above recovery mechanism needs to kick in.

### Archive
The workflow engine has two sets of database tables. A main table set and an archive table set. The archive set keeps workflow instances and their work item history if they are fully executed or aborted. These instances are generally only of history interest and are kept separate in order not to decrease the engine's execution performance. The main table set keeps information of workflow instances that are not completed yet.

### Configuration parameters

* **workflowengine.cluster.hazelcast.name**  
  This parameter sets the Hazelcast instance name, so that the same instance can be accessed by Hazelcast.getHazelcastInstanceByName(...). If you start your own Hazelcast instance with this name before TWE starts up, then your instance will be automatically used by the work queue. (default: telekomWorkflowEngineHazelcast)
* **workflowengine.cluster.name**  
  This parameter is used as the Hazelcast cluster group name. It is also used to group workflow instances into groups. This leverages several clusters to run against one database (e.g. a cluster for every developer and a test instance and a prelive instance).
* **workflowengine.cluster.multicast.group** (default: HC multicast group default "224.2.2.3")
* **workflowengine.cluster.multicast.port** (default: HC multicast port default 54327)
* **workflowengine.cluster.multicast.ttl** (default: 0, which means multicasts are restricted to the same host)  
  These parameters are used for Hazelcasts cluster member auto-detection. Their default values are only suitable for a one node cluster in a development environment and are not suitable for production purposes. An explanation on the concept of multicasts can be found at http://www.tldp.org/HOWTO/Multicast-HOWTO-2.html.
* **workflowengine.node.name** (default: the machine's hostname)  
  This parameter is used as name when indicating which cluster node is currently executing a workflow instance as described in the SQL statements above.
* **workflowengine.heartbeat.intervalSeconds**  
  Must be a value less than workflowengine.heartbeat.maximumPauseSeconds.  
  Used as interval in seconds to run health check.
  * Update node's heart beat field to current date (see database table and field node.heartbeat)
  * If master: 
    * Refresh locks expire time (sets the lock expire time to current time + workflowengine.heartbeat.maximumPauseSeconds)
    * Find other nodes that are did not have a heartbeat for longer than workflowengine.heartbeat.maximumPauseSeconds and mark their status as failed
  * If slave: 
    * Test whether lock has expired and attempt to acquire it
  * If master: Run recovery
* **workflowengine.heartbeat.maximumPauseSeconds** (default: 600)  
  Must be a value greather than workflowengine.heartbeat.intervalSeconds.  
  Used as interval in seconds:
  * to declare a node as FAILED if it is in ENALBED state but did not have a heartbeat in the given interval
  * that the master lock is valid (afterwards it expires)
* **workflowengine.maximumNodeAssignementTimeSeconds**  
  The maximum time a consumer is granted to update a workflow instance's node_name field after taking a work unit from the queue.
* **workflowengine.producer.intervalSeconds** (default: 10)  
  The interval in seconds after which the poller attempts to find new work units.
* **workflowengine.consumer.threads** (default: 8)
* **workflowengine.pluginApplicationContextFile**  
  The Spring application context file for plugins. The context is started when the engine starts and closed when it shuts down. It is used to:
  * resolve beans by name during call and callAsync executions,
  * find listeners to engine events,
  * find workflow definitions.
* **workflowengine.developmentMode**  
  Determines whether the engine runs ins development or production mode. It is used to determine whether workflow definitions are re-loaded before every usage. (This feature is reasonable only in conjunction with JRebel).
* **workflowengine.environment** (default: DEV)  
  Environment name, will be displayed (when not empty) in web console after application name
* **workflowengine.exception.mail.notification.enabled** (default: false)  
  Is workflow exception notification service enabled (true/false). When enabled, then in case of exception in most critical engine components an email is sent. Email is sent at most once per cluster node in every workflowengine.exception.mail.notification.interval.minutes minutes.
* **workflowengine.exception.mail.notification.intervalMinutes** (default: 15)  
  Interval in minutes to specify the minimum time between cluster node 2 exception notification emails
* **workflowengine.exception.mailer.host**
* **workflowengine.exception.mail.from**
* **workflowengine.exception.mail.recipients**
* **environment.level**  
  Used in exception mail subject to indicate from which environment mail is sent

# Supported Workflow Patterns
The authors of WorkflowPatterns.com describe a detailed list of common workflow patterns. This section lists those workflow patterns which are supported by the telekom workflow engine.

##### 01 Sequence
Motivation: The Sequence pattern serves as the fundamental building block of workflow definitions. It is used to construct a series of consecutive actions which execute in turn one after another. Two actions form part of a Sequence if there is a transition from one of them to the next which has no conditions associated with it.

Synonyms: Sequential routing, serial routing.

```
[1]--[2]
```

##### 02 Parallel Split
Motivation: The Parallel Split pattern allows a single thread of execution to be split into two or more branches which can execute tasks concurrently. These branches may or may not be re-synchronized at some future point in time.

Synonyms: AND-split, parallel routing, parallel split, fork.

```
         +--[3]
[1]-[AND]
         +--[4]
```

##### 03 Synchronization
Motivation: Synchronization provides a means of reconverging the execution threads of two or more parallel branches. Commonly, these branches are created using the Parallel Split (AND-split) or the Multi-Choice (OR-split) construct earlier in the workflow definition. The thread of control is passed to the task immediately following the synchronizer once all of the incoming branches have completed.

Synonyms: AND-join, rendezvous, synchronizer.

```
         +--[3]--+
[1]--[AND]       [AND]--[6]
         +--[4]--+
```

##### 04 Exclusive Choice
Motivation: The divergence of a branch into two or more branches such that an incoming thread is immediately routed along precisely one of the outgoing branches. The choice of branch commonly depends on the evalution of a condition at runtime.

Synonyms: XOR-split, exclusive OR-split, conditional routing, switch, decision, case statement.

```
         +-(condition1)-[3]
[1]--[XOR]
         +-(condition2)-[4]
```

##### 05 Simple Merge
Motivation: The convergence of two or more branches into a single subsequent branch such that each incoming thread of control is immediately passed to the subsequent branch. Commonly, the converged branches initiated from an Exclusive Choice split (XOR-split) construct earlier in the workflow definition. The simple merge does not synchronize incoming threads of control. As such, this presents the opportunity to simplify a workflow definition by removing the need to explicitly replicate a sequence of tasks that are common to two or more branches.

Synonyms: XOR-join, exclusive OR-join, asynchronous join, merge.

```
         +-(condition1)-[3]-+
[1]--[XOR]                  [XOR]-[6]
         +-(condition2)-[4]-+
```

##### 06 Multi-Choice
Motivation: The divergence of a branch into two or more branches such that the thread of control is immediately passed to one or more of the outgoing branches. The choice of branches commonly depends on the evalution of a condition at runtime. 

Synonyms: Conditional routing, selection, OR-split, multiple choice.

```
        +-(condition1)-[3]
[1]--[OR]
        +-(condition2)-[4]
```

##### 07 Structured Synchronizing Merge
Motivation: The Structured Synchronizing Merge pattern provides a means of merging the branches resulting from a specific Multi-Choice (or OR-split) construct earlier in a process into a single branch. Implicit in this merging is the synchronization of all of the threads of execution resulting from the preceding Multi-Choice. 

Synonyms: Synchronizing join, synchronizer. 
```
        +-(condition1)-[3]--+
[1]--[OR]                   [AND]
        +-(condition2)-[4]--+
```

##### 08 Cancelling Discriminator
Motivation: The convergence of two or more branches into a single subsequent branch following one or more corresponding divergences earlier in the process model. The thread of control is passed to the subsequent branch when the first incoming thread of control arrives. Triggering the Cancelling Discriminator also cancels the execution of all of the other incoming threads of control.

```
         +--[3]--+
[1]--[AND]       [CD]--[6]
         +--[4]--+
```

##### 09 Structured Loop
Description: The ability to execute a task or sub-process repeatedly. The loop has either a pre-test or post-test condition associated with it that is either evaluated at the beginning or end of the loop to determine whether it should continue. The looping structure has a single entry and exit point.

Motivation: There are two general forms of this pattern - the while loop which equates to the classic while...do pre-test loop construct used in programming languages and the repeat loop which equates to the repeat...until post-test loop construct. The while loop allows for the repeated sequential execution of a specified task or a sub-process zero or more times providing a nominated condition evaluates to true. The pre-test condition is evaluated before the first iteration of the loop and is re-evaluated before each subsequent iteration. Once the pre-test condition evaluates to false, the thread of control passes to the task immediately following the loop. The repeat loop allows for the execution of a task or sub-process one or more times, continuing with execution until a nominated condition evaluates to true. The post-test condition is evaluated after the first iteration of the loop and is re-evaluated after each subsequent iteration. Once the post-test condition evaluates to true, the thread of control passes to the task immediately following the loop.

```
[1]--[XOR]--[2]--[3]--[XOR]--(else)--[4]
       |                |(condition1)
       +-------<--------+
```

##### 10 Transient Trigger
Description: The ability for a task instance to be triggered by a signal from another part of the process or from the external environment. These triggers are transient in nature and are lost if not acted on immediately by the receiving task. A trigger can only be utilized if there is a task instance waiting for it at the time it is received.

Motivation: Transient triggers are a common means of signalling that a pre-defined event has occured and that an appropriate handling response should be undertaken - comprising either the initiation of a single task, a sequence of tasks or a new thread of execution in a process. Transient triggers are events which must be dealt with as soon as they are received. In other words, they must result in the immediate initiation of a task. The process provides no form of memory for transient triggers. If they are not acted on immediately, they are irrevocably lost.

# Unsupported Workflow Patterns
This section lists those workflow patterns, which are not supported in the workflow engine.

* Structured Discriminator

  The Structured Discriminator pattern provides a means of merging two or more distinct branches in a process into a single subsequent branch such that the first of them to complete results in the subsequent branch being triggered, but completions of other incoming branches thereafter have no effect on (and do not trigger) the subsequent branch. As such, the Structured Discriminator provides a mechanism for progressing the execution of a process once the first of a series of concurrent tasks has completed. 
* Blocking Discriminator

  The Blocking Discriminator pattern is a variant of the Structured Discriminator pattern that is able to run in environments where there are potentially several concurrent execution threads within the same process instance. This quality allows it to be used in loops and other process structures where more than one execution thread may be received in a given branch in the time between the first branch being enabled and the Blocking Discriminator being reset. 
* Structured Partial Join

  The Structured Partial Join pattern is one possible variant of the AND-Join construct where the number of incoming arcs that will cause the join to fire (n) is between 2 and m-1 (i.e. the total number of incoming branches less one, i.e. 2 ≤ n < m). There are a number of possible specializations of the AND-join pattern and they form a hierarchy based on the value of n. Where only one incoming arc must be live for firing (i.e. n=1), this corresponds to one of the variants of the Discriminator pattern (see Structured Discriminator, Blocking Discriminator and Cancelling Discriminator). An AND-Join where all incoming arcs are considered (i.e. N=M) is either the Synchronizationor Generalized AND-Join pattern.
* Blocking Partial Join

  The Blocking Partial Join is a variant of the Structured Partial Join that is able to run in environments where there are concurrent process instances, particularly process instances that have multiple concurrent execution threads.
* Cancelling Partial Join

  This pattern provides a means of expediting a process instance where a series of incoming branches to a join need to be synchronized but only a subset of those tasks associated with each of the branches needs to be completed.
* Deferred Choice

  The Deferred Choice pattern provides the ability to defer the moment of choice in a process, i.e. the moment as to which one of several possible courses of action should be chosen is delayed to the last possible time and is based on factors external to the process instance (e.g. incoming messages, environment data, resource availability, timeouts etc.). Up until the point at which the decision is made, any of the alternatives presented represent viable courses of future action.
* Arbitrary Cycles

  The Arbitrary Cycles pattern provides a means of supporting repetition in a process model in an unstructured way without the need for specific looping operators or restrictions on the overall format of the process model.

# Notes
* The workflow engine at hand executes parallel branches pseudo-concurrently. I.e. branches are executed one at a time until they reach a wait state. The order of branch execution is identical to the transition definition from the diverging split (OR-split or AND-split).
* The execution of a graph instance terminates if there are no active tokens. This behaviour is generally referred to as implicit termination. There is no explicit termination mechanism. When the execution of a token completes on a node without any outgoing transition then the token is terminated (marked inactive).