In this section we will see how we start a third process run that needs to use a table which remained locked by another completed process run and how the third process run will release that orphan lock.

After failing to acquire a lock on the table already locked, the third process run will check the locks on that resource and release the orphan lock. After the orphan lock is released, the third process run will be able to acquire the lock on the table. 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/11984161/178126132-d77d6db6-e0aa-417b-b996-830240a4843b.png">

# Step 8: start process run P3

We start process P3 using the procedure start_process in package processing.

<img width="312" alt="image" src="https://user-images.githubusercontent.com/11984161/175319424-6388dc56-390a-4769-9abd-d30a0e33a116.png">

A new record was inserted in the process runs table with run id 3, process name P3, run status running (0) and end date null.

<img width="737" alt="image" src="https://user-images.githubusercontent.com/11984161/175319662-d1fa0fa8-02be-436c-8ea6-f2db5f924144.png">

# Step 9: P3 tries to acquire FX lock on resource T2 but fails

We attempt to set a full exclusive application lock on table T2 with run id 3 for process run P3 using the procedure acquire_lock in package application_locking but the output parameter v_lock_id is returned null, meaning that the attempt failed. 

<img width="513" alt="image" src="https://user-images.githubusercontent.com/11984161/175320220-e28b8c97-d11d-40ba-b5c8-3afe80c5cbb1.png">

No new record was inserted in the applications locks table because the acquire lock failed.

<img width="350" alt="image" src="https://user-images.githubusercontent.com/11984161/175323674-fb347e06-b1c1-4a88-88c4-bcc74a4d120e.png">

# Step 10: P3 checks the locks on resource T2

We check the existing application locks on table T2 using the procedure get_locks_on_resource in package application_locking. 

<img width="608" alt="image" src="https://user-images.githubusercontent.com/11984161/175324105-1356dae0-21f3-4fb3-ad5a-4723744f394d.png">

There is a record in the applications locks table with lock id 2 on table T2 of type shared (1) set by process run id 2 (P2).

<img width="350" alt="image" src="https://user-images.githubusercontent.com/11984161/175324385-e7957d48-652a-4287-8462-bef2f24c34de.png">

# Step 11: P3 releases the orphan lock on resource T2

We release the orphan locks on table T2 using the procedure release_orphan_locks_on_resource in package processing.

<img width="831" alt="image" src="https://user-images.githubusercontent.com/11984161/175324757-46bdd2a2-8e96-497d-8128-10e2d5c27a20.png">

There are no more records in the applications locks table, meaning that the orphan lock was deleted.

<img width="317" alt="image" src="https://user-images.githubusercontent.com/11984161/175324979-349157f7-3acd-464d-b248-eb9a2f44c453.png">

Now, process run P3 can acquire the full exclusive application lock on table T2.
