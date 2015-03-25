# Checkout Source form GitHub
First you need a Eclipse for Java EE (current version is eclipse luna) with the following plugins installed:
* **m2eclipse** (Install it from eclipse market place)
* **eGit**: http://download.eclipse.org/egit/updates
* **GitHub eclipse integration**: http://download.eclipse.org/egit/github/updates
* **Google plugin** [https://developers.google.com/eclipse/](https://developers.google.com/eclipse/)
* optional: **Spring IDE** (Install it from eclipse market place)

Make sure eclipse has a JDK 7 registered and not only a jre. (Window > Preferences > Java > installed JREs)

With GitHub there a two ways to checkout the project: cloning and forking. Cloning gives you a copy of the source code you can work on, but without more, no easy way to contribute changes back. Forking sets you up with the source code, and makes it easy to contribute changes back.

If you think you might be making changes to the wte4j source code, you’re probably best to create a fork on GitHub right from the start.

Step 1 (optional, but recommended): To create a fork, log in to GitHub, visit https://github.com/wte4j/wte4j then press the “Fork” button.

Step 2: Create your local repository (git clone)

To do it from within Eclipse: 
Open the git perspective (Window > Open Perspective > Other > Git). Click "Clone a Git Repository", select GitHub and search for wte4j and select wte4j/wte4j or your fork:

![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/clone-repo-01.png)

![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/clone-repo-02.png)

Or select URI and enter the Uri from your fork: e.g.: git@github.com:ofreivogel/wte4j.git
![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/clone-repo-03.png)

# Setup project
Next step is create the eclipse projects of wte4j modules: Select File > Import > Existing Maven Projects. Browse to the location of the local wte4j repository and select "Finish"

![import-project-01.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/import-project-01.png)

Eclipse will ask you how to handle the unknown openjpa-maven-plugin. Set the status for all plugins to resolve later:

![mport-project-02.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/import-project-02.png)

Click "Finish".

## Setup gwt in wte4j-admin
First run a maven clean and maven install tasks in eclipse and refresh the projects. Then right click on the wte4j-admin module and select Properties. Select "Google" and set the following settings for "Web Application" and  "Web Toolkit": 

![setup-gwt-01.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/setup-gwt-01.png)

![setup-gwt-02.png](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-eclipse-setup/setup-gwt-02.png)

Now we should compile the gwt part: right click on the wte4j-admin project, select google > compile. Eclipse will ask you for the war directory: select ..../wte4j-admin/target/gwtWebAppDirectory.

Now you can deploy wte4j-admin in a Servlet-Container like Tomcat 7 form within eclipse.  






 


 
