## Introduction

Blabla.

## Requirements

1. Create a plugin for sonar
2. Comprehend and cooperate with ModelBus repository
3. Transfer as many as possible metrics from Metrino to Sonar
4. Select the model
5. Traverse the directory tree
6. Analyse sourcecodes
7. Plugin must work as efficient as possible


## Overview

1. Modelbus
2. 



## Sonar

Sonar is an open platform to manage code quality. It offers reports on duplicated code, coding standards, unit tests, code coverage, complex code, potential bugs, comments and design and architecture.

Sonar consists of 3 components:
* A **database** that stores the configuration and results of quality analysis
* A **web server** that is used to navigate the results of the analyzes and make configuration
* A **client** that will run source code analyzers to compute data on projects

Covering new languages, adding rules engines, computing advanced metrics can be done through a powerful extension mechanism. More than 50 plugins are already available.

Primary supported language is Java. Other languages are supported with extensions. Several open source and commercial extensions can cover the following languages: C, C#, PHP, Flex, Groovy, JavaScript, Python, PL/SQL, COBOL and Visual Basic 6.

It integrates with Maven, Ant and continuous integration tools (Atlassian Bamboo, Jenkins, Hudson).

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

[https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Metrino](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Metrino)