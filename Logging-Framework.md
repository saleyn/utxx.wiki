The utxx project implements an asynchronous logging framework with pluggable backends.

The implementation uses a lock-free queue where multiple writers can write messages, and a single I/O thread is used to deque messages and propagate them to configured backends.

Currently the following backends are impelemented:

* disk file
* syslog
* console
* scribe (deprecated)

The framework's implementation is optimized to reduce the log writing latency of a message writer.  Since propagation of log messages to backends is happening asynchronously, there's no penalty on a message writer.

Log Options
===========

(TODO)

Disk File Backend Options
========================

(TODO)

Syslog Backend Options
======================

(TODO)

Console Backend Options
=======================

(TODO)