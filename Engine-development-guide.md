# Introduction
This guide describes how to setup and develop the telekom-workflow-engine.

# Project setup
### Software and tools
Java JDK 17+, GIT, Maven, IDE (Eclipse, IDEA), PostgreSQL 14.x, Tomcat 9.0.x

1. Setup IDE
2. Checkout telekom-workflow-engine GIT repository
3. Import project submodules into your IDE (for example: as "Existing Maven Projects")
4. If you want to use the command line, then you can build (mvn clean install) in this order: telekom-workflow-api, telekom-workflow-engine, telekom-workflow-web, telekom-workflow-test

### Deploy and run
The engine contains an example "implementation application" with the name telekom-workflow-example.

1. copy telekom-workflow-example/conf/default/default.properties to telekom-workflow-example/conf/profile.properties
  1. remove all those lines which you don't want to change, and only keep your customized lines, for example your jrebel paths
2. administrate your local PostgreSQL server
  1. create a new user "twe-example/twe-example"
  2. create a new database "twe-example" (owner: twe-example)
  3. create a new schema in the created database, named "engine"
3. build telekom-workflow-example (mvn clean install)
4. run in telekom-workflow-example: ant setup (requires Ant and maven-ant-tasks.jar in the Ant lib folder)
5. run in telekom-workflow-example: ant start
6. open in browser: http://localhost:9999/console