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

# Setup and configure
## Hinzufügen der WTE4J und deren Abhängigkeiten zum Klassenpfad
Bei Projekten, welche mit Maven gebildet werden, wird wte4j mit folgender Abhängigkeit hinzugefügt:
     
'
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
'     

wte4j verwendet das Logging Framework SLF4J. Abhängig vom verwendeten Logging-System der Anwendung, sollte das entsprechende "SLF4J Binding" verwendet werden. Hier im Beispiel wird log4j verwendet. Log4j2, Logback, JDK-Logging und Ausgabe in der Konsole sind weitere Varianten die von SLF4J unterstütz werden.
