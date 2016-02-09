# Preconditions
This manual is written for users with knowledge of the following frameworks and standards:
## Spring Framework 4.1
Wte4j is a Spring component. The setup and the access to the component is handled via the Spring framework.
## JPA 2.0
The access to the saved templates is handled via JPA 2.0.
## Servlet 3.0
Wte4j-admin needs a Servlet-3.0 compatible Servlet container.
## Maven 3.X
Wte4j modules are Maven artifacts. The simplest usage in a project is to access wte4j via Maven so that all the dependencies are solved automatically. Currently the wte4j modules are not available from the maven central repository. You have to build it your self.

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
        <version>1.7.7</version>
      </dependency>
      ....
    <dependencies>
     
The wte4j uses SLF4J as logging Framework. Depending on the logging framework used by the application, the correct "SLF4J Binding" should be used as well. In this example we use log4j but also Log4j2, Logback, JDK-Logging and console output are supported alternatives of SLF4J.

# Setup JPA 2.0
Wte4j uses its own JPA Persistence-Unit called "wte4j-templates". The file "persistence.xml" of your project must contain the statement below:

    <persistence>
    ...
      <persistence-unit name="wte4j-templates">
      ...
      <mapping-file>/META-INF/wte4j-mapping.xml</mapping-file>
      <exclude-unlisted-classes>true</exclude-unlisted-classes>
      ...
      </persistence-unit>
    ...
    </persistence>

The mapping-file "wte4j-mapping.xml" lists all the entities needed by wte4j. The rest of the configuration depends on your application and its JPA-Provider. Below is an example if one uses Hibernate as JPA-Provider:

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
Wte4j-core needs the following setup.

## Transaction and persistence
The handling of transaction is done using annotations. The Spring Framework has to be configured for this purpose: 
* Handling of transactions via annotations has to be activated (e.g. in Spring's XML configuration: `<tx:annotation-driven />`).
* A TransactionManager with the qualifier „wte4j“ has to be configured. The exact setup depends on the application and the runtime environment where wte4j runs. The configuration can be found in the Spring documentation.

Below you can find an example how the configuration looks like with wte4j running in a serlvet container like Tomcat:
    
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
Most of the Spring beans the wte4j-core modules uses are already preconfigured in the Spring-configuration of the module and you can find it in the wte4j-core-application-context.xml. An import of the config-file into the client application is the only thing needed. Below you find an example how this has to be done:


    <import resource="classpath:/wte4j-core-application-context.xml"/>

### Setup Wte4jModelService
Wte4j needs a bean of the type org.wte4j.WteModelService at runtime. This bean provides access to the data and transforms it into a form wte4j can use. You can either create it or use the existing implementation:

<table>
<tr>
 <th>Class</th>
 <th>Description</th>
</tr>
<tr>
 <td>org.wte4j.impl.service
     .SimpleDbViewModelService</td>
 <td>The data for the document generation are in view or tables in the database. As input for the document generation an ID is transfered which the key/value pair in the view or table identifies. All columns of a view or table can now be put into the document.</td>
</tr>
<tr>
 <td>org.wte4j.impl.service
     .FlatBeanModelService</td>
 <td>The data for a document is passed to a Java-Bean with simple attributes (string, numbers and dates).</td>
</tr>
</table>