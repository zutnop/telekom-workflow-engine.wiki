# Introduction
This document describes the Telekom workflow engine architecture via different views.

# Technologies view
The main technologies behind the telekom-workflow-engine are:
* Java 8
  * Spring Framework 5.2.1
  * Spring Web MVC 5.2.1
  * Spring Security 5.2.1
  * Hazelcast 3.12
  * Expression Language 3.0
  * Apache Commons
  * Slf4j, Logback
  * JUnit, Mockito, Spring test
* Maven, Git
* PostgreSQL 9.4 (managed with Liquibase scripts, easy to support other DB engines)
* Apache Tomcat 8.0.x web server

# Component view
![](images/engine_components.png)

# Database model
![](images/engine_schema.png)

# Deployment view
### Minimal deployment
The workflow engine itself is an empty framework and only has value together with workflow definitions and plugins to outer world (business logic services, event listeners, etc.). Because of that, the engine itself can not be deployed and started separatelly. Instead the engine builds to JAR artifacts and must be deployed inside "an implementing application" WAR file. A minimal "implementing application" (such as the telekom-workflow-example example module) would need to define one WorkflowDefinition and a web.xml and must build a WAR file which includes the telekom workflow engine JAR artifacts.

The resulting WAR archive can then be deployed into an Apache Tomcat 8.0.x web server (just a standalone server is fine for a minimal deployment). The workflow engine also requires a PostgreSQL database connection where it can persist its state. That's it, now when the Tomcat is started, the engine spools up and waits for your command to create a workflow instance based on the deployed WorfklowDefinition.

# State diagrams
### Workflow instance statuses
The green statuses are intermediate statuses and are only persisted to the database as long as it takes to start or abort the workflow (This statement might not hold if there is a failure, e.g. machine crash or database connectivity issue.) The blue states are the states the poller is looking for.

![](images/workflow_instance_statuses.png)

| Status | Description |
| --- | --- |
| NEW | Initial status. Instance can be polled for running the 'starting sequence'. |
| STARTING | Intermediate status during 'starting sequence'. |
| EXECUTING | Work items that are 'ready for action' can be polled. They cannot be polled when the instance is in any other status. |
| EXECUTED | Final status. Instance is fully executed. |
| ABORT | Instance will be aborted. The poller will ignore any work items that are 'ready for action'. |
| ABORTING | Intermediate status during 'aborting sequence'. |
| ABORTED | Final status. Instance is fully aborted. |
| SUSPENDED | Status to pause instance execution. An instance can be suspended and resumed. Note, that instance that are not started cannot be suspended. |
| *_ERROR | An error occurred while running the 'starting sequence', the 'aborting sequence' or while running the 'executing sequence' or 'completing sequence' of a work item. Different error statuses are needed here to determine to which status to recover when the the error cause has been removed. |

### Work item statuses
The green statuses are intermediate statuses and are only persisted to the database as long as it takes to start or abort the workflow (This statement might not hold if there is a failure, e.g. machine crash or database connectivity issue.) The blue states are the states the poller is looking for.

![](images/work_item_statuses.png)

| Status | Description |
| --- | --- |
| NEW | Initial status. Item is polled if it is a due timer or a task item to be executed. |
| EXECUTING | Intermediate status during 'executing sequence' of tasks. |
| EXECUTED | Status of executed tasks, executed human tasks, and notified signals. Item is polled if it is a task, human task or signal item. |
| COMPLETING | Intermediate status during 'completing sequence' of item (the sequence ran to continue execution of the workflow and submit work item results). |
| COMPLETED | Final status. Work item is fully handled. |
| CANCELLED | Final status. Work item has been cancelled either because the workflow instance became aborted entirely or because the item was cancelled due to another thread of execution in the workflow (e.g. a token reaching a cancelling discriminator join. |
| *_ERROR | An error occurred while running the 'the 'executing sequence' of a task item or the 'completing sequence' of any work item. Different error statuses are needed here to determine to which status to recover when the the error cause has been removed. |

### Node statuses
![](images/node_statuses.png)

| Status | Description |
| --- | --- |
| ENABLE | Node will run it's engine start-up sequence next time it polls for its status. Status is set during a clean node shutdown if previous status is ENBALED. |
| ENABLED | Node is alive and executing workflow instances. |
| DISABLE | Node will run it's engine shut-down sequence next time it polls for its status |
| DISABLED | Node's engine is shut down and waiting to be re-enabled. |
| FAILED | Failure state. A node determines that this node does not have a heartbeat in the frequency although its supposed to be working (ENABLED state). Or the node itself polls its status and finds that it should be ENABLED (and not ENABLE). In that case, the last shutdown was unclean. |

# Enterprise Architect file
The EAP file with the diagrams can be found from here: [telekom_workflow_engine_architecture.eap](eap/telekom_workflow_engine_architecture.eap)