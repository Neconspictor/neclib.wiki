Log messages produced by the neclib library can be configured in _**'Gothic II root'/System/neclib/neclib.ini**_ .
This file has the following content (with default values):

````
[LOGGING]
logFile=neclib-log.txt
logInfos=false
logWarnings=false
logErrors=true
logFatals=true
logToZSpy=true
logToFile=true
logToConsole=false
debugEnabled=false
`````

* `logFile` specifies the path (relative) of the file to store log messaeges.

* `logInfos` to `logFatals` specify which log levels should be considered.

* `logToZSpy` if enabled log messages will be printed to zSpy.

* `logToFile` if enabled log messages will be printed to file.

* `logToConsole` prints log messages to system output console. That option is only useful if you have started gothic from the command line.

* `debugEnabled` enables debug messages. This option shouldn't be used, normally, since it might slow down performance.



All log messages will start with `neclib` . This is helpful if you want to filter zSpy log messages with text filtering applied.
