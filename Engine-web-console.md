# Introduction
This document describes the workflow engine web console functionality. The web console is located in the telekom-workflow-web module and builds into a JAR artifact. When you write an "implementation application", then you use this JAR file content via your web.xml to provide the web console for your workflow engine.

# Login
You have to provice a Spring Security AuthenticationProvider implementation that controls the web console authentication process. You can tap into your company's central user database or you can use local users created only for the web console.

# Engine status
This page provides a technical overview of the workflow engine health. It outputs all the data which is accessible via the JMX MBeans: cluster, configuration, engine, hazelcast and work queue info.

# Workflows
### Workflow definitions and instance counts
![](images/twe_workflow_def.png)

Provides an overview of workflow definitions together with instance counts grouped by status. All fields act as links to workflow instances page:
* clicking on the workflow definition value shows all instances for this workflow definition
* clicking on a "instance count by status" value shows all instances with given status for this workflow definition.

Web console statuses represent a set of engine statuses grouped as described below:

| Web console status | Workflow engine statuses |
| --- | --- |
| Active | NEW, STARTING, EXECUTING, ABORT, ABORTING |
| Error | STARTING_ERROR, EXECUTING_ERROR, ABORTING_ERROR |
| Suspended | SUSPENDED |
| Aborted | ABORTED |
| Completed | EXECUTED |

### Workflow instances
![](images/twe_workflow_instances.png)

The main features on this page are:
* search filter on the top to define which workflow instances do you want to see (for example, if you choose "- All definitions - ", "- All statuses - " and enter "100001,100002" for Label 1 field, then you will see all instances where the label 1 value is either 100001 or 100002)
* the list of workflow instances that match the search criteria
* batch operations on one or more selected workflow instances (for example, you can mark all instances and then Abort them)

Clicking on the workflow instance ID value shows the workflow instance details page for this instance.

### Workflow instance
![](images/twe_workflow_instance.png)

This page provides the detail view for the selected workflow instance:
* instance status overview
* environment attributes
* work items
  * for active pending work items the available actions are displayed in the "Action" column (fire the timer immediatelly; send a signal; complete a human task)
* tokens
* execution history
* error stacktrace

# Create instances
On this page you can create either a single workflow instance via the simple form or create multiple workflow instances by submiting a JSON data in the batch request form. Arguments can be provided in JSON format, e.g. 
```
{
  "customerId": "100001",
  "waitToDate": { "c": "java.util.Date", "v": "28.01.2015 13:14:15.16"},
}
```

### Single instance
![](images/twe_create_one.png)

### Multiple instances
![](images/twe_create_many.png)

# Customization
You can customize the web console header logo and the favicon by overriding those files in your implementing application: place your logo.png (195x30) and/or favicon.ico file(s) into your projects /src/main/webapp/images/ folder.