The process runs table stores process runs identified uniquely by a run id and having as attributes start time, end time and a run status that can be running, completed successfully or failed. 

This is the structure of the Process runs table:

Column	        Data type	Constraint	Comment
RUN_ID	        INTEGER	        PRIMARY KEY	Process run id
PROCESS_NAME	VARCHAR2		        Process name
RUN_STATUS	INTEGER		                Run status: 0 = running, 1 = successful, 2 = failed
RUN_START	TIMESTAMP		        Run start time
RUN_END	        TIMESTAMP		        Run end time

