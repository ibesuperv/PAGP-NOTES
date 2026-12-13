# Unit 5: Exam Question Bank & Model Solutions (OpenACC)

> **Note:** Only **Unit 5** questions (OpenACC) from the pasted papers are solved below. Unit 4 topics (decomposition, task graphs, load balancing, MPI, parallel algorithm models) and TPU questions have been filtered out.

---

## Question 1: Name the three levels of parallelism in OpenACC. [02 Marks]

### Model Answer:
OpenACC provides three hierarchical levels of parallelism (from coarsest to finest):
1. **`gang`** (Coarsest level): Independent groups of workers (e.g., CUDA thread blocks on an NVIDIA GPU). Gangs cannot synchronize with each other.
2. **`worker`** (Middle level): Threads working inside a gang (e.g., warps on an NVIDIA GPU). Workers in the same gang can synchronize.
3. **`vector`** (Finest level): SIMD / SIMT data-parallel operations where one instruction operates on multiple data elements at once (e.g., threads inside a warp or CPU SIMD lanes).

---

## Question 2: What is the difference between OpenACC and CUDA? [02–04 Marks]

### Model Answer:

| Feature | OpenACC | CUDA |
|:---|:---|:---|
| **Programming Approach** | **High-level, directive-based** (`#pragma acc ...` hints added to C/C++). | **Low-level, explicit language extension** (requires writing GPU `__global__` kernels). |
| **Portability** | **Highly portable:** Same code runs on NVIDIA GPUs, AMD GPUs, and multicore CPUs (serial compilers ignore directives). | **Vendor-specific:** Runs only on **NVIDIA GPUs**. |
| **Coding Effort** | **Low:** Compiler handles thread creation, indexing, and basic memory transfers automatically. | **High:** Programmer must manually manage `cudaMalloc`, `cudaMemcpy`, grid/block dimensions, and thread IDs. |
| **Hardware Control & Tuning** | **Moderate:** Can guide with `gang`, `worker`, `vector`, and `cache`. | **Maximum:** Full control over shared memory, registers, warps, and streams. |

---

## Question 3: Fill-in-the-Blank Questions [01 Mark Each]

1. **"In OpenACC, to implement overlapping of computation with data transfer/PCIe copies, a technique _________ could be used that breaks the given problem to smaller independent chunks."**
   * **Answer:** **Pipelining** (or **Asynchronous Pipelining / Data Blocking**)

2. **"OpenACC does not provide any lock mechanism except for _________ operations to prevent race conditions."**
   * **Answer:** **`atomic`** (atomic operations)

---

## Question 4: How does OpenACC handle reduction operations? [02–04 Marks]

### Model Answer:
In a loop that updates a single scalar variable across iterations (e.g., `sum += a[i]`), iteration `i` depends on iteration `i - 1`. Normally, this **loop-carried dependence** prevents parallel execution.

OpenACC handles this safely using the **`reduction(operator:variable)`** clause:

```c
int sum = 0;
#pragma acc parallel loop reduction(+:sum)
for (int i = 0; i < N; i++) {
    sum += a[i];
}
```

#### How It Works Behind the Scenes:
1. **Private Copies:** The compiler creates a separate **private copy** of `sum` for each thread and automatically initializes it (e.g., `0` for `+`, `1` for `*`).
2. **Parallel Partial Computation:** Each thread updates only its own private copy in parallel, avoiding race conditions.
3. **Final Combine:** At the end of the loop/region, the compiler combines all private copies using the specified operator (`+`, `*`, `max`, `min`, `&`, `|`, `&&`, `||`) and updates the original variable `sum`.

*(Note: Reductions are only supported on **scalar** variables, not arrays or struct/class members.)*

---

## Question 5: Illustrate the concept of OpenACC data management using directives such as `copy`, `copyin`, and `copyout`. [08 Marks]

### Model Answer:
On systems with separate CPU (host) and GPU (device) memories, moving data across the PCIe bus is slow. OpenACC uses **`#pragma acc data`** (or data clauses on `parallel`/`kernels`) to control **when** data is allocated and copied between host and device.

### 1. Key Data Clauses:
1. **`copy(var)`** *(Input + Output)*:
   * **On Entry:** Allocates `var` on the device (if not already present) and copies data **Host $\to$ Device**.
   * **On Exit:** Copies updated data **Device $\to$ Host** (when reference count reaches 0) and frees device memory.
2. **`copyin(var)`** *(Input only)*:
   * **On Entry:** Allocates `var` on the device and copies data **Host $\to$ Device**.
   * **On Exit:** Frees device memory **without** copying back to the host.
3. **`copyout(var)`** *(Output only)*:
   * **On Entry:** Allocates `var` on the device **without** copying from the host.
   * **On Exit:** Copies results **Device $\to$ Host** and frees device memory.
4. *(Related)* **`create(var)`**: Allocates scratch memory on the device with no host transfer on entry or exit.

```
   HOST (CPU RAM)                              DEVICE (GPU VRAM)
  ┌──────────────┐    copyin / copy (entry)   ┌───────────────┐
  │  Input Data  │ ─────────────────────────► │  Device Copy  │
  └──────────────┘                            └───────┬───────┘
                                                      │ (Compute)
  ┌──────────────┐   copyout / copy (exit)    ┌───────▼───────┐
  │ Output Data  │ ◄───────────────────────── │ Updated Copy  │
  └──────────────┘                            └───────────────┘
```

### 2. Example: Keeping Data on GPU Across Multiple Loops
```c
// Array shaping [0:N] specifies the number of elements to transfer
#pragma acc data copyin(a[0:N], b[0:N]) copyout(c[0:N]) create(temp[0:N])
{
    #pragma acc parallel loop
    for (int i = 0; i < N; i++) {
        temp[i] = a[i] * 2.0f;
    }

    #pragma acc parallel loop
    for (int i = 0; i < N; i++) {
        c[i] = temp[i] + b[i];
    }
} // Here: c is copied back to Host; a, b, temp are freed on GPU!
```
* **Why this is fast:** `a`, `b`, and `temp` stay on the GPU between the two loops instead of being copied back and forth after every loop.

---

## Question 6: Explain the key differences between the `parallel` and `kernels` constructs in OpenACC, providing examples of when to use each. [10 Marks]

### Model Answer:

| Feature | `#pragma acc parallel` | `#pragma acc kernels` |
|:---|:---|:---|
| **Who is in control?** | **Programmer-driven:** You explicitly tell the compiler what is safe to parallelize. | **Compiler-driven:** Compiler analyzes the code and decides what can be safely parallelized. |
| **Loop Directive Needed?** | **Yes.** Without `#pragma acc loop`, every thread runs the entire loop redundantly! | **Optional.** The compiler automatically finds parallelizable loops inside the block. |
| **Multiple Loops Inside Block** | Loops **may run concurrently** (no automatic barrier between loops). | Each parallel loop becomes a **separate kernel** that runs **sequentially (one after another)**. |
| **Safety Guarantee** | Compiler trusts you; wrong hints can cause race conditions. | Compiler plays it safe; if unsure about dependencies, it runs the loop serially to guarantee correctness. |
| **When to Use** | When **you know** your loops are independent and want tight control over `gang`/`worker`/`vector` mapping. | When porting **existing complex code** quickly or when you have multiple consecutive loops you want the compiler to analyze and fuse/sequence safely. |

### Example 1: Using `parallel` (Tight Programmer Control)
```c
// Best when you know the loop is independent and want explicit mapping
#pragma acc parallel loop gang vector copyin(a[0:N], b[0:N]) copyout(c[0:N])
for (int i = 0; i < N; i++) {
    c[i] = a[i] + b[i];
}
```

### Example 2: Using `kernels` (Multiple Dependent Loops)
```c
// Best when Loop 2 depends on Loop 1 finishing first
#pragma acc kernels copyin(b[0:N]) create(a[0:N]) copyout(c[0:N])
{
    // Kernel 1 runs and finishes completely first
    for (int i = 0; i < N; i++) {
        a[i] = b[i] * 2;
    }

    // Kernel 2 starts only after Kernel 1 finishes (safe!)
    for (int i = 0; i < N; i++) {
        c[i] = a[i] + 5;
    }
}
```

---

## Question 7: Illustrate the 3 Steps to Accelerate with OpenACC. [04–06 Marks]

### Model Answer:
Accelerating an application with OpenACC follows an iterative **3-Step Workflow** (Analyze $\rightarrow$ Parallelize $\rightarrow$ Optimize):

```
   ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
   │  1. ANALYZE       │ ──► │  2. PARALLELIZE   │ ──► │  3. OPTIMIZE      │
   │  Profile code to  │     │  Add compute      │     │  Minimize data    │
   │  find hotspots    │     │  directives &     │     │  transfers & tune │
   │  (slow loops)     │     │  verify output    │     │  loop mapping     │
   └───────────────────┘     └───────────────────┘     └───────────────────┘
```

1. **Step 1: Analyze (Profile the Application)**
   * Run a profiler on your serial code to find **hotspots**—the loops where the program spends most of its execution time.
   * Check for loop dependencies and see how much data those loops use.
2. **Step 2: Parallelize (Add Compute Directives)**
   * Add `#pragma acc kernels` or `#pragma acc parallel loop` around the hotspot loops.
   * Compile (e.g., with `-Minfo=accel`) and **verify that the output is still 100% correct** before worrying about speed.
3. **Step 3: Optimize (Data Movement & Loop Tuning)**
   * **Optimize Data:** Add `#pragma acc data` (`copyin`, `copyout`, `create`, `enter data`/`exit data`) to eliminate unnecessary Host $\leftrightarrow$ Device PCIe transfers.
   * **Optimize Loops:** Tune `gang`, `worker`, `vector`, `collapse`, or use `async`/`wait` pipelining to overlap transfers with computation.

---

## Question 8: Illustrate Various Forms of Parallelism Allowed by the OpenACC Execution Model. [06 Marks]

### Model Answer:
The OpenACC execution model supports parallelism in **two major dimensions**:

### 1. Hierarchical Loop-Level (Data) Parallelism
Within a single compute kernel (`parallel` or `kernels`), OpenACC splits loop iterations across three nested hardware levels:
* **`gang` (Coarse-grained):** Independent work groups (e.g., GPU thread blocks). Cannot synchronize across gangs.
* **`worker` (Medium-grained):** Threads inside a gang (e.g., GPU warps). Can synchronize within the same gang.
* **`vector` (Fine-grained):** SIMD/SIMT lanes executing the same instruction on multiple data elements (e.g., CUDA threads in a warp).
* **Loop Collapsing (`collapse(n)`):** Combines multiple nested loops into one larger parallel iteration space.

### 2. Task Parallelism (Asynchronous Execution)
OpenACC also allows **multiple independent compute kernels and data transfers to run at the same time** using asynchronous queues:
* **`async(queue_id)`:** Launches a `parallel`, `kernels`, or `update` operation without blocking the host CPU, placing it on a specific execution queue. Different queues can execute concurrently on the device.
* **`wait(queue_id)`:** Synchronizes the host (or another queue) until the work in `queue_id` finishes.

---

## Question 9: Analyze & Illustrate Pipelining in OpenACC (Blocked Data Transfers & Across Multiple Devices) with Pseudo-Code. [06–10 Marks]

### Model Answer:

### 1. Why Pipelining is Needed:
In many applications, data arrays are huge, or copying a giant array to the GPU over PCIe takes a long time while the GPU sits idle. **Pipelining** solves this by:
1. Breaking the array into **`K` smaller independent chunks (blocks)**.
2. Using **`async` queues** so that while the GPU is computing **Chunk $i$**, the PCIe bus is simultaneously copying **Chunk $i+1$** to the GPU (and copying **Chunk $i-1$** back to the host).

```
Time ──►
Queue 0: [ CopyIn Chunk 0 ] [ Compute Chunk 0 ] [ CopyOut Chunk 0 ]
Queue 1:          [ CopyIn Chunk 1 ] [ Compute Chunk 1 ] [ CopyOut Chunk 1 ]
Queue 2:                   [ CopyIn Chunk 2 ] [ Compute Chunk 2 ] [ CopyOut Chunk 2 ]
         ▲────────── Overlapped PCIe Transfers & GPU Compute! ──────────▲
```

---

### 2. Pseudo-Code: Blocked Pipelining on a Single Device (Using `async` and `wait`)
```c
// Divide array of size N into num_chunks blocks of size chunk_size
int chunk_size = N / num_chunks;

// Allocate space on device for all chunks (or reuse buffers)
#pragma acc data create(A[0:N], B[0:N])
{
    for (int c = 0; c < num_chunks; c++) {
        int start = c * chunk_size;
        int queue = c % 2;   // Alternate between 2 async queues (streams)

        // 1. Copy chunk 'c' Host -> Device asynchronously
        #pragma acc update device(A[start:chunk_size]) async(queue)

        // 2. Compute on chunk 'c' asynchronously on the SAME queue
        #pragma acc parallel loop present(A, B) async(queue)
        for (int i = start; i < start + chunk_size; i++) {
            B[i] = A[i] * 2.0f + 1.0f;
        }

        // 3. Copy result chunk 'c' Device -> Host asynchronously
        #pragma acc update self(B[start:chunk_size]) async(queue)
    }

    // 4. Wait for ALL asynchronous queues to finish before continuing
    #pragma acc wait
}
```
* **Key Rule:** Putting `update device`, `parallel loop`, and `update self` for chunk `c` on the **same `async(queue)`** guarantees they run in order for chunk `c`, while different queues (`0` and `1`) overlap with each other!

---

### 3. Implementing Pipelining Across Multiple Devices (Multi-GPU):
To pipeline across `num_gpus` devices, assign each chunk (or loop iteration) to a different GPU using `acc_set_device_num()` (from `openacc.h`):

```c
#include "openacc.h"

int num_gpus = acc_get_num_devices(acc_device_nvidia);
int chunk_size = N / num_chunks;

for (int c = 0; c < num_chunks; c++) {
    int dev = c % num_gpus;
    int start = c * chunk_size;

    // Select target GPU device
    acc_set_device_num(dev, acc_device_nvidia);

    // Launch copyin + compute + copyout asynchronously on that GPU
    #pragma acc parallel loop copyin(A[start:chunk_size]) \
                              copyout(B[start:chunk_size]) async(dev)
    for (int i = start; i < start + chunk_size; i++) {
        B[i] = A[i] * 2.0f + 1.0f;
    }
}

// Wait for every GPU to finish its assigned chunks
for (int d = 0; d < num_gpus; d++) {
    acc_set_device_num(d, acc_device_nvidia);
    #pragma acc wait
}
```

---

## Question 10: Different Levels of Parallelism, Three Rules of Offload Mode Programming, and Challenges with Locks in OpenACC. [10 Marks]

### 1. Different Levels of Parallelism in OpenACC:
*(Summary — see Question 1 for full details)*
* **`gang`:** Coarse-grained independent thread groups (no inter-gang synchronization).
* **`worker`:** Threads within a gang (can synchronize inside the gang).
* **`vector`:** Fine-grained SIMD/SIMT operations on multiple data elements.

---

### 2. Three Rules of Offload Mode Programming:
When offloading work from a host CPU to an accelerator (like a GPU), follow these three golden rules for high performance:

1. **Rule 1 — Minimize Host $\leftrightarrow$ Device Data Transfers:**
   * PCIe bus bandwidth is much slower than GPU memory bandwidth. Keep data on the device across multiple compute regions (`#pragma acc data`, `enter data`/`exit data`) and only copy back final results.
2. **Rule 2 — Expose Massive Parallelism:**
   * GPUs need thousands of active threads to hide memory latency. Use `parallel loop`, `collapse`, and appropriate `gang`/`worker`/`vector` mappings so the accelerator stays fully utilized.
3. **Rule 3 — Overlap Data Transfers with Computation (and Avoid Serialization):**
   * Use `async` and `wait` pipelining to overlap PCIe data copies with kernel execution, and avoid serializing parallel loops with locks or unnecessary barriers.

---

### 3. Challenges with Locks in Critical Regions & Proposed Solution:

#### Why Traditional Locks Fail / Cause Problems in OpenACC:
1. **Deadlock in SIMT / Vector Execution:**
   * On GPUs, threads in a warp (`vector`) execute in lock-step. If Thread 0 acquires a spinlock and Thread 1 waits for it in a `while` loop, the hardware may serialize their execution paths such that Thread 1 spins forever waiting for Thread 0 to release—causing a **deadlock**.
2. **No Cross-Gang Synchronization:**
   * Different `gang`s run independently and may not even be scheduled on hardware at the same time. If Gang 0 holds a lock and gets swapped out or waits, Gang 1 cannot safely coordinate with it.
3. **Severe Performance Drop:**
   * Forcing parallel GPU threads to wait one-by-one at a lock destroys massive parallelism and turns parallel code into slow serial code.

#### Proposed Solutions in OpenACC:
1. **Use `#pragma acc atomic` for Simple Shared Updates:**
   * Instead of a lock, use hardware-supported atomic operations (`read`, `write`, `update`, `capture`) which safely update a memory location without deadlocking:
     ```c
     #pragma acc parallel loop
     for (int i = 0; i < N; i++) {
         #pragma acc atomic update
         histogram[bin[i]]++;
     }
     ```
2. **Use `reduction` for Scalar Accumulations:**
   * For sums, products, min, or max into a single scalar variable, use `reduction(+:sum)` so each thread accumulates into a private copy with zero contention.


---

## Question 11: With an Example Code, Discuss the `parallel` Directive of OpenACC. [06–08 Marks]

### Model Answer:
The **`#pragma acc parallel`** directive is a **programmer-driven** compute construct. It tells the compiler to launch a team of parallel threads (gangs/workers/vectors) on the accelerator (such as a GPU) to execute the code block that follows.

### 1. Important Rule: `parallel` Alone vs. `parallel loop`
If you put `#pragma acc parallel` on a loop **without** `#pragma acc loop`, every thread executes the **entire loop redundantly** instead of splitting the iterations:
```c
// WRONG: Every thread runs all N iterations redundantly!
#pragma acc parallel
for (int i = 0; i < N; i++) {
    a[i] = a[i] * 2;
}
```
To actually split loop iterations across threads, you **must** combine `parallel` with `loop` (either on two lines or combined as `#pragma acc parallel loop`).

### 2. Complete Example Code:
```c
#include <stdio.h>

void scale_array(float *a, float *b, int n) {
    // 'parallel loop' creates parallel threads AND splits iterations among them
    // 'copyin(a[0:n])' sends 'a' to GPU; 'copyout(b[0:n])' brings 'b' back
    #pragma acc parallel loop copyin(a[0:n]) copyout(b[0:n])
    for (int i = 0; i < n; i++) {
        b[i] = a[i] * 2.5f;
    }
}
```

### 3. Key Properties of `parallel`:
* **Programmer responsibility:** The compiler trusts you that the loop iterations are independent and safe to run in parallel.
* **Automatic data detection:** If you omit `copyin`/`copyout`, the compiler still detects arrays used inside the region and generates conservative data transfers.
* **Fine-grained control:** You can add clauses like `gang`, `worker`, `vector`, `num_gangs()`, `vector_length()`, and `reduction()` to tune performance.

---

## Question 12: Write an OpenACC Program for Vector Addition. [06–08 Marks]

### Model Answer:
Below is a complete, runnable C program using OpenACC to perform parallel vector addition ($C[i] = A[i] + B[i]$) on an accelerator:

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n = 100000;

    // 1. Allocate vectors on the host (CPU)
    float *a = (float *)malloc(n * sizeof(float));
    float *b = (float *)malloc(n * sizeof(float));
    float *c = (float *)malloc(n * sizeof(float));

    // 2. Initialize input vectors
    for (int i = 0; i < n; i++) {
        a[i] = (float)i;
        b[i] = (float)(i * 2);
    }

    // 3. Offload vector addition to the GPU using OpenACC
    //    copyin(a[0:n], b[0:n]) -> Copy inputs Host -> Device
    //    copyout(c[0:n])        -> Copy result Device -> Host
    #pragma acc parallel loop copyin(a[0:n], b[0:n]) copyout(c[0:n])
    for (int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }

    // 4. Verify a few results on the CPU
    printf("c[0] = %.1f, c[10] = %.1f, c[%d] = %.1f\n",
           c[0], c[10], n - 1, c[n - 1]);

    // 5. Free host memory
    free(a);
    free(b);
    free(c);

    return 0;
}
```
* **Compile & Run (using GCC or PGI):**
  * GCC: `gcc -fopenacc vec_add.c -o vec_add`
  * PGI: `pgcc -acc -Minfo=accel vec_add.c -o vec_add`

---

## Question 13: Describe Loop-Level Parallelism in OpenACC Using `parallel loop`. Why Does It Provide More Control Than `kernels`? [06–08 Marks]

### 1. Loop-Level Parallelism with `parallel loop`
Most scientific workloads spend their time in nested loops over arrays. The **`#pragma acc parallel loop`** directive lets you distribute loop iterations across the accelerator's parallel hardware in three levels:
* **`gang`:** Coarse-grained independent thread groups (e.g., GPU thread blocks).
* **`worker`:** Medium-grained threads inside a gang (e.g., GPU warps).
* **`vector`:** Fine-grained SIMD/SIMT operations on data elements (e.g., threads in a warp).

```c
#pragma acc parallel loop collapse(2) num_gangs(64) vector_length(128)
for (int i = 0; i < N; i++) {
    for (int j = 0; j < M; j++) {
        particles[i][j] = particles[i][j] * 2.0;
    }
}
```

### 2. Why `parallel loop` Gives More Programmer Control Than `kernels`:
1. **Explicit Parallelism Guarantee:** With `kernels`, the compiler *guesses* if a loop is safe; if it is unsure (e.g., complex pointer or index math), it silently falls back to slow **serial execution**. With `parallel loop`, the programmer asserts independence, guaranteeing parallel execution.
2. **Direct Hardware Mapping:** The programmer can explicitly assign `gang`, `worker`, and `vector` to specific loops in a nest, and set exact counts with `num_gangs()`, `num_workers()`, and `vector_length()`.
3. **Predictable Kernel Launches:** `parallel loop` creates **one single parallel region** controlled by the programmer, whereas `kernels` lets the compiler decide how many separate kernels to split or fuse.
4. **Loop Transformation Clauses:** You can explicitly flatten loops (`collapse(n)`), force an inner loop to stay serial (`seq`), or handle scalar accumulations (`reduction`).

---

## Question 14: Distinguish Between `copyin` and `copyout` Clauses of OpenACC. [02–04 Marks]

### Model Answer:

| Feature | `copyin(var)` | `copyout(var)` |
|:---|:---|:---|
| **Purpose** | Used for **read-only input** data sent from Host to Device. | Used for **write-only output** results computed on the Device. |
| **Action on Region Entry** | Allocates memory on the device and **copies data Host $\to$ Device**. | Allocates memory on the device (**does NOT copy** data from Host). |
| **Action on Region Exit** | Frees device memory (**does NOT copy back** to Host). | **Copies computed data Device $\to$ Host** and frees device memory. |
| **Example** | `copyin(A[0:N], B[0:N])` | `copyout(C[0:N])` |

---

## Question 15: What is the Role of a `gang` in OpenACC Execution? [02–04 Marks]

### Model Answer:
In OpenACC, a **`gang`** is the **coarsest (highest) level of parallelism**:
1. **Independent Work Groups:** A gang is a group of `worker`s that executes independently of all other gangs (either at the same time or at different times).
2. **Hardware Mapping:** On an NVIDIA GPU (CUDA), a gang typically maps to a **Thread Block** (running on an SM). On a multicore CPU, it maps to a **CPU / NUMA domain**.
3. **Synchronization Rule:**
   * **No cross-gang synchronization:** Different gangs **cannot** synchronize with each other during a kernel.
   * **Intra-gang sharing & sync:** Workers *within the same gang* can synchronize and share a fast gang-level cache memory.
