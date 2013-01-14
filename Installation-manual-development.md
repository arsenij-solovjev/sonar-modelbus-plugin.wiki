For development following software components are needed:

* Java 1.6
	* we tested the software with Java 1.6/1.7
	* you can get those from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Eclipse Juno
	* download it [here] (http://www.eclipse.org/juno/)
* Maven
	* download maven from [here](http://maven.apache.org/download.html)
	* follow the instruction from the README
* Maven Plugin for Eclipse
	* go to the [Eclipse Juno update site](http://download.eclipse.org/releases/juno)
	* download m2e Team Provider
* Git or Egit for Eclipse
	* if you have installed juno, egit is already integrated
	* if not so, you can download egit from [here](http://download.eclipse.org/egit/updates)
	* or you get and install git from [here](http://git-scm.com/download/)
* Modelbus Team Provider
	* [here](http://www.modelbus.org/modelbus/downloads/current/site) is the update site
	* select only the ModelBus Team Provider
* Modelbus 1.9.7
	* download it from [here](http://www.fokus.fraunhofer.de/files/file.php?h=Rcc8351d66e35a7e0df7740402bbfe7e5)
        * download the Eclipse from ftp://ftp.fokus.fraunhofer.de/pub/motion/FUBerlin/
        * from the plugins folder of the Eclipse copy the following jars into the $MODELBUS_SERVER_HOME/bin/plugins
            * de.fraunhofer.fokus.metrino.ruleEvaluator_1.0.0.jar
            * de.fraunhofer.fokus.metrino.measure_1.0.0.201212171130.jar
                 


# How to get a working Sonar plugin project in Eclipse

In that what follows we explain every detail. Just skip a section if you think you still have done that what the regarding section focuses.  

## Install Java Development Kit

Select and download the current JDK to install it to your system. If java is ready make sure that the following system variables exist:

JAVA_HOME = C:\Program Files\Java\jdk1.7.0_09 (change the path to your JDK install path)

Also you must add your JAVA_HOME variable (add \bin\ ) to your path variable.

PATH =…;%JAVA_HOME%\bin\;

## Install maven 

Download the current maven binary to your system:

http://maven.apache.org/download.html

Extract it somewhere and after this create following Path variables:

M2_HOME = C:\Program Files\apache-maven-3.0.4 (change the path to your maven folder)
M2 = %M2_HOME%\bin\

Next step is to add M2 to your path variable. 

PATH = …%M2%;

## Get a working Eclipse version

We recommend an actual eclipse Version. We use Eclipse Juno (4.2) for Java developer. You can get it at

http://www.eclipse.org/downloads/

Remember to select the correct version for your system. 

## Install maven plugin for eclipse

Install in Eclipse via 

Help -> Install New Software…

Now select or add the repository of you eclipse version. In our example we’ll use 

http://download.eclipse.org/releases/juno
 
Select m2e – Maven Integration for Eclipse and click through the progress to install the plugin. If everything works well eclipse will ask you for an eclipse restart. 

![screen1](http://s1.directupload.net/images/121210/onf9flp2.png)

## Get the example plugin from GitHub and use it as an Eclipse Project

Download the following copy of our repository:

(https://github.com/arsenij-solovjev/sonar-modelbus-plugin/archive/master.zip)

Extract the archive and if you like copy the folder sonar-modelbus-plugin-master a special folder. It’s just important that u don’t copy this folder in your workspace.

Now create a new Eclipse project

![http://s1.directupload.net/images/121210/tmupjdcj.png](http://s1.directupload.net/images/121210/tmupjdcj.png)

Unselect the Use default location box and select the sonar-modelbus-plugin-master folder. Don’t forget to choose a project name.
 
![http://s1.directupload.net/images/121210/rpxapqvu.png](http://s1.directupload.net/images/121210/rpxapqvu.png)

Notice: If you finish the project creation process you may get “EGit could not detect where GIT is installed” or “Check HOME directory” warning but it doesn’t matter in this case.


## Convert your project to a maven project and prepare it for future execution

Right click to your project folder and choose:
Configure -> Convert to Maven Project
 
![http://s1.directupload.net/images/121210/rxe8c43x.png](http://s1.directupload.net/images/121210/rxe8c43x.png)

_Notice: If you get any error ( this is not unusual ) just ignore it. If you can’t do the next step just repeat the previous step_
Next step is right click your project again, select Run as -> Maven install .
 
![http://s14.directupload.net/images/121210/cj6wnxaz.png](http://s14.directupload.net/images/121210/cj6wnxaz.png)

If everything works well you see some reports like this:
 
![http://s1.directupload.net/images/121210/pxwp2xxq.png](http://s1.directupload.net/images/121210/pxwp2xxq.png)

## Start Sonar with the example plugin via eclipse

To run Sonar with our example plugin we need to build the maven project. Right click your Project and select Run as -> Maven Build…
In Goals you paste
org.codehaus.sonar:sonar-dev-maven-plugin::start-war -Dsonar.runtimeVersion=3.1
and press Run to start the build process and run Sonar. 

![http://s7.directupload.net/images/121210/qkm2u3v4.png](http://s7.directupload.net/images/121210/qkm2u3v4.png)
 
Notice: this can take some minuets and if it seems to be frozen just restart the build process. If some errors occur just restart. 

Sometimes you’ll get an error like this:
> 
> _[INFO] ------------------------------------------------------------------------_
> _[INFO] BUILD FAILURE_
> _[INFO] ------------------------------------------------------------------------_
> _[INFO] Total time: 36.523s_
> _[INFO] Finished at: Fri Dec 07 14:54:12 CET 2012_
> _[INFO] Final Memory: 12M/160M_
> _[INFO] ------------------------------------------------------------------------_
> _[ERROR] Failed to execute goal org.codehaus.sonar:sonar-dev-maven-plugin:1.6:start-war (default-cli) on project sonar-modelbus-plugin: Failed to execute: Executing Ant script: dev.build.xml [start-war]: Failed to execute. The following error occurred while executing this line:_
> _[ERROR] C:\Users\akrillo\AppData\Local\Temp\plexus-ant-component1642284228033867161.build.xml:252: The following error occurred while executing this line:_
> _[ERROR] C:\Users\akrillo\AppData\Local\Temp\plexus-ant-component1642284228033867161.build.xml:266: The following error occurred while executing this line:_
> _[ERROR] C:\Users\akrillo\AppData\Local\Temp\plexus-ant-component1642284228033867161.build.xml:521: Execute failed: java.io.IOException: Cannot run program "C:\Users\akrillo\Downloads\sonar-modelbus-plugin-master\sonar-modelbus-plugin-master\EMBEDDED\bin\mvn.bat": CreateProcess error=2, Das System kann die angegebene Datei nicht finden_
> _[ERROR] -> [Help 1]_

To hotfix this issue on the required location you can create the requested file mvn.bat with the following content:
call "C:\Program Files\apache-maven-3.0.4\bin\mvn.bat"
This path should be your maven path.
If everything went fine you’ll see some status messages:
 
![http://s1.directupload.net/images/121210/8erhhwtz.png](http://s1.directupload.net/images/121210/8erhhwtz.png)

Now you can check localhost:9000  in your browser.

![http://s14.directupload.net/images/121210/vloxbxbb.png](http://s14.directupload.net/images/121210/vloxbxbb.png)

You’ll see a running sonar version. If you like to analyse your project you can start a build process with the goal:

Sonar:sonar

![http://s7.directupload.net/images/121210/mzefyd2c.png](http://s7.directupload.net/images/121210/mzefyd2c.png)
 
After he’s done you refresh your localhost:9000 uri and u’ll see some analystics.

![http://s14.directupload.net/images/121210/wdk3t67f.png](http://s14.directupload.net/images/121210/wdk3t67f.png)

Now you can start developing your plugin in eclipse and start a Sonar version that use your plugin.