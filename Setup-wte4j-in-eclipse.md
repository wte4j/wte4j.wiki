# Checkout Source form GitHub
First you need a Eclipse for Java EE (current version is eclipse luna) with the following plugins installed:
* **Maven Integration for Eclipse** (Install it from eclipse market place)
* **Eclipse Git Team Provider (eGit)**: http://download.eclipse.org/egit/updates
* **GitHub eclipse integration**: http://download.eclipse.org/egit/github/updates
* **Google plugin** [https://developers.google.com/eclipse/](https://developers.google.com/eclipse/)
* optional: **Spring IDE** (Install it from eclipse market place)

Make sure eclipse has a JDK 7 registered and not only a jre. (Window > Preferences > Java > Installed JREs)

With GitHub there a two ways to checkout the project: cloning and forking. Cloning gives you a copy of the source code you can work on, but without more, no easy way to contribute changes back. Forking sets you up with the source code, and makes it easy to contribute changes back.

If you think you might be making changes to the wte4j source code, you’re probably best to create a fork on GitHub right from the start.

Step 1 (optional, but recommended): To create a fork, log in to GitHub, visit https://github.com/wte4j/wte4j then press the “Fork” button.

Step 2: Create your local repository (git clone)

To do it from within Eclipse: 
Open the git perspective (Window > Open Perspective > Other > Git). Click "Clone a Git Repository", select GitHub and search for wte4j and select wte4j/wte4j or your fork (if your fork not appears in the search result -> use the URI method below):

![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/clone-repo-01.png)

![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/clone-repo-02.png)

Or select URI and enter the Uri from your fork: e.g.: git@github.com:ofreivogel/wte4j.git
![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/clone-repo-03.png)

# Setup project
Next step is create the eclipse projects of wte4j modules: Select File > Import > Existing Maven Projects. Browse to the location of the local wte4j repository and select "Finish"

![import-projects-01.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/import-projects-01.png)

Eclipse will ask you how to handle the unknown openjpa-maven-plugin. Set the status for all plugins to resolve later:

![import-projects-02.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/import-projects-02.png)

Click "Finish".

## Setup gwt in wte4j-admin-war
First run a maven clean and maven install tasks on the wte4j-parent project in eclipse and refresh the projects. Then right click on the wte4j-admin-war module and select Properties. Select "Google" and set the following settings for "Web Application" and  "Web Toolkit": 

![setup-gwt-01.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/setup-gwt-01.png)

![setup-gwt-02.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/setup-gwt-02.png)

Now we should compile the gwt part: right click on the wte4j-admin-war project, select google > GWT Compile. Eclipse will ask you for the war directory: select ..../wte4j-admin-war/target/gwtWebAppDirectory.

# Run wte4j-admin from eclipse

We recommend to run the web application on apache tomcat. First you have to register a Tomcat 7 or higher in eclipse. Then edit the tomcat-user.xml of the tomcat-server: Add the role "wte4j-admin" and a user which have this role. You can use this user to log in in the web application later on:

![run-wte4j-admin-01.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/run-wte4j-admin-01.png)

Before you deploy the wte4j-admin module in tomcat from eclipse you have to run the maven phase process-classes. To run maven right click on the wte4j-admin-war project select run as > maven build ...

![run-wte4j-admin-02.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/run-wte4j-admin-02.png)

and click run.

This will enhance some classes used by openJpa, which is used as JPA provider. You should refresh the workspace after running maven. Then you can deploy the project and start tomcat. 

If you do not define a database connection in WEB-INF/wte.properties a HSQL-Database named wte4j is started automatically and used in the application.

## Activate GWT Super Dev Mode

If you want to activate incremental build of the classes compiled by gwt you can run a gwt code server:
Open eclipse run configuration and select "google web application" and click on the "new lunch configuration" button: 

![gwt-code-server-01.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/gwt-code-server-01.png)

![gwt-code-server-02.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/gwt-code-server-02.png)

![gwt-code-server-03.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/gwt-code-server-03.png)

Start the new configuration and then start the tomcat server. For more information about the super dev mode of GWT see [GWT Documentation](http://www.gwtproject.org/articles/superdevmode.html)

# Run wte4j-showcase from eclipse
To run the wte4j-showcase from eclispe you have to redo the steps described in [[Run wte4j-admin from eclipse | https://github.com/wte4j/wte4j/wiki/Setup-wte4j-in-eclipse#run-wte4j-admin-from-eclipse]] on the project wte4j-showcase. **Make sure that you either deploy wte4j-admin-war or wte4j-showcase.**


 


 
