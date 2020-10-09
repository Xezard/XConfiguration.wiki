Consider the following example:
```java
@Getter
public class MessagesConfiguration
extends Configuration
{
    public MessagesConfiguration(File folder)
    {
        super(folder.getAbsolutePath() + File.separator + "messages.yml");
    }
	
    @ConfigurationField("Hello-world")
    public String helloWorld = "Hello, world!";
}
```

First of all, we need to create our configuration class. 
This class must be inherited from ru.xezard.configurations.Configuration.
In the superclass constructor, you need to pass the full path to file with name for the configuration. 
Inside a class, all declared fields annotated with @ConfigurationField are considered configuration fields. 
The @ConfigurationField annotation value is the path for the field value in the configuration.

In the main class of the plugin:
```java
public class Main
extends JavaPlugin 
{
    private MessagesConfiguration messagesConfiguration = new MessagesConfiguration(this.getDataFolder());

    @Override
    public void onEnable() 
    {
    	/* 
	 * This method automatically creates a configuration file 
	 * if it has not already been created. Also, it fills your class 
	 * with values from the configuration, or vice versa fills the 
	 * configuration with values from the class if there are no 
	 * corresponding fields in the configuration.
	 *
	 * You can also call this method when you want to reload 
	 * the configuration of your plugin.
	 */
        this.messagesConfiguration.load();
		
	/*
	 * After loading the configuration, we can easily get
	 * the values of our fields from the class.
	 */
	this.getLogger().info(this.messagesConfiguration.getHelloWorld());
    }
	
    @Override
    public void onDisable() 
    {
	this.messagesConfiguration = null;
    }
}
```