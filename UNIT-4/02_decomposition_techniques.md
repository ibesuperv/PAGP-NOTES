# Unit 4 — Part 2: Decomposition Techniques

---

## 1. Overview of Decomposition Techniques

To run a problem in parallel, we must split it into tasks. There are **four main decomposition techniques**, plus **hybrid** combinations:

| Category | Technique | Best Used For |
|:---|:---|:---|
| **General Purpose** | **1. Recursive Decomposition** | Divide-and-conquer problems (e.g., Quicksort, Merge Sort). |
| **General Purpose** | **2. Data Decomposition** | Problems that process large arrays, matrices, or datasets. |
| **Special Purpose** | **3. Exploratory Decomposition** | Search-space problems (e.g., puzzles, state-space search). |
| **Special Purpose** | **4. Speculative Decomposition** | Problems with branches/conditions whose outcome isn't known yet. |
| **Combined** | **5. Hybrid Decomposition** | Multi-stage problems needing two or more techniques together. |

---

## 2. Recursive Decomposition

**Recursive decomposition** extracts concurrency from problems solved using the **divide-and-conquer** strategy:
1. **Divide** the problem into independent smaller subproblems.
2. **Solve** each subproblem recursively in parallel.
3. **Combine** the results.

### 2.1 Example 1: Quicksort
To sort an array $A$ of $n$ elements:
1. Pick a pivot $x$ and **partition** $A$ into two subarrays: $A_0$ (elements $< x$) and $A_1$ (elements $\ge x$).
2. Recursively run Quicksort on $A_0$ and $A_1$ **in parallel**.
3. Keep splitting until each subarray has only $1$ element.

```
                  [ Unsorted Array (12 elements) ]   <-- 1 task (root)
                     /                        \
            [ Subarray A0 ]              [ Subarray A1 ]  <-- 2 tasks in parallel
              /         \                  /         \
          [ ... ]     [ ... ]          [ ... ]     [ ... ] <-- 4 tasks in parallel
```
*(Notice: Concurrency starts at $1$ at the root and grows as you move down the tree.)*

---

### 2.2 Example 2: Restructuring a Serial Algorithm (`RECURSIVE_MIN`)
Even if a standard algorithm is serial, you can sometimes rewrite it as divide-and-conquer to make it parallel.

* **Serial Min (No Concurrency):** Scans $A[0 \dots n-1]$ one by one in a loop.
* **Recursive Min (Parallel Concurrency):** Split $A$ into two halves ($n/2$ each), find the minimum of both halves in parallel, and return the smaller of the two.

```c
int recursive_min(int *A, int n) {
    if (n == 1) {
        return A[0];
    } else {
        int lmin = recursive_min(A, n / 2);                // Can run in parallel
        int rmin = recursive_min(&A[n / 2], n - n / 2);    // with lmin!
        return (lmin < rmin) ? lmin : rmin;
    }
}
```
```
   Array: { 4, 9, 1, 7, 8, 11, 2, 12 }
            \ /    \ /   \  /    \ /
            [4]    [1]   [8]     [2]    <-- Level 1: 4 tasks in parallel
              \    /       \     /
               [1]           [2]        <-- Level 2: 2 tasks in parallel
                 \           /
                      [1]               <-- Level 3: 1 task (Final Min)
```

---

## 3. Data Decomposition

**Data decomposition** is used for algorithms that operate on large data structures (like matrices or databases). It works in **two steps**:
1. **Partition the data** into smaller chunks.
2. **Use those data partitions** to divide the computation into tasks (each task performs similar operations on its chunk).

There are **four ways** to partition data:

### 3.1 Partitioning Output Data
When each element of the output can be computed independently from the inputs, split the **output** and assign one piece to each task.

* **Example 1 — Matrix Multiplication ($C = A \times B$):**
  Split $A$, $B$, and $C$ into $2 \times 2$ blocks (submatrices of size $n/2 \times n/2$). Create **4 tasks**, where each task computes one block of $C$:
  * **Task 1:** $C_{1,1} = A_{1,1}B_{1,1} + A_{1,2}B_{2,1}$
  * **Task 2:** $C_{1,2} = A_{1,1}B_{1,2} + A_{1,2}B_{2,2}$
  * **Task 3:** $C_{2,1} = A_{2,1}B_{1,1} + A_{2,2}B_{2,1}$
  * **Task 4:** $C_{2,2} = A_{2,1}B_{1,2} + A_{2,2}B_{2,2}$
  *(Note: The same $2 \times 2$ data split can also be broken into $8$ tasks if each product term is a separate task.)*

* **Example 2 — Itemset Frequency in a Transaction Database:**
  Given $n$ customer transactions and $m$ itemsets, split the $m$ itemsets into two halves. Task 1 counts the first $m/2$ itemsets across all transactions; Task 2 counts the other $m/2$ itemsets.

---

### 3.2 Partitioning Input Data
Sometimes you **cannot** partition the output—for example, when the output is a **single number** (like `sum`, `min`, or `max`), or in **sorting** where individual output positions aren't known ahead of time.
* **How it works:** Split the **input data** into $p$ chunks. Each task computes a partial result on its local input chunk, and then a final step **combines** the partial results.
* **Example 1 — Sum of $N$ numbers:** Split the $N$ numbers across $p$ tasks. Each task sums its $N/p$ numbers; then add the $p$ partial sums together.
* **Example 2 — Itemset Frequency:** Split the $n$ transactions into two halves. Each task counts all itemsets in its half of the transactions, and then add the two count lists together.

---

### 3.3 Partitioning Both Input and Output Data
You can combine both to get even more concurrency!
* **Example (Itemset Frequency — 4-way split):** Split both the transactions into 2 halves **and** the itemsets into 2 halves $\rightarrow$ **4 tasks** (each handles one transaction half + one itemset half). Then add the matching pairs of partial counts together.

---

### 3.4 Partitioning Intermediate Data
For multi-stage algorithms, you can introduce and partition an **intermediate** data structure to unlock extra concurrency.

* **Example — Matrix Multiplication via 3D Intermediate Matrix $D$:**
  Instead of 4 tasks directly summing into $C$, create an intermediate 3D matrix $D$ where $D_{k,i,j} = A_{i,k} \times B_{k,j}$:
  * **Stage 1 (8 tasks in parallel):** Tasks $1 \dots 8$ each compute one $n/2 \times n/2$ product block $D_{k,i,j}$ (work $= O(n^3/8)$ each).
  * **Stage 2 (4 tasks in parallel):** Tasks $9 \dots 12$ add the matching pairs $C_{i,j} = D_{1,i,j} + D_{2,i,j}$ (work $= O(n^2/4)$ each).
  * **Trade-off:** Increases maximum concurrency from $4$ to **$8$**, at the cost of **extra memory** to store $D$.

---

### 3.5 The Owner-Computes Rule
A decomposition based on partitioning input or output data follows the **Owner-Computes Rule**:
> **Each task/partition performs all the computations involving the data that it owns.**
* If **input data** is partitioned: a task runs all computations that can be done using its owned input data.
* If **output data** is partitioned: a task computes all the output values in its owned output partition.

---

## 4. Exploratory Decomposition

**Exploratory decomposition** is used for problems that **search a state space** for a solution (such as tree search or puzzle solving).
* **How it works:** Partition the search space into separate branches/parts and search them **concurrently**. As soon as **any** task finds the solution, it tells all other tasks to **stop (terminate)** immediately.

### 4.1 Example: The 15-Puzzle Problem
The 15-puzzle has 15 numbered tiles and 1 blank space on a $4 \times 4$ grid. Moving a tile into the blank creates up to 4 new board configurations (state-space graph).
1. Generate the first few levels of the search tree serially until there are enough leaf configurations.
2. Assign each leaf configuration to a separate task to search concurrently.
3. As soon as one task (e.g., Task 4) reaches the goal configuration, all other tasks abort.

### 4.2 Anomalous Speedups (Crucial Property!)
Unlike data decomposition (where every task always finishes all its work), exploratory decomposition can terminate early. This means the total work done in parallel can be **very different** from the serial algorithm:
* **Superlinear Speedup (Best Case):** If the solution sits near the start of Task 3's search space, Task 3 finds it **almost immediately**—while the serial algorithm would have wasted time searching all of Tasks 1 and 2 first!
* **No Speedup / Slowdown (Worst Case):** If the solution sits at the very end of Task 1's space, the parallel version wastes effort searching Tasks 2, 3, and 4 at the same time—doing up to **$4\times$ more total work** than serial with zero speedup.

---

## 5. Speculative Decomposition

**Speculative decomposition** is used when a program reaches a **branch** (like a `switch` or `if/else`) whose condition depends on an earlier computation that hasn't finished yet.

* **How it works:**
  * While one task computes the condition, other tasks **speculatively start computing the next stage(s) ahead of time**.
  * **Approach 1 (Eager / All branches):** Run *all* possible branches in parallel. Once the condition is known, keep the **correct** branch's result and **discard** the rest.
  * **Approach 2 (Most-likely branch):** Run only the **most likely** branch in parallel. If the prediction is wrong, **roll back** and run the correct branch.
* **Example — Parallel Discrete Event Simulation:** Components in a network pass jobs to each other. Even though Component B depends on Component A's output, a task can speculatively simulate Component B assuming the most likely input job, restarting only if Component A produces something different.

---

### Exploratory vs. Speculative Decomposition (Key Exam Comparison)

| Feature | Exploratory Decomposition | Speculative Decomposition |
|:---|:---|:---|
| **What is unknown?** | **The output** (which search branch leads to the solution). | **The input** (which branch condition will be chosen). |
| **Serial Work Comparison** | Serial algorithm also searches branches one by one, so parallel work can be **less, equal, or more** than serial. | Serial algorithm already knows the exact branch when it reaches it and runs **only 1 branch**. Parallel runs extra branches, so it usually does **more aggregate work** than serial. |
| **Typical Use Case** | State-space search, puzzles, optimization trees. | `switch` branches, discrete event simulation. |

---

## 6. Hybrid Decompositions

Real parallel programs often have **multiple stages** and combine two or more decomposition techniques:

### 6.1 Example 1: Finding Minimum of $n$ Numbers on $P$ Processes
Using purely recursive decomposition on 16 numbers creates too many tiny tasks. A **hybrid decomposition** works better:
1. **Stage 1 (Input Data Decomposition):** Split the 16 numbers equally among $4$ tasks (4 numbers each). Each task finds its local minimum serially.
2. **Stage 2 (Recursive Decomposition):** Combine the 4 local minimums in a binary tree (2 tasks, then 1 final task).

```
  Input Array (16 numbers) split into 4 chunks (Input Data Decomposition)
   [4 nums]     [4 nums]     [4 nums]     [4 nums]
      │            │            │            │
   (min1)       (min2)       (min3)       (min4)
      └─────┬──────┘            └─────┬──────┘
            ▼                         ▼
         [ min ]                   [ min ]      <-- Recursive Decomposition
            └────────────┬────────────┘
                         ▼
                   [ Final Min ]
```

### 6.2 Example 2: Parallel Quicksort
In pure recursive Quicksort, the very first partitioning step of $n$ elements takes $O(n)$ serial time, limiting speedup. By using **Recursive Decomposition** across subarrays **AND** **Input Data Decomposition** to parallelize the partitioning step itself, we get a highly concurrent hybrid algorithm.
