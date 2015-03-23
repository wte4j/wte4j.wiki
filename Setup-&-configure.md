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
wte4j uses its own JPA Persistence-Unit called "wte4j-templates". The file "persistence.xml" of the project within wte4j is used does need the statement below:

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

In the mapping-file "wte4j-mapping.xml" are all entities listed which wte4j needs. The rest of the configuration depends on the using application and their JPA-Provider. Below is an example if one uses Hibernate as JPA-Provider:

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

The schema of the wte4j database you can find [[here | DB Schema]].

# Setup Spring
wte4j-core needs the following setup.

## Transaction and persists
The handling of transaction is done by annotations. The Spring Framework has to be configured for this purpose: 
* Handling of transactions via annotations has to be activated (e.g. in Springs XML configuration: `<tx:annotation-driven />`).
* A TransactionManager with the qualifier „wte4j“ has to be configured. The exact setup depends on the application and the runtime environment where wte4j runs. The exact configuration can be found in the Spring documentation.

Below you can find an example how the configuration looks like when wte4j running in a serlvet container like Tomcat:
    
    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans" 
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns:tx="http://www.springframework.org/schema/tx"
    	....> 
    	<bean id=wte4jDataSource class="....">
    		....
    	</bean>
    
    	<bean id="entityManagerFactoryWte4j"
    		class="org.springframework.orm.jpa
                          .LocalContainerEntityManagerFactoryBean" >
    		<property name="dataSource" ref="wte4jDataSource"/>
    		<property name="persistenceUnitName" value="wte4j-templates">
                </property>
    	</bean>
    
    	<bean id="transactionManager" 
    		class="org.springframework.orm.jpa.JpaTransactionManager">
    		<property name="entityManagerFactory" 
                          ref="entityManagerFactoryWte4j" />
		<qualifier value="wte4j"/>
    	</bean>
    
	
    	....
    </beans

## Spring Beans
Most of the Spring-Beans the wte4j-core modules uses are already preconfigured in the Spring-configuration of the module and you can find it in the wte4j-core-application-context.xml. An import of the config-file into the client application is the only thing needed. Below you find an example how this has to be done:
     `<import resource="classpath:/wte4j-core-application-context.xml"/>`

## Setup Wte4jModelService
wte4j benötigt zur Laufzeit ein Bean vom Typ ch.born.wte4j.ModelService. Dieses Bean kapselt den Zugriff auf die Daten und verpackt diese in eine Form die wte4j verwenden kann. Dieses Bean kann selbst implementiert werden, oder es kann ein bereits existierende Implementierung verwendet werden. Folgende Implementationen sind im Module wte4j-core vorhanden:

    ch.born.wte4j.impl.service.SimpleDbViewModelService:
Daten für die Dokumentengenerierung sind in einzelnen Views oder Tabellen vorhanden. Als Input für die Erstellung eines Dokuments wird eine ID übergeben, welche das Tupel in der Tabelle oder View identifiziert. Alle Spalten der View oder Tabelle können dann in das Dokument eingefügt werden.

    ch.born.wte4j.impl.service.FlatBeanModelService:
Daten für ein Dokument werden mit einem Java-Bean mit einfachen Attributen (Strings, Zahlen und Datumsangaben) übergeben.


