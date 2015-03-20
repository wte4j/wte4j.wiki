# Preconditions
This manual is written for users with a knowledge of the following frameworks and standards:
## Spring Framework 4.1
wte4j is a Spring-component. The setup and the access to the component is handled via the Spring framework.
## JPA 2.0
The access to the saved templates is handled via JPA 2.0
## Servlet 3.0
wte4j-admin needs a Servlet-3.0 compatible Servlet-Container.
## Maven 3.X
wte4j moduls are Maven artifacts. The simplest usage in a project is to access wte4j via Maven, all the dependencies are solved automatically by Maven.

# Add wte4j and dependencies
Within projects built with Maven you can add wte4j as follows:

    <dependencies>
      .....
      <dependency>
        <groupId>org.wte4j</groupId>
        <artifactId>wte4j-core</artifactId>
        <version>[Version]</version>
      </dependency>
    
      <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>[slf4j-log4j12]</artifactId>
        <version>1.7.7 </version>
      </dependency>
      ....
    <dependencies>
     
The wte4j uses SLF4J as logging Framework. Depending on the used logging framework used by the application, the correct "SLF4J Binding" should be used as well. In this example we use log4j but also Log4j2, Logback, JDK-Logging and console output are supported alternatives of SLF4J.