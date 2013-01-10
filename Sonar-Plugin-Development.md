## Building and Packaging
To create a plugin for Sonar, at least Java 5 is needed. Maven is also required to compile and package the plugin. The [documentation](http://docs.codehaus.org/display/SONAR/User+Guide) of Sonar  says, that a recommanded way is to duplicate one of the example plugins, which can be found in the /plugins directory of the github repository: [https://github.com/SonarSource/sonar-examples](https://github.com/SonarSource/sonar-examples)

It is recommanded to use /plugins/sonar-reference-plugin. The example plugin can be copied by cloning the repository. Github provides the possibility to [download the repository directly](https://github.com/SonarSource/sonar-examples/zipball/master).

The plugin can be built and deployed by executing in the plugin root directory, so for example /path/to/sonar-reference-plugin:

    mvn clean install

Thereafter a JAR file is generated in the /target directory. After copying this JAR to the /extensions/plugin directory of Sonar, the server has to be restarded. There you go, you packaged your own Sonar plugin.

## Creating an own plugin
A Sonar plugin is a set of Java objects, which implement extension points, which are interfaces or abstract classes to model an aspect of the system and define contracts of what needs to be implemented. Such extensions could be pages in the web application or sensors generating measures.

This plugin extensions must be declared in a Java class, that extends org.sonar.api.Plugin. This class must then be declared in the pom with the property <pluginClass>:

    <artifactId>sonar-foo-plugin</artifactId>
    <packaging>sonar-plugin</packaging>
    <build>
        <plugins>
            <plugin>
                <groupId>org.codehaus.sonar</groupId>
                <artifactId>sonar-packaging-maven-plugin</artifactId>
                <version>1.1</version>
                <extensions>true</extensions>
                <configuration>
                    <pluginClass>com.mycompany.sonar.MyPlugin</pluginClass>
                </configuration>
            </plugin>
        </plugins>
    </build>

There are also more advanced parameters like Maven descriptors, etc. possible. The full list of advanced parameters can be found [here](http://docs.codehaus.org/display/SONAR/sonar-packaging-maven-plugin).

There is a list of all known sub-interfaces and implementing classes of [org.sonar.api.Extension](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/Extension.html). The most important and well known extension points are listed [here](http://docs.codehaus.org/display/SONAR/Coding+a+Plugin#CodingaPlugin-ExtensionPoints).

## Sensors and Decorators
Two extension enable methods to save measures: sensors and decorators. In plugin development it is often a problem to decide which one to use.

### Sensor
A sensor is invoked once during the analysis of the project. The sensor then can invoke a maven plugin, parse flat files or connect to web servers. The generated XML file is parsed and used to save the first-level of measures on resources (project, package or class). The sensor can access and save measures on the whole tree of resources. They generally are used to add measures at the lowest level of the resource tree.

### Decorator
Decorators are used when all sensors have completed their work. The decorate method is called on every resource of a certain level bottom up. Decorators load (SELECT) and save (INSERT) measures. Because of contextual calls it is only possible to access the resource and its children. So decorators are generally used  to consolidate measured at higher levels that have been added by sensors at lower levels.

## Modify the front-end of Sonar and working with sensors and decorators

Our plugin front-end consists of the following structure:

**Package edu.swp.modelbus.reference**

_ModelbusMetrics.java_

Our class ModelsbusMetrics implements the Metrics Interface of Sonar. In this file we define all Metrics that we'll create in other files. The obligatory metric definitions consist of the name, key and the return type. Optionally you can add more parameters with the description, direction, setQualitativ,  and setDomain methods. At least we have to define the method getMetrics() because of the interface Metrics. In this method we add all metrics to an array list and set this as return value of the getMetrics() method.

_ModelbusPlugin.java_

This file is the main entry point for Sonar. With annotations we can define some Plugin meta data like the description and the name. The class ModelbusPlugin extends the class SonarPlugin and has the method getExtensions(). We add in this method all Sonar extensions that we want to use like definition classes. batch classes or ui classes.

**Package edu.swp.modelbus.batch**

_ExampleSensor.java_

We created an exampleSensor to demonstrate how it must be defined. In this file it's possible to do all things you like to do. An example would be to connect to a server. In our case we don't need a sensor.

_RandomDecorator.java_

Our first decorator is a real random decorator. It will give a random value to all files.

**Package edu.swp.modelbus.ui**

_ExampleFooter.java_

It's possible to change the layout with plugins. This file implements the interface Footer. We just add the method getHtml() and return an example text to change the front-end layout of sonar.

_ExampleRubyWidget.java_

We can also add Widgets. The administrator can add widgets to the users layout. If our sensors get some values, the can be written from our widget and presented with plain text or with visual objects.
