# Logging: Transparent and Human-Readable Insights
Armature's logging mechanism is designed to provide transparent and human-readable insights into the dependency injection process. It leverages the standard System.Diagnostics.Trace class to output log messages, which can be easily captured and analyzed using any compatible listener.

## HOCON Format: Structured and Easy to Parse
Log messages in Armature are formatted using the HOCON (Human-Optimized Config Object Notation) format. This format offers a clean and structured way to represent data, making it easy for both humans and machines to read and parse. The use of indentation, key-value pairs, and comments enhances the readability and understandability of the logs.

## Log Levels: Filtering and Controlling Output
Armature supports multiple log levels, allowing you to control the verbosity of the output. The available log levels are:

* `None` No logging is performed.
* `Info` Logs essential information about the build process.
* `Verbose` Includes additional details for debugging purposes.
* `Trace` Provides the most detailed logging, including information about every step of the build process.

## Controlling and Refining Log Output
You can enable or disable logging for specific levels using the Log.Enable() and Log.Disable() methods. This gives you granular control over the amount of information logged.

The Log.Enable() and Log.Disable() methods in Armature return an IDisposable object. This design choice offers several benefits:

**Scoped Logging**: By using a using block with the returned IDisposable, you can easily control the scope of logging. The log level will be set to the specified value within the block and automatically reverted to its **previous** state when the block exits. This allows for fine-grained control over logging without having to manually manage log level changes.

**Cleaner Code**: The use of IDisposable and using blocks leads to cleaner and more concise code compared to manually setting and resetting log levels. It also helps to prevent potential errors caused by forgetting to restore the log level after a change.

**Exception Safety**: Even if an exception occurs within the using block, the IDisposable object's Dispose method will still be called, ensuring that the log level is restored correctly. This prevents unintended logging behavior in the event of errors.
