The utxx project implements an asynchronous logging framework with pluggable backends.

The implementation uses a lock-free queue where multiple writers can write messages, and a single I/O thread is used to deque messages and propagate them to configured backends.

Currently the following backends are impelemented:

* disk file
* syslog
* console
* scribe (deprecated)

The framework's implementation is optimized to reduce the log writing latency of a message writer.  Since propagation of log messages to backends is happening asynchronously, there's no penalty on a message writer.

## Using Framework ##

Add the following include:
```c++
#include <utxx/logger.hpp>
```

In your `main()` function initialize the logger by providing it a configuration file:
```c++
int main(int argc, char* argv[])
{
    ...
    const char* cfg = argv[1];
    logger&     log = logger::instance();
    log.init(argv);

    ...

    log.finalize();
    return 0;
}
```

In your code use the `UTXX_LOG_*(Fmt, ...)` macros to write messages to the logger:
```c++
UTXX_LOG_DEBUG("This is message#%d\n", 10);
UTXX_LOG_ERROR("This is an error!\n");
```

If you require to categorize your messages by providing a message category, use
"CLOG" macros `UTXX_CLOG_*(Fmt, ...)`:
```c++
UTXX_CLOG_DEBUG("encoder",   "This is message#%d\n", 10);
UTXX_CLOG_ERROR("main-loop", "This is an error!\n");
```

The `UTXX_LOG(Level)` and `UTXX_CLOG(Level)` logger macros allow streamed '<<' logging:
```c++
UTXX_LOG(ERROR)  << "This is an error #" << 10 << " and bool "
                 << true << ' ' << std::endl;

UTXX_CLOG(ERROR, "main-loop") << "This is an error #" << 10 << " and bool "
                              << true << ' ' << std::endl;
```

## Log Options ##

This backend is used for writing messages to disk file.
The options below may be configured inside the `logger` node:
```
logger {
   ...
}
```
The full configuration schema is defined in the [logger_options.xml](/saleyn/utxx/blob/master/include/utxx/logger/logger_options.xml) file.

|Option                |Type|Default|Description   |
|----------------------|----|-------|--------------|
|show-location         |bool|false|When true the log entries contain File:Line                      |
|show-fun-namespaces   |int |3    |Max number of namespaces included in printing function names.    |
|                      |    |     |* 0 - no function name is printed.                               |
|                      |    |     |* 1 - function name is printed without namespaces.               |
|show-category         |bool|true |When true message category is added to output lines              |
|show-ident            |bool|false|When true logger's ident property is added to output lines       |
|show-thread           |bool|false|When true logging thread id of a message is added to output lines|
|ident                 |str |     |Process's identifier (can use env variables in the name)         |
|timestamp             |str |     |Format of the timestamp (case-insensitive)                       |
|                      |    |     | no/none/no-timestamp            - No timestamp                  |
|                      |    |     | time                            - HH:MM:DD                      |
|                      |    |     | time-msec                       - HH:MM:DD.sss                  |
|                      |    |     | time-usec                       - HH:MM:DD.ssssss               |
|                      |    |     | time-nsec                       - HH:MM:DD.sssssssss            |
|                      |    |     | date                            - YYYYmmdd                      |
|                      |    |     | date-time                       - YYYYmmdd-HH:MM:DD             |
|                      |    |     | date-time-msec                  - YYYYmmdd-HH:MM:DD.sss         |
|                      |    |     | date-time-usec                  - YYYYmmdd-HH:MM:DD.ssssss      |
|                      |    |     | date-time-nsec                  - YYYYmmdd-HH:MM:DD.sssssssss   |
|levels                |str |     |Mask (delimiter: ' |,;') that specifies minimum severity of messages to log (def: '')|
|min-level-filter      |str |     |Minimum severity of messages to log (use ether this one or the 'levels' option)      |
|                      |    |     |false/none/trace/trace{1..5}/debug/notice/info/warning/error/fatal/alert             |
|wait-timeout-ms       |int |1000 |Wait milliseconds before checking queue of log messages                              |
|sched-yield-us        |int |100  |Spill calling sched_yield() for this msec time before sleeping for wait-timeout-ms   |
|silent-finish         |bool|false|When true logger doesn't write completion status to log at termination               |
|handle-crash-signals  |bool|true |When true logger installs signal handlers (may contain one or more 'signals' nodes)  |
|handle-crash-signals.signals|str ||Pipe/comma-delimitted list of signal handlers (def: SIGABRT,SIGFPE,SIGILL,SIGSEGV,SIGTERM) |
|block-signals         |bool|true |Block all signals by the logger's writing thread                                     |

## Disk File Backend Options ##

These options may be configured inside the `logger.file` node:
```
logger {
  file {
    ...
  }
}
```

## Syslog Backend Options ##

This backend is used for writing messages to syslog.
The options below may be configured inside the `logger.syslog` node:
```
logger {
  syslog {
    ...
  }
}
```
|Option                |Type|Default|Description   |
|----------------------|----|-------|--------------|
|levels                |str ||Pipe or comma-delim filter of severity levels (def: info,warning,error,alert,fatal)|
|facility              |str |log-local6|Syslog facility to use (log-user, log-local{0-6}, log-daemon)            |
|show-pid              |bool|true      |When true output includes the pid of current process                     |

## Console Backend Options ##

This backend is used for writing messages to console.
The options below may be configured inside the `logger.console` node:
```
logger {
  console {
    ...
  }
}
```
|Option                |Type|Default|Description                                                                       |
|----------------------|----|-------|----------------------------------------------------------------------------------|
|stdout-levels         |str ||Filter of log severity levels to print to stdout (def: notice,info,warning)              |
|stderr-levels         |str ||Filter of log severity levels to print to stderr (def: error,fatal,alert)                |
|min-stdout-level      |str |notice|Minimum severity of messages to log to stdout (this option overrides stdout-levels)|
|show-location         |bool|false |Overrides logger.show-location option                                              |
|show-ident            |bool|false |Overrides logger.show-ident option                                                 |
