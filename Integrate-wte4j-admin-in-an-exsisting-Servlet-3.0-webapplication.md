# Übersicht
wte4j-admin steht als Web-Fragment gemäss Servlet 3.0 Spezifikation zur Verfügung. Hier die nötigen Schritte zur Integration des Moduls in eine Webanwendung.

1. Hinzufügen des wte4j-admin-webfragment.jar zur Webanwendung
2. Registrieren der Spring-Beans von wte4j im Spring Kontext der Anwendung.
3. Das wte4j-admin GUI in einer Seite der Anwendung einbinden.

# Details zu den einzelnen Schritten

## Schritt 1
Ist die Webanwendung ein Maven Projekt müssen nur folgende Artefakte als Abhängigkeiten definiert werden:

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

wte4j verwendet das Logging Framework SLF4J. Abhängig vom verwendeten Logging-System der Anwendung, sollte das entsprechende "SLF4J Binding" verwendet werden. Hier im Beispiel wird log4j verwendet. Log4j2, Logback, java Util Logging und Ausgabe in der Konsole sind weitere Varianten die von SLF4J unterstütz werden.

## Schritt 2
Als erstes müssen alle Schritte beschrieben in Kap. „Setup und Konfiguration wte4j-core“ ausgeführt werden. Zusätzlich muss noch die Spring-Konfiguration wte4j-admin-application-context.xml importiert werden. Zum Beispiel mit:

     <import resource="classpath:/wte4j-admin-application-context.xml"/>

## Schritt 3
Fügen sie auf der Seite ihrer Webanwendung auf der das Wte4j-Admin GUI angezeigt werden soll ein <div>-Element mit der id “ wte4j-admin“ hinzu:

     <div id=“wte4j-admin“>

Genau in diesem <div>-Tag erscheint dann die Vorlagenverwaltung.
Weiter müssen sie im <Head> der Seite folgende JavaScript-Datei hinzufügen: `Wte4jAdmin/Wte4jAdmin.nocache.js`. (Achtung: Bei absoluten Pfaden muss der Kontextpfad mit berücksichtigt werden) Hier ein Bsp.:

    <script type="text/javascript" language="javascript" 
    	src="Wte4jAdmin/Wte4jAdmin.nocache.js"/>

Styling kann durch überschreiben von CSS-Klassen der entsprechenden GUI-Elemente durchgeführt werden. Es stehen für alle Elemente des GUIs CSS-Klassen zur Verfügung.
