# Unit 4: Exam Question Bank & Model Solutions

> **Note:** Only **Unit 4** questions (Parallel Algorithm Design & Message-Passing / MPI) from the pasted papers are solved below. OpenACC questions (Unit 5) have been filtered out.

---

## Question 1: Critical Path Length & Average Degree of Concurrency (Fig 1.4) [02–04 Marks]

### Problem:
For the task-dependency graph shown in **Fig 1.4**, calculate the **critical path length** and **average degree of concurrency**.

![Fig 1.4 Task Dependency Graph](../images/fig_1_4_task_graph_question.jpg)

### Step-by-Step Solution:

1. **List All Task Weights (Work):**
   * $\text{Task } 1 = 10$, $\text{Task } 2 = 10$, $\text{Task } 3 = 10$, $\text{Task } 4 = 10$
   * $\text{Task } 5 = 6$, $\text{Task } 6 = 11$, $\text{Task } 7 = 7$

2. **Calculate Total Amount of Work:**
   $$\text{Total Work} = 10 + 10 + 10 + 10 + 6 + 11 + 7 = \mathbf{64}$$

3. **Find All Paths from Start Nodes (Tasks 1–4) to Finish Node (Task 7):**
   * $\text{Task } 4 \to \text{Task } 7 = 10 + 7 = 17$
   * $\text{Task } 3 \to \text{Task } 6 \to \text{Task } 7 = 10 + 11 + 7 = 28$
   * $\text{Task } 1 \to \text{Task } 5 \to \text{Task } 6 \to \text{Task } 7 = 10 + 6 + 11 + 7 = \mathbf{34}$
   * $\text{Task } 2 \to \text{Task } 5 \to \text{Task } 6 \to \text{Task } 7 = 10 + 6 + 11 + 7 = \mathbf{34}$

4. **Critical Path Length (Longest Path):**
   $$\text{Critical Path Length} = \mathbf{34}$$

5. **Average Degree of Concurrency:**
   $$\text{Average Degree of Concurrency} = \frac{\text{Total Work}}{\text{Critical Path Length}} = \frac{64}{34} \approx \mathbf{1.88}$$

---

## Question 2: Quick 1–2 Mark Definitions & Syntax

### 1.5 Define Mapping. [01 Mark]
* **Mapping** is the process of assigning **tasks** (created by decomposition) onto **processes** (or processors) for execution, with the goal of minimizing total runtime by balancing workload and reducing inter-process communication.

### 1.6 Give the syntax for `MPI_Send` and `MPI_Recv`. [02 Marks]
```c
int MPI_Send(void *buf, int count, MPI_Datatype datatype,
             int dest, int tag, MPI_Comm comm);

int MPI_Recv(void *buf, int count, MPI_Datatype datatype,
             int source, int tag, MPI_Comm comm, MPI_Status *status);
```

### 1.7 Give the basic structure of an MPI Program. [02 Marks]
```c
#include <stdio.h>
#include <mpi.h>

int main(int argc, char *argv[]) {
    int npes, myrank;

    MPI_Init(&argc, &argv);                       // 1. Initialize MPI
    MPI_Comm_size(MPI_COMM_WORLD, &npes);         // 2. Total number of processes
    MPI_Comm_rank(MPI_COMM_WORLD, &myrank);       // 3. Current process ID (rank)

    printf("Hello from process %d of %d\n", myrank, npes);

    MPI_Finalize();                               // 4. Clean up and exit MPI
    return 0;
}
```

### 1.11 Differentiate between Fine-Grained and Coarse-Grained Decomposition. [02 Marks]

| Feature | Fine-Grained Decomposition | Coarse-Grained Decomposition |
|:---|:---|:---|
| **Number & Size of Tasks** | Splits the problem into a **large number of small tasks**. | Splits the problem into a **small number of large tasks**. |
| **Degree of Concurrency** | **High** (more tasks can run in parallel). | **Low** (fewer tasks available at once). |
| **Communication Overhead** | **Higher** (more frequent inter-task communication). | **Lower** (more work done locally before communicating). |
| **Example ($y = A \times b$)** | $n$ tasks, each computing $1$ row dot product. | $4$ tasks, each computing $n/4$ row dot products. |

---

## Question 3: Differentiate Between Exploratory Decomposition and Hybrid Decomposition. [02 Marks]

### Model Answer:

| Feature | Exploratory Decomposition | Hybrid Decomposition |
|:---|:---|:---|
| **Core Idea** | Partitions a **search space** into branches and searches them in parallel; stops all tasks as soon as one finds a solution. | **Combines two or more** decomposition techniques (e.g., Data + Recursive) in different stages of an algorithm. |
| **Purpose** | Designed for **search/optimization problems** (e.g., 15-puzzle, tree search). | Used when a **single technique** alone cannot give enough concurrency or good load balance. |
| **Work Done vs. Serial** | Can do **less, equal, or more** work than serial (anomalous speedups). | Improves efficiency and scalability across multi-stage problems (e.g., finding min of $n$ items, Parallel Quicksort). |

---

## Question 4: Recursive Decomposition with Detailed Steps (Quicksort Example). [06–07 Marks]

### Model Answer:
**Recursive decomposition** extracts parallelism from problems solved using **divide-and-conquer**:
1. **Divide** the problem into smaller independent subproblems.
2. **Solve** those subproblems recursively in parallel.
3. **Combine** the results if needed.

### Detailed Steps Using Quicksort:
Consider sorting an unsorted sequence $A$ of $n$ elements using Quicksort:

1. **Step 1 — Root Task (Initial Partition):**
   * A single process picks a **pivot element $x$** from $A$.
   * It partitions $A$ into two subarrays:
     * $A_0$: all elements $< x$
     * $A_1$: all elements $\ge x$
2. **Step 2 — Spawn Parallel Subtasks:**
   * Sorting $A_0$ and sorting $A_1$ are now **completely independent**.
   * Two parallel tasks are created—one sorts $A_0$ and the other sorts $A_1$ **concurrently**.
3. **Step 3 — Recursive Splitting:**
   * Each task picks its own pivot and splits its subarray into two smaller subarrays, spawning 4 tasks at the next level, then 8, and so on.
4. **Step 4 — Base Case (Termination):**
   * Splitting stops when a subarray contains only **1 element** (already sorted).

```
                  [ Unsorted Array (12 elements) ]     <-- Level 0: 1 task
                     /                        \
            [ Subarray A0 ]              [ Subarray A1 ]   <-- Level 1: 2 tasks in parallel
              /         \                  /         \
          [ ... ]     [ ... ]          [ ... ]     [ ... ] <-- Level 2: 4 tasks in parallel
```

---

## Question 5: Explain the Four Characteristics of Tasks in a Parallel Algorithm. [08 Marks]

### Model Answer:
The choice of a good mapping scheme depends heavily on **four task characteristics**:

1. **Task Generation (Static vs. Dynamic):**
   * *Static:* All tasks and their dependencies are **known before execution starts** (e.g., Matrix Multiplication, `RECURSIVE_MIN`).
   * *Dynamic:* Tasks are created **at runtime** based on input values; the task graph shape is not known beforehand (e.g., Quicksort, dynamic 15-puzzle search).
2. **Task Size (Uniform vs. Non-Uniform):**
   * Task size is the relative time/work required to finish a task.
   * *Uniform:* All tasks take roughly the same time (e.g., matrix blocks) $\to$ easy to balance.
   * *Non-Uniform:* Task sizes vary widely (e.g., Quicksort subarrays) $\to$ harder to balance.
3. **Knowledge of Task Size (Known vs. Unknown):**
   * *Known:* Task execution time is predictable beforehand (e.g., Matrix Multiplication).
   * *Unknown:* Execution time cannot be predicted ahead of time (e.g., 15-puzzle—you don't know how many moves lead to the goal). Requires dynamic load balancing.
4. **Size of Data Associated with Tasks:**
   * A process needs a task's data to run it, so data size vs. computation size affects mapping:
     * *Small input, large compute:* 15-puzzle (one small $4 \times 4$ board state takes huge search time).
     * *Large input, tiny output:* Finding minimum of a list (output is 1 number).
     * *Equal input/output:* Parallel Quicksort.

---

## Question 6: Explain the Difference Between Task Interaction Graphs and Task Dependency Graphs with an Example. [06 Marks]

### Model Answer:

| Feature | Task-Dependency Graph | Task-Interaction Graph |
|:---|:---|:---|
| **What it represents** | **Execution order** constraints (which task must finish before another can start). | **Communication / data-sharing** patterns between tasks. |
| **Graph Type** | Always a **Directed Acyclic Graph (DAG)**. | Usually **undirected** (directed only if data flows one way). |
| **Edge Meaning** | Directed edge $A \to B$: Task $B$ cannot start until Task $A$ finishes. | Edge $(A, B)$: Tasks $A$ and $B$ share or exchange data. |
| **Edge Relationship** | Subset of interaction graph edges (can even have **zero edges** if tasks are independent). | Usually a **superset** of dependency graph edges (includes shared-input communication even between independent tasks). |

### Example: Dense Matrix-Vector Multiplication ($y = A \times b$)
* Each Task $i$ computes $y[i] = \text{row } i \text{ of } A \times b$.
* **Task-Dependency Graph:** Has **zero edges** (all $n$ tasks are completely independent and can run at the same time).
* **Task-Interaction Graph:** Still has **edges**, because every task needs access to the shared input vector $b$ (and in sparse matrix-vector multiplication, Task $i$ has edges to every Task $j$ whose $b[j]$ it needs).

---

## Question 7: Compare Static and Dynamic Mapping Techniques for Load Balancing. [04–06 Marks]

### Model Answer:

| Feature | Static Mapping | Dynamic Mapping (Dynamic Load Balancing) |
|:---|:---|:---|
| **When tasks are mapped** | **Before** program execution begins. | **During** execution (at runtime). |
| **Best Suited For** | Statically generated tasks with **known, uniform** sizes. | Dynamically generated tasks or **unknown / non-uniform** task sizes. |
| **Design Complexity** | **Simple** to design and code. | **More complex** (especially in message passing). |
| **Runtime Overhead** | Low (no runtime queue or work-stealing needed). | Higher (central queue bottleneck or distributed work-transfer messages). |
| **Common Schemes** | 1D/2D Block, Block-Cyclic, Randomized Block, Graph Partitioning. | Centralized (Master-Slave, Self/Chunk Scheduling) & Distributed Work Stealing. |

---

## Question 8: Taking an Example of the 15-Puzzle Problem, Illustrate Exploratory Decomposition. [08 Marks]

### Model Answer:
**Exploratory decomposition** is used for problems that **search a state space** for a solution. The search space is split into parts and explored in parallel; as soon as **one** task finds the solution, all other tasks stop.

### 15-Puzzle Example:
* **The Problem:** A $4 \times 4$ grid has 15 numbered tiles (`1–15`) and 1 empty slot. Sliding a neighbor tile into the empty slot creates up to $4$ new board configurations. Starting from an initial board, we want a sequence of moves to reach the target board.
* **Parallel Steps:**
  1. **Initial Expansion (Serial):** Starting from the initial board, expand a few levels of the search tree (Breadth-First Search) until there are enough leaf board states (e.g., 4 or more).
  2. **Parallel Search:** Assign each leaf configuration to a separate **Task** ($T_1, T_2, T_3, T_4$) to explore its subtree concurrently.
  3. **Early Termination:** As soon as one task (say, Task 4) reaches the goal configuration, it broadcasts a stop signal and all other tasks terminate immediately.

```
                   [ Initial 15-Puzzle Board ]
                  /       |           |       \
            [State A]  [State B]  [State C]  [State D]
               │          │          │          │
             Task 1     Task 2     Task 3     Task 4  ──► (Finds Goal! Stop Tasks 1–3)
```

* **Anomalous Speedup:** Because unfinished tasks stop early, parallel work can be **much smaller** than serial work (superlinear speedup if Task 3 finds the goal immediately) OR **much larger** (if the goal is at the end of Task 1, Tasks 2–4 do wasted work).

---

## Question 9: Illustrate Any 4 Parallel Algorithm Models in Detail. [09–10 Marks]

### Model Answer:

### 1. Data-Parallel Model
* **Idea:** The **same operation** is applied simultaneously to **different parts of a dataset**.
* **How it works:** Data (e.g., an array or matrix) is partitioned uniformly and mapped **statically** onto processes. Computation runs in phases separated by synchronization/data exchange.
* **Example:** Dense Matrix Multiplication ($C = A \times B$). Scales naturally as problem size grows.

### 2. Task Graph Model
* **Idea:** Computations are modeled explicitly as a **task-dependency graph (DAG)**, and tasks are mapped **statically** based on the graph's edges to minimize communication.
* **When used:** When each task has **large data** compared to its computation (so moving tasks at runtime would be too costly).
* **Example:** Parallel Quicksort, Sparse Matrix Factorization.

### 3. Work Pool (Task Pool) Model
* **Idea:** Tasks sit in a shared (centralized or distributed) **work pool** with **no fixed pre-mapping**. Any idle process grabs any available task dynamically.
* **When used:** When **task sizes are unknown/irregular** and task **data is small** compared to computation. (If dynamic and decentralized, requires a **termination detection** algorithm.)
* **Example:** Chunk-scheduled loops, parallel 15-puzzle tree search.

### 4. Master-Slave (Manager-Worker) Model
* **Idea:** One **Master** process generates tasks and assigns them to **Worker** processes.
* **Key points:** Naturally two-way, works well in both shared memory and message passing. Must keep tasks coarse enough so the Master does not become a **bottleneck**.
* *(Note: A **5th model — Pipeline / Producer-Consumer** passes a data stream step-by-step through a chain of stages, e.g., 2D pipelined LU factorization.)*

---

## Question 10: Discuss Message-Passing Building Blocks (`send`/`receive`) and Types of Operations in MPI (Blocking, Non-Blocking, Buffered, Non-Buffered). [06–10 Marks]

### 1. The Building Blocks (`send` and `receive`)
In message passing, processes have private memories and communicate via:
* `send(void *sendbuf, int nelems, int dest)`
* `receive(void *recvbuf, int nelems, int source)`
* **Semantic Rule:** If $P_0$ sets `a = 100`, calls `send(&a, 1, 1)`, and immediately sets `a = 0`, $P_1$ **must** receive `100` (not `0`). Because modern DMA hardware transfers data asynchronously, protocols must balance **buffer safety** against **speed**.

---

### 2. Four Types of Message-Passing Operations

#### A. Blocking Non-Buffered (`send` / `receive`)
* Uses a **handshake** (no system buffers): sender sends a request $\to$ waits for receiver to post `receive` and reply $\to$ transfers data directly $\to$ both return.
* **Pros:** Zero buffer-copy overhead.
* **Cons:** High **idling** if sender and receiver arrive at different times; **easy deadlocks** if two processes both call `send` first:
  ```c
  // P0: send(to P1); recv(from P1);   // DEADLOCK if both send first!
  // P1: send(to P0); recv(from P0);
  ```

#### B. Blocking Buffered (`send` / `receive`)
* Uses **system buffers**: `send` copies data into a system buffer and **returns immediately** (hardware/DMA sends it in the background). `receive` still blocks until data arrives and copies it into `recvbuf`.
* **Pros:** Eliminates sender idle time.
* **Cons:** Buffer copy overhead; **buffer overflow** can still block the sender if the receiver is slow; circular `receive`-first code still deadlocks.

#### C. Non-Blocking Operations (`MPI_Isend` / `MPI_Irecv`)
* Returns **immediately** *before* it is safe to modify `sendbuf` or read `recvbuf`, returning an `MPI_Request` handle.
* **Benefit:** Lets the CPU perform **useful computation while data transfers in the background** (overlapping communication and computation) and avoids most deadlocks.
* Later, the program calls **`MPI_Test`** (non-blocking check) or **`MPI_Wait`** (blocking wait) before touching the buffer.
  ```c
  MPI_Request req;
  MPI_Status status;
  MPI_Irecv(b, 10, MPI_INT, 0, 2, MPI_COMM_WORLD, &req);
  // ... do independent computation here ...
  MPI_Wait(&req, &status);   // Now safe to read 'b'!
  ```
* Can also be **non-buffered** (direct DMA from user buffer) or **buffered** (DMA into system buffer, shortening the unsafe window).

---

## Question 11: Give the Different Collective Communication and Computation Operations Used in MPI. [08–10 Marks]

### Model Answer:
Collective operations involve **all** processes in a communicator `comm` (every process must call them; no tags are used):

1. **`MPI_Barrier(comm)` — Synchronization:**
   * Blocks every process until **all** processes in `comm` reach the barrier.
2. **`MPI_Bcast(buf, count, datatype, source, comm)` — Broadcast (One-to-All):**
   * Sends `count` items from `source`'s `buf` to every other process in `comm`.
3. **`MPI_Reduce(sendbuf, recvbuf, count, datatype, op, target, comm)` — Reduction (All-to-One):**
   * Combines values from all processes using `op` (`MPI_SUM`, `MPI_MAX`, `MPI_MIN`, `MPI_PROD`, `MPI_MAXLOC`, etc.) and stores the result on `target`.
   * *Variant:* **`MPI_Allreduce`** gives the final reduced result to **every** process.
4. **`MPI_Scan(sendbuf, recvbuf, count, datatype, op, comm)` — Prefix / Scan:**
   * Process $i$ receives the reduction of values from processes $0$ through $i$.
5. **`MPI_Gather` & `MPI_Allgather` — Gather (All-to-One / All-to-All):**
   * Collects `sendcount` elements from every process into `recvbuf` in rank order. (`MPI_Gatherv` allows variable sizes per process.)
6. **`MPI_Scatter` — Scatter (One-to-All):**
   * Opposite of Gather: `source` splits `sendbuf` into equal chunks and sends chunk $i$ to process $i$. (`MPI_Scatterv` allows variable chunk sizes.)
7. **`MPI_Alltoall` — All-to-All Personalized:**
   * Every process sends a distinct chunk of data to every other process. (`MPI_Alltoallv` allows variable sizes.)


---

## Question 12: Quick 1–2 Mark Questions [01–02 Marks Each]

1. **Define Critical Path of a Task-Dependency Graph. [01–02 Marks]**
   * In a task-dependency graph (DAG), let *start nodes* be nodes with no incoming edges and *finish nodes* be nodes with no outgoing edges.
   * The **Critical Path** is the **longest directed path** (in terms of total node weights/work) between any start node and any finish node. The sum of weights along this path is the **critical path length**.

2. **"MPI provides a general method for partitioning a graph of processes known as _______________." [01 Mark]**
   * **Answer:** **`MPI_Comm_split`**

---

## Question 13: Classify the Various Decomposition Techniques and Explain Any Two in Detail. [08 Marks]

### 1. Classification of Decomposition Techniques:
Decomposition techniques are broadly classified into two groups (plus **Hybrid**):

```
                    DECOMPOSITION TECHNIQUES
                               │
         ┌─────────────────────┴─────────────────────┐
         ▼                                           ▼
  General-Purpose                             Special-Purpose
  (Wide variety of problems)                  (Specific problem classes)
  • 1. Recursive Decomposition                • 3. Exploratory Decomposition
  • 2. Data Decomposition                     • 4. Speculative Decomposition

  (+ 5. Hybrid Decomposition: combines two or more techniques across stages)
```

---

### 2. Detailed Explanation of Two Techniques:

#### A. Recursive Decomposition (General-Purpose)
* **Concept:** Used for problems solved with **divide-and-conquer**:
  1. Divide the problem into smaller independent subproblems.
  2. Solve each subproblem recursively **in parallel**.
  3. Combine the results.
* **Example — Finding Minimum (`RECURSIVE_MIN`):**
  Split an array of $n$ elements into two halves ($n/2$ each), recursively find the minimum of each half in parallel, and return the smaller of the two. For $8$ elements, Level 1 has $4$ parallel pair-comparisons, Level 2 has $2$, and Level 3 has $1$ final comparison.
* **Example — Quicksort:** Pick a pivot $x$, partition into $A_0$ ($< x$) and $A_1$ ($\ge x$), and recursively sort both subarrays concurrently until size $1$.

#### B. Data Decomposition (General-Purpose)
* **Concept:** Used for algorithms that process large data structures (arrays, matrices, databases). Done in **two steps**:
  1. Partition the **data** into chunks.
  2. Use those data chunks to divide the **computation** into tasks (**Owner-Computes Rule**: each task computes using the data it owns).
* **Four Ways to Partition Data:**
  1. **Output Data Partitioning:** Each task computes a separate part of the output (e.g., splitting output matrix $C = A \times B$ into four $n/2 \times n/2$ submatrices).
  2. **Input Data Partitioning:** Used when output is a single value (e.g., sum/min) or sorting. Each task computes a partial result on its input chunk, then partial results are combined.
  3. **Both Input & Output Partitioning:** Splits both input and output for extra concurrency (e.g., 4-way split for transaction itemset frequencies).
  4. **Intermediate Data Partitioning:** Introduces an explicit intermediate structure (e.g., 3D matrix $D_{k,i,j} = A_{i,k} B_{k,j}$) to raise concurrency at the cost of extra memory.

---

## Question 14: Examine the Methods for Containing (Reducing) Interaction Overheads Among Concurrent Tasks. [08 Marks]

### Model Answer:
Interaction overhead depends on **data volume**, **communication frequency**, and **access patterns**. Six key methods reduce this overhead:

1. **Maximizing Data Locality:**
   * *Minimize Volume (Temporal Locality):* Use higher-dimensional data distributions (e.g., 2D matrix multiplication reduces shared data per process to $\frac{2n^2}{\sqrt{p}}$ vs. $O(n^2)$ for 1D). Keep intermediate sums local (compute a local partial dot product before updating the global sum once, cutting shared writes from $n$ to $p$).
   * *Minimize Frequency (Spatial Locality):* Group small transfers into fewer large messages to amortize startup costs (e.g., in sparse matrix-vector multiplication, scan the non-zero pattern once and pre-fetch all needed remote elements of $b$ in bulk).
2. **Minimizing Contention and Hot Spots:**
   * Contention happens when many tasks access the same memory block, network link, or master process simultaneously.
   * *Fix:* Reorder block accesses (e.g., shifted modulo schedule in 2D matrix multiplication so no two tasks in a row read $A_{0,0}$ at the same time) and prefer distributed queues over a single master queue.
3. **Overlapping Computations with Interactions:**
   * Start communication early using **non-blocking primitives** (`MPI_Isend` / `MPI_Irecv`) in message passing, or hardware/compiler **prefetching** in shared memory, so the CPU computes while data is in transit.
4. **Replicating Data or Computations:**
   * *Replicate small read-only data* (like a shared hash table) on every process so all reads are local (trades memory for zero communication).
   * *Replicate computations* (like FFT twiddle factors) locally when recomputing is cheaper than sending over the network.
5. **Using Optimized Collective Operations:**
   * Use vendor-tuned collective routines (`MPI_Bcast`, `MPI_Reduce`, `MPI_Barrier`) that minimize both transfer time and network contention.
6. **Overlapping Interactions with Other Interactions:**
   * Pipeline multi-message broadcasts along a linear chain (sending 4 messages in **6 steps** instead of $4 \times 2 = 8$ steps with a tree broadcast).

---

## Question 15: Discuss the Data-Parallel Model and the Pipeline (Producer-Consumer) Model. [08 Marks]

### 1. The Data-Parallel Model
* **Concept:** Identical operations are applied concurrently to **different elements/chunks of data** (**data parallelism**).
* **Structure:**
  * Data (e.g., arrays or matrices) is uniformly partitioned and mapped **statically** (or semi-statically) onto processes.
  * Execution proceeds in computation phases separated by synchronization or data-exchange phases.
* **Key Properties:**
  * Easy to load-balance with uniform data partitioning.
  * Degree of parallelism **grows with problem size**, allowing more processes on larger datasets.
  * *Message-passing* gives tighter control over data locality; *Shared-memory* is easier when data layouts change between phases.
* **Example:** Dense Matrix Multiplication ($C = A \times B$).

```
  [Chunk 0] ──► P0 (executes f)
  [Chunk 1] ──► P1 (executes f)      (Same operation 'f' on different data)
  [Chunk 2] ──► P2 (executes f)
```

### 2. The Pipeline (Producer-Consumer) Model
* **Concept:** A **stream of data** flows step-by-step through a chain (or directed graph) of processes. Each process performs one stage of work on a data item and passes it to the next process (**stream parallelism**).
* **Structure:**
  * Uses **static mapping** of stages onto processes.
  * Every intermediate process acts as a **consumer** (receiving from the previous stage) and a **producer** (sending to the next stage).
* **Granularity Trade-off:**
  * *Too coarse:* Long startup time to **fill the pipeline**, leaving later stages idle.
  * *Too fine:* Too many small messages between stages (high communication overhead).
* **Interaction Reduction:** Overlap sending/receiving with computing the next chunk.
* **Example:** 2D Pipelined Parallel LU Factorization.

```
  Data Stream ──► [ Stage 1 (P0) ] ──► [ Stage 2 (P1) ] ──► [ Stage 3 (P2) ] ──► Output
```

---

## Question 16: Give the Prototype and Use of `MPI_Gather`, `MPI_Reduce`, `MPI_Bcast`, and `MPI_Barrier`. [08 Marks]

### 1. `MPI_Gather`
* **Prototype:**
  ```c
  int MPI_Gather(void *sendbuf, int sendcount, MPI_Datatype senddatatype,
                 void *recvbuf, int recvcount, MPI_Datatype recvdatatype,
                 int target, MPI_Comm comm);
  ```
* **Use:** Collects `sendcount` elements from `sendbuf` of **every** process in `comm` and stores them in rank order inside `recvbuf` on the `target` process (process $i$'s data starts at `i * sendcount`).

### 2. `MPI_Reduce`
* **Prototype:**
  ```c
  int MPI_Reduce(void *sendbuf, void *recvbuf, int count,
                 MPI_Datatype datatype, MPI_Op op, int target, MPI_Comm comm);
  ```
* **Use:** Combines `count` elements from `sendbuf` across all processes element-by-element using the operation `op` (e.g., `MPI_SUM`, `MPI_MAX`, `MPI_MIN`, `MPI_PROD`) and places the final result in `recvbuf` on process `target`.

### 3. `MPI_Bcast`
* **Prototype:**
  ```c
  int MPI_Bcast(void *buf, int count, MPI_Datatype datatype,
                int source, MPI_Comm comm);
  ```
* **Use:** Performs a one-to-all broadcast—copies `count` elements from `buf` on process `source` into `buf` on **all** other processes in `comm`.

### 4. `MPI_Barrier`
* **Prototype:**
  ```c
  int MPI_Barrier(MPI_Comm comm);
  ```
* **Use:** Synchronizes all processes in `comm`. Every process pauses at `MPI_Barrier` and can only continue once **all** processes in `comm` have reached it.

---

## Question 17: Develop an MPI Program for Matrix Multiplication ($A \times B$) Using Cannon's Algorithm on a Process Grid. [08 Marks]

### Overview of Cannon's Algorithm:
Cannon's algorithm arranges $p = q \times r$ processes in a **2D wraparound Cartesian grid** (normally a square grid $q = r = \sqrt{p}$ so each process holds a matching sub-block of $A$, $B$, and $C$):
1. **Create 2D Torus Grid:** Use `MPI_Cart_create` with `periods = {1, 1}`.
2. **Initial Alignment (Skewing):**
   * Shift block $A_{i,j}$ **left** by $i$ steps (row index).
   * Shift block $B_{i,j}$ **up** by $j$ steps (column index).
3. **Multiply & Shift Loop ($\sqrt{p}$ iterations):**
   * Multiply local blocks `C += A * B`.
   * Shift $A$ **left by 1** and $B$ **up by 1** using `MPI_Sendrecv_replace`.

### MPI C Function Implementation:
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <mpi.h>

// Helper: Multiply two local (nlocal x nlocal) blocks: c += a * b
void MatrixMultiply(int nlocal, double *a, double *b, double *c) {
    for (int i = 0; i < nlocal; i++) {
        for (int j = 0; j < nlocal; j++) {
            for (int k = 0; k < nlocal; k++) {
                c[i * nlocal + j] += a[i * nlocal + k] * b[k * nlocal + j];
            }
        }
    }
}

void CannonMatrixMultiply(int n, double *a, double *b, double *c, MPI_Comm comm) {
    int npes, dims[2], periods[2];
    int myrank, my2drank, mycoords[2];
    int uprank, downrank, leftrank, rightrank;
    int shiftsource, shiftdest;
    MPI_Status status;
    MPI_Comm comm_2d;

    // 1. Get total processes and set up q x r (square sqrt(p) x sqrt(p)) grid
    MPI_Comm_size(comm, &npes);
    dims[0] = dims[1] = (int)sqrt((double)npes);
    periods[0] = periods[1] = 1; // Wraparound (torus) in both dimensions

    // 2. Create 2D Cartesian topology and get rank & (row, col) coordinates
    MPI_Cart_create(comm, 2, dims, periods, 1, &comm_2d);
    MPI_Comm_rank(comm_2d, &my2drank);
    MPI_Cart_coords(comm_2d, my2drank, 2, mycoords);

    int nlocal = n / dims[0]; // Size of local submatrix block

    // 3. Find immediate neighbors: Left/Right (dim 1) and Up/Down (dim 0)
    MPI_Cart_shift(comm_2d, 1, -1, &rightrank, &leftrank);
    MPI_Cart_shift(comm_2d, 0, -1, &downrank, &uprank);

    // 4. Initial Alignment:
    //    Shift A left by row coordinate (mycoords[0])
    MPI_Cart_shift(comm_2d, 1, -mycoords[0], &shiftsource, &shiftdest);
    MPI_Sendrecv_replace(a, nlocal * nlocal, MPI_DOUBLE, shiftdest, 1,
                         shiftsource, 1, comm_2d, &status);

    //    Shift B up by column coordinate (mycoords[1])
    MPI_Cart_shift(comm_2d, 0, -mycoords[1], &shiftsource, &shiftdest);
    MPI_Sendrecv_replace(b, nlocal * nlocal, MPI_DOUBLE, shiftdest, 1,
                         shiftsource, 1, comm_2d, &status);

    // 5. Main Computation Loop: Multiply local blocks, then shift A left & B up by 1
    for (int i = 0; i < dims[0]; i++) {
        MatrixMultiply(nlocal, a, b, c);

        // Shift A left by 1
        MPI_Sendrecv_replace(a, nlocal * nlocal, MPI_DOUBLE, leftrank, 1,
                             rightrank, 1, comm_2d, &status);

        // Shift B up by 1
        MPI_Sendrecv_replace(b, nlocal * nlocal, MPI_DOUBLE, uprank, 1,
                             downrank, 1, comm_2d, &status);
    }

    // 6. Clean up 2D communicator
    MPI_Comm_free(&comm_2d);
}
```
*(Note: Standard Cannon's algorithm requires a square process grid $q = r = \sqrt{p}$ so every shift aligns matching matrix blocks cleanly.)*


---

## Question 18: Quick 1–2 Mark Questions (Batch 2) [01–02 Marks Each]

1. **Define Tasks and Decomposition. [01–02 Marks]**
   * **Decomposition:** The process of dividing a large computation into smaller parts, some or all of which can potentially run in parallel.
   * **Tasks:** Programmer-defined, indivisible units of computation created by decomposition.

2. **"The number and size of tasks into which a problem is decomposed determines the _________ of the decomposition." [01 Mark]**
   * **Answer:** **`granularity`** (fine-grained vs. coarse-grained).

3. **What are the required MPI routines to generate a minimum parallel code? [02 Marks]**
   * The **6 minimal MPI routines** are:
     1. `MPI_Init` (initialize MPI)
     2. `MPI_Finalize` (terminate MPI)
     3. `MPI_Comm_size` (get total number of processes)
     4. `MPI_Comm_rank` (get calling process rank)
     5. `MPI_Send` (send a message)
     6. `MPI_Recv` (receive a message)

4. **Differentiate between OpenMP and MPI. [02 Marks]**

| Feature | OpenMP | MPI |
|:---|:---|:---|
| **Memory Model** | **Shared-Memory** (all threads share one address space). | **Distributed-Memory** (each process has its own private memory). |
| **Parallelism Approach** | **Directive-based** (`#pragma omp ...` hints in C/C++). | **Explicit library calls** (`MPI_Send`, `MPI_Recv`, etc.). |
| **Scalability** | Limited to a **single compute node** (tens of cores). | Scales across **thousands of nodes** (clusters & supercomputers). |
| **Programming Difficulty** | Easier (compiler handles threads & shared access). | Harder (programmer must explicitly partition data & send messages). |

---

## Question 19: Write an Iterative Program for Finding the Minimum Element in an Array $A$ of Length $n$. [06 Marks]

### 1. Standard Iterative Program (Algorithm 3.1 — Serial Baseline):
```c
#include <stdio.h>

int serial_min(int A[], int n) {
    int min = A[0];                 // Assume first element is minimum
    for (int i = 1; i < n; i++) {   // Iteratively scan remaining elements
        if (A[i] < min) {
            min = A[i];
        }
    }
    return min;
}
```
* *(Note: On its own, this serial loop has a loop-carried dependence on `min`, so it exhibits no concurrency.)*

### 2. Parallel Iterative Version Using MPI (Input Data Partitioning):
To parallelize it iteratively, split array $A$ into $p$ equal chunks (one per process). Each process runs the iterative loop on its local chunk, and `MPI_Reduce` combines the local minimums:
```c
#include <stdio.h>
#include <mpi.h>

int main(int argc, char *argv[]) {
    int n = 16, myrank, npes;
    int A[16] = {14, 9, 3, 7, 8, 11, 2, 12, 5, 19, 1, 6, 10, 4, 15, 20};

    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &myrank);
    MPI_Comm_size(MPI_COMM_WORLD, &npes);

    int chunk = n / npes;
    int local_A[16];

    // Distribute equal chunks of A to all processes
    MPI_Scatter(A, chunk, MPI_INT, local_A, chunk, MPI_INT, 0, MPI_COMM_WORLD);

    // Iterative local minimum on each process's chunk
    int local_min = local_A[0];
    for (int i = 1; i < chunk; i++) {
        if (local_A[i] < local_min) {
            local_min = local_A[i];
        }
    }

    // Combine all local minimums into global_min on Rank 0
    int global_min;
    MPI_Reduce(&local_min, &global_min, 1, MPI_INT, MPI_MIN, 0, MPI_COMM_WORLD);

    if (myrank == 0) {
        printf("Minimum element = %d\n", global_min);
    }

    MPI_Finalize();
    return 0;
}
```

---

## Question 20: Discuss with Appropriate Examples the Various Forms of Data Decomposition (Operating on Large Data Structures). [10 Marks]

### Model Answer:
**Data decomposition** works in two steps: (1) partition the large data structure into chunks, and (2) use those chunks to define parallel tasks (following the **Owner-Computes Rule**, where each task performs computations on the data it owns).

There are **four forms of data decomposition**:

### 1. Partitioning Output Data
Used when each output element can be computed independently from the inputs.
* **Example — Matrix Multiplication ($C = A \times B$):**
  Split $A$, $B$, and $C$ into $2 \times 2$ submatrices of size $n/2 \times n/2$. Create **4 tasks**, where Task 1 computes $C_{1,1} = A_{1,1}B_{1,1} + A_{1,2}B_{2,1}$, Task 2 computes $C_{1,2}$, Task 3 computes $C_{2,1}$, and Task 4 computes $C_{2,2}$.
* **Example — Itemset Frequencies:** Split $m$ target itemsets into two halves; each task counts its half across all customer transactions.

### 2. Partitioning Input Data
Used when the output **cannot** be partitioned—such as when the output is a **single value** (sum, min, max) or in sorting.
* **How it works:** Partition the **input** into $p$ chunks. Each task computes a partial result locally, and a final step combines them.
* **Example — Sum of $N$ Numbers / Transaction Itemset Frequencies:** Split the $N$ transactions into two halves. Task 1 counts all itemsets in the first half; Task 2 counts the second half; then add both count arrays together.

### 3. Partitioning Both Input and Output Data
Combines both approaches to unlock **higher concurrency**.
* **Example — 4-Way Itemset Frequency Counting:** Split both the transactions into $2$ halves **and** the itemsets into $2$ halves $\rightarrow$ **4 independent tasks** (each handles 1 transaction half + 1 itemset half). Add matching partial results at the end.

### 4. Partitioning Intermediate Data
For multi-stage computations, explicitly introduce and partition an **intermediate** data structure to increase concurrency even further.
* **Example — 3D Matrix Multiplication ($D_{k,i,j} = A_{i,k} \times B_{k,j}$):**
  * **Stage 1 (8 tasks in parallel):** Multiply submatrices of $A$ and $B$ into intermediate 3D matrix $D$.
  * **Stage 2 (4 tasks in parallel):** Add $C_{i,j} = D_{1,i,j} + D_{2,i,j}$.
  * **Trade-off:** Doubles concurrency from $4$ to **$8$**, at the cost of extra memory to store $D$.

---

## Question 21: Describe How MPI Splits a Group of Processes in a Communicator into Subgroups. [06 Marks]

### Model Answer:
MPI provides **two main collective functions** to split a communicator into smaller, independent subgroup communicators:

### 1. General Splitting: `MPI_Comm_split`
```c
int MPI_Comm_split(MPI_Comm comm, int color, int key, MPI_Comm *newcomm);
```
* **Must be called by all processes** in `comm`.
* **`color`:** Determines **which subgroup** a process joins. All processes passing the **same `color`** value are placed into the same new communicator `newcomm`.
* **`key`:** Determines the **new rank** inside that subgroup (processes are sorted in ascending order of `key`; ties are broken by their original rank in `comm`).
* **Example:** If 8 processes (`0–7`) call `MPI_Comm_split` with `color = myrank / 3`, MPI creates three disjoint communicators: `{0, 1, 2}`, `{3, 4, 5}`, and `{6, 7}`.

### 2. Splitting Cartesian Grids: `MPI_Cart_sub`
```c
int MPI_Cart_sub(MPI_Comm comm_cart, int *keep_dims, MPI_Comm *comm_subcart);
```
* Used when processes are arranged in a multi-dimensional virtual grid (`comm_cart`) and you want **row** or **column** sub-communicators.
* **`keep_dims[i]`:** Set to `1` (true) to **keep** dimension $i$, or `0` (false) to split along it.
* **Example:** On a 3D grid of size $2 \times 4 \times 7$, setting `keep_dims = {1, 0, 1}` splits it into **$4$** separate 2D sub-grids of size $2 \times 7$.


---

## Question 22: Quick 1–2 Mark Questions (Batch 3) [01–02 Marks Each]

1. **State the Owner-Computes Rule. [01–02 Marks]**
   * The **Owner-Computes Rule** states that **each process/partition performs all the computations involving the data that it owns** (either computing all outputs assigned to it in output partitioning, or performing all work possible on its local inputs in input partitioning).

2. **Identify the issues addressed by Block-Cyclic Distribution. [02 Marks]**
   * It solves **load imbalance** and **process idling** in computations where different regions of a matrix require unequal amounts of work (such as **LU factorization**), while still preserving better **spatial locality** than pure cyclic distribution.

3. **In the call `MPI_Send(message, 4, MPI_CHAR, 5, tag, MPI_COMM_WORLD)`, a message is sent to which process? [02 Marks]**
   * **Answer:** Process with **rank `5`** (the 4th parameter is `dest`, the destination rank in `MPI_COMM_WORLD`).

4. **Name two additional datatypes that MPI allows which are not part of the C language. [02 Marks]**
   * **Answer:** **`MPI_BYTE`** (8-bit raw byte) and **`MPI_PACKED`** (non-contiguous packed data).

5. **Give the prototypes of `MPI_Comm_split` and `MPI_Cart_sub`. [02 Marks]**
   ```c
   int MPI_Comm_split(MPI_Comm comm, int color, int key, MPI_Comm *newcomm);
   int MPI_Cart_sub(MPI_Comm comm_cart, int *keep_dims, MPI_Comm *comm_subcart);
   ```

---

## Question 23: Write an MPI Program to Sort a Sequence of $n$ Elements Using a Simple Sorting Algorithm (Parallel Odd-Even Transposition Sort). [08 Marks]

### How It Works:
1. **Scatter:** Rank `0` distributes $n/p$ elements to each of the $p$ processes.
2. **Local Sort:** Each process sorts its own chunk locally using `qsort`.
3. **$p$ Odd-Even Exchange Phases:** In each phase, adjacent pairs (`(0,1), (2,3)...` in even phases; `(1,2), (3,4)...` in odd phases) exchange their sorted chunks via `MPI_Sendrecv`. The lower-rank process keeps the **smaller $n/p$ elements** and the higher-rank process keeps the **larger $n/p$ elements**.
4. **Gather:** Rank `0` gathers the final sorted chunks using `MPI_Gather`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <mpi.h>

int cmp_int(const void *a, const void *b) {
    return (*(int *)a - *(int *)b);
}

// Merge two sorted arrays of size m: keep smallest m if keep_low=1, else largest m
void compare_split(int *local, int *recv, int m, int keep_low) {
    int *temp = (int *)malloc(m * sizeof(int));
    if (keep_low) {
        int i = 0, j = 0, k = 0;
        while (k < m) temp[k++] = (local[i] <= recv[j]) ? local[i++] : recv[j++];
    } else {
        int i = m - 1, j = m - 1, k = m - 1;
        while (k >= 0) temp[k--] = (local[i] >= recv[j]) ? local[i--] : recv[j--];
    }
    for (int i = 0; i < m; i++) local[i] = temp[i];
    free(temp);
}

int main(int argc, char *argv[]) {
    int myrank, npes, n = 16;
    int data[16] = {34, 12, 5, 89, 21, 7, 45, 3, 66, 18, 91, 2, 50, 11, 29, 8};

    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &myrank);
    MPI_Comm_size(MPI_COMM_WORLD, &npes);

    int m = n / npes;
    int *local = (int *)malloc(m * sizeof(int));
    int *recv  = (int *)malloc(m * sizeof(int));

    // 1. Scatter equal chunks to all processes
    MPI_Scatter(data, m, MPI_INT, local, m, MPI_INT, 0, MPI_COMM_WORLD);

    // 2. Sort local chunk
    qsort(local, m, sizeof(int), cmp_int);

    // 3. Odd-Even Transposition phases
    for (int phase = 0; phase < npes; phase++) {
        int partner;
        if (phase % 2 == 0) { // Even phase
            partner = (myrank % 2 == 0) ? myrank + 1 : myrank - 1;
        } else {              // Odd phase
            partner = (myrank % 2 == 1) ? myrank + 1 : myrank - 1;
        }

        if (partner >= 0 && partner < npes) {
            MPI_Sendrecv(local, m, MPI_INT, partner, 0,
                         recv,  m, MPI_INT, partner, 0,
                         MPI_COMM_WORLD, MPI_STATUS_IGNORE);
            compare_split(local, recv, m, myrank < partner);
        }
    }

    // 4. Gather sorted chunks back to Rank 0
    MPI_Gather(local, m, MPI_INT, data, m, MPI_INT, 0, MPI_COMM_WORLD);

    if (myrank == 0) {
        printf("Sorted array: ");
        for (int i = 0; i < n; i++) printf("%d ", data[i]);
        printf("\n");
    }

    free(local);
    free(recv);
    MPI_Finalize();
    return 0;
}
```

---

## Question 24: Discuss the Characteristics of Inter-Task Interactions Highlighting the Salient Aspects of Each. [08 Marks]

### Model Answer:
Inter-task interactions describe how parallel tasks share data, work, or synchronization. They are characterized along **four key dimensions**:

1. **Static vs. Dynamic Interactions:**
   * *Static:* Both the **partner tasks** and the **exact timing** of communication are known before execution (e.g., Matrix Multiplication). Easy to program in both Shared-Memory and Message-Passing (MPI).
   * *Dynamic:* Neither timing nor partner tasks are known beforehand (e.g., dynamic work stealing in 15-puzzle). Easy in Shared-Memory, **hard in Message-Passing** (requires polling or extra synchronization).
2. **Regular vs. Irregular Interactions:**
   * *Regular:* Follows a clean, structured spatial pattern (e.g., **Image Dithering**, where each pixel block only talks to its 4 neighbors in a 2D mesh).
   * *Irregular:* No predictable geometric pattern (e.g., **Sparse Matrix-Vector Multiplication**, where communication depends on where non-zeros sit in matrix $A$). Irregular + dynamic patterns are hardest in MPI.
3. **Read-Only vs. Read-Write Interactions:**
   * *Read-Only:* Tasks only read shared data (e.g., input matrices $A$ and $B$). Needs no locks.
   * *Read-Write:* Multiple tasks read and modify shared data (e.g., shared priority queue in 15-puzzle heuristic search). Requires synchronization/locks to avoid race conditions.
4. **One-Way vs. Two-Way Interactions:**
   * *One-Way:* Only one task initiates and finishes the data access without interrupting the other (e.g., reading shared memory).
   * *Two-Way:* Both sender and receiver must actively participate. Message-passing **only supports two-way** directly (`Send` + `Recv`), so any one-way interaction must be converted to two-way (via matching `Send`/`Recv` if static, or polling if dynamic).

---

## Question 25: Describe the Static Mapping Techniques Used in Parallel Algorithms. [09 Marks]

### Model Answer:
**Static mapping** assigns tasks to processes **before** execution starts. It is used when tasks are statically generated and generally easier to program than dynamic mapping. Static mapping schemes fall into **three main categories**:

### 1. Mappings Based on Data Partitioning
By the **Owner-Computes Rule**, mapping data blocks onto processes maps the computations:
* **Block Distributions (1D & 2D):** Splits arrays into contiguous blocks along 1 dimension (rows/columns) or 2 dimensions ($p_1 \times p_2$ grid). Great for spatial locality. 2D allows up to $n^2$ processes and cuts shared data in matrix multiplication from $O(n^2)$ down to $\frac{2n^2}{\sqrt{p}}$.
* **Cyclic & Block-Cyclic Distributions:** Divides an array into $a \cdot p$ blocks (more blocks than processes) and deals them **round-robin** ($b_i \to P_{i \bmod p}$) so every process gets work from all regions of the matrix (solves load imbalance in LU factorization).
* **Randomized Block Distributions:** Randomly permutes the $a \cdot p$ blocks before assigning $a$ blocks per process—fixes load imbalance on special patterns like diagonal sparse matrices.
* **Graph Partitioning:** For irregular meshes (e.g., Lake Superior simulation), splits vertices into $p$ equal-sized contiguous regions while **minimizing edges crossing boundaries** (minimizing communication).

### 2. Mappings Based on Task Partitioning
Uses a static **task-dependency graph** or **task-interaction graph** directly:
* **Binary Tree Mapping:** Maps tasks along a branch onto the same process and siblings onto neighboring processes (e.g., `RECURSIVE_MIN` on a hypercube).
* **Interaction Graph Partitioning:** Partitions sparse matrix-vector tasks to minimize vector element exchanges across processes.

### 3. Hierarchical Mappings
Combines task partitioning at the top levels with data partitioning inside large tasks (e.g., in **Parallel Quicksort** or **Sparse Matrix Factorization** elimination trees, the large root task is split across all $p$ processes via data partitioning, while leaf tasks map $1$-to-$1$).

---

## Question 26: Analyze Cyclic and Block-Cyclic Distributions of Mappings Based on Data Partitioning with an Example. [06–08 Marks]

### 1. Why Plain Block Distribution Fails (LU Factorization Example):
In **Dense LU Factorization (Gaussian Elimination)**, step $k$ updates only the trailing $(n-k) \times (n-k)$ submatrix. As $k$ increases from $1$ to $n$, the active matrix **shrinks toward the bottom-right corner**.
* With a simple 2D **Block** distribution, processes holding top-left blocks finish very early (e.g., Task 1 only) and sit idle, while bottom-right processes do far more work (e.g., Tasks 9, 13, 14) $\rightarrow$ **severe load imbalance**.

### 2. Block-Cyclic Distribution (How It Solves This):
1. Partition the matrix into **many more blocks** than processes: $a \cdot p$ blocks (for $p$ processes, where $1 \le a \le n/p$).
2. Distribute blocks to processes in a **wraparound (round-robin)** order:
   $$\text{Block } b_i \text{ is assigned to Process } P_{i \bmod p}$$
* **Example (1D, 8 blocks across 4 processes):**
  * $P_0$ gets Blocks $\{0, 4\}$
  * $P_1$ gets Blocks $\{1, 5\}$
  * $P_2$ gets Blocks $\{2, 6\}$
  * $P_3$ gets Blocks $\{3, 7\}$
* **Benefit:** Every process receives a sample of blocks from **all regions** (top-left, middle, bottom-right), so the total workload balances out and every process stays busy throughout execution.

### 3. Cyclic Distribution (The Extreme Case) & Trade-off:
* **Block ($a = 1$):** Maximum spatial locality, but worst load balance for LU factorization.
* **Cyclic ($a = n/p$, 1 row/element per block):** Near-perfect load balance, **but destroys spatial locality** (no contiguous data) and causes **high communication overhead**.
* **Block-Cyclic (medium $a$):** Strikes the ideal balance between **good load balance** and **preserving spatial locality**. (2D block-cyclic is preferred over 1D for even lower communication.)


---

## Question 27: Binary Tree Task-Dependency Graph Analysis (7a) [08 Marks]

### Problem:
For the binary-tree task-dependency graph shown below (assuming each task takes $1$ unit of time):

![Binary Tree Task Graph](../images/q_7a_binary_tree_task_graph.jpg)

Determine:
1. Maximum degree of concurrency
2. Critical path length
3. Maximum achievable speedup with arbitrarily large number of processes
4. Minimum number of processes needed for maximum speedup
5. Maximum achievable speedup if processes are limited to (a) $2$, (b) $4$, and (c) $8$.

---

### Step-by-Step Solution:

**Graph Structure:**
* **Level 1 (Top / Leaves):** $8$ tasks
* **Level 2:** $4$ tasks
* **Level 3:** $2$ tasks
* **Level 4 (Root / Bottom):** $1$ task
* **Total Work (Serial Time $T_S$):** $8 + 4 + 2 + 1 = \mathbf{15\text{ time units}}$

1. **Maximum Degree of Concurrency:**
   * For a tree-shaped task graph, the maximum degree of concurrency equals the number of leaf nodes:
   $$\text{Max Degree of Concurrency} = \mathbf{8}$$

2. **Critical Path Length:**
   * The longest path from any start (leaf) node to the finish (root) node spans $4$ levels ($1$ unit each):
   $$\text{Critical Path Length} = 1 + 1 + 1 + 1 = \mathbf{4}$$

3. **Maximum Achievable Speedup (Arbitrarily Many Processes):**
   * Even with infinite processes, parallel time $T_P$ cannot be less than the critical path length ($4$):
   $$\text{Max Speedup} = \frac{T_S}{T_P} = \frac{15}{4} = \mathbf{3.75}$$

4. **Minimum Number of Processes Needed for Maximum Speedup ($3.75$):**
   * At Level 1, all $8$ leaf tasks must run simultaneously in $1$ step (subsequent levels need $4, 2, 1$ processes):
   $$\text{Minimum Processes Needed} = \mathbf{8}$$

5. **Maximum Achievable Speedup When Processes $p$ Are Limited:**
   * **(a) $p = 2$ processes:**
     * Level 1 ($8$ tasks): $8 / 2 = 4$ steps
     * Level 2 ($4$ tasks): $4 / 2 = 2$ steps
     * Level 3 ($2$ tasks): $2 / 2 = 1$ step
     * Level 4 ($1$ task): $1$ step
     * Total $T_P = 4 + 2 + 1 + 1 = \mathbf{8\text{ steps}}$
     * $\text{Speedup} = \frac{15}{8} = \mathbf{1.875}$

   * **(b) $p = 4$ processes:**
     * Level 1 ($8$ tasks): $8 / 4 = 2$ steps
     * Level 2 ($4$ tasks): $4 / 4 = 1$ step
     * Level 3 ($2$ tasks): $1$ step
     * Level 4 ($1$ task): $1$ step
     * Total $T_P = 2 + 1 + 1 + 1 = \mathbf{5\text{ steps}}$
     * $\text{Speedup} = \frac{15}{5} = \mathbf{3.0}$

   * **(c) $p = 8$ processes:**
     * Level 1 ($8$ tasks): $8 / 8 = 1$ step
     * Level 2 ($4$ tasks): $1$ step
     * Level 3 ($2$ tasks): $1$ step
     * Level 4 ($1$ task): $1$ step
     * Total $T_P = 1 + 1 + 1 + 1 = \mathbf{4\text{ steps}}$
     * $\text{Speedup} = \frac{15}{4} = \mathbf{3.75}$

---

## Question 28: Itemset Frequency Computation — Input, Output, Intermediate, and Both Input+Output Data Decompositions [08 Marks]

### Problem:
Demonstrate **Output**, **Input**, **Both Input & Output**, and **Intermediate** data decompositions for the given $10$-transaction database and $8$ target itemsets:

![Itemset Frequency Table](../images/q_itemset_frequency_table.jpg)

---

### Step-by-Step Solution:

### 1. Output Data Decomposition (2 Tasks)
Partition the **8 output itemsets** into two halves ($4$ each). Both tasks scan all $10$ transactions independently:
* **Task 1 (First 4 Itemsets):** Computes `{A,B,C}`, `{D,E}`, `{C,F,G}`, `{A,E}` $\implies \mathbf{[1, \; 3, \; 0, \; 2]}$
* **Task 2 (Last 4 Itemsets):** Computes `{C,D}`, `{D,K}`, `{B,C,F}`, `{C,D,K}` $\implies \mathbf{[1, \; 2, \; 0, \; 0]}$
* *(No combine step needed—outputs are already disjoint!)*

---

### 2. Input Data Decomposition (2 Tasks + Combine)
Partition the **10 input transactions** into two halves ($5$ transactions each). Both tasks count all $8$ itemsets on their own subset:
* **Task 1 (Transactions 1–5):**
  * `{A,B,C}`: $1$ (T1), `{D,E}`: $2$ (T2, T4), `{C,F,G}`: $0$, `{A,E}`: $1$ (T1), `{C,D}`: $0$, `{D,K}`: $1$ (T2), `{B,C,F}`: $0$, `{C,D,K}`: $0$
  * Partial counts $\implies \mathbf{[1, \; 2, \; 0, \; 1, \; 0, \; 1, \; 0, \; 0]}$
* **Task 2 (Transactions 6–10):**
  * `{A,B,C}`: $0$, `{D,E}`: $1$ (T9), `{C,F,G}`: $0$, `{A,E}`: $1$ (T6), `{C,D}`: $1$ (T7), `{D,K}`: $1$ (T9), `{B,C,F}`: $0$, `{C,D,K}`: $0$
  * Partial counts $\implies \mathbf{[0, \; 1, \; 0, \; 1, \; 1, \; 1, \; 0, \; 0]}$
* **Combine Step:** Add Task 1 + Task 2 element-wise $\implies \mathbf{[1, \; 3, \; 0, \; 2, \; 1, \; 2, \; 0, \; 0]}$.

---

### 3. Both Input and Output Data Decomposition (4 Tasks + Combine)
Split **Transactions** into 2 halves (`T1–5`, `T6–10`) **AND** **Itemsets** into 2 halves (`I1–4`, `I5–8`) to get **4 parallel tasks**:
* **Task 1 (`T1–5` $\times$ `I1–4`):** $\mathbf{[1, \; 2, \; 0, \; 1]}$
* **Task 2 (`T6–10` $\times$ `I1–4`):** $\mathbf{[0, \; 1, \; 0, \; 1]}$
* **Task 3 (`T1–5` $\times$ `I5–8`):** $\mathbf{[0, \; 1, \; 0, \; 0]}$
* **Task 4 (`T6–10` $\times$ `I5–8`):** $\mathbf{[1, \; 1, \; 0, \; 0]}$
* **Combine Step:**
  * $\text{Task } 1 + \text{Task } 2 = \mathbf{[1, \; 3, \; 0, \; 2]}$ (frequencies of `I1–4`)
  * $\text{Task } 3 + \text{Task } 4 = \mathbf{[1, \; 2, \; 0, \; 0]}$ (frequencies of `I5–8`)

---

### 4. Intermediate Data Decomposition (10 + 8 Tasks / Binary Presence Matrix)
Introduce an explicit **$10 \times 8$ intermediate binary matrix $M$**, where $M[t][k] = 1$ if transaction $t$ contains itemset $k$, else $0$:
* **Stage 1 (10 parallel tasks, 1 per transaction):** Each task $t$ checks transaction $t$ against the $8$ itemsets and writes row $M[t][0 \dots 7]$ (e.g., Task 1 writes `[1, 0, 0, 1, 0, 0, 0, 0]`; Task 2 writes `[0, 1, 0, 0, 0, 1, 0, 0]`, etc.).
* **Stage 2 (8 parallel sum tasks, 1 per itemset):** Each task $k$ sums column $k$ of $M$ across all $10$ rows to produce the final frequencies $\mathbf{[1, \; 3, \; 0, \; 2, \; 1, \; 2, \; 0, \; 0]}$.


---

## Question 29: What is Load Balancing with Respect to Parallel Algorithm Design? [02–04 Marks]

### Model Answer:
**Load balancing** is the technique of **distributing tasks (workload) evenly across all available processes/processors** so that every process stays busy and finishes at roughly the same time, minimizing **idle time**.

* **Why it matters:** If one process gets much more work than others, all the faster processes finish early and sit idle waiting for the slowest process—limiting parallel speedup.
* **Important Note:** Simply giving every process the same *total* work is not always enough—work must also be balanced across each **synchronization stage** (governed by the task-dependency graph).
* **How it is achieved:**
  * **Static Load Balancing:** For uniform, predictable tasks (e.g., 1D/2D Block, Block-Cyclic, Randomized Block, Graph Partitioning).
  * **Dynamic Load Balancing:** For unpredictable or dynamically generated tasks (e.g., Master-Slave work pools, Self/Chunk scheduling, Distributed work stealing).

---

## Question 30: Compare Speculative Decomposition with Exploratory Decomposition. [02–04 Marks]

### Model Answer:

| Feature | Exploratory Decomposition | Speculative Decomposition |
|:---|:---|:---|
| **Core Purpose** | Searches a **state space** in parallel by exploring different search branches concurrently; stops all tasks once one finds a solution. | Evaluates **conditional branches** (like `switch` / `if-else`) in parallel *before* the condition/input is known; keeps the valid branch and discards/rolls back the rest. |
| **What is Unknown?** | **The output** (which branch will lead to the goal). | **The input / condition** (which branch will actually be taken). |
| **Aggregate Work vs. Serial** | Serial also searches branches one by one, so parallel work can be **less, equal, or more** than serial (can give superlinear speedup). | Serial already knows the branch when it reaches it and runs **only 1 branch**, so parallel almost always does **more aggregate work** than serial. |
| **Example** | **15-puzzle** state-space search. | **Parallel discrete event simulation**, speculative `switch` branches. |


---

## Question 31: Discuss the Use of Exploratory and Speculative Decomposition Techniques with Suitable Examples. [08 Marks]

### 1. Exploratory Decomposition
* **When Used:** For problems that **search a state space** for a valid or optimal solution (tree search, puzzles, AI search).
* **How It Works:** Split the search space into independent subtrees/branches and search them concurrently. As soon as **any one** task finds a solution, all other tasks are **terminated immediately**.
* **Example — The 15-Puzzle Problem:**
  1. Generate the first few levels of board configurations serially from the starting $4 \times 4$ board.
  2. Assign each leaf configuration to a separate parallel task to search.
  3. Once any task reaches the goal board, it signals the others to stop.
* **Key Property (Anomalous Speedup):** Parallel work can be *less* than serial (superlinear speedup if a later branch has the answer right away) or *more* than serial (wasted work in other branches).

### 2. Speculative Decomposition
* **When Used:** When a program reaches a **conditional branch** (e.g., `switch` or `if/else`) whose input condition has not finished computing yet.
* **How It Works:** While one task computes the branch condition, other tasks **speculatively compute the next stage(s) ahead of time**:
  * *All-branch approach:* Compute every branch concurrently; once the condition resolves, keep the correct result and **discard** the rest.
  * *Most-likely approach:* Compute only the most probable branch; if the prediction is wrong, **roll back** and run the correct branch.
* **Example — Parallel Discrete Event Simulation:**
  Components in a network feed jobs into neighboring components' input queues. Even before Component A finishes producing its output job, another task can speculatively simulate Component B assuming the most likely job type—restarting only if Component A produces a different output.

---

## Question 32: Illustrate Any 2 Parallel Algorithm Models in Detail with Respect to MPI (Message Passing Interface). [08 Marks]

### 1. The Data-Parallel Model in MPI
* **Concept:** All MPI processes run the **same operations** (SPMD) on **different partitions of a dataset**.
* **How MPI Implements It:**
  * Data is distributed statically across processes using **`MPI_Scatter`** (or **`MPI_Bcast`** for shared read-only arrays).
  * Each MPI process computes on its local partition (exploiting local cache/memory with no cross-node traffic).
  * Processes synchronize or collect final results using **`MPI_Gather`**, **`MPI_Reduce`**, or **`MPI_Allreduce`**.
* **Why MPI Suits It:** Because MPI has a partitioned address space, the programmer explicitly controls where every data block lives—maximizing **data locality** and minimizing network communication.
* **Example:** Distributed Matrix-Matrix Multiplication or Vector Addition across $p$ MPI ranks.

---

### 2. The Master-Slave (Manager-Worker) Model in MPI
* **Concept:** Rank `0` acts as the **Master (Manager)** that generates tasks and hands them out; Ranks `1` to `p - 1` act as **Slaves (Workers)** that request tasks, compute results, and send them back.
* **How MPI Implements It:**
  * **Two-way point-to-point messaging:** Workers send a *"ready for work"* request (or previous result) to Rank `0` via **`MPI_Send`**, and receive the next task via **`MPI_Recv`**.
  * The Master uses **`MPI_Recv(..., MPI_ANY_SOURCE, MPI_ANY_TAG, ...)`** to serve whichever worker finishes first, and sends a special "stop" tag when all tasks are done.
* **Preventing the Master Bottleneck:** Make tasks coarse enough so worker compute time is much larger than MPI message time, and use non-blocking **`MPI_Isend` / `MPI_Irecv`** so the Master prepares the next task while workers compute.

---

## Question 33: Write an MPI Program That Computes the Value of $\pi$ Using the Monte Carlo Algorithm. [08 Marks]

### How the Monte Carlo $\pi$ Algorithm Works:
1. Imagine a $1 \times 1$ unit square with a quarter-circle of radius $1$ inside it.
2. The area of the square is $1$, and the area of the quarter-circle is $\frac{\pi}{4}$.
3. Generate $N$ random points $(x, y)$ uniformly in $[0, 1] \times [0, 1]$.
4. Count how many points fall inside the circle ($x^2 + y^2 \le 1$).
5. Since $\frac{\text{Hits}}{N} \approx \frac{\pi}{4}$, we estimate:
   $$\pi \approx 4 \times \frac{\text{Total Hits}}{\text{Total Samples}}$$
6. **In MPI:** Each of the $p$ processes independently generates `N / p` random points, counts its `local_hits`, and **`MPI_Reduce`** sums all `local_hits` onto Rank `0` to compute $\pi$.

### Complete MPI C Program:
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <mpi.h>

int main(int argc, char *argv[]) {
    int myrank, npes;
    long long total_samples = 10000000; // 10 million random points
    long long local_hits = 0, total_hits = 0;

    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &myrank);
    MPI_Comm_size(MPI_COMM_WORLD, &npes);

    // Give each process a different random seed!
    unsigned int seed = (unsigned int)time(NULL) + myrank * 100;
    long long local_samples = total_samples / npes;

    // Each process generates its share of random (x, y) points
    for (long long i = 0; i < local_samples; i++) {
        double x = (double)rand_r(&seed) / RAND_MAX;
        double y = (double)rand_r(&seed) / RAND_MAX;

        if ((x * x + y * y) <= 1.0) {
            local_hits++;
        }
    }

    // Sum all local hits from all processes into total_hits on Rank 0
    MPI_Reduce(&local_hits, &total_hits, 1, MPI_LONG_LONG,
               MPI_SUM, 0, MPI_COMM_WORLD);

    if (myrank == 0) {
        double pi_estimate = 4.0 * (double)total_hits / (double)(local_samples * npes);
        printf("Estimated PI = %.6f\n", pi_estimate);
    }

    MPI_Finalize();
    return 0;
}
```


---

## Question 34: Task Graph with Root, 8 Children, and a Vertical Chain [06–08 Marks]

### Problem:
For the task-dependency graph shown below (assuming each task takes $1$ unit of time):

![Task Graph with Chain](../images/q_tree_chain_task_graph.png)

Determine:
1. Maximum degree of concurrency.
2. Critical path length.
3. Maximum achievable speedup over one process assuming arbitrarily many processes.
4. Minimum number of processes needed to obtain the maximum possible speedup.

---

### Step-by-Step Solution:

**Counting the Tasks:**
* **Level 1 (Root):** $1$ task
* **Level 2 (Children of root):** $8$ tasks
* **Chain below the 7th child:** $5$ additional tasks
* **Total Work (Serial Time $T_S$):** $1 + 8 + 5 = \mathbf{14\text{ tasks (14 time units)}}$

1. **Maximum Degree of Concurrency:**
   * Once the root task finishes, all **$8$** children at Level 2 can execute simultaneously:
   $$\text{Max Degree of Concurrency} = \mathbf{8}$$

2. **Critical Path Length:**
   * Longest directed path goes from the Root ($1$) down the 7th child's vertical chain ($6$ nodes):
   $$\text{Critical Path Length} = 1 + 6 = \mathbf{7}$$

3. **Maximum Achievable Speedup (Arbitrarily Large Number of Processes):**
   * Minimum parallel execution time equals the critical path length ($T_P = 7$):
   $$\text{Max Speedup} = \frac{T_S}{T_P} = \frac{14}{7} = \mathbf{2.0}$$

4. **Minimum Number of Processes Needed to Obtain Maximum Speedup ($2.0$):**
   * **Important Insight:** You do **NOT** need $8$ processes! The other $7$ leaf children have no tasks depending on them, so they can run over the next $6$ time steps while the vertical chain executes:
   * With **$p = 2$** processes: $P_0$ runs the Root ($1$) + 6-node chain ($6$) $= 7$ steps, while $P_1$ can only run $6$ of the $7$ side-children in parallel $\implies$ needs $8$ steps ($T_P = 8$, speedup $= 14/8 = 1.75$).
   * With **$p = 3$** processes ($P_0, P_1, P_2$):
     * **Step 1:** $P_0$ runs Root.
     * **Steps 2–7:** $P_0$ runs the 6-node critical chain, while $P_1$ and $P_2$ easily finish all $7$ remaining side-children within 4 steps!
     * Total time $T_P = \mathbf{7}$ steps $\implies \text{Speedup} = \frac{14}{7} = \mathbf{2.0}$.
   $$\text{Minimum Processes Needed} = \mathbf{3}$$
