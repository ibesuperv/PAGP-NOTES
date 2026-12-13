# Unit 5 — Part 2: OpenACC Loop-Level Parallelism

---

## 1. Why Loop-Level Parallelism?

Most scientific and HPC programs spend the majority of their time inside **nested loops** that process large multidimensional arrays.

```c
double particles[N][M][P];

for (int i = 0; i < N; i++) {
    for (int j = 0; j < M; j++) {
        for (int k = 0; k < P; k++) {
            particles[i][j][k] = particles[i][j][k] * 2;
        }
    }
}
```

To make this fast on modern hardware (GPUs and manycore CPUs), we split the loop iterations across different processing units. OpenACC lets you control this mapping in detail using **`kernels`**, **`parallel`**, **`loop`**, and hardware-mapping clauses.

---

## 2. `kernels` vs. `parallel` Loops

Both `kernels` and `parallel` offload loops to an accelerator, but they work very differently:

### 2.1 Single Loop Nest
* **Using `kernels`:** The compiler analyzes the loop, checks if it is safe, and decides how to parallelize it.
  ```c
  #pragma acc kernels
  {
      for (int i = 0; i < N; i++) {
          for (int j = 0; j < M; j++) {
              for (int k = 0; k < P; k++) {
                  particles[i][j][k] = particles[i][j][k] * 2;
              }
          }
      }
  }
  ```
* **Using `parallel` (WRONG without `loop`):**
  ```c
  #pragma acc parallel
  {
      for (int i = 0; i < N; i++) { ... } // BAD: Every thread runs the ENTIRE loop!
  }
  ```
  Without `loop`, `#pragma acc parallel` does **not** split loop iterations—it runs the exact same loop redundantly on every thread, giving wrong results and no speedup.
* **Using `parallel loop` (CORRECT):**
  ```c
  #pragma acc parallel loop
  for (int i = 0; i < N; i++) {
      for (int j = 0; j < M; j++) {
          for (int k = 0; k < P; k++) {
              particles[i][j][k] = particles[i][j][k] * 2;
          }
      }
  }
  ```

---

### 2.2 Multiple Loops Inside One Region (Crucial Difference!)

What happens if you put **two separate loops** inside one region where the second loop uses results from the first?

```c
#pragma acc parallel
{
    #pragma acc loop
    for (int i = 0; i < 1000; i++) {
        a[i] = b[i];
    }

    #pragma acc loop
    for (int i = 0; i < 1000; i++) {
        b[i] = b[i] * 2;
        c[i] = b[i] + a[i];   // BUG! Loop 2 might read a[i] BEFORE Loop 1 writes it!
    }
}
```

* **Inside `kernels`:** Each parallelizable loop becomes a **separate kernel**, and they execute **sequentially (one after the other)**. The first loop finishes before the second loop starts $\rightarrow$ **Safe & Correct**.
* **Inside `parallel`:** There is **no guarantee** that the first loop finishes before the second loop begins—they may run at the same time $\rightarrow$ **Not guaranteed to be correct!**

---

## 3. Three Levels of Parallelism (`gang`, `worker`, `vector`)

Modern accelerators have multiple layers of parallel hardware (cores, thread groups, and SIMD vector units). OpenACC models this using **three levels of parallelism**, from coarsest to finest:

```
┌──────────────────────────────────────────────────────────────────────┐
│                         GANG (Coarse-grained)                        │
│  • Independent groups of workers.                                    │
│  • NO synchronization allowed between different gangs.               │
│  • Exposes a shared cache memory inside the gang.                    │
│                                                                      │
│   ┌───────────────────────────────┐  ┌─────────────────────────────┐ │
│   │       WORKER (Threads)        │  │      WORKER (Threads)       │ │
│   │ • Threads inside a gang.      │  │ • Can synchronize with      │ │
│   │ • Can synchronize within gang.│  │   other workers in same gang│ │
│   │                               │  │                             │ │
│   │   ┌───────────────────────┐   │  │   ┌─────────────────────┐   │ │
│   │   │  VECTOR (Fine SIMD)   │   │  │   │ VECTOR (Fine SIMD)  │   │ │
│   │   │  [d0][d1][d2]...[dn]  │   │  │   │ [d0][d1][d2]...[dn] │   │ │
│   │   └───────────────────────┘   │  │   └─────────────────────┘   │ │
│   └───────────────────────────────┘  └─────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.1 What Each Level Means
1. **`gang` (Coarsest level):**
   * Groups of workers that run **completely independently** (at the same time or different times).
   * You **cannot synchronize** between different gangs.
   * Within a gang, OpenACC exposes a fast cache memory shared by all workers/vectors in that gang.
2. **`worker` (Middle level):**
   * Individual threads inside a gang.
   * Workers in the **same gang** can synchronize with each other and share gang-level memory.
3. **`vector` (Finest level):**
   * SIMD / instruction-level parallelism where one instruction operates on multiple data items at once (defined by a **vector length**).

---

### 3.2 How They Map to Real Hardware

| Hardware Platform | `gang` Maps To | `worker` Maps To | `vector` Maps To |
|:---|:---|:---|:---|
| **Multicore CPU** | Whole CPU (NUMA domain) | CPU Core | SIMD vector unit |
| **Manycore CPU (e.g., Xeon Phi)** | NUMA domain (chip / quadrant) | CPU Core | SIMD vector unit |
| **NVIDIA GPU (CUDA)** | Thread Block | Warp | Thread |
| **AMD GPU (OpenCL)** | Workgroup | Wavefront | Thread |

*(Note: The exact mapping is chosen by the compiler and runtime; this table shows the typical mapping.)*

---

### 3.3 Controlling Parallelism Sizes & Performance Portability

You do **not** have to specify `gang`, `worker`, or `vector`—if you omit them, the compiler picks a mapping automatically. It is best to **get your program working correctly first**, and add manual tuning later.

If you want to tune the sizes explicitly on a `parallel` or `kernels` directive, use:
* `num_gangs(N)` — Number of gangs to launch.
* `num_workers(N)` — Number of workers per gang.
* `vector_length(N)` — Number of elements operated on per vector instruction.

```c
#pragma acc parallel loop num_gangs(32) vector_length(128)
for (int i = 0; i < N; i++) {
    for (int j = 0; j < M; j++) {
        for (int k = 0; k < P; k++) {
            particles[i][j][k] = particles[i][j][k] * 2;
        }
    }
}
```

* **Hardware limits:** If you ask for a value larger than the hardware supports, the runtime may silently use a smaller value.
* **Performance Portability Trade-off:** Hardcoding `num_gangs`, `num_workers`, or `vector_length` can make your code very fast on one specific GPU, but may make it slower when moved (**ported**) to a different GPU or CPU.

---

## 4. Other Important Loop Constructs & Clauses

### 4.1 `collapse(n)` — Flattening Nested Loops
If your outer loop has very few iterations (e.g., 8 iterations), it may not have enough work to keep thousands of GPU threads busy. And putting `#pragma acc loop` on every nested loop can be tedious.

The **`collapse(n)`** clause merges `n` nested loops into **one giant loop** so the compiler has a much larger iteration space to distribute.

```c
#pragma acc parallel
#pragma acc loop collapse(3)
for (int i = 0; i < 8; i++) {
    for (int j = 0; j < 8; j++) {
        for (int k = 0; k < 8; k++) {
            // 8 * 8 * 8 = 512 iterations treated as ONE flat loop!
        }
    }
}
```
* **Requirements for `collapse`:**
  1. Loops must be **tightly nested** (no extra code between the `for` statements).
  2. Loop bounds must be computable and **must not change** while the loop runs.

---

### 4.2 `independent` — Overriding Conservative Compilers
In a `kernels` region, the compiler checks for data dependencies. If it is unsure whether iterations are safe to run together, it **plays it safe and runs the loop sequentially**, hurting performance.

```c
#pragma acc kernels
#pragma acc loop independent
for (int i = 0; i < 512; i++) {
    for (int j = 0; j < 1024; j++) {
        int local_index = (i * 1024) + j;
        halo_data[local_index] = particle_data[i][j];
    }
}
```
* Here, `local_index` depends on the outer loop counter `i`, which can confuse the compiler into thinking there is a loop-carried dependency.
* Adding **`independent`** tells the compiler: *"I guarantee no iteration depends on another—go ahead and parallelize it!"*
* **Where to use it:**
  * Only needed inside **`kernels`** regions (because `parallel` already assumes loops are independent unless marked `seq`).
  * Use compiler feedback flags (e.g., `-Minfo=accel` in PGI compilers) to spot loops that failed to parallelize automatically.

---

### 4.3 `seq` and `auto` Clauses

#### 1. `seq` (Force Sequential Execution)
Forces a specific loop inside `parallel` or `kernels` to run **sequentially** on a single thread.
* **Mutually exclusive** with `gang`, `worker`, and `vector` (you cannot use them together on the same loop).
* **When to use `seq`:**
  1. A loop has a real data dependency and must not be parallelized.
  2. You have **more than 3 nested loops** (since there are only 3 parallel levels: `gang`, `worker`, `vector`) and cannot use `collapse`.

```c
#pragma acc parallel
#pragma acc loop gang
for (int f = 0; f < A; f++) {
    #pragma acc loop worker
    for (int g = 0; g < B; g++) {
        #pragma acc loop seq          // This loop runs sequentially
        for (int h = 0; h < X; h++) {
            #pragma acc loop vector
            for (int i = 0; i < Q; i++) {
                // ...
            }
        }
    }
}
```

#### 2. `auto` (Let the Compiler Choose)
Instructs the compiler to automatically choose the best parallelism levels (`gang`, `worker`, `vector`) for the loop.
* Applied **by default** to loops inside `kernels` that have no `gang`/`worker`/`vector`/`seq` clause.
* **Important:** `auto` does **not** mean `independent`. Inside `kernels`, you may need `auto independent` if the compiler cannot prove safety.
* Inside `parallel`, adding `auto` turns **on** compiler dependency checking for that loop.

---

### 4.4 `reduction(op:var)` — Handling Accumulations Safely

Consider a loop that adds all elements of an array into a single `total` variable:
```c
int total = 0;
for (int i = 0; i < 100; i++) {
    total += data[i];
}
```
Because iteration `i` reads and updates `total` from iteration `i - 1`, this is a **loop-carried dependency**, so the compiler cannot parallelize it directly.

#### Solution: The `reduction` Clause
```c
int total = 0;
#pragma acc parallel loop reduction(+:total)
for (int i = 0; i < 100; i++) {
    total += data[i];
}
```

* **How it works behind the scenes:**
  1. The compiler creates a **private local copy** of `total` for each thread and automatically initializes it (e.g., to `0` for `+`).
  2. Every thread sums its assigned elements into its own local copy **in parallel** (no race conditions!).
  3. At the end, the compiler combines all the threads' local sums into the final `total`.

#### Supported C/C++ Reduction Operators
| Operator | Meaning |
|:---:|:---|
| `+` | Sum |
| `*` | Product |
| `max` | Maximum value |
| `min` | Minimum value |
| `&` | Bitwise AND |
| `\|` | Bitwise OR |
| `&&` | Logical AND |
| `\|\|` | Logical OR |

* **Restrictions:** Reductions are only allowed on **scalar variables** (not on arrays, array elements, or C/C++ struct/class members).
* **Placement & Update Timing:**
  * On `parallel`: Can be placed on `parallel` or `loop`.
  * On `kernels`: Can **only** be placed on `loop`.
  * If `reduction` is on a `worker` or `vector` loop (not `gang`) and the variable is `private`, it updates at the **end of the loop**. If it is on a `gang` loop (or not `private`), the final value is guaranteed to be updated at the **end of the `parallel` region**.
