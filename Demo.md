In the next sections you will see a demo with multiple flows of using the PL/SQL Application Locking framework.

The demo will have 3 sections with different scenarios for:
* <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Acquire-Lock">acquire lock</a>: we will see how we start two process runs, how only one process can set a write exclusive application lock on a table at a time to write in it and how two parallel processes can set shared application locks on the same table at the same time to read from it.

    <img width="500" alt="image" src="https://user-images.githubusercontent.com/11984161/178126174-46ae59e8-147c-4b15-8a01-8e85a904a2e1.png">


* <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Release-Locks">release locks</a>: we will see how we complete one process run successfully and release its locks, while the second process will fail and will not release its locks, leaving orphan locks in the system.

    <img width="500" alt="image" src="https://user-images.githubusercontent.com/11984161/178126181-6103a29e-bbc1-457e-bebb-fe5bb7636f57.png">


* <a href="https://github.com/lucienlazar/plsql-application-locking/wiki/Release-Orphan-Locks">release orphan locks</a>: we will see how we start a third process run that needs to use a table which remained locked by another completed process run and how the third process run will release that orphan lock.

    <img width="500" alt="image" src="https://user-images.githubusercontent.com/11984161/178126184-0e745820-793f-4391-9f24-684dbcf845fb.png">


You can download and run the <a href="https://github.com/lucienlazar/plsql-application-locking/blob/main/demo.sql">demo.sql</a> script that contains all the flows of using the PL/SQL Application Locking framework. 