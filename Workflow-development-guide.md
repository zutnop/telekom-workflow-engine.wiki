# Introduction
This guide describes how to develop workflows on top of the new Telekom workflow engine.

# What is a workflow definition?
The workflow engine is built for running long-lived business processes. The execution logic for these business processes (or process parts) is defined via workflow definitions. You need to write and deploy a workflow definition for every business process (or multiple definitions, if you want to split the process into subprocesses/steps) that you want to run on the workflow engine.

A workflow definition is a plain Java class which implements the WorkflowDefinition interface and uses the WorkflowFactory DSL API to define the process execution logic. There is no visual drag and drop process view, there is no BPMN.

In addition to a execution logic description, a workflow definition also has a human readable name and a version number. When a new workflow instance (one execution of this business process) is created, it starts with the specified (or latest) version number. This workflow instance will live it's entire life on this version number. If you make changes into the workflow definition that don't break the backward compatibility, then you may keep the same version number and this workflow instance will start using the new definition after the next deployment. But if you make changes that break the backward compatibility, you need to increase the version number, and then the instance won't automatically migrate to the new definition. This also means that you must keep the workflow definition previous versions present for as long as there are running instances on these previous versions (when you increase the workflow definition version from 1 to 2, you must keep the old java file with version 1 and add a new java file with version 2).

The workflow definitions are meant to be kept in your implementation projects (far away from the engine implementation repository, to provide a clear distinction between the platform and the actual workflow business logic code) together with your service layer beans and plugins/event listeners. The workflow definitions must be defined as Spring beans in your implementation project's app context (@Component). A simple HelloWorld example would look like this:
```java
package ee.telekom.workflow.example;

import org.springframework.stereotype.Component;
import ee.telekom.workflow.api.WorkflowDefinition;
import ee.telekom.workflow.api.WorkflowFactory;

/**
 * A small workflow definition demo. When started, it calls the sendHelloToCustomer(customerId) method from the helloWorldService Spring bean. 
 * 
 * @author Erko Hansar
 */
@Component
public class HelloWorldWorkflow implements WorkflowDefinition{
	
    @Override
    public String getName(){
        return this.getClass().getCanonicalName();
    }

    @Override
    public int getVersion(){
        return 1;
    }

    @Override
    public void configureWorkflowDefinition( WorkflowFactory factory ){
        /* @formatter:off */
        factory
            .start()
            .call( 1, "helloWorldService", "sendHelloToCustomer", "${customerId}" )
            .end();
        /* @formatter:on */
    }

}
```
The workflow engine converts your definition into internal graph format and stores the result in the internal repository. The engine then provides you with different interfaces (web console, REST services, engine facade) to start a new workflow instance and to interact with existing instances.

# Project setup
1. Add the following dependencies to your project's pom.xml.  
   **NB!** workflow-api artifact should be the only engine compile time dependency.

   ```xml
   <dependency>
     <groupId>ee.telekom.workflow</groupId>
     <artifactId>workflow-api</artifactId>
     <version>1.0.0</version>
     <scope>compile</scope>
   </dependency>
   <dependency>
     <groupId>ee.telekom.workflow</groupId>
     <artifactId>workflow-web</artifactId>
     <version>1.0.0</version>
     <scope>runtime</scope>
   </dependency>
   ```
   An example pom.xml can be seen in telekom-workflow-example module.
2. Add the following into application context to include engine functionality:
  1. If you want to use the default jdbc and jta configurations (datasource and transactionManager) then you should import the one-size-fits-all xml file:

     ```xml
     <import resource="classpath:workflow-engine-application-context.xml" />
     ```
  2. But if you need to specify your own datasource and transaction manager, then you should break this one-size-fits-all import down into more details imports:

     ```xml
     <import resource="classpath:workflow-engine-components.xml" />
     <!-- START: overriding jta and jdbc configuration files with in-house connection and transaction manager -->
     <import resource="classpath:override-workflow-engine-jta.xml" />
     <import resource="classpath:override-workflow-engine-jdbc.xml" />
     <!-- END: overriding jta and jdbc configuration files with in-house connection and transaction manager -->
     <import resource="classpath:workflow-engine-jmx.xml" />
     <import resource="classpath:workflow-engine-aop.xml" />
     <import resource="classpath:workflow-console-security-context.xml" />
     ```
3. Add a Spring bean, providing custom authentication for web console, named "webConsoleAuthenticationProvider" into application context:

   ```java
   org.springframework.security.authentication.AuthenticationProvider
   
   @Component("webConsoleAuthenticationProvider")
   public class MyAuthenticationProvider implements AuthenticationProvider {
    
     ...
    
   }
   ```
4. Configuration properties are needed to run the engine. By default no properties file is available in engine classpath. Application is required to add its own properties file (see Engine concepts chapter "Configuration parameters"), example application.properties file is available in telekom-workflow-example project.

   For configuration the following options are available:
   * Add your own external properties solution.
   * Include built-in configuration solution as following:

   ```xml
   <import resource="classpath:workflow-engine-configuration.xml" />
   
   <bean id="configuration" class="org.apache.commons.configuration.PropertiesConfiguration">
     <constructor-arg value="application.properties" />
   </bean>
   ```

   ```xml
   <dependency>
     <groupId>commons-configuration</groupId>
     <artifactId>commons-configuration</artifactId>
     <version>1.10</version>
   </dependency>
   ```
5. At minimum, application web.xml should contain the following:

   ```xml
   <web-app version="3.0" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd">
     <context-param>
       <param-name>contextConfigLocation</param-name>
       <param-value>/WEB-INF/your-application-context.xml</param-value>
     </context-param>
     <!-- Servlet context destory hook: stop logback to properly release resources. -->
     <listener>
       <listener-class>ee.telekom.workflow.web.util.LogbackStopListener</listener-class>
     </listener>
     <!-- Servlet context destory hook: de-register JDBC drivers to properly release resources. -->
     <listener>
       <listener-class>ee.telekom.workflow.web.util.JdbcDriverDeregisterListener</listener-class>
     </listener>
     <listener>
       <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
     </listener>
     <filter>
       <filter-name>springSecurityFilterChain</filter-name>
       <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
     </filter>
     <filter-mapping>
       <filter-name>springSecurityFilterChain</filter-name>
       <url-pattern>/*</url-pattern>
     </filter-mapping>
     <servlet>
       <servlet-name>workflow-web</servlet-name>
       <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
       <init-param>
         <param-name>contextConfigLocation</param-name>
         <param-value>classpath:workflow-web-servlet.xml</param-value>
       </init-param>
       <load-on-startup>1</load-on-startup>
     </servlet>
     <servlet-mapping>
       <servlet-name>workflow-web</servlet-name>
       <url-pattern>/</url-pattern>
     </servlet-mapping>
   </web-app>
   ```
6. Define your Engine plugin Spring context file (file name specified via workflowengine.pluginApplicationContextFile property).  
   **NB!** All implementations using engine API classes should live in this context. This is a requirement for clean engine shutdown.

# Plugins, events and listeners
As already stated, the empty workflow engine doesn't do much on its own. To get value out of the workflow engine, you need to build an implementation project, which:
* contains workflow definitions
* provides access to business logic services via a plugin Spring application context
* plugs into workflow instance and human task lifecycles via event listeners to do special handling where necessary 
* builds a deployable WAR archive that contains the engine artifacts
* controls which workflow instances and when should be started

# Workflow DSL
### WorkflowFactory
This is the **MOST IMPORTANT** part when you are developing actual workflows. You will use the workflow API interfaces to define your workflow logic. All the available DSL contructs are documented in the API files (WorkflowFactory and the related interfaces). Please study the javadoc documentation from the source code!

### DSL parse time vs. runtime
There is a Gotcha here: DSL parse time vs. workflow instance run time. All the java objects (for example new Date()) are created at the DSL parse time (server startup) vs. all the EL expressions (for example "${NOW}") are evaluated at the runtime when this workflow node is processed. So when you are doing <code>.variable( "name" ).value( 1, new Date() )</code> then you are actually getting the server startup date value there, not the runtime moment, when this instance node 1 was processed. So you should use only constant values (like strings, numbers, enums etc.) as java objects, and EL expressions for creating runtime dynamic objects.

### Expression Language 3.0
Most of the DSL constructs support using expression strings in one way or the other. Those expressions are evaluated at workflow instance runtime against current workflow instance Environment variables. There are two things I would like to point out:

1. You can write expression only against variables which have been defined in this workflow instance before this expression (either as workflow instance input parameters, or as .variable( "clientAge" )... nodes; null value is OK), otherwise you will get an runtime exception: "ELResolver cannot handle a null base Object with identifier 'clientAge'".
2. We support some additional custom parameters, which are not resolved from Environment, but directly by the engine. Those parameter names are also "reserved keywords" and can't be used as variable names in the .variable() method. These parameters are defined in the ReservedVariables.java class.
  * NOW - evaluates to current Date
  * WORKFLOW_INSTANCE_ID - evaluates to current workflow instance id (ref_num) value

### Workflow Arguments
It is considered good style to document required and optional workflow arguments at the beginning of your workflow definition.
```java
.validateArgument( 1, "maacRefNum", String.class, true) // required String argument
.validateArgument(2, "waitToDate", Date.class, false, null) // optional Date argument with null default value.
```