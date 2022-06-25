# PL/SQL Application Locking Framework

PL/SQL Application Locking is a core PL/SQL framework that implements logical locking of objects at application level for applications that use Oracle databases. It can be translated for Microsoft, Postgres or other databases.

# Objects

The framework consists in two tables: process runs and application locks and two packages: processing and application locking. You can read more technical details about the objects in the <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Objects">objects page</a> on wiki and in the sections below.

### Process Runs Table

The <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Process-Runs-Table">process runs table</a> stores process runs identified uniquely by a run id and having as attributes start time, end time and a run status that can be running, completed successfully or failed. 

### Application Locks Table

The <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Application-Locks-Table">application locks table</a> is the core of the framework and stores the logical locks set by the client. A lock is identified uniquely by a lock id, is set on a certain object, by a certain process run id and can have three <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Acquire-Lock-Algorithm">modes</a>: shared, write exclusive or full exclusive. 

### Processing Package

The <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Processing-Package">processing package</a> has two procedures: start process that starts a process with status running and end process that completes a process run and updates its status to successful or failed.

### Application Locking Package

The <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Application-locking-package">application locking package</a> contains the logic of the framework encapsulated in four procedures: acquire lock that adds a logical lock to a certain object by a certain run id, respecting an <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Acquire-Lock-Algorithm">algorithm</a> that allows upgrading certain lock modes, release locks that deletes the locks at the end of a process, get locks that lists the locks on a certain object and release orphan locks that deletes orphan locks on a certain resource left by completed process runs.

# Demo

The demo contains multiple flows of using the PL/SQL Application Locking framework. You can read more technical details about the flows in the <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Demo">demo page</a> on wiki and in the sections below.

### Acquire Lock

In the <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Acquire-Lock">acquire lock</a> page we will see how we start two process runs, how only one process can set a write exclusive application lock on a table at a time to write in it and how two parallel processes can set shared application locks on the same table at the same time to read from it.

### Release Locks

In the <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Release-Locks">release locks page</a> page we will see how we complete one process run successfully and release its locks, while the second process will fail and will not release its locks, leaving orphan locks in the system.

### Release Orphan Locks

In the <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Release-Orphan-Locks">release orphan locks</a> page we will see how we start a third process run that needs to use a table which remained locked by another completed process run and how the third process run will release that orphan lock.




