In this section we will see how we complete the two process runs and how we release the application locks for one of these two processes.

The first process will complete successfully and release its locks, while the second process will fail and will not release its locks, leaving orphan locks in the system. 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/11984161/178126152-992bc405-e519-43ba-9421-d14c20100bb1.png">

# Step 6: complete process run P1 successfully and release its locks

We complete process P1 using the procedure end_process in package processing with status completed successfully (1).

<img width="726" alt="image" src="https://user-images.githubusercontent.com/11984161/175316648-51656252-bebf-4984-9928-d339e6dfce6b.png">

The record with run id 1 from the process runs table was updated with run status completed successfully (1) and current date as end date.

<img width="737" alt="image" src="https://user-images.githubusercontent.com/11984161/175317081-6799c829-1b0c-4587-a8ff-0ddb49c0c44e.png">

The locks with lock id 1 and 2 from the application locks table belonging to run id 1 were deleted.

<img width="348" alt="image" src="https://user-images.githubusercontent.com/11984161/175317411-fff34db1-76bc-42d8-8430-ec8138de77c3.png">

# Step 7: complete process run P2 with errors and do not release its locks

We complete process P2 using the procedure end_process in package processing with status failed (2).

<img width="583" alt="image" src="https://user-images.githubusercontent.com/11984161/175317868-9d3a0643-3a66-485c-b1d5-3c8b02846beb.png">

The record with run id 2 from the process runs table was updated with run status failed (2) and current date as end date.

<img width="739" alt="image" src="https://user-images.githubusercontent.com/11984161/175318121-1d8f41e0-7e01-4041-9d79-b144ebc9b7a5.png">

The lock with lock id 3 from the application locks table belonging to run id 2 remained.

<img width="350" alt="image" src="https://user-images.githubusercontent.com/11984161/175318351-356019ad-ddcd-4a7a-86b3-99f80d0116fc.png">
