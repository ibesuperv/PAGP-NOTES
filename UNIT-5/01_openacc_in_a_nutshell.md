# Unit 5 — Part 1: OpenACC in a Nutshell

---

## 1. What is OpenACC?

**OpenACC** is a high-level, **directive-based programming model** for C and C++. It is designed to help programmers run code on heterogeneous High-Performance Computing (HPC) hardware (like GPUs, multicore CPUs, and accelerators) with **much less effort** than low-level programming models (like CUDA or OpenCL).

* **How it works:** You insert simple compiler hints (called **directives**) into your normal C/C++ code to tell the compiler which parts can run in parallel.
* **Compiler does the heavy lifting:** At compile time, the OpenACC compiler translates your directives into parallel code for the target hardware (e.g., NVIDIA GPUs, x86 multicore CPUs, ARM, OpenPOWER, FPGAs).
* **Single Code Base & Portability:**
  * If you compile the exact same code with a **non-OpenACC compiler** (or with OpenACC turned off), the compiler simply ignores the directives and builds a normal **serial program** that still produces the correct output.
  * This lets you keep **one clean code base** that works across many different hardware platforms.

---

## 2. OpenACC Syntax

OpenACC is not a brand-new programming language by itself. It is a collection of **compiler directives, library routines, and environment variables** added on top of C or C++.

### 2.1 Basic Directive Format (C/C++)
```c
#pragma acc <directive> [clause [[,] clause] ...]
```

* **`#pragma acc`**: Tells the C/C++ compiler that this line is an OpenACC directive.
* **`<directive>`**: Tells the compiler *what* action to take on the code that follows.
* **`[clause ...]`**: Optional extra instructions that give more details (e.g., how to move data or split loop work).
* **Line continuation:** If a directive is too long for one line, put a backslash (`\`) at the end of the line to continue it on the next line.
* **OpenACC Construct:** A directive together with the statement, loop, or `{ ... }` code block immediately following it is called an **OpenACC construct**.

---

### 2.2 Three Types of Directives

1. **Compute Directives**
   * Mark a block of code to be accelerated by running it in parallel across multiple threads.
   * Directives: `parallel`, `kernels`, `routine`, `loop`.
2. **Data Management Directives**
   * Control when data moves between host (CPU) memory and device (GPU/accelerator) memory, helping avoid slow, unnecessary data transfers.
   * Directives: `data`, `update`, `cache`, `atomic`, `declare`, `enter data`, `exit data`.
   * *(Note: `enter data` and `exit data` are the only two-word directives in OpenACC.)*
3. **Synchronization Directives**
   * Support task parallelism when multiple constructs run at the same time.
   * Directive: `wait` (forces the program to wait for one or all concurrent tasks to finish).

---

### 2.3 Three Categories of Clauses

Clauses are attached to directives to fine-tune how the compiler behaves:

1. **Data Handling Clauses:** Tell the compiler how to treat variables and move data.
   * Examples: `default`, `private`, `firstprivate`, `copy`, `copyin`, `copyout`, `create`, `delete`, `deviceptr`.
2. **Work Distribution Clauses:** Override the compiler's default choices for how loop iterations are divided among threads.
   * Examples: `seq`, `auto`, `gang`, `worker`, `vector`, `tile`, `num_gangs`, `num_workers`, `vector_length`.
3. **Control Flow Clauses:** Control parallel execution at runtime.
   * Conditional execution: `if`, `if_present`
   * Dependency overrides / reductions: `independent`, `reduction`
   * Asynchronous task parallelism: `async`, `wait`

---

### 2.4 API Routines and Environment Variables

For low-level manual control, OpenACC provides a runtime library API. To use it in C/C++, include the header file:
```c
#include "openacc.h"
```

* **What the API lets you do:**
  * **Device management:** Check or choose which accelerator device to use (also configurable via environment variables `ACC_DEVICE_TYPE` and `ACC_DEVICE_NUM`).
  * **Runtime control:** Initialize and shut down the OpenACC runtime.
  * **Task parallelism:** Check or wait for asynchronously launched tasks.
  * **Memory management:** Manually allocate, map, free, and transfer memory on the device.
* **Important Trade-off:** Calling functions from `openacc.h` creates a dependency on the OpenACC runtime. If you compile that code with a normal non-OpenACC compiler, linking will fail unless you guard those calls.

---

## 3. Compute Constructs

Compute constructs are the core of OpenACC—they offload work to the accelerator and distribute loop iterations across parallel threads (ideally **one loop iteration per thread**).

OpenACC provides two main compute constructs: **`kernels`** and **`parallel`**.

### 3.1 `kernels` vs. `parallel` (Key Difference)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     KERNELS  vs.  PARALLEL                              │
├──────────────────────────────────┬──────────────────────────────────────┤
│ #pragma acc kernels              │ #pragma acc parallel                 │
├──────────────────────────────────┼──────────────────────────────────────┤
│ • Compiler-driven.               │ • Programmer-driven.                 │
│ • Acts as a hint: "Run this on   │ • You explicitly tell the compiler   │
│   the accelerator if possible."  │   what to parallelize.               │
│ • Compiler analyzes loops and    │ • Compiler assumes you know the      │
│   decides whether to parallelize │   parallelism and trusts your        │
│   or run sequentially to keep    │   directives (usually paired with    │
│   results correct.               │   `loop`).                           │
└──────────────────────────────────┴──────────────────────────────────────┘
```

---

### 3.2 The `kernels` Directive

With `kernels`, the compiler does the heavy lifting of checking whether a loop is safe to parallelize. No matter what it decides, it guarantees the result matches serial execution.

```c
int a[n][m], b[n][m], c[n][m];
init(a, b, n, m);

#pragma acc kernels
for (int j = 0; j < n; ++j) {
    for (int k = 0; k < m; ++k) {
        c[j][k] = a[j][k];
        a[j][k] = c[j][k] + b[j][k];
    }
}
```

#### Multiple Loop Nests Inside a `kernels` Block
If there are multiple loops inside one `#pragma acc kernels` block:
```c
#pragma acc kernels
{
    for (int j = 0; j < n; ++j) {
        for (int k = 0; k < m; ++k) {
            c[j][k] = a[j][k];
            a[j][k] = c[j][k] + b[j][k];
        }
    }
    for (int j = 0; j < n; ++j) {
        for (int k = 0; k < m; ++k) {
            d[j][k] = a[j][k] - 5;
        }
    }
}
```
The compiler can optimize this in two main ways:
1. **Loop Fusion:** Merge both loop nests into a single loop nest so it only launches **one** kernel (saving kernel-launch overhead).
2. **Separate Kernels:** Generate **two separate kernels** (equivalent to writing two `#pragma acc parallel loop` blocks).

---

### 3.3 The `parallel` Directive

With `parallel`, the programmer is responsible for specifying how loops should be split across threads.

**Common Mistake (Missing `loop`):**
```c
#pragma acc parallel
for (int j = 0; j < n; ++j) {
    for (int k = 0; k < m; ++k) {
        c[j][k] = a[j][k];
        a[j][k] = c[j][k] + b[j][k];
    }
}
```
* **Why is this wrong?** Without `#pragma acc loop`, the compiler launches multiple threads, and **every thread redundantly executes the entire loop nest!**
* Depending on how many threads the compiler picks, this may run very slowly or produce wrong/non-portable results.
* *(Note: The compiler still automatically detects that `a` and `b` are used inside the region and generates the needed host-to-device data transfers.)*

---

### 3.4 The `loop` Directive

The `loop` directive is placed inside `parallel` or `kernels` to tell the compiler how to distribute a loop's iterations:

* Inside **`parallel`**: Tells the compiler that the loop iterations are **independent** (no iteration modifies data used by another iteration), so they can safely run in parallel.
* Inside **`kernels`**: Helps the compiler recognize a loop is independent when the compiler cannot prove it automatically.
* **`seq` clause**: Forces a specific loop inside a compute construct to run sequentially.

```c
// Compiler chooses the best levels of parallelism
void foo(int *a, int *b, int n) {
    #pragma acc parallel
    #pragma acc loop
    for (int j = 0; j < n; ++j) {
        a[j] += b[j];
    }
}

// Programmer explicitly requests all 3 levels of parallelism
void bar(int *a, int *b, int n) {
    #pragma acc parallel
    #pragma acc loop gang worker vector
    for (int j = 0; j < n; ++j) {
        a[j] += b[j];
    }
}
```
*(Note: Even in `foo()`, the compiler is free to use multiple levels of parallelism if nothing else needs them.)*

---

### 3.5 The `routine` Directive

If you want to **call a function from inside a `parallel` or `kernels` region**, the compiler must also compile a device version of that function. The `routine` directive marks a function for device compilation.

#### Three Ways to Use `routine`:
```c
// 1. On a function declaration (for external functions)
#pragma acc routine
extern void foo(int *a, int *b, int n);

// 2. Using the named form for an already-prototyped function
#pragma acc routine(foo)

// 3. Directly on a function definition
#pragma acc routine
void foo(int *a, int *b, int n) {
    #pragma acc loop gang
    for (int j = 0; j < n; ++j) {
        a[j] += b[j];
    }
}
```
* **Important Rule:** No level of parallelism (`gang`, `worker`, `vector`) can be requested more than once across nested routines and loops.

#### Advanced `routine` Clauses:
```c
#pragma acc routine vector device_type(nvidia) gang bind(foo_nvidia)
void foo(int *a, int *b, int n);

#pragma acc routine nohost
void foo_nvidia(int *a, int *b, int n) {
    #pragma acc loop gang
    for (int j = 0; j < n; ++j) {
        a[j] += b[j];
    }
}
```
* **`device_type(nvidia)`**: Applies the following clauses only when compiling for NVIDIA GPUs.
* **`bind(foo_nvidia)`**: Replaces calls to `foo()` inside compute regions with `foo_nvidia()` on NVIDIA targets.
* **`nohost`**: Generates code **only for the device**, not for the host CPU. This reduces binary size and avoids compilation errors when using device-only intrinsics.

---

## 4. The Data Environment

In many systems (such as a CPU host + discrete GPU), the host and device have **separate memories**. Moving data back and forth across the PCIe bus is often the biggest performance bottleneck. OpenACC gives you directives and clauses to control where data lives and when it moves.

### 4.1 Predetermined Private Variables (Automatic Rules)
OpenACC automatically makes the following variables **private** (each thread gets its own separate copy):
1. Loop control variables of a `loop` construct (e.g., `j` in `for (int j = ...)`).
2. Variables declared **inside** a C/C++ `{ ... }` block within a compute region.
3. Local variables declared inside device functions (`routine`).

* **Scalar Variables:** Any scalar variable used in a `parallel` region without a data clause is automatically treated as:
  * **`firstprivate`** (private copy initialized with the host's value) if it is read first, or
  * **`private`** if it is written first.

---

### 4.2 Data Regions and Data Lifetimes
* **Data Region:** The code scope where a data construct or compute construct is active.
* **Data Lifetime:** Starts when a variable is created/made available on the device, and ends when it is removed from the device.
* **Four Types of Data Regions:** `data` construct, compute construct (`parallel`/`kernels`), a procedure, and the whole program.

---

### 4.3 Data Directives: Structured vs. Unstructured

1. **Structured Data Region (`#pragma acc data`):**
   * Has a single, clear beginning and end defined by `{ ... }` in the same scope.
   ```c
   #pragma acc data copy(a)
   {
       // Data lifetime of 'a' starts at '{' and ends at '}'
       // Multiple parallel/kernels regions here can reuse 'a' on the device!
   }
   ```
2. **Unstructured Data Region (`enter data` / `exit data`):**
   * Useful when allocation and deallocation happen in **different functions** (like C++ constructors and destructors).
   ```c
   void allocate_on_device(int *array, int n) {
       #pragma acc enter data copyin(array[0:n])
   }

   void free_from_device(int *array, int n) {
       #pragma acc exit data copyout(array[0:n])
   }
   ```
   *(Using explicit data directives is an optimization—it keeps data on the device across multiple compute regions instead of copying it back and forth every time.)*

---

### 4.4 Data Clauses (Reference-Counted)

OpenACC tracks device memory using a **reference count** (how many active data regions are using that variable). Memory is only freed when the reference count drops to **zero**.

| Clause | Action on Entry to Region | Action on Exit from Region | Primary Use Case |
|:---|:---|:---|:---|
| **`create(x)`** | Allocates `x` on device (if not already present) and increments reference count. No data copied. | Frees memory if reference count reaches 0. | Temporary/scratch arrays created only on the device. |
| **`present(x)`** | Checks that `x` is **already** on the device (runtime error if missing). | Decrements reference count. | Inside functions/libraries to verify data is already on GPU. |
| **`copy(x)`** | If not present, allocates `x` and **copies Host $\to$ Device**. | If ref count hits 0, **copies Device $\to$ Host** and frees memory. | Input-output data modified on the device and needed back on CPU. |
| **`copyin(x)`** | If not present, allocates `x` and **copies Host $\to$ Device**. | Frees memory if ref count hits 0 (**does NOT copy back**). | Read-only input data sent to the device. |
| **`copyout(x)`** | Allocates `x` on device (**does NOT copy from Host**). | If ref count hits 0, **copies Device $\to$ Host** and frees memory. | Output-only arrays computed on the device. |
| **`delete(x)`** | *(Used with `exit data`)* Checks if `x` is present (if not, does nothing). | **Forces reference count to 0** and immediately frees device memory. | Forcefully cleaning up device memory in unstructured regions. |
| **`deviceptr(p)`** | Tells OpenACC that pointer `p` is **already a device address** (e.g., allocated via `cudaMalloc`). | Leaves pointer untouched. | Mixing native CUDA/device pointers with OpenACC regions. |

---

### 4.5 The `cache` Directive

The `cache` directive hints to the compiler that certain array elements should be loaded into **faster on-chip memory** (like GPU shared memory / software cache) if possible.

```c
#pragma acc loop
for (int j = 0; j < m; ++j) {
    #pragma acc cache(b[j])
    b[j] = b[j] * c;
}
```
* Moving data to fast memory has some overhead, so it helps most when the loop body **reuses those elements multiple times** (or when the cached data is read-only).

---

### 4.6 Partial Data Transfers (Array Shaping)

Sometimes the compiler **cannot know the size of an array** at compile time (for example, dynamically allocated arrays created with `malloc`), or you may only want to transfer **part** of a huge array.

In C/C++, OpenACC uses **array shaping** syntax:
```c
#pragma acc data copy(array_name[start_index : count])
```

* **`start_index`**: The index where copying begins.
* **`count`**: The **number of elements** to copy (not the ending index!).

**Example:** Copy `n` elements of dynamically allocated array `a`, starting at index `0`:
```c
#pragma acc data copy(a[0:n])
{
    // Use a[0] through a[n-1] on the device
}
```
* **Why array shaping is useful:**
  1. Essential for dynamic pointers (`int *a = malloc(...)`).
  2. Lets you process arrays that are **larger than device memory** by transferring and computing one chunk at a time (software pipelining).
* **Programmer Responsibility:** If you only transfer part of an array, you must make sure your device code only accesses that transferred range—otherwise, your program will suffer undefined behavior.
