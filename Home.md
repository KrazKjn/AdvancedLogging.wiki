Welcome to the AdvancedLogging wiki!

The AdvancedLogging solution is a comprehensive logging framework designed to enhance the logging capabilities of C# and VB.NET applications. It includes various projects targeting different aspects of logging, such as advanced logging mechanisms, Auto Coder for automated code rewriting adding logging and error handling, and unit tests to ensure the reliability of the logging framework. The solution focuses on unhandled exceptions and provides a robust logging mechanism to capture and handle unhandled errors effectively and verbosely. In essence, the AdvancedLogging solution aims to provide DEBUGGING Session level information to the support staff. The solution support Log4Net and SeriLog and any other logging framework. Other noteworthy features include the ability trace thread instances and indented logging showing call hierarchy. Included is a large set of Extension classes providing Web and Data "Retry on Timeout" methods for many of the action Methods. The extension functions support Max Retries, Retry Delay, Incremented Timeout Value, and logging.

    /// <param name="retries">The number of times to retry the request if it fails.</param>
    /// <param name="retryWaitMS">The wait time in milliseconds between retries.</param>
    /// <param name="autoTimeoutIncrement">The increment value for the timeout in case of a timeout exception.</param>

The ApplicationSettings library is able to monitor the Application Config file and reload changes at run-time.

Examples will be created as time permits. Until then, use the AdvancedLogging.TestConsoleApp project as a beginning point.
