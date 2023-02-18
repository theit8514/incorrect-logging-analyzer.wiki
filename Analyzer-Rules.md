# Current Analyzer Rules

<a id="ILA1001"></a>
## ILA1001: ILogger interface is wrong generic type
The ILogger field in this class is not of the same type as the containing class. This might have been generated or copied from another class.

### Example
```C#
namespace ConsoleApp1
{
    internal class AService
    {
        private readonly ILogger<BService> logger; // ILA1001: ILogger<ConsoleApp1.BService> found, expected ILogger<ConsoleApp1.AService>

        public AService(ILogger<BService> logger)
        {
            this.logger = logger;
        }

        public void Test()
        {
            this.logger.LogInformation("Test");
        }
    }
}
```

<a id="ILA1002"></a>
## ILA1002: ILogger interface with generic type used in static class
The ILogger field in this static class has a generic type argument of another class. Use the non-generic ILogger interface.

### Example
```C#
namespace ConsoleApp1
{
    internal static class StaticService
    {
        private static ILogger<BService> logger; // ILA1002: ILogger<ConsoleApp1.BService> found in static class

        public static void Test()
        {
            logger.LogInformation("Test");
        }
    }
}
```
### Corrected
```C#
namespace ConsoleApp1
{
    internal static class StaticService
    {
        private static ILogger logger;

        public static void Test()
        {
            logger.LogInformation("Test");
        }
    }
}
```