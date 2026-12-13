# Unit 4 — Part 5: Methods for Containing Interaction Overheads

---

## 1. Why Contain Interaction Overheads?

When parallel tasks communicate or share data, they spend extra time on **interaction overhead**. This overhead depends on:
* The **volume** of data exchanged.
* The **frequency** (number) of interactions.
* The **spatial and temporal pattern** of interactions.

There are **six main techniques** to reduce this overhead.

---

## 2. Maximizing Data Locality

Data locality techniques promote reusing local or recently fetched data so processes spend less time fetching remote data.

### 2.1 Minimize Volume of Data Exchange (Temporal Locality)
* **Use better decomposition/mapping:**
  * In $n \times n$ matrix multiplication, **2D block mapping** reduces shared data per process to $\frac{2n^2}{\sqrt{p}}$, compared to $\frac{n^2}{p} + n^2$ for 1D mapping. Higher-dimensional distributions generally cut down non-local data volume.
* **Keep intermediate results local:**
  * *Example (Dot Product of length $n$ across $p$ tasks):* Instead of having each task add every single product directly to a shared global variable ($n$ shared accesses), each task computes a **local partial dot product** over its $n/p$ elements and updates the shared variable **only once** at the end (reducing shared accesses from **$n$ down to $p$**).

---

### 2.2 Minimize Frequency of Interactions (Spatial Locality)
Every network message or remote memory access has a high **startup cost**. Even if the total data volume stays the same, sending **fewer, larger messages** is much faster than sending many tiny messages.
* **Shared-Address-Space:** Spatial locality means consecutive accesses fall inside the same **cache line**, fetching fewer cache blocks.
* **Message-Passing:** Combine multiple small messages going between the same sender and receiver into **one large message**.
* **Example (Repeated Sparse Matrix-Vector Multiplication $y = Ab$):**
  * Scan the non-zero structure of the matrix **once** at the start to learn exactly which remote elements of vector $b$ are needed.
  * Before each multiplication step, **fetch all needed remote elements of $b$ in bulk**, and then run the multiplication completely interaction-free!

---

## 3. Minimizing Contention and Hot Spots

**Contention** happens when multiple tasks try to use the **same resource at the same time** (same network link, same memory block, or same master process). Because only one can proceed at a time, the rest must wait in a queue.

### 3.1 Contention in 2D Matrix Multiplication ($C = A \times B$)
Suppose $p$ processes each compute one block $C_{i,j}$ using the straightforward formula:
$$C_{i,j} = \sum_{k=0}^{\sqrt{p}-1} A_{i,k} \times B_{k,j}$$
* **The Problem:** At step $k=0$, **every** process in row $0$ ($C_{0,0}, C_{0,1}, C_{0,2}, \dots$) tries to read **$A_{0,0}$ at the exact same time!** Similarly, every process in a column hits the same block of $B$. This creates severe **hot-spot contention**.

### 3.2 Contention-Free Shifted Formula
We can eliminate contention simply by **changing the order** in which each process multiplies its blocks (using modulo `%`):
$$C_{i,j} = \sum_{l=0}^{\sqrt{p}-1} A_{i, \, (i+j+l) \bmod \sqrt{p}} \times B_{(i+j+l) \bmod \sqrt{p}, \, j}$$
* **Result:** At any step $l$, every process in the same row reads a **different** block of $A$, and every process in the same column reads a **different** block of $B$—completely eliminating contention!

*(Also, switching from a **centralized** master queue to a **distributed** dynamic mapping removes hot-spot contention at the master process.)*

---

## 4. Overlapping Computations with Interactions

Instead of sitting idle while waiting for remote data or new work, a process can **do useful computation during the wait time**:
1. **Start interactions early:** Request data well before it is needed, and perform independent calculations while waiting.
2. **Anticipate work exhaustion:** In dynamic load balancing, request new work slightly *before* the current local queue hits zero.
3. **Non-blocking primitives (Message-Passing):** Use non-blocking send/receive functions (e.g., `MPI_Isend` / `MPI_Irecv`) that return control immediately so computation and network transfer run at the same time.
4. **Prefetching (Shared-Address-Space):** Hardware prefetchers (or compiler-inserted prefetch hints) load upcoming memory blocks into cache before the CPU actually needs them.

---

## 5. Replicating Data or Computations

### 5.1 Replicating Read-Only Data
If many processes frequently read a shared structure (like a **hash table**) in an irregular pattern:
* Give each process its **own local copy** upfront. After that one-time copy, all reads are local with **zero interaction overhead**.
* *(Shared-address-space caches do this automatically; message-passing benefits most from doing it explicitly.)*
* **Trade-off:** Total memory used grows linearly with the number of processes ($p$), so only replicate **relatively small** read-only data structures.

### 5.2 Replicating Computations
Sometimes it is faster for every process to **recompute** an intermediate value locally rather than wait for another process to send it.
* **Example — Fast Fourier Transform (FFT):** Different processes need overlapping sets of $N$ "twiddle factors" (powers of $\omega$). In message passing, it is faster for each process to compute its own twiddle factors locally than to communicate them.

---

## 6. Using Optimized Collective Interaction Operations

Many parallel algorithms use standard group communication patterns, classified into three categories:
1. **Data access** (e.g., Broadcast, Scatter, Gather).
2. **Communication-intensive computations** (e.g., Reduction / global sum).
3. **Synchronization** (e.g., Barrier).

Libraries like **MPI** provide heavily optimized collective routines that minimize transfer time and contention, so you do not have to write them from scratch.

---

## 7. Overlapping Interactions with Other Interactions

If the network allows multiple pairs of processes to send data simultaneously, overlapping transfers reduces total communication time.

### Example: One-to-All Broadcast ($P_0 \to P_1, P_2, P_3$)
* **Tree Broadcast (2 steps for 1 message):**
  * Step 1: $P_0 \to P_2$
  * Step 2: $P_0 \to P_1$ **and** $P_2 \to P_3$ (at the same time!)
* **Linear Chain Broadcast (3 steps for 1 message):**
  * $P_0 \to P_1 \to P_2 \to P_3$

**Surprise — Broadcasting 4 Messages Back-to-Back (Figure 3.41):**
* Using the **2-step Tree Broadcast** 4 times takes $4 \times 2 = \mathbf{8\text{ steps}}$.
* Using the **Linear Chain** in a **pipelined** way takes only **6 steps**!
  * Step 1: $P_0 \xrightarrow{m_1} P_1$
  * Step 2: $P_0 \xrightarrow{m_2} P_1, \; P_1 \xrightarrow{m_1} P_2$
  * Step 3: $P_0 \xrightarrow{m_3} P_1, \; P_1 \xrightarrow{m_2} P_2, \; P_2 \xrightarrow{m_1} P_3$
  * ...
  * Step 6: $m_4$ arrives at $P_3$!
*(This is a rare case where writing your own pipelined collective function beats a standard library call.)*
