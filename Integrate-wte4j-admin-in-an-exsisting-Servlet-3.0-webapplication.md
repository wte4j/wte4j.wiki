# Übersicht
The wte4j-admin module is provided as a web fragment in the sense of the servlet 3.0 specification. Below you find the required steps to integrate wte4j-admin into your web application:

1. Adding the wte4j-admin-webfragment.jar to your web application.
2. Register the Spring beans of wte4j in the Spring context of your application.
3. Add wte4j-admin GUI in one of your websides of your application.

A detail description of each step you find below.

# Step 1
If your web application is already a Maven project you simply have to add the following artifacts as dependencies:

    <dependency>
    	<groupId>org.wte4j</groupId>
    	<artifactId>wte4j-core</artifactId>
    	<version>[Version]</version>
    </dependency>
    
    <dependency>
    	<groupId>org.wte4j</groupId>
    	<artifactId>wte4j-admin-webfragment</artifactId>
    	<version>[Version]</version>
    </dependency>
    
    <dependency>
    	<groupId>org.slf4j</groupId>
    	<artifactId>[slf4j-log4j12]</artifactId>
    	<version>1.7.7 </version>
    </dependency>

The wte4j uses SLF4J as logging Framework. Depending on the used logging framework used by the application, the correct "SLF4J Binding" should be used as well. In this example we use log4j but also Log4j2, Logback, JDK-Logging and console output are supported alternatives of SLF4J.

# Step 2
Als erstes müssen alle Schritte beschrieben in Kap. „Setup und Konfiguration wte4j-core“ ausgeführt werden. Zusätzlich muss noch die Spring-Konfiguration wte4j-admin-application-context.xml importiert werden. Zum Beispiel mit:

     <import resource="classpath:/wte4j-admin-application-context.xml"/>

# Step 3
Fügen sie auf der Seite ihrer Webanwendung auf der das Wte4j-Admin GUI angezeigt werden soll ein <div>-Element mit der id “ wte4j-admin“ hinzu:

     <div id=“wte4j-admin“>

Genau in diesem <div>-Tag erscheint dann die Vorlagenverwaltung.
Weiter müssen sie im <Head> der Seite folgende JavaScript-Datei hinzufügen: `Wte4jAdmin/Wte4jAdmin.nocache.js` (Achtung: Bei absoluten Pfaden muss der Kontextpfad mit berücksichtigt werden). Hier ein Bsp.:

    <script type="text/javascript" language="javascript" 
    	src="Wte4jAdmin/Wte4jAdmin.nocache.js"/>

Styling kann durch überschreiben von CSS-Klassen der entsprechenden GUI-Elemente durchgeführt werden. Es stehen für alle Elemente des GUIs CSS-Klassen zur Verfügung.
