Log messages produced by the neclib library can be configured in _**'Gothic II root'/System/Nec/Nec.ini**_ .
This file has the following content (with default values):

````
[LOGGING]
logFile=Nec_log.txt
logInfos=false
logWarnings=false
logErrors=true
logFatals=true
logToZSpy=true
logToFile=true
logToConsole=false
debugEnabled=false
`````
`debugEnabled` enables debug messages. This option shouldn't be used, normally. 

All log messages will start with `neclib` . This is helpful if you want to filter zSpy log messages with text filtering applied.
