A plugin consists of a plugin class and a collection of extension classes.

The plugin class (derived from [SonarPlugin](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/SonarPlugin.html)) is the entry point of the plugin. Here you can declare all extensions that the plugin provides.

An extension class implements the [Extension](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/Extension.html) interface or one of its sub interfaces or sub classes. A short overview with descriptions can be found [here](http://docs.codehaus.org/display/SONAR/Coding+a+Plugin#CodingaPlugin-ExtensionPoints).

All we have to do is to write a plugin class that provides the extensions to sonar like it is done [here](https://github.com/SonarSource/sonar-examples/blob/master/plugins/sonar-reference-plugin/src/main/java/com/mycompany/sonar/reference/ExamplePlugin.java). 

    public final class ExamplePlugin extends SonarPlugin {
      // This is where you're going to declare all your Sonar extensions
      public List getExtensions() {
        return Arrays.asList(
            // Definitions
            ExampleMetrics.class,
            // Batch
            ExampleSensor.class, RandomDecorator.class,
            // UI
            ExampleFooter.class, ExampleRubyWidget.class);
      }
    }

## Extensions

Which extensions are interesting for us? We want to generate metrics from Metrino and enter them into Sonar. So, all we need is a way to define new metric types and a mechanism to measure that metrics for a resource. Maybe we should also define a new "Modelbus" language.

### Metrics

Metric types are introduced by the [Metrics] (http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/measures/Metrics.html) interface. It should be implemented to provide a list of Metrics built by the [Metric.Builder](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/measures/Metric.html) class. The usage of the Builder is shown [here](https://github.com/SonarSource/sonar-examples/blob/master/plugins/sonar-reference-plugin/src/main/java/com/mycompany/sonar/reference/ExampleMetrics.java).

    public final class ExampleMetrics implements Metrics {
      public static final Metric MESSAGE = new Metric.Builder("message_key", "Message", Metric.ValueType.STRING)
          .setDescription("This is a metric to store a well known message")
          .setDirection(Metric.DIRECTION_WORST)
          .setQualitative(false)
          .setDomain(CoreMetrics.DOMAIN_GENERAL)
          .create();
    
      public static final Metric RANDOM = /* ... */;
    
      // getMetrics() method is defined in the Metrics interface and is used by
      // Sonar to retrieve the list of new metrics
      public List<Metric> getMetrics() {
        return Arrays.asList(MESSAGE, RANDOM);
      }
    }

### Measure mechanism

To measure a metric againt a resource, implement the [Sensor](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/batch/Sensor.html) interface. A detailed usage can be seen [here](https://github.com/SonarCommunity/sonar-javascript/blob/master/sonar-javascript-plugin/src/main/java/org/sonar/plugins/javascript/JavaScriptSquidSensor.java).

    public class ExampleSensor implements Sensor {
      public boolean shouldExecuteOnProject(Project project) {
        // This sensor is executed on any type of projects
        return true;
      }

      public void analyse(Project project, SensorContext sensorContext) {
        Measure measure = new Measure(ExampleMetrics.MESSAGE, "Hello World!");
        sensorContext.saveMeasure(measure);
      }
    }

To calculate a metric on a composite resource like a package, implement the [Decorator](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/batch/Decorator.html) interface. A usage can be found [here](https://github.com/SonarSource/sonar-examples/blob/master/plugins/sonar-reference-plugin/src/main/java/com/mycompany/sonar/reference/batch/RandomDecorator.java)

    public class RandomDecorator implements Decorator {
      public boolean shouldExecuteOnProject(Project project) {
        // Execute only on Java projects
        return StringUtils.equals(project.getLanguageKey(), Java.KEY);
      }
    
      public void decorate(Resource resource, DecoratorContext context) {
        // This method is executed on the whole tree of resources.
        // Bottom-up navigation : Java methods -> Java classes -> files -> packages -> modules -> project
        if (Scopes.isBlockUnit(resource)) {
          // Sonar API includes many libraries like commons-lang and google-collections
          double value = RandomUtils.nextDouble();
          // Add a measure to the current Java method
          context.saveMeasure(ExampleMetrics.RANDOM, value);
        } else {
          // we sum random values on resources different than method
          context.saveMeasure(ExampleMetrics.RANDOM, MeasureUtils.sum(true, context.getChildrenMeasures(ExampleMetrics.RANDOM)));
        }
      }
    }

### Language support

When we want to define a own language for ModelBus, we should write an extension that implements the [Language](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/resources/Language.html) interface or extends the [AbstractLanguage](http://docs.sonarsource.org/latest/apidocs/index.html?org/sonar/api/resources/AbstractLanguage.html) class. A usage can be found [here](https://github.com/SonarCommunity/sonar-javascript/blob/master/sonar-javascript-plugin/src/main/java/org/sonar/plugins/javascript/core/JavaScript.java).

    public class JavaScript extends AbstractLanguage {
      public static final String KEY = "js";
      private Configuration configuration;

      public JavaScript(Configuration configuration) {
        super(KEY, "JavaScript");
        this.configuration = configuration;
      }
    
      public Configuration getConfiguration() {
        return this.configuration;
      }
    
      public String[] getFileSuffixes() {
        String[] suffixes = configuration.getStringArray(JavaScriptPlugin.FILE_SUFFIXES_KEY);
        if (suffixes == null || suffixes.length == 0) {
          suffixes = StringUtils.split(JavaScriptPlugin.FILE_SUFFIXES_DEFVALUE, ",");
        }
        return suffixes;
      }
    }