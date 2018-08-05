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

In your code using the `UTXX_LOG_*(Fmt, ...)` macros to write messages to the logger:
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

The `UTXX_LOG(Level)` and `UTXX_CLOG(Level)` logger macros allow streamed logging use:
```c++
UTXX_LOG(ERROR)  << "This is an error #" << 10 << " and bool "
                 << true << ' ' << std::endl;

UTXX_CLOG(ERROR, "main-loop") << "This is an error #" << 10 << " and bool "
                              << true << ' ' << std::endl;
```

## Log Options ##

|Option|Type   |Default|Description   |
|------|-------|-------|--------------|
|logger.show-location|bool|false|When true the log entries contain File:Line|
|   |   |   |   |   |

## Disk File Backend Options ##

(TODO)

## Syslog Backend Options ##

(TODO)

## Console Backend Options ##

(TODO)