# Parallel Architecture and GPU Programming (PAGP) — Notes & Exam Solutions

Comprehensive lecture notes and exam question bank solutions for **Parallel Architecture and GPU Programming (PAGP)** (7th Semester B.Tech Computer Science and Engineering), structured according to *Computer Architecture: A Quantitative Approach* (Hennessy & Patterson, 6th Edition) and the NVIDIA CUDA C Programming Guide.

---

## Repository Structure

### 📁 [UNIT-1: Instruction-Level Parallelism & Processor Architecture](./UNIT-1)
1. **[01. Historical Trends and the Multicore Shift](./UNIT-1/01_historical_trends_and_the_multicore_shift.md)**
2. **[02. Classes of Parallelism and Flynn's Taxonomy](./UNIT-1/02_classes_of_parallelism_and_flynns_taxonomy.md)**
3. **[03. Defining Computer Architecture and ISA](./UNIT-1/03_defining_computer_architecture_and_isa.md)**
4. **[04. Dependability and Performance Metrics](./UNIT-1/04_dependability_and_performance_metrics.md)**
5. **[05. Quantitative Principles and the CPU Performance Equation](./UNIT-1/05_quantitative_principles_and_cpu_performance_equation.md)**
6. **[06. Fundamentals of Pipelining and the Classical RISC Pipeline](./UNIT-1/06_fundamentals_of_pipelining_and_risc_pipeline.md)**
7. **[07. Pipeline Hazards and Solutions](./UNIT-1/07_pipeline_hazards_and_solutions.md)**
8. **[08. Instruction-Level Parallelism (ILP) and Dependences](./UNIT-1/08_instruction_level_parallelism_and_dependences.md)**
9. **[09. Compiler Techniques for ILP and Loop Unrolling](./UNIT-1/09_compiler_techniques_for_ilp_and_loop_unrolling.md)**
10. **[10. Advanced Dynamic Branch Prediction and Intel Core i7](./UNIT-1/10_advanced_dynamic_branch_prediction_and_intel_core_i7.md)**
11. **[11. Dynamic Scheduling and Tomasulo's Algorithm](./UNIT-1/11_dynamic_scheduling_and_tomasulo_algorithm.md)**

---

### 📁 [UNIT-2: Multiprocessors, Cache Coherence & Consistency](./UNIT-2)
1. **[01. Performance of Symmetric Shared-Memory Multiprocessors](./UNIT-2/01_performance_of_symmetric_shared_memory_multiprocessors.md)** (Section 5.3)
2. **[02. Distributed Shared-Memory and Directory-Based Coherence](./UNIT-2/02_distributed_shared_memory_and_directory_based_coherence.md)** (Section 5.4, with FSM state diagrams)
3. **[03. Multiprocessor Synchronization: The Basics](./UNIT-2/03_multiprocessor_synchronization_the_basics.md)** (Section 5.5: Atomic primitives, `lr`/`sc`, TTAS spinlocks, 8-step bus trace)
4. **[04. Models of Memory Consistency](./UNIT-2/04_models_of_memory_consistency.md)** (Section 5.6: Sequential Consistency, DRF, TSO, PSO, WO, Release Consistency, fences)
5. **[05. Unit 2 Master Exam Question Bank & Model Solutions](./UNIT-2/05_unit2_exam_question_bank_solutions.md)** (29 fully-solved university exam questions)

---

### 📁 [UNIT-3: Data-Level Parallelism, Vector Architectures & GPU Programming](./UNIT-3)
1. **[01. Unit 3 Exam Question Bank Solutions](./UNIT-3/01_unit3_exam_question_bank_solutions.md)** (Gather/Scatter, Vector Chaining, Loop-carried dependence, Warps, CUDA Vector Add)
2. **[02. Vector Architecture & Loop Parallelism Solutions](./UNIT-3/02_unit3_vector_architecture_and_loop_parallelism_solutions.md)** (Vector lanes, GCD test, Convoys & chimes, VMIPS architecture)
3. **[03. Vector Memory & GPU Branching Solutions](./UNIT-3/03_unit3_vector_memory_and_gpu_branching_solutions.md)** (Stride-1 vs. Stride-32 bank latencies, VLR/VMR, Fermi innovations)
4. **[04. Vector, GPU & Thread Scheduling Solutions](./UNIT-3/04_unit3_vector_gpu_and_thread_scheduling_solutions.md)** (VMIPS ISA, DAXPY MIPS vs. VMIPS, SIMD thread scheduling)
5. **[05. SIMD Thread Scheduling & VMIPS Innovations](./UNIT-3/05_unit3_simd_thread_scheduling_and_vmips_innovations.md)** (OpenCL NDRange, Scalar register justification, Vectorization)
6. **[06. CUDA Processing Flow, Matrix Multiplication & DAXPY](./UNIT-3/06_unit3_cuda_processing_flow_matrix_mul_and_daxpy_solutions.md)** (CUDA Host-to-Device flow, full CUDA C Matrix Multiplication program)
7. **[07. Gather-Scatter, CUDA DAXPY & VMIPS Solutions](./UNIT-3/07_unit3_gather_scatter_cuda_daxpy_and_vmips_solutions.md)** (Sparse matrices, 256 threads/block CUDA kernel)
8. **[08. Matrix Multiplication CPU to GPU & DAXPY Solutions](./UNIT-3/08_unit3_matrix_multiplication_cpu_to_gpu_and_daxpy_solutions.md)** (Shared memory scope, CPU host vs. GPU device matrix multiplication)
9. **[09. SIMD Multimedia, CPU vs. GPU & Matrix Solutions](./UNIT-3/09_unit3_simd_multimedia_cpu_vs_gpu_and_matrix_solutions.md)** (CPU vs. GPU architectural differences, SIMD extensions MMX/SSE/AVX)
10. **[10. GPU Memory, Warp Divergence & Architectural Trade-offs](./UNIT-3/10_unit3_gpu_memory_warp_divergence_and_architectural_tradeoffs.md)** (Shared, constant, texture memory, warp divergence mitigation, Vector vs. SIMD vs. GPU trade-offs)

---

### 📁 [UNIT-4: Parallel Algorithm Design & Message-Passing Programming (MPI)](./UNIT-4)
1. **[01. Principles of Parallel Algorithm Design (Preliminaries)](./UNIT-4/01_parallel_algorithm_design_preliminaries.md)** (Decomposition, DAGs, Granularity, Critical Path, Task-Interaction Graphs, Mapping)
2. **[02. Decomposition Techniques](./UNIT-4/02_decomposition_techniques.md)** (Recursive, Data, Exploratory, Speculative, Hybrid, Owner-Computes Rule)
3. **[03. Characteristics of Tasks and Inter-Task Interactions](./UNIT-4/03_characteristics_of_tasks_and_interactions.md)**
4. **[04. Mapping Techniques for Load Balancing](./UNIT-4/04_mapping_techniques_for_load_balancing.md)** (Static: Block, Block-Cyclic, Randomized, Graph Partitioning; Dynamic: Centralized & Distributed)
5. **[05. Methods for Containing Interaction Overheads](./UNIT-4/05_containing_interaction_overheads.md)** (Locality, Contention, Overlapping, Replication, Collectives)
6. **[06. Parallel Algorithm Models](./UNIT-4/06_parallel_algorithm_models.md)** (Data-Parallel, Task Graph, Work Pool, Master-Slave, Pipeline, Hybrid)
7. **[07. Message-Passing Principles & Send/Receive Protocols](./UNIT-4/07_message_passing_principles_and_protocols.md)** (Blocking/Non-Blocking, Buffered/Non-Buffered, Deadlocks)
8. **[08. MPI Basics & Point-to-Point Communication](./UNIT-4/08_mpi_basics_and_point_to_point.md)** (`MPI_Init`, `MPI_Send`, `MPI_Recv`, `MPI_Sendrecv`, Datatypes, Deadlock Avoidance)
9. **[09. MPI Virtual Topologies & Non-Blocking Communication](./UNIT-4/09_mpi_topologies_and_nonblocking_communication.md)** (`MPI_Cart_*`, Cannon's Algorithm, `MPI_Isend`/`MPI_Irecv`)
10. **[10. MPI Collective Communication & Process Groups](./UNIT-4/10_mpi_collective_communication_and_groups.md)** (`MPI_Bcast`, `MPI_Reduce`, `MPI_Scan`, `MPI_Gather`, `MPI_Scatter`, `MPI_Alltoall`, `MPI_Comm_split`)
11. **[PAPER: Unit 4 Exam Question Bank & Model Solutions](./UNIT-4/PAPER/01_unit4_exam_question_bank_solutions.md)** (34 fully-solved university exam questions, including graph numericals & MPI C programs)

---

### 📁 [UNIT-5: OpenACC & Applied GPU Programming](./UNIT-5)
1. **[01. OpenACC in a Nutshell](./UNIT-5/01_openacc_in_a_nutshell.md)** (Syntax, Compute Constructs, Data Environment, Array Shaping)
2. **[02. OpenACC Loop-Level Parallelism](./UNIT-5/02_openacc_loop_level_parallelism.md)** (`kernels` vs. `parallel`, `gang`/`worker`/`vector`, `collapse`, `independent`, `seq`, `reduction`)
3. **[03. Programming Tools for OpenACC](./UNIT-5/03_programming_tools_for_openacc.md)** (Architecture mapping, Profiling, Compiler flags for PGI/GCC/Cray)
4. **[04. Applied GPU Programming: PyTorch, TensorFlow & Python Numba](./UNIT-5/04_applied_gpu_programming_pytorch_tensorflow_numba.md)** (Case studies, CUDA JIT kernels, Best practices)
5. **[PAPER: Unit 5 Exam Question Bank & Model Solutions](./UNIT-5/PAPER/01_unit5_exam_question_bank_solutions.md)** (15 fully-solved OpenACC exam questions)
