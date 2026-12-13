# Unit 4 — Part 4: Mapping Techniques for Load Balancing

---

## 1. The Goal of Mapping

Once a problem is decomposed into tasks, **mapping** assigns those tasks onto processes so the entire program finishes as fast as possible.

A good mapping tries to minimize two major parallel overheads:
1. **Inter-process interaction time** (communication & synchronization).
2. **Process idle time** (waiting with nothing to do due to uneven work or waiting on dependencies).

### The Core Conflict
* **To minimize communication:** Put interacting tasks on the **same process**. Taken to the extreme, putting *all* tasks on 1 process gives zero communication—but **zero speedup** and massive idle time on all other processors!
* **To minimize idle time:** Spread tasks across different processes—which increases communication between them.
* **Even total work isn't enough!** Even if every process gets the exact same total amount of work, poor ordering across **synchronization barriers** (dependencies) can leave some processes sitting idle while others finish a stage.

Mapping techniques are divided into **Static Mapping** and **Dynamic Mapping**.

---

## 2. Static vs. Dynamic Mapping

| Feature | Static Mapping | Dynamic Mapping (Dynamic Load Balancing) |
|:---|:---|:---|
| **When tasks are assigned** | **Before** execution starts. | **During** execution (at runtime). |
| **Best for** | Statically generated tasks with **known, uniform** sizes. | Dynamically generated tasks or **unknown / non-uniform** task sizes. |
| **Implementation complexity** | **Easier** to design and program. | **More complex** (especially in message passing). |
| **Data movement overhead** | Low (data placed upfront). | Can be **high** if large task data must move at runtime (works best when compute $\gg$ data size, or read-only in shared memory). |

*(Note: Finding the mathematically optimal static mapping for non-uniform tasks is **NP-complete**, so we use fast heuristics in practice.)*

---

## 3. Schemes for Static Mapping

### 3.1 Mappings Based on Data Partitioning (Arrays)
By the **Owner-Computes Rule**, mapping an array's blocks onto processes automatically maps the computations onto those processes.

#### A. Block Distributions (1D and 2D)
Splits an array into **contiguous** blocks and gives each process one block. Great when computation has **locality** (needs neighboring array elements).
* **1D Block Distribution:** Splits an $n \times n$ matrix along **one dimension** (either consecutive rows or consecutive columns) across $p$ processes ($n/p$ rows per process).
  ```
  1D Row-wise (4 processes):          1D Column-wise (4 processes):
  ┌─────────────────────────┐         ┌─────┬─────┬─────┬─────┐
  │           P0            │         │     │     │     │     │
  ├─────────────────────────┤         │ P0  │ P1  │ P2  │ P3  │
  │           P1            │         │     │     │     │     │
  ├─────────────────────────┤         │     │     │     │     │
  │           P2            │         │     │     │     │     │
  ├─────────────────────────┤         └─────┴─────┴─────┴─────┘
  │           P3            │
  └─────────────────────────┘
  ```
* **2D Block Distribution:** Splits **both** rows and columns across a $p_1 \times p_2$ process grid ($p = p_1 \times p_2$). Each process gets an $(n/p_1) \times (n/p_2)$ block.
  ```
  2D Block (4x4 grid = 16 processes):
  ┌────┬────┬────┬────┐
  │ P0 │ P1 │ P2 │ P3 │
  ├────┼────┼────┼────┤
  │ P4 │ P5 │ P6 │ P7 │
  └────┴────┴────┴────┘ ...
  ```

**Why 2D is Often Better Than 1D (Matrix Multiplication $C = A \times B$):**
1. **Higher Concurrency:** 1D can use at most $n$ processes (1 row each); 2D can use up to **$n^2$** processes (1 element each).
2. **Less Data Sharing:**
   * **1D row split:** To compute $n/p$ rows of $C$, a process needs $n/p$ rows of $A$ and **all** of matrix $B$ $\implies \frac{n^2}{p} + n^2 = O(n^2)$ data.
   * **2D block split:** Each process needs only $\frac{n}{\sqrt{p}}$ rows of $A$ and $\frac{n}{\sqrt{p}}$ columns of $B$ $\implies \frac{2n^2}{\sqrt{p}}$ data—**much less communication!**

---

#### B. Cyclic and Block-Cyclic Distributions
Sometimes different parts of a matrix have **different amounts of work**, so simple block distribution causes severe load imbalance!

* **Classic Example — Dense LU Factorization (Gaussian Elimination):**
  As step $k$ goes from $1$ to $n$, the active submatrix shrinks toward the **bottom-right corner**. Processes holding the top-left blocks finish early and sit idle, while bottom-right processes do far more work.

* **Block-Cyclic Distribution Solution:**
  1. Divide the matrix into **many more blocks** than the number of processes ($a \cdot p$ blocks for $p$ processes).
  2. Assign blocks to processes in a **round-robin (wraparound)** order: block $b_i$ goes to process $P_{i \bmod p}$.
  ```
  1D Block-Cyclic (8 blocks across 4 processes):
  Block 0 -> P0    Block 4 -> P0
  Block 1 -> P1    Block 5 -> P1
  Block 2 -> P2    Block 6 -> P2
  Block 3 -> P3    Block 7 -> P3
  ```
* **Why it works:** Every process gets a sample of blocks from **all regions** of the matrix (top-left, middle, bottom-right), so the total work balances out naturally!
* **Tuning the Block Factor $a$:**
  * **$a = 1$:** Turns back into a plain **Block** distribution (best locality, worst load balance for LU).
  * **$a = n/p$ (1 element/row per block):** Known as a **Cyclic** distribution (near-perfect load balance, but **loses spatial locality** and causes high communication).
  * Choose a medium block size to balance **locality** vs. **load balance**. (2D block-cyclic is preferred over 1D for lower communication.)

---

#### C. Randomized Block Distributions
Sometimes even block-cyclic fails—for example, in a **sparse matrix** where non-zero values sit along the diagonal. In a 2D block-cyclic grid, diagonal processes ($P_0, P_5, P_{10}, P_{15}$) get all the work while others (like $P_{12}$) get nothing!
* **Solution:** Divide the array into many blocks ($a \cdot p$ blocks), **randomly permute** the block list, and assign $a$ random blocks to each process. Every process gets a fair share of non-zero work.

---

#### D. Graph Partitioning (Irregular / Mesh Data)
For irregular, sparse problems—such as **modeling water contamination across a mesh of Lake Superior**—each mesh point interacts only with its adjacent neighbors.
* Giving each process the same number of *random* mesh points balances compute, but forces massive cross-process communication.
* **Goal of Graph Partitioning:** Split the mesh into $p$ partitions such that:
  1. Each partition has roughly the **same number of vertices** (balanced load).
  2. The number of **edges crossing partition boundaries** is **minimized** (minimum communication).
* Finding the exact optimal graph partition is **NP-complete**, so fast heuristic partitioners are used to give each process a clean, contiguous region of the mesh.

---

### 3.2 Mappings Based on Task Partitioning
When tasks and their dependencies are static and known:
* **Binary Tree Mapping (e.g., `RECURSIVE_MIN`):** Map interdependent tasks along a branch onto the **same process**, and map sibling tasks onto processes one communication link away (e.g., on a hypercube). This avoids unnecessary communication without adding any extra idle time.
* **Task-Interaction Graph Partitioning:** For sparse matrix-vector multiplication, partitioning the task-interaction graph (instead of naively slicing consecutive rows) drastically reduces how many elements of vector $b$ must be exchanged between processes.

---

### 3.3 Hierarchical Mappings
In a binary tree (like **Parallel Quicksort** or **Sparse Matrix Factorization / Elimination Trees**), tasks near the **root** are huge, but there are very few of them—so most processes would sit idle at the top!
* **Solution (Hierarchical Mapping):** Combine task partitioning and data partitioning in layers:
  * **Root task:** Split its array across all $8$ processes (data decomposition).
  * **Level 2 (2 tasks):** Split each across $4$ processes.
  * **Level 3 (4 tasks):** Split each across $2$ processes.
  * **Leaves (8 tasks):** $1$-to-$1$ mapping onto the $8$ processes.

---

## 4. Schemes for Dynamic Mapping (Dynamic Load Balancing)

Dynamic mapping assigns tasks **at runtime**. It is required when tasks are generated dynamically or when task sizes are unknown/unpredictable.

### 4.1 Centralized Schemes
All available tasks are kept in a **single central work queue** (or managed by one **Master** process, while **Slave/Worker** processes request work when idle).
* **Example — Sorting Matrix Rows:** Calling `sort(A[i], n)` for each row $i$ takes unpredictable time depending on how unsorted row $i$ is. Keep a central pool of row indices; whenever a process becomes idle, it grabs the next index and sorts that row (**Self Scheduling**).
* **The Bottleneck Problem:** If tasks are small (average size $M$) and it takes time $D$ to assign a task from the central queue, at most **$M / D$** processes can be kept busy before the central queue becomes a bottleneck.
* **Solutions:**
  1. **Chunk Scheduling:** Give each idle process a **group (chunk)** of tasks at once instead of 1 task.
  2. **Guided / Decreasing Chunk Size:** Start with **large chunks** (low queue contention) and gradually shrink the chunk size as fewer tasks remain (prevents load imbalance at the end).

---

### 4.2 Distributed Schemes
Each process holds its own local pool of tasks and **exchanges work directly with other processes** at runtime. There is **no central master bottleneck**, so it scales much better.

**Four Key Design Questions for Distributed Load Balancing:**
1. **Partner Selection:** How are sending and receiving processes paired together?
2. **Initiation:** Is the transfer **sender-initiated** (overloaded process pushes work) or **receiver-initiated** (idle process steals/requests work)?
3. **Transfer Size:** How much work is sent? (Too little $\rightarrow$ frequent transfers; too much $\rightarrow$ sender runs out of work soon!)
4. **Timing:** When is work transferred? (e.g., wait until completely idle, or request early when local work is running low).

---

### 4.3 Suitability to Parallel Architectures
* **Message-Passing (Distributed Memory):** Moving a task explicitly moves its data across the network. Therefore, **computation time must be much larger than data size** for dynamic load balancing to pay off.
* **Shared-Address-Space (Shared Memory):** Tasks don't need explicit message transfers (hardware caches handle data movement implicitly), so dynamic load balancing works well even with **much smaller task granularity**.
