# Application configuration helper class

The library provides a useful static wrapper around the `Microsoft.Framework.Configuration` group of classes enabling easy application wide access via static helpers. Developers still get to enjoy the freedom offered by Microsoft's new configuration layer such as being able to register as many different combination of configuration sources as you desire.

This is primarily aimed at those who want easy access to application configuration without having to write their own helpers or use dependency injection

To get started you define your configuration source as normal:

```
Dictionary<string, string> collection = new Dictionary<string, string>() { { "key1", "value1" }, { "key2", "value2" } };
var config1 = new ConfigurationBuilder().AddInMemoryCollection(collection).Build();
```

Then pass the built configuration object into the static wrapper:

```
AppConfig.AddConfigurationObject(config1, "memorySource");
```

The second argument is a unique name for this configuration instance which will be used when you come to retrieve values from it later and if you opted to enable the `/env` endpoint the configuration source name will be visible there too.

To retrieve values simply do:

```
AppConfig.Get("memorySource", "key1");
```

Where "memorySource" is the unique name you gave to the particular configuration instance you want to retrieve a value from.

A configuration object can be removed from the list of active instances by running:

```
AppConfig.RemoveConfigurationObject("memorySource");
```