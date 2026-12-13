# Unit 4 — Part 3: Characteristics of Tasks and Inter-Task Interactions

---

## 1. Why Study Task & Interaction Characteristics?

Once a problem is decomposed into tasks, we must **map** those tasks onto processes. The best mapping scheme depends directly on:
1. The properties of the **tasks** themselves.
2. The pattern of **interactions** (communication/data sharing) between those tasks.

---

## 2. Four Characteristics of Tasks

### 2.1 Task Generation (Static vs. Dynamic)
* **Static Task Generation:**
  * All tasks and their dependency graph are **completely known before execution starts**.
  * *Examples:* Data decomposition (Matrix Multiplication, LU Factorization) and balanced recursive decomposition (`RECURSIVE_MIN`).
* **Dynamic Task Generation:**
  * Tasks are created **on the fly during execution**; the exact shape and number of tasks are not known beforehand (only the rules for creating them are known).
  * *Examples:* **Quicksort** (the tree shape depends on the input values and pivots) and dynamic **15-puzzle** search (expanding states as you go).

---

### 2.2 Task Sizes (Uniform vs. Non-Uniform)
* **Task Size:** The relative amount of time/work needed to finish a task.
* **Uniform Tasks:** All tasks take roughly the **same amount of time** (e.g., submatrix blocks in Matrix Multiplication). Easy to load-balance!
* **Non-Uniform Tasks:** Task execution times vary widely (e.g., Quicksort partitions depend on pivot choices). Harder to balance!

---

### 2.3 Knowledge of Task Sizes (Known vs. Unknown)
* **Known:** You know how long each task will take *before* running the program (e.g., Matrix Multiplication). This makes static mapping easy.
* **Unknown:** You **cannot predict** how long a task will take beforehand (e.g., in the **15-puzzle**, you don't know how many moves a state needs to reach the goal). Requires dynamic load balancing.

---

### 2.4 Size of Data Associated with Tasks
A process must have a task's data in order to run it. Moving huge data across processors is expensive, so we compare **data size vs. computation size**:
* **Small input, large computation:** *15-puzzle* (input is just one small $4 \times 4$ board state, but searching from it takes huge computation).
* **Large input, tiny output:** *Finding minimum of a list* (input size matches the work, output is just 1 number).
* **Balanced input & output:** *Parallel Quicksort* (input and output data sizes are proportional to the work).

---

## 3. Four Characteristics of Inter-Task Interactions

Tasks communicate to share data, work, or synchronization signals. These interactions are classified along **four dimensions**:

### 3.1 Static vs. Dynamic Interactions
* **Static Interaction:** Both **who** interacts with whom **and when** (at which stage) are known **before** the program runs.
  * *Example:* Matrix Multiplication.
  * *Programming:* Easy in both Shared-Memory and Message-Passing (MPI), because sender and receiver both know when to `Send` and `Recv`.
* **Dynamic Interaction:** Neither the **timing** nor the **partner task** is known ahead of time.
  * *Example:* Dynamic work stealing in the **15-puzzle** (when one task hits dead ends and runs out of work, it grabs an unexplored state from another busy task).
  * *Programming:* Easy in Shared-Memory, **hard in Message-Passing** (requires polling or extra synchronization because the receiver doesn't know when a message will arrive).

---

### 3.2 Regular vs. Irregular Interactions
* **Regular Interaction:** Follows a clean, predictable geometric structure (like a 1D ring or 2D grid).
  * *Example — Image Dithering:* Each pixel's new color depends on its immediate neighbor pixels. Splitting the image into square blocks creates a neat **2D mesh** interaction graph where each task only talks to its top, bottom, left, and right neighbors.
* **Irregular Interaction:** No clean, predictable pattern exists.
  * *Example — Sparse Matrix-Vector Multiplication ($y = Ab$):* Which elements of vector $b$ Task $i$ needs depends on where the non-zero values happen to sit in row $i$ of sparse matrix $A$.
  * *(Irregular + dynamic interactions are the hardest to program in message-passing.)*

---

### 3.3 Read-Only vs. Read-Write Interactions
* **Read-Only Interaction:** Tasks only **read** shared data without modifying it.
  * *Example:* Reading shared input matrices $A$ and $B$ in Matrix Multiplication. (No synchronization/locks needed!)
* **Read-Write Interaction:** Multiple tasks both **read and update** the same shared data.
  * *Example:* Heuristic search for the **15-puzzle**, where all tasks read the most promising states from a shared **priority queue** and write newly expanded states back into it. (Requires locks/synchronization!)

---

### 3.4 One-Way vs. Two-Way Interactions
* **One-Way Interaction:** Only **one** task initiates and completes the data transfer without interrupting the other task (e.g., reading a shared variable in memory). All read-only interactions can be one-way.
* **Two-Way Interaction:** **Both** the producer (sender) and consumer (receiver) must actively participate.
* **Paradigm Impact:**
  * **Shared-Address-Space:** Handles both one-way and two-way easily.
  * **Message-Passing:** Only supports **two-way** interactions directly (the sender must explicitly call `Send` and the receiver must call `Recv`). Every one-way interaction must be converted to two-way—easily if static, or using **periodic polling** if dynamic.

---

### Summary Table: Task & Interaction Dimensions

| Category | Dimension | Options |
|:---|:---|:---|
| **Tasks** | Generation | Static vs. Dynamic |
| | Uniformity | Uniform vs. Non-Uniform |
| | Size Knowledge | Known vs. Unknown |
| | Data Size | Small/Large Input & Output relative to compute |
| **Interactions** | Timing & Partners | Static vs. Dynamic |
| | Spatial Pattern | Regular (Mesh) vs. Irregular (Sparse) |
| | Access Type | Read-Only vs. Read-Write |
| | Participation | One-Way vs. Two-Way |
