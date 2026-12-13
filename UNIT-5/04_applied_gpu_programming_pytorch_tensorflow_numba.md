# Unit 5 — Part 4: Applied GPU Programming (PyTorch, TensorFlow, and Python Numba)

---

## 1. Why Use Python for GPU Programming?

Writing raw C/C++ CUDA code gives maximum control over the GPU, but it takes a lot of code and time (manual `cudaMalloc`, `cudaMemcpy`, pointer math, and kernel launches). 

Modern Python GPU frameworks solve this by letting you write clean, high-level Python code while running heavy math at full GPU speed under the hood:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   PYTHON GPU PROGRAMMING STACK                          │
├───────────────────────────┬──────────────────────────┬──────────────────┤
│      High-Level DL        │      High-Level DL       │  Custom Kernels  │
│        PyTorch            │       TensorFlow         │   Python Numba   │
├───────────────────────────┴──────────────────────────┴──────────────────┤
│     C++ / CUDA Backends (cuBLAS, cuDNN, NVVM, LLVM PTX Compiler)        │
├─────────────────────────────────────────────────────────────────────────┤
│                 NVIDIA GPU Hardware (SMs, CUDA Cores)                   │
└─────────────────────────────────────────────────────────────────────────┘
```

* **PyTorch & TensorFlow:** Built for Deep Learning, matrix math, and automatic differentiation. They automatically call optimized NVIDIA libraries (**cuBLAS**, **cuDNN**) behind the scenes.
* **Python Numba:** Built for general-purpose scientific computing when you need to write **your own custom CUDA kernels** directly in Python without touching C/C++.

---

## 2. GPU Programming with PyTorch

**PyTorch** is an open-source deep learning framework developed by Meta. It uses **dynamic computation graphs** (define-by-run), which means operations execute immediately like normal Python code, making it easy to write and debug.

### 2.1 Core GPU Concepts in PyTorch
1. **Tensors (`torch.Tensor`):** Multidimensional arrays (like NumPy arrays), except they can live in **GPU memory (VRAM)** and run operations in parallel on GPU cores.
2. **Device Management (`torch.device`):** You explicitly choose whether a tensor or neural network lives on the CPU or GPU.
   * **Important Rule:** All tensors involved in an operation (e.g., `A + B`) **must be on the same device**. Mixing a CPU tensor and a GPU tensor throws a runtime error.
3. **Autograd (Automatic Differentiation):** PyTorch automatically tracks operations on tensors (`requires_grad=True`) and computes gradients on the GPU during backpropagation (`loss.backward()`).

---

### 2.2 Moving Data & Models to the GPU
```python
import torch

# 1. Check if a CUDA GPU is available
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print("Using device:", device)

# 2. Create tensors directly on the GPU
a = torch.randn(1000, 1000, device=device)
b = torch.randn(1000, 1000, device=device)

# 3. Or move an existing CPU tensor to the GPU
c_cpu = torch.ones(1000, 1000)
c_gpu = c_cpu.to(device)

# 4. Matrix multiplication runs in parallel on the GPU (via cuBLAS)
result = torch.matmul(a, b) + c_gpu

# 5. Move result back to CPU (needed before converting to NumPy)
result_cpu = result.cpu()
```

---

### 2.3 Application Case Study: Training a Neural Network on GPU (PyTorch)

Below is a complete end-to-end GPU training workflow:

```python
import torch
import torch.nn as nn
import torch.optim as optim

# Step 1: Set target device
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# Step 2: Define a simple Neural Network and move it to GPU
model = nn.Sequential(
    nn.Linear(784, 256),
    nn.ReLU(),
    nn.Linear(256, 10)
).to(device)

criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Step 3: Dummy training batch (64 images, 784 features each) moved to GPU
inputs = torch.randn(64, 784, device=device)
labels = torch.randint(0, 10, (64,), device=device)

# Step 4: Training Loop (Forward -> Loss -> Backward -> Update on GPU)
for epoch in range(5):
    optimizer.zero_grad()             # Clear previous gradients
    outputs = model(inputs)           # Forward pass on GPU
    loss = criterion(outputs, labels) # Compute loss on GPU
    loss.backward()                   # Backpropagation (Autograd) on GPU
    optimizer.step()                  # Update weights on GPU
    print(f"Epoch {epoch+1}, Loss: {loss.item():.4f}")
```

* **Multi-GPU Scaling:** PyTorch supports multiple GPUs using `nn.DataParallel` (single machine, quick setup) or `DistributedDataParallel` / `DDP` (faster, works across multiple machines).

---

## 3. GPU Programming with TensorFlow

**TensorFlow** is an open-source machine learning and numerical computing platform developed by Google. It is widely used in both research and large-scale production deployment.

### 3.1 Core GPU Concepts in TensorFlow
1. **Automatic GPU Placement:** Unlike PyTorch (where you manually call `.to('cuda')`), TensorFlow **automatically runs supported tensor operations on the GPU** if a CUDA GPU is detected.
2. **Eager Execution vs. Graph Mode (`@tf.function`):**
   * **Eager Execution (Default):** Runs operations immediately for easy debugging.
   * **Graph Mode (`@tf.function`):** Compiles a Python function into an optimized **static computation graph**, fusing operations and eliminating Python interpreter overhead for much faster GPU execution.
3. **Explicit Device Placement (`tf.device`):** You can still force specific code blocks to run on a chosen CPU or GPU.

---

### 3.2 Device Checking & Graph Acceleration
```python
import tensorflow as tf

# 1. List available GPUs
gpus = tf.config.list_physical_devices('GPU')
print("Available GPUs:", gpus)

# 2. Explicitly place computation on GPU:0
with tf.device('/GPU:0'):
    a = tf.random.normal([1000, 1000])
    b = tf.random.normal([1000, 1000])

# 3. Compile function into a fast GPU computation graph
@tf.function
def fast_matmul(x, y):
    return tf.matmul(x, y)

c = fast_matmul(a, b)
```

---

### 3.3 Application Case Study: Image Classification Training on GPU (TensorFlow / Keras)

Using TensorFlow's high-level **Keras API**, GPU acceleration happens automatically:

```python
import tensorflow as tf
import numpy as np

# Step 1: Prepare dataset (600 samples, 784 features)
x_train = np.random.randn(600, 784).astype(np.float32)
y_train = np.random.randint(0, 10, size=(600,))

# Step 2: Build the model
model = tf.keras.Sequential([
    tf.keras.layers.Dense(256, activation='relu', input_shape=(784,)),
    tf.keras.layers.Dense(10, activation='softmax')
])

# Step 3: Compile (sets optimizer and loss)
model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

# Step 4: Train (automatically uses GPU if available)
model.fit(x_train, y_train, batch_size=64, epochs=5)
```

* **Multi-GPU Scaling (`tf.distribute`):**
  Wrapping model creation inside `tf.distribute.MirroredStrategy().scope()` automatically copies the model across all GPUs on a machine and splits every training batch evenly among them.

---

## 4. GPU Programming with Python Numba

**Numba** is a **Just-In-Time (JIT) compiler** for Python. While PyTorch and TensorFlow are built around pre-made tensor/matrix operations, **Numba lets you write low-level, custom CUDA kernels directly in Python**.

### 4.1 How Numba Works
```
Python Function (@cuda.jit)
         │
         ▼  (LLVM + NVIDIA NVVM Compiler at runtime)
   PTX / GPU Machine Code
         │
         ▼
Executes directly on GPU Threads & Blocks!
```

* When you decorate a Python function with `@cuda.jit`, Numba compiles that Python code into **NVIDIA PTX machine instructions** the first time you call it.
* You get full access to CUDA concepts right inside Python:
  * **Thread & Block IDs:** `cuda.threadIdx.x`, `cuda.blockIdx.x`, `cuda.blockDim.x`
  * **Shortcut for Global Thread ID:** `cuda.grid(1)` (for 1D) or `cuda.grid(2)` (for 2D)
  * **Shared Memory:** `cuda.shared.array(...)`
  * **Thread Synchronization:** `cuda.syncthreads()`

---

### 4.2 Application Case Study 1: Vector Addition Kernel (`@cuda.jit`)

This is the classic `C[i] = A[i] + B[i]` parallel kernel written in pure Python using Numba:

```python
import numpy as np
from numba import cuda

# Step 1: Define the CUDA Kernel (runs on GPU)
@cuda.jit
def vector_add_kernel(A, B, C):
    # Compute global 1D thread index
    idx = cuda.grid(1)
    
    # Boundary check so extra threads don't go out of bounds
    if idx < C.size:
        C[idx] = A[idx] + B[idx]

# Step 2: Prepare data on Host (CPU)
N = 1000000
A_host = np.ones(N, dtype=np.float32)
B_host = np.ones(N, dtype=np.float32) * 2.0

# Step 3: Copy data from Host (CPU) to Device (GPU)
A_dev = cuda.to_device(A_host)
B_dev = cuda.to_device(B_host)
C_dev = cuda.device_array(N, dtype=np.float32)  # Allocate output on GPU

# Step 4: Configure Grid & Block dimensions
threads_per_block = 256
blocks_per_grid = (N + threads_per_block - 1) // threads_per_block

# Step 5: Launch the Kernel on GPU
vector_add_kernel[blocks_per_grid, threads_per_block](A_dev, B_dev, C_dev)

# Step 6: Copy result back from Device (GPU) to Host (CPU)
C_host = C_dev.copy_to_host()
print("First 5 results:", C_host[:5])  # Output: [3. 3. 3. 3. 3.]
```

---

### 4.3 Application Case Study 2: 2D Matrix Multiplication (`@cuda.jit`)

For 2D grids (like matrices or images), Numba uses `cuda.grid(2)`:

```python
@cuda.jit
def matmul_kernel(A, B, C):
    # Get 2D row and column index for this thread
    row, col = cuda.grid(2)
    
    if row < C.shape[0] and col < C.shape[1]:
        tmp = 0.0
        for k in range(A.shape[1]):
            tmp += A[row, k] * B[k, col]
        C[row, col] = tmp
```

---

### 4.4 Quick Element-Wise Functions with `@vectorize`

If you do not want to manually configure blocks and grids, Numba's **`@vectorize`** decorator automatically turns a simple scalar math function into a GPU-accelerated NumPy ufunc:

```python
from numba import vectorize, float32

@vectorize([float32(float32, float32)], target='cuda')
def gpu_add(x, y):
    return x + y

# Automatically runs on GPU when called on NumPy arrays!
result = gpu_add(A_host, B_host)
```

---

## 5. Comparison: PyTorch vs. TensorFlow vs. Python Numba

| Feature | PyTorch | TensorFlow | Python Numba (`numba.cuda`) |
|:---|:---|:---|:---|
| **Primary Purpose** | Deep Learning, Research, Neural Networks | Deep Learning, Production AI Pipelines | Custom Scientific Kernels & Algorithms |
| **Abstraction Level** | High-level (Tensors & `nn.Module`) | High-level (Tensors, Keras, Graphs) | Low-level (Threads, Blocks, Grids) |
| **Execution Style** | Dynamic graphs (Eager by default) | Eager + Static graphs (`@tf.function`) | JIT-compiled native CUDA PTX kernels |
| **GPU Data Placement** | **Explicit** (`.to('cuda')`) | **Automatic** (uses GPU by default) | **Explicit** (`cuda.to_device()`) |
| **Custom Kernel Control** | Limited (uses built-in ops or C++ extensions) | Limited (uses built-in ops or XLA) | **Full control** (exact thread/shared memory access) |
| **Best Use Case** | Training/testing DL models quickly | Large-scale production ML & serving | Irregular loops, physics simulations, custom math |

---

## 6. Key Performance Bottlenecks & Best Practices

When writing GPU applications in Python, keep these four rules in mind to avoid slow code:

1. **Minimize Host $\leftrightarrow$ Device Data Transfers (PCIe Bottleneck):**
   * Moving arrays between CPU RAM and GPU VRAM across the PCIe bus is **very slow** compared to GPU computation.
   * **Best Practice:** Create or load data onto the GPU once, run all steps on the GPU, and only copy final results back to the CPU at the end.
2. **Use Large Batch Sizes / Workloads:**
   * Launching a GPU kernel has a small startup overhead. Tiny arrays (e.g., 10 elements) will actually run **slower** on a GPU than on a CPU.
   * **Best Practice:** Process large matrices or batches (hundreds/thousands of elements) so parallel GPU speed outweighs launch overhead.
3. **Avoid Python Loops Around GPU Operations:**
   * Running a Python `for` loop that calls tiny GPU functions 10,000 times creates massive Python overhead.
   * **Best Practice:** Vectorize operations (in PyTorch/TF) or move the loop *inside* a `@tf.function` / `@cuda.jit` kernel.
4. **Watch GPU Memory (VRAM) Limits:**
   * GPU memory is smaller than CPU RAM (e.g., 8 GB – 24 GB vs. 64+ GB).
   * **Best Practice:** Use appropriate data types (`float32` or `float16` mixed precision instead of `float64`) and free unused tensors (`del tensor`, `torch.cuda.empty_cache()`).
