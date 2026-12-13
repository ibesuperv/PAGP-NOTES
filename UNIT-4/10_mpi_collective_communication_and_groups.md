# Unit 4 — Part 10: MPI Collective Communication & Process Groups

---

## 1. General Rules of MPI Collective Operations

Collective operations involve **all** processes belonging to a communicator `comm`.

1. **Everyone Must Call:** Every process in `comm` must call the collective routine.
2. **Virtual Synchronization (No Tags Needed):** Collectives do not necessarily block like a barrier, *except* you must write your program as if all processes synchronize before and after the call. Because of this, **message tags are not used**.
3. **Matching Root / Arguments:** If a collective uses a `source` or `target` root process, every process must pass the exact same root rank.
4. **Equal-Size vs. Vector (`v`) Variants:** Standard collectives transfer the **same amount of data** per process; vector variants (`MPI_Gatherv`, `MPI_Scatterv`, `MPI_Alltoallv`) allow **different sizes** per process.

---

## 2. Barrier (`MPI_Barrier`)

```c
int MPI_Barrier(MPI_Comm comm);
```
* **What it does:** Blocks each calling process until **every** process in `comm` has reached `MPI_Barrier`. Only then can any process continue.

---

## 3. Broadcast (`MPI_Bcast`)

```c
int MPI_Bcast(void *buf, int count, MPI_Datatype datatype,
              int source, MPI_Comm comm);
```
* **What it does:** One-to-all broadcast. Copies `count` elements from `buf` on process `source` into `buf` on **every** other process in `comm`.
* `count` and `datatype` must match on all processes.

```
  Before:  P0:[X]   P1:[ ]   P2:[ ]   P3:[ ]
             │
             ├───► MPI_Bcast(source = 0)
             ▼
  After:   P0:[X]   P1:[X]   P2:[X]   P3:[X]
```

---

## 4. Reduction (`MPI_Reduce` & `MPI_Allreduce`)

### 4.1 `MPI_Reduce` (All-to-One)
```c
int MPI_Reduce(void *sendbuf, void *recvbuf, int count,
               MPI_Datatype datatype, MPI_Op op, int target, MPI_Comm comm);
```
* **What it does:** Combines `sendbuf` across all processes element-by-element using `op` and stores the final result in `recvbuf` on process `target`.
* *(Note: All processes must pass a `recvbuf` argument, even if they are not the `target`.)*

### 4.2 Predefined MPI Reduction Operations (`MPI_Op`)

| Operation | Meaning | Allowed Datatypes |
|:---|:---|:---|
| `MPI_MAX`, `MPI_MIN` | Maximum / Minimum | C integers and floating-point |
| `MPI_SUM`, `MPI_PROD` | Sum / Product | C integers and floating-point |
| `MPI_LAND`, `MPI_LOR`, `MPI_LXOR` | Logical AND / OR / XOR | C integers |
| `MPI_BAND`, `MPI_BOR`, `MPI_BXOR` | Bit-wise AND / OR / XOR | C integers and `MPI_BYTE` |
| **`MPI_MAXLOC`**, **`MPI_MINLOC`** | Max / Min value **and** its location (rank) | Special **data-pair** types (below) |

#### `MPI_MAXLOC` and `MPI_MINLOC`
Used when you want **both** the max/min value $v$ **and** the smallest process rank $l$ that holds it. They require pair datatypes (implemented as C structs):
* `MPI_2INT` (pair of `int`), `MPI_SHORT_INT`, `MPI_LONG_INT`, `MPI_FLOAT_INT`, `MPI_DOUBLE_INT`, `MPI_LONG_DOUBLE_INT`.

---

### 4.3 `MPI_Allreduce` (All-to-All Reduce)
```c
int MPI_Allreduce(void *sendbuf, void *recvbuf, int count,
                  MPI_Datatype datatype, MPI_Op op, MPI_Comm comm);
```
* Same as `MPI_Reduce`, except **every process** receives the final reduced result in its `recvbuf` (so there is **no `target` parameter**).

---

## 5. Prefix / Scan (`MPI_Scan`)

```c
int MPI_Scan(void *sendbuf, void *recvbuf, int count,
             MPI_Datatype datatype, MPI_Op op, MPI_Comm comm);
```
* **What it does:** Computes a **running (prefix) reduction** across ranks.
* At the end, process with rank $i$ holds in `recvbuf` the reduction of `sendbuf` from processes **$0, 1, \dots, i$**.

```
  Input (sendbuf):    P0:[2]     P1:[3]     P2:[1]     P3:[4]
  MPI_Scan (SUM):     P0:[2]     P1:[5]     P2:[6]     P3:[10]
```

---

## 6. Gather (`MPI_Gather`, `MPI_Allgather`, & Vector Variants)

### 6.1 `MPI_Gather` (All-to-One Collect)
```c
int MPI_Gather(void *sendbuf, int sendcount, MPI_Datatype senddatatype,
               void *recvbuf, int recvcount, MPI_Datatype recvdatatype,
               int target, MPI_Comm comm);
```
* **What it does:** Every process (including `target`) sends `sendcount` items from `sendbuf` to `target`.
* `target` stores process $i$'s data in `recvbuf` starting at index **`i * sendcount`**.
* **Important:** `recvcount` is the number of items received **from each single process** (so `recvcount == sendcount`), *not* the total across all processes!

```
  Before:  P0:[A]   P1:[B]   P2:[C]   P3:[D]
             └───┬──────┴──────┴──────┘
                 ▼ MPI_Gather (target = 0)
  After:   P0:[A | B | C | D]
```

### 6.2 `MPI_Allgather` (All-to-All Collect)
```c
int MPI_Allgather(void *sendbuf, int sendcount, MPI_Datatype senddatatype,
                  void *recvbuf, int recvcount, MPI_Datatype recvdatatype,
                  MPI_Comm comm);
```
* Every process gathers the data from all processes into its own `recvbuf` (no `target`).

### 6.3 Vector Variants: `MPI_Gatherv` & `MPI_Allgatherv`
Used when different processes send **different numbers of elements**:
```c
int MPI_Gatherv(void *sendbuf, int sendcount, MPI_Datatype senddatatype,
                void *recvbuf, int *recvcounts, int *displs,
                MPI_Datatype recvdatatype, int target, MPI_Comm comm);
```
* `recvcounts[i]`: Exact number of elements sent by process $i$.
* `displs[i]`: Starting offset (displacement) inside `recvbuf` where process $i$'s data is placed.

---

## 7. Scatter (`MPI_Scatter` & `MPI_Scatterv`)

### 7.1 `MPI_Scatter` (One-to-All Split)
```c
int MPI_Scatter(void *sendbuf, int sendcount, MPI_Datatype senddatatype,
                void *recvbuf, int recvcount, MPI_Datatype recvdatatype,
                int source, MPI_Comm comm);
```
* **Opposite of Gather:** Process `source` splits its `sendbuf` into equal chunks of size `sendcount` and sends chunk $i$ (starting at `i * sendcount`) to process $i$'s `recvbuf`.

```
  Before:  P0:[A | B | C | D]
                 │
                 ▼ MPI_Scatter (source = 0)
  After:   P0:[A]   P1:[B]   P2:[C]   P3:[D]
```

### 7.2 Vector Variant: `MPI_Scatterv`
```c
int MPI_Scatterv(void *sendbuf, int *sendcounts, int *displs,
                 MPI_Datatype senddatatype, void *recvbuf, int recvcount,
                 MPI_Datatype recvdatatype, int source, MPI_Comm comm);
```
* Sends `sendcounts[i]` elements to process $i$, starting from `sendbuf[displs[i]]`. (By adjusting `displs`, you can even send **overlapping** chunks!)

---

## 8. All-to-All Personalized Communication (`MPI_Alltoall` & `MPI_Alltoallv`)

```c
int MPI_Alltoall(void *sendbuf, int sendcount, MPI_Datatype senddatatype,
                 void *recvbuf, int recvcount, MPI_Datatype recvdatatype,
                 MPI_Comm comm);
```
* **What it does:** Every process sends a **different** chunk of `sendcount` items to **every** other process:
  * Process $j$ sends `sendbuf[i * sendcount ...]` to process $i$.
  * Process $i$ stores data received from process $j$ into `recvbuf[j * recvcount ...]`.
* **`MPI_Alltoallv`:** Vector variant using `sendcounts[]`, `sdispls[]`, `recvcounts[]`, and `rdispls[]` for variable-sized personalized transfers.

---

## 9. Splitting Groups & Communicators

### 9.1 `MPI_Comm_split` (Arbitrary Subgroups)
```c
int MPI_Comm_split(MPI_Comm comm, int color, int key, MPI_Comm *newcomm);
```
A collective call that partitions `comm` into **disjoint subgroups**:
* **`color`:** All processes that pass the **same `color`** are placed into the same new communicator `newcomm`.
* **`key`:** Controls the **new rank ordering** inside that subgroup (smallest `key` gets rank `0`; ties are broken by original rank in `comm`).

---

### 9.2 `MPI_Cart_sub` (Splitting Cartesian Grids)
```c
int MPI_Cart_sub(MPI_Comm comm_cart, int *keep_dims, MPI_Comm *comm_subcart);
```
Slices a multi-dimensional Cartesian grid into **lower-dimensional sub-grids** (e.g., splitting a 2D grid into separate row or column communicators):
* **`keep_dims[i]`:** Set to `1` (true) to **keep** dimension $i$ in the sub-grid, or `0` (false) to slice along dimension $i$.
* **Example (3D grid of size $2 \times 4 \times 7$):**
  * `keep_dims = {1, 0, 1}` $\implies$ Creates **$4$** separate 2D sub-grids of size $2 \times 7$.
  * `keep_dims = {0, 0, 1}` $\implies$ Creates **$2 \times 4 = 8$** separate 1D sub-grids of size $7$.
* *(Each process receives only the `comm_subcart` for its own slice, and its new coordinate drops the discarded dimensions.)*
