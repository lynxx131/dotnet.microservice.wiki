# Endpoints

Several actuator style endpoints are provided to view application environment, perform health checks and verify application version information.

These endpoints are accessible to anything that can reach the application so for security it is advised you configure your reverse proxy or load balancer to reject outside traffic to the below endpoints.

## Health Endpoint

The health endpoint which is available at `/health` allows a developer to register and carry out health checks on application dependencies such as databases, caching and other services the developer wishes. Useful on its own for quick verification that an application's dependent services are available it also provides a good mechanism for monitoring systems to be able to query application status.

To activate the health endpoint use the following extension method somewhere in your startup class's Configure method:

`app.UseHealthEndpoint();`

Health checks are simple functions that can be registered like so:

```
HealthCheckRegistry.RegisterHealthCheck("SampleOperation", () => SampleHealthCheckOperation());

public static HealthResponse SampleHealthCheckOperation()
{
    return HealthResponse.Unhealthy("Sample operation failed");
}
```

The function passed to the `RegisterHealthCheck` method may perform whatever actions you wish as long as it returns a HealthResponse object to indicate either healthy or unhealthy, providing a message is optional.

A health endpoint with several registered checks returns output similar to the following:

```
{
  "IsHealthy": false,
  "Results": [
    {
      "Name": "MyCustomMonitor",
      "Check": {
        "IsHealthy": true,
        "Message": "Test Message"
      }
    },
    {
      "Name": "MyCustomMonitor2",
      "Check": {
        "IsHealthy": true,
        "Message": "Test Message2"
      }
    },
    {
      "Name": "SampleOperation",
      "Check": {
        "IsHealthy": false,
        "Message": "Sample operation failed"
      }
    }
  ]
}
```

Should any checks fail a 503 service unavailable status code is returned.

## Information Endpoint

The information endpoint available at `/info` simply prints the application assembly name and version. This is useful for verification purposes.

For those who plan to run on .NET Core there is currently no GetCallingAssembly method available in the Core API which is what the info endpoint uses so a small workaround is required.

The following code snippet can be used to support both the full .NET Framework and the .NET CoreCLR:

```
#if DNXCORE50
    app.UseInfoEndpoint(typeof(Startup).GetTypeInfo().Assembly.GetName());
#else
    app.UseInfoEndpoint();
#endif
```

The info endpoint produces the following output:

```
{
  "Name": "aspnet5.microservice.sample",
  "Version": "1.0.0"
}
```

A future update will allow the inclusion of SCM commit information.

## Environment Endpoint

The environment endpoint returns information about the application's current running environment such as:

- Operating system name and version
- .NET Runtime type (.NET Framework, .NET CoreCLR or Mono)
- PID and process start time
- Command line used to start the process
- Environment Variables visible to the process
- Application configuration (Only if using the AppConfig static wrapper bundled with this library)

To activate the environment endpoint use the following extension method in your startup class's Configure method:

`app.UseEnvironmentEndpoint();`

The environment endpoint returns output similar to the following:

```
{
  "ProcessId": 21644,
  "ProcessStartTime": "2015-09-08T11:58:22.7681491+01:00",
  "CommandLine": "\"dnx.exe\"  --appbase \"src\\aspnet5.microservice.sample\" \"Microsoft.Dnx.ApplicationHost\"  --configuration Release \"web\" ",
  "Hostname": "dev-machine",
  "Os": "Windows",
  "OsVersion": "6.2.9200.0",
  "Framework": ".NET Framework",
  "EnvironmentVariables": {
  },
  "ApplicationConfiguration": {
    "memorySource": {
      "key1": "value1",
      "key2": "value2"
    },
    "iniSource": {
      "server": "Microsoft.AspNet.Server.WebListener",
      "server.urls": "http://localhost:5000"
    }
  }
}
```