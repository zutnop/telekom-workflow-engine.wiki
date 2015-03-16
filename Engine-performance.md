# Introduction
This document describes the Telekom workflow engine performance abilities.

# Summary
The workflow engine was able to complete over 1 million workflow instances and this did not deteriorate the performance. A batch of 10000 workflow instances took the same time to complete both at the start of the testing, when the engine database was empty, and at the end of the testing, when the engine database had over 1 million completed workflow instances. The web console was also working fine with those 1 million instances. As 1 million is plenty, I didn't push futher.

The workflow engine was able to execute 50000 concurrent active workflow instances without any problems. I didn't push futher.

The workflow engine runs perfectly fine both as a single node deployment or as a two node cluster deployment. Any mediocre server should do. I used 1.5GB heap size for Tomcat instances but the GC logs show that 1GB would also be enough.

# Details
### Setup
Performance tests where executed on top of the Workflow example "implementation application". This example application provides a four-step workflow definition and demonstrates the full scope of engine functionality. The example workflow has plenty of wait states (timers, signals, asynchronous method calls, human tasks) and uses a dummy CustomerService business logic service implementation (it doesn't connect to a backend system, it works based on local hardcoded data). The example workflow was modified to better suit the performance testing:
* HumanTaskAutoCompleter was switched on to submit human tasks 1 second after creation
* CustomerServiceImpl.getSuspendTimeAfterWarning was changed to return "1 second" instead of "3 minutes"
* Example_03_CreateSchedule was changed to complete the ".waitSignal( 10, "BANKRUPTCY" )" via a new split and 1 second timer (so that the execution could proceed without receiving a signal)

The workflow engine used the default setup (workflowengine.producer.intervalSeconds=10, workflowengine.consumer.threads=8). A single new workflow instance took ~3 minutes to run from start (start of step 00) to finish (end of step 03) without any manual interaction. It takes so much time because there are a few timers plus a lot of wait states and each wait state getss picked up only when the next "producer run" happens (in ~10 seconds). So this 3 minutes result is caused by the design of the example workflow definition and not because it would take this long to execute any workflow instance (if you build a workflow definition without wait states, it would complete in one run and could only take milliseconds if it doesn't include long-running business logic invocations).

I ran the tests on two different environments:
* a single node with Tomcat and PostgreSQL in the same machine (Lenovo ThinkPad T420, Windows 7 64bit)
* two tomcat nodes as a cluster plus the PostgreSQL database in a third machine (mediocre Red Hat 4.4.4 machines, 64bit)

The test results were similar, so I'm only going to discuss the later case (cluster testing in linux servers).

### Tests
Starting with an empty engine deployment. 2 Tomcat nodes and 1 PostgreSQL node. The table lists the workflow instance batches in the order of running and shows the time it took to finish all those instances. Keep in mind that a single instance takes around 3 minutes to finish because of the wait states.

| Number of new workflow instances started (batch size) | Time it took to finish all those workflow instances (batch time) |
| --- | --- |
| 12 | 2min 56sec |
| 1000 | 3min 24sec |
| 10000 | 4min 44sec |
| 10000 | 4min 48sec |
| 30000 (10000 + 10000 + 10000) | 9min 9sec |
| 10000 | 4min 47sec |
| 10000 | 4min 44sec |
| 30000 (10000 + 10000 + 10000) | 9min 16sec |
| 30000 (10000 + 10000 + 10000) | |
| 30000 (10000 + 10000 + 10000) | |
| 10000 | 4min 45sec |
| 50000 (10000 + 10000 + 10000 + 10000 + 10000) | |
| ... | |
| by now, the engine has over 1 million completed workflow instances | |
| ... | |
| 10000 | 4min 57sec |
| 10000 | 4min 39sec |

Here are the engine service statistics for the last batch of 10000 instances (bear in mind that the measuring used System.currentTimeMillis(), which is not exact for values under 10ms):

| method | count | min (ms) | max (ms) | avg (ms) | sum (ms) |
| --- | --- | --- | --- | --- | --- |
| GraphInstanceRepository.load | 52500 | 1 | 957 | 3 | 158153 |
| GraphInstanceRepository.save | 82500 | 2 | 962 | 8 | 658682 |
| LockService.eagerAcquire | 20 | 1 | 7 | 3 | 67 |
| LockService.refreshOwnLock | 20 | 1 | 5 | 2 | 49 |
| NodeService.doHeartBeat | 10 | 1 | 2 | 2 | 15 |
| NodeService.findFailedNodes | 5 | 1 | 5 | 2 | 10 |
| NodeService.findOrCreateByName | 10 | 1 | 16 | 3 | 32 |
| NodeService.markDeadNodesFailed | 10 | 1 | 2 | 1 | 12 |
| WebWorkItemService.submitHumanTask | 2500 | 1 | 30 | 2 | 4313 |
| WebWorkflowService.findGroupedWorkflowStatuses | 1 | 1043 | 1043 | 1043 | 1043 |
| WebWorkflowService.getDeployedGraphNames | 2 | 0 | 0 | 0 | 0 |
| WorkItemService.find | 22500 | 0 | 34 | 1 | 33218 |
| WorkItemService.findActiveByWoinRefNumAndTokenId | 2502 | 1 | 30 | 2 | 4354 |
| WorkItemService.markCompleting | 52500 | 0 | 955 | 2 | 91921 |
| WorkItemService.markExecutedAndSaveResult | 22500 | 0 | 38 | 1 | 31234 |
| WorkItemService.markExecuting | 22500 | 0 | 38 | 2 | 37391 |
| WorkProducerService.produceWork | 21 | 12 | 6983 | 3455 | 72549 |
| WorkUnitService.findNewWorkUnits | 21 | 12 | 244 | 121 | 2551 |
| WorkUnitService.lock | 18 | 3 | 740 | 246 | 4419 |
| WorkflowInstanceService.create | 30000 | 1 | 50 | 2 | 56142 |
| WorkflowInstanceService.find | 30000 | 0 | 33 | 1 | 44894 |
| WorkflowInstanceService.lock | 18 | 3 | 740 | 245 | 4414 |
| WorkflowInstanceService.markStarting | 30000 | 1 | 52 | 2 | 62380 |
| WorkflowInstanceService.unlock | 22500 | 0 | 37 | 1 | 30517 |
| WorkflowInstanceService.updateNodeName | 105000 | 0 | 6204 | 11 | 1162874 |
