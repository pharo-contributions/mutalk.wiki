Loggers are objects that give feedback on the state of the analysis. They print a message for each step of the analysis, and are especially useful when an error occurs.  
There are 3 loggers for the moment:

* [MTProgressBarLogger](#mtprogressbarlogger)
* [MTNullLogger](#mtnulllogger)
* [MTFileLogger](#mtfilelogger)
* [MTTranscriptLogger](#mttranscriptlogger)


## MTProgressBarLogger

_This is the default logger used by the analysis._  
This logger uses a progress bar to display in real time what the analysis is doing.
To use this logger:
```smalltalk
analysis logger: MTProgressBarLogger new
```

## MTNullLogger

This logger is an empty one, it doesn't log anything.  
To use it:
```smalltalk
analysis logger: MTNullLogger new
```

## MTFileLogger

This logger fills a file with its logging information. You just need to give it a name for the file, and it will create it and fills it.  
To log into a file named "log.txt":
```smalltalk
analysis logger: (MTFileLogger toFileNamed: 'log.txt')
```

## MTTranscriptLogger

This logger does the same as the one above, but fills the transcript of Pharo instead.  
To use this logger:
```smalltalk
analysis logger: MTTranscriptLogger new
```