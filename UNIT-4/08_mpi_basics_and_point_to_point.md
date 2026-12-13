# Unit 4 — Part 8: MPI (Message Passing Interface) Basics & Point-to-Point Communication

---

## 1. Why MPI?

Before MPI, every parallel computer vendor had its own proprietary message-passing library, making programs impossible to port across different machines. **MPI (Message Passing Interface)** was created to solve this by defining a **standard, portable library** (for C/C++ and Fortran) with fixed syntax and behavior across all major parallel hardware.

Even though MPI has over 125 functions, you can write complete parallel programs using just **6 core routines**:

| MPI Routine | Purpose |
|:---|:---|
| `MPI_Init` | Initializes the MPI environment. |
| `MPI_Finalize` | Cleans up and terminates the MPI environment. |
| `MPI_Comm_size` | Finds the total number of processes. |
| `MPI_Comm_rank` | Finds the ID (rank) of the calling process. |
| `MPI_Send` | Sends a message to another process. |
| `MPI_Recv` | Receives a message from another process. |

*(Every MPI C/C++ program must `#include <mpi.h>`. All MPI functions, types, and constants start with `MPI_`, and successful calls return `MPI_SUCCESS`.)*

---

## 2. Starting & Terminating MPI

```c
int MPI_Init(int *argc, char ***argv);
int MPI_Finalize(void);
```

* **`MPI_Init(&argc, &argv)`:**
  * Must be called **before** any other MPI routine (and only **once**).
  * MPI processes and removes any MPI-specific command-line flags from `argc`/`argv`, so you should parse your own command-line arguments *after* `MPI_Init`.
* **`MPI_Finalize()`:**
  * Must be called at the very end to clean up. **No** MPI routine (not even `MPI_Init`) may be called after `MPI_Finalize`.
* **Important Rule:** **Every** process must call both `MPI_Init` and `MPI_Finalize`, or behavior is undefined.

---

## 3. Communicators & Process Information

### 3.1 Communicators (`MPI_Comm`)
A **communicator** defines a **communication domain**—a group of processes allowed to send messages to one another.
* Keeping separate communicators prevents messages in one group from accidentally interfering with another group.
* **`MPI_COMM_WORLD`** is the default communicator created automatically when MPI starts—it contains **all** processes in your program.

### 3.2 Getting Size and Rank
```c
int MPI_Comm_size(MPI_Comm comm, int *size);
int MPI_Comm_rank(MPI_Comm comm, int *rank);
```
* **`MPI_Comm_size`:** Returns the total number of processes in `comm` (stored in `size`).
* **`MPI_Comm_rank`:** Returns the calling process's unique integer ID (**rank**), numbered from **`0` to `size - 1`**.

### 3.3 Example: MPI "Hello World"
```c
#include <stdio.h>
#include <mpi.h>

int main(int argc, char *argv[]) {
    int npes, myrank;

    MPI_Init(&argc, &argv);
    MPI_Comm_size(MPI_COMM_WORLD, &npes);
    MPI_Comm_rank(MPI_COMM_WORLD, &myrank);

    printf("From process %d out of %d, Hello World!\n", myrank, npes);

    MPI_Finalize();
    return 0;
}
```

---

## 4. Sending and Receiving Messages (`MPI_Send` & `MPI_Recv`)

```c
int MPI_Send(void *buf, int count, MPI_Datatype datatype,
             int dest, int tag, MPI_Comm comm);

int MPI_Recv(void *buf, int count, MPI_Datatype datatype,
             int source, int tag, MPI_Comm comm, MPI_Status *status);
```

### 4.1 Parameters Explained
* `buf`: Pointer to the memory buffer holding data to send or space to receive.
* `count`: **Number of elements** (NOT bytes!) of `datatype`. Using element counts makes MPI portable across 32-bit/64-bit machines where `int` or `long` byte sizes might differ.
* `datatype`: Type of each element in `buf`.
* `dest` / `source`: Rank of the destination or source process inside `comm`.
* `tag`: Integer label ($0$ to `MPI_TAG_UB`, at least $32,767$) used to distinguish different kinds of messages.
* `comm`: Communicator (e.g., `MPI_COMM_WORLD`).
* `status`: Output struct giving details about the received message.

---

### 4.2 MPI Datatypes
Every standard C datatype has a matching MPI datatype, **plus MPI provides two extra datatypes that do NOT exist in C**:

| MPI Datatype | C Equivalent | MPI Datatype | C Equivalent |
|:---|:---|:---|:---|
| `MPI_CHAR` | `signed char` | `MPI_UNSIGNED_CHAR` | `unsigned char` |
| `MPI_SHORT` | `signed short int` | `MPI_UNSIGNED_SHORT` | `unsigned short int` |
| `MPI_INT` | `signed int` | `MPI_UNSIGNED` | `unsigned int` |
| `MPI_LONG` | `signed long int` | `MPI_UNSIGNED_LONG` | `unsigned long int` |
| `MPI_FLOAT` | `float` | `MPI_DOUBLE` | `double` |
| `MPI_LONG_DOUBLE` | `long double` | | |
| **`MPI_BYTE`** | *(No C equivalent — raw 8-bit byte)* | **`MPI_PACKED`** | *(No C equivalent — non-contiguous packed data)* |

---

### 4.3 Wildcards, Overflow, and `MPI_Status`
* **Wildcards in `MPI_Recv`:**
  * `MPI_ANY_SOURCE`: Accept a message from *any* process in `comm`.
  * `MPI_ANY_TAG`: Accept a message with *any* tag.
* **Buffer Size Rule:** The received message length must be **$\le$ `count`**. If the incoming message is larger than `buf`, an overflow error (`MPI_ERR_TRUNCATE`) occurs.
* **`MPI_Status` Struct:** Useful when using wildcards—contains 3 fields:
  ```c
  status.MPI_SOURCE   // Rank of the process that actually sent the message
  status.MPI_TAG      // Tag of the received message
  status.MPI_ERROR    // Error code
  ```
* **Getting Exact Message Length:** `status` does not store the count directly; call:
  ```c
  int MPI_Get_count(MPI_Status *status, MPI_Datatype datatype, int *count);
  ```

---

## 5. Blocking Behavior, Safe Programs, and Deadlocks

* `MPI_Recv` is **always blocking** (returns only after the message is safely copied into `buf`).
* `MPI_Send` may be implemented in **two ways** depending on the MPI vendor/system:
  1. **Non-buffered:** Blocks until the matching `MPI_Recv` is posted and data is sent.
  2. **Buffered:** Copies data into a system buffer and returns immediately.
* In both cases, `buf` is safe to reuse once `MPI_Send` returns.
* **Safe MPI Program:** A program that runs correctly **regardless** of whether `MPI_Send` is buffered or non-buffered. (Best rule: **always assume `MPI_Send` blocks!**)

### 5.1 Deadlock Example 1: Out-of-Order Tags
```c
if (myrank == 0) {
    MPI_Send(a, 10, MPI_INT, 1, 1, MPI_COMM_WORLD);  // Sends tag 1 first
    MPI_Send(b, 10, MPI_INT, 1, 2, MPI_COMM_WORLD);
} else if (myrank == 1) {
    MPI_Recv(b, 10, MPI_INT, 0, 2, MPI_COMM_WORLD, &status);  // Waits for tag 2 first!
    MPI_Recv(a, 10, MPI_INT, 0, 1, MPI_COMM_WORLD, &status);
}
```
* **Why it's unsafe:** If `MPI_Send` is non-buffered, Rank 0 waits for Rank 1 to receive tag `1`, while Rank 1 waits for Rank 0 to send tag `2` $\rightarrow$ **Deadlock!**
* **Fix:** Match the `MPI_Send` and `MPI_Recv` order on both processes.

### 5.2 Deadlock Example 2: Circular Ring Exchange
If every process sends to `(myrank + 1) % npes` *first* and then receives from `(myrank - 1 + npes) % npes`:
```c
// UNSAFE: Deadlocks if MPI_Send is non-buffered!
MPI_Send(a, 10, MPI_INT, (myrank + 1) % npes, 1, MPI_COMM_WORLD);
MPI_Recv(b, 10, MPI_INT, (myrank - 1 + npes) % npes, 1, MPI_COMM_WORLD, &status);
```
* **Fix — Odd-Even Pairing:** Split processes into odd and even ranks so one sends while the other receives:
```c
if (myrank % 2 == 1) {
    MPI_Send(a, 10, MPI_INT, (myrank + 1) % npes, 1, MPI_COMM_WORLD);
    MPI_Recv(b, 10, MPI_INT, (myrank - 1 + npes) % npes, 1, MPI_COMM_WORLD, &status);
} else {
    MPI_Recv(b, 10, MPI_INT, (myrank - 1 + npes) % npes, 1, MPI_COMM_WORLD, &status);
    MPI_Send(a, 10, MPI_INT, (myrank + 1) % npes, 1, MPI_COMM_WORLD);
}
```

---

## 6. Simultaneous Send & Receive (`MPI_Sendrecv`)

Because ring/pair exchanges are so common, MPI provides a **deadlock-free** combined function:

### 6.1 `MPI_Sendrecv` (Disjoint Buffers)
```c
int MPI_Sendrecv(void *sendbuf, int sendcount, MPI_Datatype senddatatype, int dest, int sendtag,
                 void *recvbuf, int recvcount, MPI_Datatype recvdatatype, int source, int recvtag,
                 MPI_Comm comm, MPI_Status *status);
```
* Sends and receives **simultaneously** without circular deadlocks.
* `sendbuf` and `recvbuf` must be **separate (disjoint)** memory buffers.

### 6.2 `MPI_Sendrecv_replace` (Single In-Place Buffer)
```c
int MPI_Sendrecv_replace(void *buf, int count, MPI_Datatype datatype,
                         int dest, int sendtag, int source, int recvtag,
                         MPI_Comm comm, MPI_Status *status);
```
* Uses a **single buffer `buf`**: the incoming data **replaces** the outgoing data in place, saving memory and extra buffer copies. (Send and receive must use the same `datatype`.)
