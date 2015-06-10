# Overview
The wte4j-admin module is provided as a web fragment in the sense of the servlet 3.0 specification. Below you find the required steps to integrate wte4j-admin into your web application:

1. Import the wte4j-admin-webfragment jar into your web application.
2. Register the Spring beans of wte4j in the Spring context of your application.
3. Add Springs RequestContextListener to your web.xml if not allready added
4. Add wte4j-admin GUI in one of the websites of your application.

A detail description of each step you find below.

# Step 1
If your web application is already a Maven project you simply have to add the following artifacts as dependencies:
``` 
    <dependency>
    	<groupId>org.wte4j</groupId>
    	<artifactId>wte4j-core</artifactId>
    	<version>[Version]</version>
    </dependency>
    
    <dependency>
    	<groupId>org.wte4j</groupId>
    	<artifactId>wte4j-admin</artifactId>
    	<version>[Version]</version>
    </dependency>
    
    <dependency>
    	<groupId>org.slf4j</groupId>
    	<artifactId>[slf4j-log4j12]</artifactId>
    	<version>1.7.7 </version>
    </dependency>
``` 
The wte4j uses SLF4J as logging Framework. Depending on the used logging framework used by the application, the correct "SLF4J Binding" should be used as well. In this example we use log4j but also Log4j2, Logback, JDK-Logging and console output are supported alternatives of SLF4J.

# Step 2
First of all you need to [[Setup the wte4j-core module|Setup & configure wte4j-core]]. Additionally you have to import org.wte4j.ui.server.config.Wte4jAdminConfig class into your Spring configuration. Examples are shown below:
``` 
<beans
    <context:annotation-config/>
    ...
    <bean class="org.wte4j.ui.server.config.Wte4jAdminConfig"/>
    ....
</beans>         
```java 
    @Configuration
    @Import({Wte4jAdminConfig.class, .... })
    public class MyConfiguration {
      ....
   }
```
# Step 3
Add the following listener to your web.xml:
``` 
     <listener>
         <listener-class>org.springframework.web.context.request.RequestContextListener</listener-class>
     </listener>
``` 

# Step 4
On your webside where you want the wte4j-admin GUI to be shown, add a `<div>`-tag with the id "wte4j-admin":

     <div id=“wte4j-admin“>

At the position of this `<div>`-tag the wte4j-admin GUI appears.

Furthermore you have to add "Wte4jAdmin/Wte4jAdmin.nocache.js" in `<Head>`-tag of your webside:

    <script type="text/javascript" language="javascript" 
    	src="Wte4jAdmin/Wte4jAdmin.nocache.js"/>

The styling can be done by overwriting the CSS classes of the corresponding GUI elements. For all the elements of the GUI corresponding CSS classes are provided.