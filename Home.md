Welcome to the sonar-modelbus-plugin wiki!

## Requirements

1. Create a plugin for sonar
2. Extend Sonar to comprehend and cooperate with ModelBus repository
3. Transfer as many as possible metrics from Metrino to Sonar
4. Select the model
5. Traverse the directorytree
6. Analyse the sourcecode
7. Provide functions of the model repository 
8. Binding to treemap
9. The plugin must be as fast as possible

## Modelbus

### Scenario
Imagine, you are in a software developement process. You and your team partners use different developement tools and a lot of artefacts are produced by different team members. In such a case, the artefacts may be inconsitent and a developer needs to make updates and changes by hand to keep them consistent. A tool which would automate this process and do more, is ModelBus.

### What is ModelBus?
It is a model-driven open source framework for the integration of development tools during a [MDE](http://en.wikipedia.org/wiki/Model-driven_engineering) process. It keeps the artefacts of the development process consistent. It offers a communication between tools with the help of adapters: the tools are connected to the bus via adapters and can offer their services to other tools connected to the bus. 

### Goals
* Data Integration: Tools can share (data) models
* Control Integration: Tools connected to the bus can use the service of other connected tools
* Process Integration: Several tools are used together in the development and are highly supported
* Support: Support of distributed [MDE](http://en.wikipedia.org/wiki/Model-driven_engineering) development
* Architecture: Based on SOA

### Architecture

* based on SOA
* central bus-like communication structure
* number of core services
* a copule of model management tools
* different tools can be added to the bus via adapters
* if a tool is connected, it is handled as a service for other tools
* [orchestration](http://www2.htw-dresden.de/~fegis/DA/DA_JAEGER_WEIDENHAGEN_2008/index.html): a lot of tools (with their service) and automation are connected together to a complex system

![ModelBus orchestration](http://www.modelbus.org/modelbus/images/stories/mbconcept.png)
![ModelBus architecture](http://www.modelbus.org/modelbus/images/stories/mbarchitecture.png)

### Features
**Automation of development tasks**
* define tasks as modeling services
* orchestrate defined tasks with other modelling services
* orchestrations can be run automatically (by user or other orchestrations)

**Inbuilt and transparent model management**
* problem: development produces artefacts and developer don't want to care about where they came from and how they have to be imported
* artefacts are acceessed to the rigth model by each connected tool on the ModelBus bus

**Support of large and complex models**
* models often have complex structure
* model A imports parts if model B and B references package C and ...
* thus, a lof ot developers work on the models concurrently
* solution: versioning of (complex) models and model fragments in the _model repository_
* core service _notification_: notification system, which informs about changes to a model

**Distributed and heterogeneous**
* normally, if a tool is updated, different artefacts may be non-compatible together
* this may happen frequently in larger development teams
* but this would be crucial, espepcially for model operations tools (for example tools, which transform models)
* solution: via the adapters, models from the tools are translated into a ModelBus known format
* distribution of models is therefore realized
* data models stay consistent, even when tools are updated

**Built on industry standards**
* Transportation: HTTP, HTTPS, XMPP, CXF, JMS, SOAP
* Core services: Distributed OSGi, SVN, EMF
* ...

### Adapters for tools

* [Doors](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/doors)
* [Eclipse Papyrus](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/eclipse-papyrus)
* [Enterprise Architect](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/enterprise-architect)
* [Eclipse TeamProvider](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/modelbus-teamprovider)
* [Office](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/office)
* [Rational Software Architect] (http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/rational-software-architect)
* [Rhapsody] (http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/rhapsody)
* [Simulink](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/simulink)

### User Guide
The [official user guide for ModelBus](http://www.modelbus.org/modelbus/downloads/current/ModelBus_UserGuide_097_v1.9.7.pdf) contains
* everything about ModelBus (features, architecture, ...)
* installation guide
* set-up of protocols (HTTP, HTTPS)
* set-up of ModelBus client in Eclipse
* access to the ModelBus repository
* team synchronization
* core services
* orchestration
* examples

There is also a [FAQ page](http://www.modelbus.org/modelbus/index.php/documentation/faqmenu) and screencasts can be seen [here](http://www.modelbus.org/modelbus/index.php/documentation/screencastmenu) (see also the [YouTube channel of ModelBus](http://www.youtube.com/user/ModelBusOrg)).

ModelBus can be downloaded [here](http://www.modelbus.org/modelbus/index.php/downloads).

## Sonar

Sonar is an open platform to manage code quality. It offers reports on duplicated code, coding standards, unit tests, code coverage, complex code, potential bugs, comments and design and architecture.

Sonar consists of 3 components:
* A **database** that stores the configuration and results of quality analysis
* A **web server** that is used to navigate the results of the analyzes and make configuration
* A **client** that will run source code analyzers to compute data on projects

Covering new languages, adding rules engines, computing advanced metrics can be done through a powerful extension mechanism. More than 50 plugins are already available.

Primary supported language is Java. Other languages are supported with extensions. Several open source and commercial extensions can cover the following languages: C, C#, PHP, Flex, Groovy, JavaScript, Python, PL/SQL, COBOL and Visual Basic 6.

It integrates with Maven, Ant and continuous integration tools (Atlassian Bamboo, Jenkins, Hudson).

TODO
* It is possible to set rules.

## SonarPlugin Development
### Building and Packaging
To create a plugin for Sonar, at least Java 5 is needed. Maven is also required to compile and package the plugin. The [documentation](http://docs.codehaus.org/display/SONAR/User+Guide) of Sonar  says, that a recommanded way is to duplicate one of the example plugins, which can be found in the /plugins directory of the github repository: [https://github.com/SonarSource/sonar-examples](https://github.com/SonarSource/sonar-examples)

It is recommanded to use /plugins/sonar-reference-plugin. The example plugin can be copied by cloning the repository. Github provides the possibility to [download the repository directly](https://github.com/SonarSource/sonar-examples/zipball/master).

The plugin can be built and deployed by executing in the plugin root directory, so for example /path/to/sonar-reference-plugin:

    mvn clean install

Thereafter a JAR file is generated in the /target directory. After copying this JAR to the /extensions/plugin directory of Sonar, the server has to be restarded. There you go, you packaged your own Sonar plugin.

### Creating an own plugin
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

### Sensors and Decorators
Two extension enable methods to save measures: sensors and decorators. In plugin development it is often a problem to decide which one to use.

#### Sensor
A sensor is invoked once during the analysis of the project. The sensor then can invoke a maven plugin, parse flat files or connect to web servers. The generated XML file is parsed and used to save the first-level of measures on resources (project, package or class). The sensor can access and save measures on the whole tree of resources. They generally are used to add measures at the lowest level of the resource tree.

#### Decorator
Decorators are used when all sensors have completed their work. The decorate method is called on every resource of a certain level bottom up. Decorators load (SELECT) and save (INSERT) measures. Because of contextual calls it is only possible to access the resource and its children. So decorators are generally used  to consolidate measured at higher levels that have been added by sensors at lower levels.

## Metrino

Information.