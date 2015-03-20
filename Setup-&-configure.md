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

# Setup JPA 2.0
wte4j verwendet ein eigenes JPA Persistence-Unit mit dem Namen "wte4j-templates". Die Datei "persistence.xml" des Projektes in dem die WTE4J verwendet wird, muss entsprechend erweitert werden:

    <persistence ….>
    ....
      <persistence-unit name="wte4j-templates">
      .....
      <mapping-file>/META-INF/wte4j-mapping.xml</mapping-file>
      <exclude-unlisted-classes>true</exclude-unlisted-classes>
      .....
      </persistence-unit>
    ....
    </persistence>

Im Mapping "wte4j-mapping.xml" sind alle Entities aufgelistet, welche die wte4j benötigt. Die restliche Konfiguration ist von der Anwendung und vom verwendeten JPA-Provider abhängig.
Hier ein Beispiel wenn Hibernate als JPA-Provider verwendet wird:

    <persistence xmlns="http://java.sun.com/xml/ns/persistence" 
                 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                 xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
                  http://java.sun.com/xml/ns/persistence/persistence_1_0.xsd"
                 version="1.0"> 
      <persistence-unit name="wte4j-templates">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <non-jta-data-source>java:comp/env/jdbc/wte4j</non-jta-data-source>
        <mapping-file>/META-INF/wte4j-mapping.xml</mapping-file>
        <exclude-unlisted-classes>true</exclude-unlisted-classes>
        <properties>
          <property name="hibernate.dialect" 
                    value="org.hibernate.dialect.Oracle10gDialect" />
        </properties>
      </persistence-unit>
    </persistence>	

Datenbank-Schema ist im Anhang dieses Dokuments enthalten.
