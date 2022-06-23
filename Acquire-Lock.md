In this section we will see how we start two process runs and how we set application locks on two tables for these two processes.

We will see how only one process can set a write exclusive application lock on a table at a time to write in it and how two processes can set shared application locks on the same table at the same time to read from it. 

## Step 1: start process run P1

We start process P1 using the procedure start_process in package processing.

As a result...

## Step 2: process run P1 acquires WX lock on resource T1

We set a write exclusive application lock on table T1 for process run P1 using the procedure acquire_lock in package application_locking. 

As a result...

## Step 3: process run P1 acquires S lock on resource T2

We set a shared application lock on table T2 for process run P1 using the procedure acquire_lock in package application_locking. 

As a result...

## Step 4: start process run P2

We start process P2 using the procedure start_process in package processing.

As a result...

## Step 5: process run P2 acquires S lock on resource T2

We set a shared application lock on table T2 for process run P2 using the procedure acquire_lock in package application_locking. 

As a result...


