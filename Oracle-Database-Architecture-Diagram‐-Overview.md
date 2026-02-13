1. Oracle Database Architecture 
<img width="994" height="361" alt="image" src="https://github.com/user-attachments/assets/ea5d1473-78eb-458c-99b9-877c431150c7" />

2. Oracle Database Architecture is divided into 3 main parts

1️⃣ Logical Part– System Global Area (SGA)

2️⃣ Background Processes (BG)

3️⃣ Physical Part – Database Files (Storage)

3. System Global Area (SGA)

The System Global Area (SGA) is the shared memory (RAM) allocated when the Oracle database instance starts.

It stores the logical part of the database and is used by all connected users to improve performance.
When the database starts:

When the database starts:

* The SGA is created in RAM

* Background processes are started

* The database becomes ready to accept connections

The SGA contains several components such as:

* Shared Pool

* Database Buffer Cache

* Redo Log Buffer

* Large Pool 

* Java Pool

🔹 Share Pool:
***
<img width="576" height="129" alt="image" src="https://github.com/user-attachments/assets/1eb7c537-1eca-4160-b1e5-9d3bbcfc5be5" />

🔹 Components of Shared Pool:
***
1️⃣ Library Cache

* Stores parsed SQL statements
* Stores execution plans
* Helps in SQL reuse 

2️⃣ Data Dictionary Cache 

* Stores metadata information
* Example: table names, column names, user privileges

3️⃣ Optimizer

* After syntax and dictionary checks, Optimizer selects the best execution plan.

* Generates multiple plans and evaluates cost of each plan.

* Chooses the plan with:

  * Lowest resource usage

  * Minimum time

  * Fastest execution

Think of it like planning a trip: multiple routes considered, best route selected based on time, cost, and resources.

***
Resources, such as RAM and processor availability, are needed to execute a query. The server process considers these resources and chooses the optimum execution plan. Once the plan is determined, the server process accesses the data files in their physical storage location to retrieve the required data.

4. Database Buffer Cache:

* The server process receives a user query.

* It fetches the required data block from the data files.

* The data block is placed into the Database Buffer Cache.

* At this point, the block is called a clean block.

* The server process reads the block from the cache to generate the query result.

* Finally, the result is returned to the user.

5. Background Processes: 

When the database starts, several background processes are automatically initiated. These processes manage and maintain the overall functioning of the database. Some of the key background processes are:
 
<img width="702" height="124" alt="image" src="https://github.com/user-attachments/assets/f947f62c-63f4-45fa-80d4-8ccfe110f082" />

* SMON(System Monitor): This background process performs system-level recovery and maintenance tasks.

* PMON(Process Monitor): This background process is responsible for monitoring and cleaning up after user processes

* DBWn(Database Writer): This background process is responsible for writing modified data from the buffer cache to the data files on disk. Its main tasks are:

  * Writes Dirty Blocks: Saves data blocks that have been changed from the buffer cache to the data files.

  * Improves Performance: Helps free up space in the buffer cache for new queries.

  * Handles Multiple Writers: In large databases, there can be multiple DBWn processe to improve efficiency.

* CKPT (Checkpoint): This background process helps synchronize the database and ensure data consistency. 

  * Updates Data File Headers: Marks in the data files which changes from the buffer cache have been written to disk.

  * Signals DBWn: Tells the Database Writer (DBWn) which dirty blocks need to be written to disk.

  * Reduces Recovery Time: Ensures that, in case of a crash, the database only needs to recover changes made after the last checkpoint.

***


* Incremental Checkpoint

  * Writes only the dirty blocks that have changed since the last checkpoint.

  * Reduces I/O and improves performance in large databases.

* Full Checkpoint

  * Writes all dirty blocks in the buffer cache to disk, regardless of change time.

  * Ensures maximum consistency but can be resource-intensive.

* LGWR (Log Writer): This background process is responsible for writing redo log entries from the redo log buffer to the redo log files on disk.

***
6. The writing occurs in the following four scenarios:

  * Every 3 seconds – periodic writing to keep redo logs up to date.

  * When one-third of the Redo Log Buffer Cache is full – 

  * When a transaction commits – ensures all committed changes are saved to disk.

  * When 1 MB of redo log data is accumulated – triggers a write to maintain efficient log management.

<img width="500" height="269" alt="image" src="https://github.com/user-attachments/assets/b12d0314-3281-4105-9a77-8d808676e4b7" />

***

7. Physical Part: This is where the actual data is stored in the database. The physical storage is divided into three main components:

<img width="704" height="114" alt="image" src="https://github.com/user-attachments/assets/d1fabd34-6864-48bd-b8f8-214fc43792f6" />

Data File

* A data file stores all the database data, including tables and views, in the form of data blocks.

* The Oracle data block size can be 2 KB, 4 KB, 8 KB, 16 KB, or 32 KB, with 8 KB being the industry standard default.

* When a user query is executed, the server process locates the data block containing the required data, copies it, and moves it to the Database Buffer Cache in the System Global Area (SGA) for processing.

Data Block

* A data block is the smallest unit of storage in a database and does not correspond to a full table.

* Data in a table is not stored sequentially as we see it on the screen; instead, values are stored wherever space is available.

Name Id
Cobb 10
Din  12

* In physical storage, values like Cobb and 12 might be stored randomly in different blocks, with pointers connecting them.

* A single data block can contain data from multiple tables, and a table’s rows can be spread across multiple blocks, connected by addresses

***

Types of Data Block:

* Clean Block

* Clear Block or New Block

* Pinned Block

* Dirty Block

<img width="364" height="263" alt="image" src="https://github.com/user-attachments/assets/16ae1c4f-4317-418b-8a7b-6da2c542451b" />

10. Execution Process of DQL Queries

 * User Connects to the Database Instance

 * When a user connects to the database, they connect to the database instance.

A database instance consists of the System Global Area (SGA) and the background processes that manage and maintain the database.

<img width="405" height="252" alt="image" src="https://github.com/user-attachments/assets/798af1ef-0882-46fa-909a-48c5a0292bb4" />

11. The process of COMMIT and ROLLBACK

COMMIT Process:

 * When a user issues a COMMIT, it signals that the current transaction is complete and all changes should be made permanent.

 * The server process ensures that all changes are written to the redo log files by LGWR.

 * The modified data blocks in the Database Buffer Cache (dirty blocks) will eventually be written to the data files by DBWn.

 * After commit, all row-level locks held by the transaction are released.

 * Once committed, the changes cannot be undone by the user.

ROLLBACK Process:

 * When a user issues a ROLLBACK, it signals that the current transaction should be undone.

 * The server process reads the redo log or undo segments to revert all changes made by the transaction.

 * The data in the buffer cache is restored to its previous state.

 * All locks held by the transaction are released.

 * After rollback, it is as if the transaction never happened.

<img width="959" height="325" alt="image" src="https://github.com/user-attachments/assets/6044aff4-84c8-4275-a79f-ff18c3a25098" />

11. When the database starts, the RAM is divided into different areas as part of the database architecture: the System Global Area (SGA), which stores data and control information; the Database Buffer Cache, which holds copies of data blocks from the data files; and the Redo Log Buffer, which stores redo entries that record all changes made to the database to ensure recoverability.

<img width="724" height="215" alt="image" src="https://github.com/user-attachments/assets/0ed18ecf-b155-47d8-b467-ba9b6b75a046" />

13. What is cache HIT?

When required data block is already present in Buffer cache it is called cache Hit.
(e.g - you are studying, Book is already on your table, so you don't need to go to cupboard. This is cache Hit)

14. what is cache Miss ?

When required data block is not present in Buffer cache it is called cache Miss.
(e.g - you need a book, but book is not on table. you must go to cupboard. This is cache Miss)