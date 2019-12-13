# Background information

The AiiDA daemon runs processes by launching workers which each have a finite number of slots representing the number of simultaneous (in the coroutine sense) processes that they can run.  Each worker maintains a single connection to the database.

This choice of implementation was guided by the following constraints:
1. There is a database connection limit (typically 100 for ubuntu) which should be respected
2. Threads don't always play nice with `Django` or `sqlalchemy` and indeed `Django` uses a [separate connection per thread](https://docs.djangoproject.com/en/3.0/ref/databases/#caveats).

# Problems

There are a number of problems with the current solution, some of which have been discussed in [#1397](https://github.com/aiidateam/aiida-core/issues/1397).  Specifically:
1. AiiDA workflows are allowed to block for lengthy periods of time e.g. if carrying out a complex local calculation.  This means that other processes on the same worker are blocked (and can't even receive message), this makes it undesirable to have too many on the same worker.
2. Workchains may spawn child processes which they wait on, however if there are no more slots left this child will never run and the parent will wait indefinitely whilst blocking a slot.

# Possible solutions

1. Is is tempting to try and pull a waiting parent processes off a worker to allow the child to run and then re-create it allowing it to continue once the child finishes.  The problem with this is that the parent would then not be able to receive messages and be unable to be killed, paused, etc.
