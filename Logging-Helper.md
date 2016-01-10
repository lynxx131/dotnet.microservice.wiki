# Logging Helper class

The Dotnet Microservice library includes a Logging helper for those who want a simple logging system without bringing in external dependencies.

To enable logging simply call the following in your code:

```
ApplicationLog.AddConsole();
```

or for file based logging:

```
ApplicationLog.AddFile("file_path");
```

To log a message you need to create a logger instance and then call the method representing the level of the message you want to log:

```
// To prefix log message with a fully qualified class name
Logger logger = ApplicationLog.CreateLogger<SomeClass>();

// Or provide a string prefix
Logger logger = ApplicationLog.CreateLogger("SomeName");

// Then log a message
logger.info("Some message");
```

Typical use would be to create a logger instance in a similar manner to log4net:

```
public class SomeClass
{
    private static readonly Logger Log = ApplicationLog.CreateLogger<SomeClass>();

    public void SomeMethod()
    {
        Log.Info("Something");
    }
}
```