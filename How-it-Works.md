# Summary
This page describes how each individual component is working. For a more simplistic guide on how to use the library, click here.

## Components

### Logging Library
The Core class of the library is called Logger. The logger class contains a global log level, a vector of pointers of type LogSinksI, and the name of the logger. Sinks are the most integral part of the logger class because without them, our logs would not go anywhere. They essentially choose the "destination" of where our log message goes. LoggerName is used for identifying the logger that we want to use, and the GlobalLogLevel enables us to choose what our logger can log.

#### LogSinks
The terminology for "Sink" comes from the Spdlog library, which I used for inspiration on how to write a proper logging library. They are essentially the logging strategy that the logger can use. For example, we currently support two types of LoggerSinks ColorConsoleSink and TextFileSink. They both inherit from LogSinksI and implement the function sinkData.The Logger Class does not care how the sinks operate. It takes the necessary logging message and forwards it to each of the loggers configured sinks. If the logger has two configured sinks and the log level is high enough to log to both sinks, then it will.

##### ColorConsole Sink
The only code that the ColorConsoleSink cares about is getting the message to print to the console and with the colored ANSI codes. It is very simple. 

##### TextFile Sink
The TextFileSink is a bit more involved. It has to worry about text file operations, specifically creating the file and ensuring it is in the correct destination. To create a TextFile Sink, it requires three parameters. OutputDirectory, fileName, and logExtension. The constructor can also take an optional fourth parameter which is the individual sinks logging level. By default it is set to NONE, but you can set it to any level you want.

#### Logging Levels
The Logger class has a single Global LogLevel parameter. Each LogSink has a local LogLevel parameter. This enables us to choose different loglevels per sink. It works as follows... IF the global loglevel is set, then EVERY sink will log to the level that the global loglevel is set at, NO MATTER what the individual sink log level is at. If you would like the logger to respect the log levels of each individual sink, then it is imperative that the Global LogLevel is set to NONE. The Global LogLevel is really just a convenience field. If you know that all Sinks will operate at the same LogLevel, then you can just set the Global LogLevel and NOT each individual sink.

#### Logger Registry
Each logger is identified by a name that is assigned to the Logger. This is important because, each Logger will be "registered" into a Global LoggerRegistry where the name acts as the Key. The LoggerRegistry uses a singleton design pattern. This gives us access to any created logger throughout the liftime of the program.