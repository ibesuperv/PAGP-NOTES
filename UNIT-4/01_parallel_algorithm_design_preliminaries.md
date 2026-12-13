# Unit 4 — Part 1: Principles of Parallel Algorithm Design (Preliminaries)

---

## 1. What Makes a Parallel Algorithm Different?

A **sequential algorithm** is simply a step-by-step recipe for solving a problem on one processor. A **parallel algorithm** must solve the problem using **multiple processors** at the same time.

To design a good parallel algorithm, a programmer usually has to decide:
1. **Identify concurrent work:** Find which parts of the calculation can run at the same time.
2. **Map work to processes:** Assign those concurrent pieces to multiple running processes.
3. **Distribute data:** Decide how input, output, and intermediate data are split across memory.
4. **Manage shared data:** Handle safe access when multiple processors read or write shared data.
5. **Synchronize:** Coordinate processors at different stages so they stay in step.

*(Automatic parallelizing compilers only work well on very simple, structured loops, so the programmer is responsible for designing parallel algorithms.)*

---

## 2. Decomposition, Tasks, and Task-Dependency Graphs

The two most important steps in parallel algorithm design are **dividing** the computation into pieces and **assigning** those pieces to processors.

* **Decomposition:** The process of breaking a large computation into smaller parts that can potentially run in parallel.
* **Tasks:** The programmer-defined, indivisible units of work created by decomposition. Tasks can be different sizes, and running multiple tasks at the same time is how we reduce total runtime.

### 2.1 Example: Dense Matrix-Vector Multiplication ($y = A \times b$)
Suppose we multiply an $n \times n$ matrix $A$ by a vector $b$ of size $n$ to get vector $y$, where each element $y[i]$ is the dot product of row $i$ of $A$ with $b$:
* **Fine-grained option:** Create $n$ tasks, where each task computes **one** entry $y[i]$.
* **Coarse-grained option:** Create $4$ tasks, where each task computes **$n/4$** entries of $y$.
* Because computing $y[0]$ does not depend on $y[1]$, **all tasks are completely independent** and can run in any order or all at once.

---

### 2.2 Task-Dependency Graph (DAG)
Often, one task needs the output produced by another task before it can start. We represent this using a **Task-Dependency Graph**:
* It is a **Directed Acyclic Graph (DAG)**.
* **Nodes** = Tasks.
* **Directed Edges (arrows)** = Dependencies between tasks. A task can only start after **all** tasks pointing into it have finished.
* *(Note: A task-dependency graph can be disconnected, or even have zero edges if all tasks are independent like in matrix-vector multiplication.)*

### 2.3 Example: Database Query Processing
Consider searching a vehicle database table for:
```sql
MODEL="Civic" AND YEAR="2001" AND (COLOR="Green" OR COLOR="White")
```
First, we scan the table in parallel to build 4 intermediate tables:
1. All **Civics**
2. All **2001** cars
3. All **Green** cars
4. All **White** cars

Because `AND` and `OR` are associative, we can combine these 4 tables in **different orders**, giving two different task-dependency graphs:

```
   PLAN A (More balanced tree)             PLAN B (Longer chain)
   ────────────────────────────             ─────────────────────
   [Civic]  [2001]   [Green] [White]        [Civic]  [2001]  [Green] [White]
      │       │         │       │              │       │        │       │
      └───┬───┘         └───┬───┘              │       │        └───┬───┘
          ▼                 ▼                  │       │            ▼
    [Civic & 2001]   [Green OR White]          │       │     [Green OR White]
          │                 │                  │       └──────┬─────┘
          └────────┬────────┘                  │              ▼
                   ▼                           │     [2001 & (Green OR White)]
           [ Final Result ]                    └───────┬──────┘
                                                       ▼
                                               [ Final Result ]
```

---

## 3. Granularity, Concurrency, and Critical Path

### 3.1 Granularity
**Granularity** refers to the **number and size** of tasks created by decomposition:
* **Fine-grained decomposition:** Breaks the problem into a **large number of small tasks** (e.g., $n$ tasks for $n$ rows of matrix-vector multiplication).
* **Coarse-grained decomposition:** Breaks the problem into a **small number of large tasks** (e.g., $4$ tasks, each doing $n/4$ rows).

---

### 3.2 Degree of Concurrency
* **Maximum Degree of Concurrency:** The maximum number of tasks that can run at the exact same time at any moment.
  * For a tree-shaped dependency graph, this equals the **number of leaves** in the tree (e.g., $4$ in the database query above).
* **Average Degree of Concurrency:** The average number of tasks running concurrently over the entire execution of the program. This is a better indicator of real performance.
* Making tasks **finer-grained** usually increases both maximum and average concurrency.

---

### 3.3 Critical Path & Critical Path Length
Even with the same granularity, the **shape** of the task-dependency graph affects concurrency:
* **Start nodes:** Nodes with no incoming edges.
* **Finish nodes:** Nodes with no outgoing edges.
* **Critical Path:** The **longest directed path** (by total work weight) between any start node and any finish node.
* **Critical Path Length:** The sum of the weights (work) of all nodes along the critical path.

$$\text{Average Degree of Concurrency} = \frac{\text{Total Amount of Work}}{\text{Critical Path Length}}$$

* A **shorter critical path** gives a **higher average degree of concurrency**.

![Figure 3.5: Abstractions of the task-dependency graphs with task weights](./images/fig_3_5_task_dependency_graphs.png)

* **Example (Figure 3.5 — comparing the two plans):**
  * **Graph (a) — Balanced Plan:**
    * Total Work $= 10 + 10 + 10 + 10 + 9 + 6 + 8 = \mathbf{63}$
    * Critical Path (longest path): Task 4 ($10$) $\to$ Task 6 ($9$) $\to$ Task 7 ($8$) $= \mathbf{27}$
    * Average Degree of Concurrency $= 63 / 27 = \mathbf{2.33}$
  * **Graph (b) — Chained Plan:**
    * Total Work $= 10 + 10 + 10 + 10 + 6 + 11 + 7 = \mathbf{64}$
    * Critical Path (longest path): Task 1 ($10$) $\to$ Task 5 ($6$) $\to$ Task 6 ($11$) $\to$ Task 7 ($7$) $= \mathbf{34}$
    * Average Degree of Concurrency $= 64 / 34 = \mathbf{1.88}$

---

### 3.4 Limits on Speedup
Why can't we just make tasks infinitely small to get infinite speedup?
1. **Inherent Granularity Bound:** Every problem has a minimum unit of work. For example, $n \times n$ matrix-vector multiplication only has $n^2$ multiplications/additions, so it cannot be split into more than $O(n^2)$ tasks.
2. **Task Interaction Overhead:** Tasks running on different processors often need to share input, output, or intermediate data, which causes communication delays.

---

## 4. Task-Interaction Graph

Even when tasks have **no dependencies** in the task-dependency graph, they may still need to **communicate** or share data!

* **Task-Interaction Graph:** Captures the pattern of communication/interaction among tasks.
  * **Nodes** = Tasks (can have weights for computation size).
  * **Edges** = Interactions between tasks (usually **undirected**, unless data flows in only one direction; can have weights for communication volume).
* **Relationship to Dependency Graph:** The edges of a task-interaction graph are usually a **superset** of the edges of the task-dependency graph (because every dependency causes an interaction, plus there can be extra interactions for shared inputs).
  * *Example:* In dense matrix-vector multiplication, all tasks are independent, yet every task still needs a copy of the entire input vector $b$.

### 4.1 Example: Sparse Matrix-Vector Multiplication ($y = A \times b$)
A matrix $A$ is **sparse** when most of its entries are `0`. To save work, we skip multiplying zeros and only compute $A[i, j] \times b[j]$ where $A[i, j] \neq 0$.

For example, suppose row $0$ only has non-zeros at columns $0, 1, 4, 8$:
$$y[0] = A[0,0]\cdot b[0] + A[0,1]\cdot b[1] + A[0,4]\cdot b[4] + A[0,8]\cdot b[8]$$

* **Decomposition:** Assign **Task $i$** to compute $y[i]$, and give Task $i$ ownership of row $A[i, *]$ and vector element $b[i]$.
* **Interactions:** To compute $y[4]$, Task $4$ needs $b[0], b[5], b[8], b[9]$ from Tasks $0, 5, 8, 9$. Similarly, Task $4$ must send its own $b[4]$ to those tasks.
* This forms a sparse **Task-Interaction Graph** where edges only connect tasks that share non-zero columns.

---

## 5. Processes and Mapping

### 5.1 What are Processes and Mapping?
* **Process:** In parallel algorithm design, a *process* is an abstract computing agent that executes one or more tasks (it does not have to match the strict OS definition of a process).
* **Mapping:** The mechanism of assigning **tasks** onto **processes** for execution.
* Even though **decomposition** decides the maximum concurrency available, **mapping** decides how much of that concurrency is actually achieved efficiently.

### 5.2 Three Goals of a Good Mapping
A good mapping tries to balance three often-conflicting goals:
1. **Maximize Concurrency:** Map independent tasks onto **different** processes so they run at the same time.
2. **Minimize Completion Time:** Keep processes ready to immediately execute tasks on the **critical path** as soon as their inputs are ready.
3. **Minimize Communication/Interaction:** Map tasks that heavily interact with each other onto the **same** process (turning expensive inter-process communication into free local access).

* *Conflict example:* Mapping all tasks onto **1 process** gives zero communication overhead, but also **zero speedup**!

### 5.3 Mapping Example (Database Query onto 4 Processes)
In our 7-task database query graph, the maximum degree of concurrency is **4** (at the leaf nodes). So using more than 4 processes ($P_0, P_1, P_2, P_3$) cannot help.
* At the start, the 4 leaf tasks are mapped to $P_0, P_1, P_2, P_3$ in parallel.
* When moving up the tree, we map each parent task onto one of the processes that already holds one of its child tasks (e.g., if $P_0$ and $P_1$ feed Task 5, map Task 5 onto $P_0$ or $P_1$—not $P_2$, which would force *both* $P_0$ and $P_1$ to send data to $P_2$).

---

## 6. Processes vs. Processors

* **Processes:** Logical computing agents that execute tasks.
* **Processors:** Physical hardware CPU cores that actually run instructions.

Usually, we assume a **1-to-1 mapping** (one process per physical processor). However, keeping them separate as concepts is very useful for **hybrid parallel hardware**—such as a cluster of multi-core nodes:
1. **Stage 1 (Across nodes):** Decompose and map the problem onto processes using **message passing** (e.g., MPI).
2. **Stage 2 (Inside each node):** Further decompose each task across the multiple CPU cores inside that node using **shared-memory** threads (e.g., OpenMP).
