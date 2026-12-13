# Unit 4 — Part 6: Parallel Algorithm Models

---

## 1. What is a Parallel Algorithm Model?

A **parallel algorithm model** is a standard blueprint for structuring a parallel program. It combines a **decomposition technique**, a **mapping strategy**, and an **interaction-reduction method** that work well together for a specific class of problems.

There are **six major parallel algorithm models**:
1. Data-Parallel Model
2. Task Graph Model
3. Work Pool Model
4. Master-Slave (Manager-Worker) Model
5. Pipeline (Producer-Consumer) Model
6. Hybrid Models

---

## 2. The Data-Parallel Model

* **Core Idea:** The **same operations** are performed at the same time on **different pieces of data** (called **data parallelism**).
* **Decomposition & Mapping:** Usually uses **data partitioning** (uniformly splitting arrays/matrices) followed by **static (or semi-static) mapping** onto processes.
* **Execution Pattern:** Runs in computation phases separated by synchronization or data-exchange steps to fetch fresh data for the next phase.

```
   [Data Chunk 0] ──► Process P0 (runs same operation f)
   [Data Chunk 1] ──► Process P1 (runs same operation f)
   [Data Chunk 2] ──► Process P2 (runs same operation f)
   [Data Chunk 3] ──► Process P3 (runs same operation f)
```

* **Key Characteristics:**
  * Easy to load-balance when data is partitioned uniformly.
  * **Scales with problem size:** Larger datasets naturally allow using more processes.
  * *Message-passing* gives better control over data placement/locality; *Shared-address-space* is easier to program when data distributions change between phases.
* **Interaction Reduction:** Locality-preserving decomposition, overlapping compute with communication, and optimized collective operations.
* **Example:** Dense Matrix Multiplication ($C = A \times B$).

---

## 3. The Task Graph Model

* **Core Idea:** Computations are represented explicitly as a **task-dependency graph (DAG)** where independent tasks run in parallel (**task parallelism**).
* **Decomposition & Mapping:** Tasks are usually mapped **statically** using the structure of the dependency/interaction graph to keep communicating tasks close together and minimize data movement.
* **Best Used When:** The amount of **data** attached to each task is **large** compared to the amount of computation (so moving tasks around dynamically would be too expensive).

```
        [ Task 1 ]          [ Task 2 ]
             \                  /
              ▼                ▼
           [ Task 3 ] ────► [ Task 4 ]
```

* **Interaction Reduction:** Map heavily interacting tasks onto the same process (promoting locality), and use asynchronous communication to overlap data transfer with computation.
* **Examples:** Parallel Quicksort, Sparse Matrix Factorization, and Divide-and-Conquer algorithms.

---

## 4. The Work Pool Model (Task Pool Model)

* **Core Idea:** All tasks sit in a shared (centralized or distributed) **work pool** (list, priority queue, hash table, or tree). **Any process can pick up and execute any task**—there is **no fixed pre-mapping**.
* **Decomposition & Mapping:** Uses **dynamic mapping** for load balancing. Tasks can exist from the start (static) or be generated dynamically during execution.
* **Best Used When:** The **data** associated with each task is **small** compared to the computation (so tasks can move freely between processes with low communication cost).

```
   Process P0 ◄──┐
   Process P1 ◄──┼──── [ Global / Distributed Work Pool ] ◄── (New tasks added)
   Process P2 ◄──┘     [ Task A | Task B | Task C | ... ]
```

* **Key Characteristics:**
  * Adjusting **task granularity** balances load-imbalance against work-pool access overhead.
  * If tasks are generated dynamically in a **decentralized** pool, you need a **termination detection algorithm** so processes know when *all* work is truly finished.
* **Examples:**
  * Loop parallelization via **chunk scheduling** (tasks known statically).
  * **Parallel tree search** (15-puzzle, where new states are added dynamically).

---

## 5. The Master-Slave Model (Manager-Worker Model)

* **Core Idea:** One (or more) **Master / Manager** process generates tasks and hands them out to **Slave / Worker** processes.
* **How Work is Assigned:**
  * *Upfront:* If the master can estimate task sizes (or random mapping balances well).
  * *On-demand / Phased:* Master hands out small pieces of work as workers finish, or synchronizes all workers between phases.
* **Hierarchical Variant:** A top-level master feeds large chunks to second-level managers, who split them further among their own workers.

```
                    ┌──────────────┐
                    │    MASTER    │ (Generates & assigns tasks)
                    └──────┬───────┘
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
        ┌─────────┐   ┌─────────┐   ┌─────────┐
        │ Worker1 │   │ Worker2 │   │ Worker3 │
        └─────────┘   └─────────┘   └─────────┘
```

* **Key Characteristics:**
  * Works equally well in **shared-memory** and **message-passing** (because interaction is naturally two-way: master knows to send, worker knows to ask).
  * **Main Risk — Master Bottleneck:** If tasks are too small or workers are very fast, the master gets overwhelmed handing out work.
  * **Fix:** Make tasks coarse enough so computation time dominates transfer/sync time, and use asynchronous messaging so the master generates the next task while workers compute.

---

## 6. The Pipeline Model (Producer-Consumer Model)

* **Core Idea:** A **stream of data** flows through a chain (or directed graph) of processes. Each process performs a specific stage of computation and passes the result to the next process (**stream parallelism**).
* **Decomposition & Mapping:** Usually uses **static mapping** of stages onto processes. Each process is both a **consumer** (of the previous stage) and a **producer** (for the next stage).

```
  Data Stream ──► [ Stage 1 ] ──► [ Stage 2 ] ──► [ Stage 3 ] ──► Output
                   (Proc P0)       (Proc P1)       (Proc P2)
```

* **Granularity Trade-off:**
  * *Too coarse (huge data chunks):* Takes a long time to **fill up the pipeline**, leaving downstream processes idle at the start.
  * *Too fine (tiny chunks):* Causes frequent communication overhead between stages.
* **Interaction Reduction:** Overlap communication with computation (send finished chunk $i$ while computing chunk $i+1$).
* **Example:** 2D Pipelined Parallel LU Factorization.

---

## 7. Hybrid Models

Many real-world problems cannot fit cleanly into just one model, so they combine **two or more models**:
1. **Hierarchical combination:** One model at the top level and a different model inside each node.
   * *Example:* Top level is a **Task Graph** of "supertasks," and each supertask internally uses the **Data-Parallel** or **Pipeline** model (e.g., **Parallel Quicksort**, **Sparse Matrix Factorization**).
2. **Sequential phases:** Different phases of the algorithm use different models (e.g., Data-Parallel in Phase 1, Master-Slave in Phase 2).

---

## 8. Quick Comparison of the Main Models

| Model | Mapping Type | Ideal Data-to-Compute Ratio | Main Strength | Main Challenge / Risk |
|:---|:---|:---|:---|:---|
| **Data-Parallel** | Static | Large uniform arrays | Easy load balance, scales with data size | Synchronization between phases |
| **Task Graph** | Static (mostly) | **Large** data per task | Minimizes data movement | Designing good graph mapping (NP-complete) |
| **Work Pool** | Dynamic | **Small** data per task | Great load balance for irregular/dynamic tasks | Pool contention & termination detection |
| **Master-Slave** | Dynamic / Semi-static | Small–Medium | Simple two-way coordination | **Master bottleneck** if tasks are too small |
| **Pipeline** | Static | Streaming data | Exploits stage-by-stage parallelism | Pipeline fill-up idle time vs. message frequency |
