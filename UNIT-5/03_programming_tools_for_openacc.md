# Unit 5 — Part 3: Programming Tools for OpenACC

---

## 1. Overview of Development Tools

Building fast OpenACC applications relies on four main types of software tools:
1. **Code Editors / IDEs:** Provide syntax highlighting to catch typos and syntax errors early.
2. **Compilers:** Translate OpenACC directives into parallel machine code, report errors, and print optimization feedback (showing which loops were parallelized or why some were not).
3. **Debuggers:** Track down runtime bugs that only appear when the compiled program is executing.
4. **Performance Analysis Tools (Profilers):** Measure execution times, data transfers, and hardware utilization so you can find bottlenecks and tune performance.

---

## 2. Common Characteristics of Accelerator Architectures

OpenACC is built for **host-directed execution** using an attached or integrated accelerator (such as a GPU):
* The **host (CPU)** runs the main program and controls when the accelerator does work.
* The **device (accelerator)** executes heavy parallel computations offloaded to it by the host.
* *(Note: Some OpenACC compilers, like PGI's multicore backend, can also generate OpenACC code directly for multicore CPUs instead of a separate accelerator.)*

### 2.1 How Hardware Matches OpenACC Parallelism
To benefit from OpenACC, a device must support at least one of the three parallelism levels (`gang`, `worker`, or `vector`):

| OpenACC Level | Typical Hardware Feature |
|:---|:---|
| **`gang`** | Clusters of ALUs — e.g., **NVIDIA Streaming Multiprocessors (SMs)** |
| **`worker`** | Multithreading units — e.g., **Intel MIC (Many Integrated Core)** threads |
| **`vector`** | Efficient vector units — e.g., **CUDA warps** (NVIDIA), **wavefronts** (AMD GPUs), **512-bit SIMD units** (Intel Xeon Phi) |

* **Why matching sizes matters:** The device's actual hardware capabilities should match the chosen `gang`, `worker`, and `vector` sizes.
* **OpenACC 2.5 Profiling Interface:** Performance tools can read these fixed `gang`, `worker`, and `vector` sizes whenever a compute kernel is enqueued.

---

### 2.2 Performance Analysis in Offloaded Systems
Because OpenACC splits execution between a host and a device, performance tools must record data from **both** sides and link (**correlate**) them together:
* **Host measurements:** Can be very fine-grained (detailed per-function/instruction data).
* **Device (accelerator) measurements:** Usually captured at the **task level**—such as the start and end timestamps of compute kernels and host-device data transfers.
  * Measuring data transfer time and size tells you the **data movement bandwidth**.
  * Device-specific APIs can also read hardware counters like **cache accesses** and **IPC (Instructions Per Cycle)**.

---

## 3. Compiling OpenACC Code

Because OpenACC uses `#pragma acc` directives on top of C/C++, any normal C/C++ compiler can still compile your code by simply ignoring the directives like comments. However, **you need an OpenACC-capable compiler** if your code calls OpenACC runtime library routines (from `openacc.h`).

### 3.1 Enabling OpenACC & Target Flags
OpenACC compilers provide:
1. A **flag to enable OpenACC** (this also automatically includes `openacc.h` and links the OpenACC runtime library).
2. A **target architecture flag** to optimize code for a specific GPU/CPU (the default generic target works across devices, but rarely gives peak speed).
3. An **info/feedback flag** to print what the compiler actually did with your directives.

#### Compiler Flags for Common OpenACC Compilers (C/C++):

| Compiler | Enable OpenACC Flag | Target Architecture / Additional Flags |
|:---|:---|:---|
| **PGI** (`pgcc` / `pgc++`) | `-acc` | `-ta=<target architecture>` (target)<br>`-Minfo=accel` (compiler feedback) |
| **GCC** (`gcc` / `g++`) | `-fopenacc` | `-foffload=<offload target>` |
| **OpenUH** | Compile: `-fopenacc`<br>Link: `-lopenacc` | `-Wb,-accarch:<target architecture>` |
| **Cray** | `-h pragma=acc` | `-h msgs` |

#### Types of OpenACC Compilers:
* **Commercial:** PGI (also offers a free Community Edition) and Cray.
* **Open-Source / Research:** GCC, Omni (University of Tsukuba), OpenARC (Oak Ridge National Laboratory), and OpenUH (University of Houston).

---

### 3.2 Example Compile Command & Compiler Output (PGI)

Here is an example of compiling `prog.c` for an NVIDIA Kepler GPU using the PGI C compiler (`pgcc`):

```bash
pgcc -acc -ta=nvidia:kepler -Minfo=accel prog.c -o prog
```

* **`-acc`**: Enables OpenACC directive processing.
* **`-ta=nvidia:kepler`**: Generates optimized device code for NVIDIA Kepler GPUs.
* **`-Minfo=accel`**: Prints detailed accelerator compilation info.
* **`-o prog`**: Outputs the executable named `prog`.

#### Sample `-Minfo=accel` Output:
```text
reduceAddOpenACC_kernel:
  40, Generating implicit copyin(data[1:size-1])
  41, Loop is parallelizable
      Accelerator kernel generated
      Generating Tesla code
      41, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
      42, Generating implicit reduction(+:sum)
```

**How to read this output:**
* **Line 40:** Compiler automatically inserted `copyin` for `data` from host to GPU.
* **Line 41:** Compiler confirmed the loop is parallelizable, generated a GPU kernel using `gang` (`blockIdx.x`) and `vector(128)` (`threadIdx.x`).
* **Line 42:** Compiler automatically detected and generated a `+` reduction for `sum`.
