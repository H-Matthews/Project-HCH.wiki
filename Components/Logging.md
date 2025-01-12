# Summary
This page takes an indepth look at how the internals of the Logging Library work. The first section gives a high level overview on how to use the component.

### Classes Covered
1. Logging
2. LogSinksI
3. TextFileSinks
    - The ColorConsoleSink is used the same as TextFileSinks in the examples, just a different constructor
4. LogRegistry

### Class Diagram
[[/images/Simple_Logging_Diagram.png]]

### QuickStart
This section gives a couple of examples on how to use the logging library

#### Ex.1 Creating logger w/TextFile
```
#include "utility/inc/Logging/TextFileSink.hpp"

// Step 1. Create Logger
auto testLogger = std::make_shared<Utility::Logger>("TestLogger");

// Step 2. Setup TextFileSink
auto textFileSink = std::make_shared< Utility::TextFileSink >( "./Test", "Test", ".log" );
textFileSink->setSinkLogLevel(Utility::LogLevel::DEBUG);

// Step 3. Attach Sink to Logger Object
testLogger->addSink(textFileSink);

// Step 4. Register Logger with Registry
Utility::LogRegistry::instance()->registerLogger(testLogger);

// Step 5. Logging Call
testLogger->logInfo("This is a Test Message");
```
##### Description
The code above does the following. 
1. Create a Logger Object. 
    - At this point if you were to try and log something with it, it wouldnt work due to having
      no sinks attached. The sink that you attach to the logger dictates how your log message is logged.
2. Create the TextfileSink since we would like to log messages to a textfile. 
3. Attach the sink to the logger object.
    - You can also use the addSinks() method to add multiple sinks
4. Register logger with the LogRegistry class.
    - LogRegistry is a singleton class design, which allows us to pull the registry from anywhere in the program, and obtain a Logger Object.
5. We are now able to use the logger object to log any messages that we wish.
    - We can log at the following Log Levels DEBUG, INFO, WARN, ERROR

#### Ex.2 Using Factory Functions to create loggers
```
// Creates a logger using a single function
Utility::Logger myLogger = Utility::Factory::createTextFileLogger("LoggerName", "Directory","FileName", "FileExtension", Utility::LogLevel::INFO);
```

##### Description
The factory function was created to reduce the amount of "setup" needed to get a quick logger if you only need it for a single sink. It is simply a convenience function. The code above creates a logger, attaches a TextFileSink to the object, and registers it with the LogRegistry.

### In-depth Knowledge
The Core class of the library is called Logger. The logger class contains a global log level, a vector of pointers of type LogSinksI, and the name of the logger. Sinks are the most integral part of the logger class without them, our logs would not go anywhere. They essentially choose the "destination" of where our log message goes. LoggerName is used for identifying the logger that we want to use, and the GlobalLogLevel enables us to choose what our logger can log.

#### Responsibilities
1. Create objects that allow us to log messages to multiple destinations (sinks).

#### LogSinks
The terminology for "Sink" comes from the Spdlog library, which I used for inspiration on how to write a proper logging library. They are essentially the logging strategy that the logger can use. For example, we currently support two types of LoggerSinks ColorConsoleSink and TextFileSink. They both inherit from LogSinksI and implement the function sinkData.The Logger Class does not care how the sinks operate. It takes the necessary logging message and forwards it to each of the loggers configured sinks. If the logger has two configured sinks and the log level is high enough to log to both sinks, then it will.

##### ColorConsole Sink
The only code that the ColorConsoleSink cares about is getting the message to print to the console and with the colored ANSI codes. It is very simple. 

##### TextFile Sink
The TextFileSink is a bit more involved. It has to worry about text file operations, specifically creating the file and ensuring it is in the correct destination. To create a TextFile Sink, it requires three parameters. OutputDirectory, fileName, and logExtension. The constructor can also take an optional fourth parameter which is the individual sinks logging level. By default it is set to NONE, but you can set it to any level you want.

#### Logging Levels
The Logger class has a single Global LogLevel parameter. Each LogSink has a local LogLevel parameter. This enables us to choose different loglevels per sink. It works as follows... IF the global loglevel is set, then EVERY sink will log to the level that the global loglevel is set at, NO MATTER what the individual sink log level is at. If you would like the logger to respect the log levels of each individual sink, then it is imperative that the Global LogLevel is set to NONE. The Global LogLevel is really just a convenience field. If you know that all Sinks will operate at the same LogLevel, then you can just set the Global LogLevel and NOT each individual sink.

#### Log Registry
Each logger is identified by a name that is assigned to the Logger. This is important because, each Logger will be "registered" into a Global LoggerRegistry where the name acts as the Key. The LoggerRegistry uses a singleton design pattern. This gives us access to any created logger throughout the liftime of the program.