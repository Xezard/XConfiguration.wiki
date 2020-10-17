In general, to save some value to the yml configuration, you just need to change the value of a field in the configuration class and call configuration.save() method.

Examples:
```java
@Getter
@Setter
public class ExampleConfiguration
extends Configuration
{
    public ExampleConfiguration(File folder)
    {
        super(folder.getAbsolutePath() + File.separator + "example.yml");
    }
	
    @ConfigurationField("Test-string")
    public String test = "test";

    @ConfigurationField("Test-list")
    public List<String> testList = Arrays.asList("test", "another test");

    @ConfigurationField("Test-map")
    public Map<String, String> testMap = new HashMap<String, String> ()
    {{
        this.put("test key", "test value");
        this.put("another test key", "another test value");
    }};
}
```

Some example place in our code, where do we want to change the value in the configuration and store it:
```java
this.configuration.setTest("modified test");
this.configuration.getTestList().add("modified list");
this.configuration.getTestMap().put("modified test key", "modified test value");

this.configuration.save();
```