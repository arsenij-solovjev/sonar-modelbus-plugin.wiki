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

