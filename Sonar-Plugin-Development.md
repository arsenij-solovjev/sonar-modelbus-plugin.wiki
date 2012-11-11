## SonarPlugin Development
### Building and Packaging
To create a plugin for Sonar, at least Java 5 is needed. Maven is also required to compile and package the plugin. The [documentation](http://docs.codehaus.org/display/SONAR/User+Guide) of Sonar  says, that a recommanded way is to duplicate one of the example plugins, which can be found in the /plugins directory of the github repository: [https://github.com/SonarSource/sonar-examples](https://github.com/SonarSource/sonar-examples)

It is recommanded to use /plugins/sonar-reference-plugin. The example plugin can be copied by cloning the repository. Github provides the possibility to [download the repository directly](https://github.com/SonarSource/sonar-examples/zipball/master).

The plugin can be built and deployed by executing in the plugin root directory, so for example /path/to/sonar-reference-plugin:

    mvn clean install

Thereafter a JAR file is generated in the /target directory. After copying this JAR to the /extensions/plugin directory of Sonar, the server has to be restarded. There you go, you packaged your own Sonar plugin.

### Creating an own plugin