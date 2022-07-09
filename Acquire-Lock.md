In this section we will see how we start two process runs and how we set different application locks on two tables for these two processes.

We will see how only one process can set a write exclusive application lock on a table at a time to write in it and how two parallel processes can set shared application locks on the same table at the same time to read from it. 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/11984161/178126164-5b59bb13-c43e-45a9-9e76-4292f82a42f1.png">

# Step 1: start process run P1

We start process P1 using the procedure start_process in package processing.

<img width="333" alt="image" src="https://user-images.githubusercontent.com/11984161/175311488-76131df5-c384-46fd-af8f-e3d5325a2d80.png">

A new record was inserted in the process runs table with run id 1, process name P1, run status running (0) and end date null.

<img width="574" alt="image" src="https://user-images.githubusercontent.com/11984161/175311258-e0c78818-a461-4bc0-9954-3f42599cb54a.png">

# Step 2: process run P1 acquires WX lock on resource T1

We set a write exclusive application lock on table T1 with run id 1 for process run P1 using the procedure acquire_lock in package application_locking. 

<img width="523" alt="image" src="https://user-images.githubusercontent.com/11984161/175312019-e0f044ca-e6a0-4ae1-b115-3c1837abfb16.png">

A new record was inserted in the applications locks table with lock id 1 on table T1 of type write exclusive (2) set by process run id 1 (P1).

<img width="354" alt="image" src="https://user-images.githubusercontent.com/11984161/175312196-e18b6ed9-ea35-4ac2-8362-b6ff57da985c.png">

# Step 3: process run P1 acquires S lock on resource T2

We set a shared application lock on table T2 for process run P1 using the procedure acquire_lock in package application_locking. 

<img width="515" alt="image" src="https://user-images.githubusercontent.com/11984161/175312948-53717651-88f7-47d2-9441-8efd6b0ba5f8.png">

A new record was inserted in the applications locks table with lock id 2 on table T2 of type shared (1) set by process run id 1 (P1).

<img width="354" alt="image" src="https://user-images.githubusercontent.com/11984161/175313182-b48ae9b6-2d09-44dd-89be-004c3f5b1706.png">

# Step 4: start process run P2

We start process P2 using the procedure start_process in package processing.

<img width="317" alt="image" src="https://user-images.githubusercontent.com/11984161/175313355-513426cc-4475-4935-bcc4-76a681237bd2.png">

A new record was inserted in the process runs table with run id 2, process name P2, run status running (0) and end date null.

<img width="578" alt="image" src="https://user-images.githubusercontent.com/11984161/175313710-ba6a93aa-216e-49df-bd69-46e0ec395c11.png">

# Step 5: process run P2 acquires S lock on resource T2

We set a shared application lock on table T2 for process run P2 using the procedure acquire_lock in package application_locking. 

<img width="511" alt="image" src="https://user-images.githubusercontent.com/11984161/175313941-a205f280-8aab-4407-9084-083f4814e2b2.png">

A new record was inserted in the applications locks table with lock id 3 on table T2 of type shared (1) set by process run id 2 (P2).

<img width="354" alt="image" src="https://user-images.githubusercontent.com/11984161/175314221-392fa6f5-00f7-4b96-a1f3-d79c203a75cf.png">


