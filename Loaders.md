There are situations when you need to load an unknown number of objects from different configuration files. 
For example, loading a lot of menu objects, or loading translations for your plugin. 
In such cases, ConfigurationsLoaders comes to the rescue.

In order to use ConfigurationLoaders, you first need to create a template class for loaded configurations.
Example:
```java
@Getter
public class TemplateConfiguration
extends Configuration
{
    /*
     * In the constructor, you need to specify one string argument, 
     * which will be the path to each loaded file
     */
    public TemplateConfiguration(String pathToFile)
    {
        super(pathToFile);
    }

    /*
     * Here we specifying an object that will necessarily be in each of the loaded configurations. 
     * You don't need to initialize it here)
     */ 
    @ConfigurationField("Complex-object")
    private ExampleObject object;
}
```

Now go to the main class of your plugin:
```java
public class Main
extends JavaPlugin 
{
    private List<ExampleObject> exampleObjects = new ArrayList<> ();

    @Override
    public void onEnable() 
    {
        List<TemplateConfiguration> templateExampleConfigurations = ConfigurationsLoaders.fromPath
        (
                TemplateConfiguration.class,
                this.getDataFolder() + File.separator + "test", // We indicate the path and name of the folder in which our files are located
                true // if true - ConfigurationLoader will load all files from all folders in specified "test" directory.
        );

        templateExampleConfigurations.forEach((template) -> this.exampleObjects.add(template.getObject()));
    }
}
```
That's all :D