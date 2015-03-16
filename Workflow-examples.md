# Introduction
This document describes the example workflow definition located in the telekom-workflow-example submodule, which is an example "implementation application" for the workflow engine. The example workflow definition is there to demonstrate engine usage and functionality and to provide support for functional testing and performance testing.

# Plugin context
The telekom-workflow-example module provides a DummyAuthenticationProvider class which grants user access to every username/password combination. So you can leave the username and password fields empty when logging into the example app engine console.

The implementation application plugin context also contains a CustomerService "service layer" bean. This is an example business logic service that will allow the example workflows to integrate with imaginary backend systems. Normally the contained methods would be located in multiple different services (like billing service, configuration service, messaging service, order service etc.) but they are all located in this single service to keep things simple for the demo app. The customer data is hardcoded and does not change during the workflow execution:

```java
new Customer( "100001", "John Doe", "ACTIVE", BigDecimal.valueOf( 10 ) );
new Customer( "100002", "Jane Roe", "ACTIVE", BigDecimal.valueOf( -7 ) );
new Customer( "100003", "Mary Major", "ACTIVE", BigDecimal.valueOf( -155 ) );
new Customer( "100004", "Richard Miles", "SUSPENDED", BigDecimal.valueOf( -10 ) );
```

The example workflow definition is split into four sub-workflows called "steps". This is done so to demonstrate how you could break a really big workflow into smaller steps to achieve better maintainability, flexible starting point and clearer overview. An alternative approach would be to define the whole logic in a single big workflow definition file.

# Workflow steps
### Example_00_StepSelection
This is the initial step that waits a given time before starting the execution and then find the next appropriate step based on the customer status.

```java
.start()

  // define customerId as a required input variable
  .validateInputVariable( 0, "customerId", String.class )
  // define waitTime as an optional input variable with a default value
  .validateInputVariable( 1, "waitTime", Long.class, false, 1000L * 30 )
  
  // wait for the waitTime duration
  .waitTimer( 2, "${waitTime}" )
  
  // find out the next step 
  .variable( "nextStep" ).call( 3, "exampleStepSelector", "findNextStep", "${customerId}", "00" )
  //  and start it, passing along the customerId attribute
  .createInstance( 4, "${nextStep}", null, "${customerId}", null ).withAttribute( "customerId", "${customerId}" ).done()

.end();
```

### Example_01_SendWarning
This is the first action step that warns the customer that we will take actions to collect the debt and then finds the next appropriate step based on the customer status. For customers with very large debt, a human task is created and you need to complete the task manually from the web console (submit this value as the task result: false).

```java
.start()

  // validate input
  .validateInputVariable( 0, "customerId", String.class)
  
  // load data into environment
  .variable( "failedToContact" ).value( 1, false )
  .variable( "customerName" ).call( 2, "customerService", "getCustomerName", "${customerId}" )
  .variable( "customerBalance" ).call( 3, "customerService", "getCustomerBalance", "${customerId}" )
  
  // only continue with the proceedings if the customer balance is negative
  .if_( 4, "customerBalance < 0" )
      // loop until the message sending succeeds
      .doWhile()
          .if_( 6, "customerBalance >= -3")
              // if small debt, then auto send the message 
              .variable( "failedToContact" ).callAsync( 13, "customerService", "sendDebtWarning", "${customerId}", "${customerBalance}", "SMALL_DEBT" )
          .elseIf( "customerBalance >= -15" )
              // if medium debt, then auto send the message
              .variable( "failedToContact" ).callAsync( 7, "customerService", "sendDebtWarning", "${customerId}", "${customerBalance}", "MEDIUM_DEBT" )
          .else_()
              // for large debt, create a manual task to contact the customer personally
              .variable( "accountManager" ).call( 8, "customerService", "getAccountManager", "${customerId}" )
              .variable( "failedToContact" ).humanTask( 9, "ROLE_ACCOUNT_MANAGER", "${accountManager}" ).withAttribute( "customerId", "${customerId}" ).withAttribute( "taskType", "LARGE_DEBT" ).done()
          .endIf()          
      .doWhile( 5, "failedToContact" )
      
      // find out the next step 
      .variable( "nextStep" ).call( 10, "exampleStepSelector", "findNextStep", "${customerId}", "01" )
      //  and start it, passing along the customerId attribute
      .createInstance( 11, "${nextStep}", null, "${customerId}", null ).withAttribute( "customerId", "${customerId}" ).done()
  .endIf()

.end();
```

### Example_02_Suspend
This is the second step that suspends the customer subscription and then finds the next appropriate step based on the customer status.

```java
.start()

// validate input
.validateInputVariable( 0, "customerId", String.class)
// load data into environment
.variable( "customerBalance" ).call( 1, "customerService", "getCustomerBalance", "${customerId}" )
// calculate the suspend time after the warning message has been sent
.variable( "suspendTime" ).call( 2, "customerService", "getSuspendTimeAfterWarning" )

.whileDo( 3, "customerBalance < 0 && suspendTime.time > System.currentTimeMillis()" )
    .split( 4 )
        .branch()
            // wait until suspendTime
            .waitUntilDate( 6, "${suspendTime}" )
        .branch()
            // and at the same time monitor balance changes
            .waitSignal( 7, "PAYMENT" )
    .joinFirst()
    .variable( "customerBalance" ).call( 8, "customerService", "getCustomerBalance", "${customerId}" )
.whileDo()

// only continue with the proceedings if the customer balance is still negative
.if_( 9, "customerBalance < 0" )
    // create a suspend order
    .variable("suspendOrderId").callAsync( 10, "customerService", "suspendCustomer", "${customerId}" )
    
    // wait until the order is beeing processed
    .doWhile()
        .waitTimer( 11, "3000" )
        .variable( "suspendOrderStatus" ).call( 12, "customerService", "getOrderStatus", "${suspendOrderId}" )
    .doWhile( 13, "suspendOrderStatus == 'PROCESSING'" )
    
    // if the order fails, create a manual task
    .if_( 14, "suspendOrderStatus != 'COMPLETED'" )
        .humanTask( 15, "ROLE_CUSTOMER_SUPPORT", null ).withAttribute( "customerId", "${customerId}" ).withAttribute( "taskType", "MANUAL_SUSPEND" ).done()
    .endIf()

    // find out the next step 
    .variable( "nextStep" ).call( 16, "exampleStepSelector", "findNextStep", "${customerId}", "02" )
    //  and start it, passing along the customerId attribute
    .createInstance( 17, "${nextStep}", null, "${customerId}", null ).withAttribute( "customerId", "${customerId}" ).done()
.endIf()

.end();
```

### Example_03_CreateSchedule
This is the third and the final step that creates a payment schedule for the customer. It then monitors the progress of the schedule. You need to manually send a "BANKRUPTCY" signal from the web console to continue the execution.

```java
.start()

// validate input
.validateInputVariable( 0, "customerId", String.class)


// load data into environment
.variables( "customerName=name", "customerBalance=balance", "customerType=type" ).call( 1, "customerService", "getCustomerVariableMap", "${customerId}" )

// only continue with the proceedings if the customer balance is still negative
.if_( 2, "customerBalance < 0" )
    // create the payment schedule
    .callAsync( 3, "customerService", "createPaymentSchedule", "${customerId}", "${customerBalance}" )
    
    .split( 4 )
        .branch()
            // listen for the balance changes until the debt has been paid off
            .doWhile()
                .waitSignal( 5, "PAYMENT" )                
                .variable( "customerBalance" ).call( 6, "customerService", "getCustomerBalance", "${customerId}" )
            .doWhile( 7, "customerBalance < 0" )
            .escalate( 8 )
            .callAsync( 9, "customerService", "debtCollected", "${customerId}" )
        .branch( "customerType == 'B2B'" )
            // for business customers, listen for the bankruptcy and write off the debt
            .waitSignal( 10, "BANKRUPTCY" )
            .escalate( 11 )
            .callAsync( 12, "customerService", "writeOffDebt", "${customerId}" )
    .joinAll()
.endIf()

.end();
```