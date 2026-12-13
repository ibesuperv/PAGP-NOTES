# Unit 4 — Part 9: MPI Virtual Topologies & Non-Blocking Communication

---

## 1. Virtual Topologies & Cartesian Grids (`MPI_Cart_*`)

By default, MPI numbers all processes in a **1D line** (`0, 1, 2, ..., p-1`). However, many scientific algorithms (like 2D/3D grids or matrix multiplication) naturally arrange processes as a **2D or 3D grid** where process $(i, j)$ talks to its immediate neighbors.

Instead of manually mapping `(row, col)` to physical hardware (which breaks portability), MPI lets you create a **virtual Cartesian topology** and lets the MPI library choose the best physical mapping for the machine's network.

---

### 1.1 Creating a Cartesian Topology: `MPI_Cart_create`
```c
int MPI_Cart_create(MPI_Comm comm_old, int ndims, int *dims,
                    int *periods, int reorder, MPI_Comm *comm_cart);
```
* **Must be called by all processes** in `comm_old`.
* **`ndims`:** Number of grid dimensions (e.g., `2` for a 2D grid).
* **`dims`:** Integer array specifying the size of each dimension (e.g., `{4, 4}` for a $4 \times 4$ grid).
* **`periods`:** Array of flags (`1` = true, `0` = false) specifying whether each dimension has **wraparound** connections (torus) or not (plain grid).
* **`reorder`:**
  * `0` (false): Keep original ranks from `comm_old`.
  * `1` (true): Allow MPI to **reorder ranks** for faster hardware communication.
* **`comm_cart`:** Output communicator attached to the new grid topology.
  * If `dims` uses *fewer* processes than `comm_old`, leftover processes get `MPI_COMM_NULL`.
  * If `dims` asks for *more* processes than `comm_old` has, an **error** occurs.

---

### 1.2 Translating Between Ranks & Coordinates
Because `MPI_Send` and `MPI_Recv` always need integer **ranks** (not `(row, col)` coordinates), MPI gives two helper functions:

```c
// Coordinates (row, col)  --->  Rank
int MPI_Cart_rank(MPI_Comm comm_cart, int *coords, int *rank);

// Rank  --->  Coordinates (row, col)
int MPI_Cart_coord(MPI_Comm comm_cart, int rank, int maxdims, int *coords);
```
*(Here `maxdims` must be at least `ndims`.)*

---

### 1.3 Finding Neighbors for Grid Shifts: `MPI_Cart_shift`
In grid algorithms, processes constantly shift data left/right or up/down. `MPI_Cart_shift` automatically calculates the **source** and **destination** neighbor ranks for a shift:

```c
int MPI_Cart_shift(MPI_Comm comm_cart, int dir, int s_step,
                   int *rank_source, int *rank_dest);
```
* **`dir`:** Which dimension to shift along (`0` for rows, `1` for columns, etc.).
* **`s_step`:** Shift distance and direction (e.g., `+1` or `-1`).
* **`rank_source`, `rank_dest`:** Output ranks of the neighbor to receive from and neighbor to send to.
  * If `periods[dir]` is **true**, edges wrap around cleanly.
  * If `periods[dir]` is **false**, out-of-bounds neighbors return **`MPI_PROC_NULL`** (sending/receiving with `MPI_PROC_NULL` is a safe no-op).

---

### 1.4 Example: Cannon's Matrix-Matrix Multiplication
Cannon's algorithm multiplies two $n \times n$ matrices $A$ and $B$ on a $\sqrt{p} \times \sqrt{p}$ 2D wraparound grid (`periods = {1, 1}`):
1. Process $P_{i,j}$ owns blocks $A_{i,j}$, $B_{i,j}$, and $C_{i,j}$ of size $(n/\sqrt{p}) \times (n/\sqrt{p})$.
2. After an initial alignment step, in each iteration:
   * Multiply the local blocks of $A$ and $B$ and add into $C_{i,j}$.
   * Shift block $A$ **left** by 1 step and block $B$ **up** by 1 step (using `MPI_Cart_shift` + `MPI_Sendrecv_replace`).

---

## 2. Overlapping Communication with Computation (Non-Blocking MPI)

In algorithms like Cannon's multiplication, each iteration spends $O(n^3 / p^{1.5})$ time computing and $O(n^2 / p)$ time shifting blocks. Using blocking `MPI_Sendrecv_replace` forces the CPU to wait idly while blocks move over the network.

Using **non-blocking** MPI functions allows the network controller to transfer messages in the background **at the same time** the CPU performs calculations!

---

### 2.1 Non-Blocking Send & Receive (`MPI_Isend`, `MPI_Irecv`)
```c
int MPI_Isend(void *buf, int count, MPI_Datatype datatype,
              int dest, int tag, MPI_Comm comm, MPI_Request *request);

int MPI_Irecv(void *buf, int count, MPI_Datatype datatype,
              int source, int tag, MPI_Comm comm, MPI_Request *request);
```
* Both functions **return immediately** before the data transfer finishes:
  * Do **not** overwrite `buf` after `MPI_Isend` until you confirm it finished!
  * Do **not** read `buf` after `MPI_Irecv` until you confirm the data arrived!
* Instead of `MPI_Status`, they return an **`MPI_Request *request`** handle used to track the operation.

---

### 2.2 Checking & Waiting for Completion (`MPI_Test`, `MPI_Wait`)

```c
// Non-blocking check: sets flag = 1 (true) if done, 0 (false) if still running
int MPI_Test(MPI_Request *request, int *flag, MPI_Status *status);

// Blocking wait: pauses until the non-blocking operation finishes
int MPI_Wait(MPI_Request *request, MPI_Status *status);
```
* When the operation completes, both `MPI_Test` (when `flag` is true) and `MPI_Wait`:
  1. Deallocate the request object and set `request = MPI_REQUEST_NULL`.
  2. Fill `status` with the transfer details (`MPI_SOURCE`, `MPI_TAG`, `MPI_ERROR`).
* **`MPI_Request_free(MPI_Request *request)`:** Manually frees the request handle without cancelling the transfer (rarely used—once freed, you can no longer check when it completes!).

---

### 2.3 Mixing Modes & Avoiding Deadlocks
* **Compatibility:** You can freely match a non-blocking `MPI_Isend` with a blocking `MPI_Recv` (or blocking `MPI_Send` with non-blocking `MPI_Irecv`).
* **Fixing Deadlocks Safely:** Remember our unsafe out-of-order tag example? Replacing the blocking `MPI_Recv` calls with `MPI_Irecv` makes it **100% deadlock-free** on every MPI implementation:

```c
MPI_Request requests[2];
MPI_Status statuses[2];

if (myrank == 0) {
    MPI_Send(a, 10, MPI_INT, 1, 1, MPI_COMM_WORLD);
    MPI_Send(b, 10, MPI_INT, 1, 2, MPI_COMM_WORLD);
} else if (myrank == 1) {
    MPI_Irecv(b, 10, MPI_INT, 0, 2, MPI_COMM_WORLD, &requests[0]);
    MPI_Irecv(a, 10, MPI_INT, 0, 1, MPI_COMM_WORLD, &requests[1]);

    // Do other work here if needed, then wait before reading 'a' or 'b'
    MPI_Wait(&requests[0], &statuses[0]);
    MPI_Wait(&requests[1], &statuses[1]);
}
```
*(Because non-blocking operations can complete in any order, `requests[1]` can finish even before `requests[0]`, eliminating the deadlock!)*
