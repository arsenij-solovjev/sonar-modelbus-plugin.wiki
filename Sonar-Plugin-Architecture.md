A plugin consists of a plugin class and a collection of extension classes.

The plugin class (derived from [SonarPlugin](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/SonarPlugin.html)) is the entry point of the plugin. Here you can declare all extensions that the plugin provides.

An extension class implements the [Extension](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/Extension.html) interface or one of its sub interfaces or sub classes. A short overview with descriptions can be found [here](http://docs.codehaus.org/display/SONAR/Coding+a+Plugin#CodingaPlugin-ExtensionPoints).

All we have to do is to write a plugin class that provides the extensions to sonar like it is done [here](https://github.com/SonarSource/sonar-examples/blob/master/plugins/sonar-reference-plugin/src/main/java/com/mycompany/sonar/reference/ExamplePlugin.java). 

## Extensions

Which extensions are interesting for us? We want to generate metrics from Metrino and enter them into Sonar. So, all we need is a way to define new metric types and a mechanism to measure that metrics for a resource. Maybe we should also define a new "Modelbus" language.

### Metrics

Metric types are introduced by the [Metrics] (http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/measures/Metrics.html) interface. It should be implemented to provide a list of Metrics built by the [Metric.Builder](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/measures/Metric.html) class. The usage of the Builder is shown [here](https://github.com/SonarSource/sonar-examples/blob/master/plugins/sonar-reference-plugin/src/main/java/com/mycompany/sonar/reference/ExampleMetrics.java).

### Measure mechanism

To measure a metric againt a resource, implement the [Sensor](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/batch/Sensor.html) interface. The usage can be seen [here](https://github.com/SonarCommunity/sonar-javascript/blob/master/sonar-javascript-plugin/src/main/java/org/sonar/plugins/javascript/JavaScriptSquidSensor.java).

To calculate a metric on a composite resource like a package, implement the [Decorator](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/batch/Decorator.html) interface. A usage can be found [here](https://github.com/SonarSource/sonar-examples/blob/master/plugins/sonar-reference-plugin/src/main/java/com/mycompany/sonar/reference/batch/RandomDecorator.java)

### Language support

When we want to define a own language for ModelBus, we should write an extension that implements the [Language](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/resources/Language.html) interface or extends the [AbstractLanguage](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/resources/AbstractLanguage.html) class. A usage can be found [here](https://github.com/SonarCommunity/sonar-javascript/blob/master/sonar-javascript-plugin/src/main/java/org/sonar/plugins/javascript/core/JavaScript.java).