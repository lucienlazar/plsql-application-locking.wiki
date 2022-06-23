In the next sections you will see a demo with multiple flows of using the PL/SQL Application Locking framework.

The demo will have 3 sections with different scenarios for:
* <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Acquire-Lock">acquire lock</a>: we will see how we start two process runs, how only one process can set a write exclusive application lock on a table at a time to write in it and how two parallel processes can set shared application locks on the same table at the same time to read from it.
* <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Release-Locks">release locks</a>: we will see how we complete one process run successfully and release its locks, while the second process will fail and will not release its locks, leaving orphan locks in the system.
* <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Release-Orphan-Locks">release orphan locks</a>: we will see how we start a third process run that needs to use a table which remained locked by another completed process run and how the third process run will release that orphan lock.

You can download and run the <a href="https://github.com/lucienlazar/plsql-application-locking/blob/main/demo.sql">demo.sql</a> script that contains all the flows of using the PL/SQL Application Locking framework. 