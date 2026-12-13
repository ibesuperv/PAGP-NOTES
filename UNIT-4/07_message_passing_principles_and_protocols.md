# Unit 4 — Part 7: Principles of Message-Passing Programming & Send/Receive Protocols

---

## 1. Principles of Message-Passing Programming

Message passing is one of the oldest and most widely used ways to program parallel computers (like clusters of workstations and distributed-memory supercomputers) because it requires minimal special hardware.

It is defined by **two main properties**:

### 1.1 Partitioned Address Space
The system consists of $p$ processes, where **each process has its own private, exclusive memory**. No process can directly read or write another process's memory.

This has two major consequences:
1. **Explicit Data Placement:** Every piece of data must be explicitly assigned to one process's memory. While this takes extra effort, it naturally encourages **data locality** (fast local memory access on NUMA/cluster machines).
2. **Explicit Two-Way Cooperation:** Every interaction (even a read-only access) requires **both** processes to participate—the owner must explicitly `send` the data, and the requester must explicitly `receive` it.
   * *Drawback:* Dynamic or irregular communication patterns become complex to code.
   * *Benefit:* Forces the programmer to stay aware of communication costs and design algorithms that minimize data transfers.

### 1.2 Explicit Parallelization
The programmer—not the compiler—is responsible for breaking the problem into parallel tasks and coding all communication. It takes more effort, but well-written message-passing programs achieve **very high performance** and scale to **thousands of processes**.

---

### 1.3 Structure of Message-Passing Programs

* **Asynchronous vs. Loosely Synchronous:**
  * **Asynchronous:** All processes run independently at their own speed and communicate whenever needed. Maximum flexibility, but hard to debug (non-deterministic race conditions).
  * **Loosely Synchronous:** Processes run **asynchronously** during computation phases, but **synchronize** together at communication points. Much easier to understand and debug; most parallel algorithms use this style.
* **SPMD (Single Program, Multiple Data):**
  * Writing a completely different program for each of the $p$ processes is unmanageable.
  * Instead, almost all message-passing programs use **SPMD**: every process runs the **exact same program code**, using its process ID (rank) to decide which data to work on (except perhaps one "root" process doing I/O).
  * *(Note: SPMD does not mean lock-step execution—different processes can still take different `if/else` branches.)*

---

## 2. The Building Blocks: `send` and `receive`

All communication happens through two basic operations:
```c
send(void *sendbuf, int nelems, int dest)
receive(void *recvbuf, int nelems, int source)
```
* `sendbuf` / `recvbuf`: Pointer to the memory buffer holding data to send or receive.
* `nelems`: Number of data items to transfer.
* `dest` / `source`: ID of the destination or source process.

### 2.1 The Semantic Safety Problem
Consider this simple code where $P_0$ sends `a = 100` to $P_1$, and immediately changes `a = 0`:
```c
// Process P0                     // Process P1
a = 100;                          receive(&a, 1, 0);
send(&a, 1, 1);                   printf("%d\n", a);   // MUST print 100!
a = 0;
```
* **Rule:** $P_1$ **must** receive `100` (the value at the time `send` was called), **not** `0`.
* **Hardware Trap:** Modern machines use **DMA** (Direct Memory Access) and network cards to transfer data asynchronously in the background. If `send()` simply starts the DMA transfer and returns immediately before the copy finishes, $P_0$ might overwrite `a = 0` while the hardware is still reading `a`, causing $P_1$ to print `0`!

To handle this trade-off between **safety** and **speed**, message-passing supports **four combinations** of protocols:

```
                   SEND / RECEIVE PROTOCOLS
                              │
           ┌──────────────────┴──────────────────┐
           ▼                                     ▼
       BLOCKING                            NON-BLOCKING
  (Safe to modify buffer               (Returns immediately;
     upon return)                      programmer checks status)
           │                                     │
     ┌─────┴─────┐                         ┌─────┴─────┐
     ▼           ▼                         ▼           ▼
Non-Buffered  Buffered                 Non-Buffered  Buffered
```

![Figure 6.3: Space of possible protocols for send and receive operations](./images/fig_6_3_protocol_space.png)

---

## 3. Blocking Message-Passing Operations

A **blocking** `send` does not return until it is **semantically safe** for the sender to overwrite `sendbuf` without corrupting the message. (Similarly, a blocking `receive` does not return until the received data is safely stored in `recvbuf`.)

### 3.1 Blocking Non-Buffered Send / Receive (Handshake)
No temporary system buffers are used. Both sender and receiver must meet via a **handshake**:
1. Sender reaches `send` and sends a *"ready to send"* request to the receiver.
2. Receiver reaches `receive` and sends back an *"ok, ready"* reply.
3. Data transfers directly from `sendbuf` to `recvbuf`, and both return.

```
Case (a): Send posted early           Case (b): Posted at same time       Case (c): Receive posted early
  P0 (Sender)    P1 (Receiver)          P0             P1                 P0             P1
      │                │                 │              │                  │              │
   [send] ──req──►     │              [send] ──req──► [recv]               │           [recv]
   (IDLE)              │                 │   ◄──ack──   │                  │           (IDLE)
   (IDLE)           [recv]               │──data transfer─►             [send] ──req──►   │
      │   ◄──ack──     │                 │              │                  │   ◄──ack──   │
      │──data transfer─►              (done)         (done)                │──data transfer─►
```

![Figure 6.1: Handshake for a blocking non-buffered send/receive operation](./images/fig_6_1_blocking_nonbuffered_handshake.png)

* **Drawback 1 — Idling Overhead:** If one process arrives early (Cases `a` and `c`), it sits completely idle waiting for the other process.
* **Drawback 2 — Easy Deadlocks:** If two processes both call blocking `send` before `receive`, **both wait forever**:
  ```c
  // Process P0                 // Process P1
  send(&a, 1, 1);               send(&a, 1, 0);     // DEADLOCK! Both wait for a recv!
  receive(&b, 1, 1);            receive(&b, 1, 0);
  ```
  *Fix:* Swap the order on one process (`receive` first on $P_1$, `send` first on $P_0$).

---

### 3.2 Blocking Buffered Send / Receive
Uses pre-allocated system **buffers** so the sender does not have to wait for the receiver:
* **With Communication Hardware (DMA):** `send` copies the message into the sender's system buffer and **returns immediately** (no sender idle time!). The hardware sends it to the receiver's buffer in the background. When the receiver calls `receive`, it copies the data from its receive buffer into `recvbuf`.
* **Without Communication Hardware:** Sender interrupts the receiver to deposit the message directly into the receiver's buffer; later, `receive` copies it into `recvbuf`.

* **Trade-offs:**
  * Removes idling when sends and receives happen at different times.
  * Adds **buffer copying overhead** (so if sends/receives happen at the exact same time, non-buffered can be faster).
  * **Finite Buffer Overflow:** If a fast producer sends 1,000 messages before a slow consumer receives them, the buffer fills up and the sender is forced to **block** until space frees up.
  * **Deadlocks can still happen:** Because `receive` is always blocking, if both processes call `receive` before `send`, both wait forever!
    ```c
    // Process P0                 // Process P1
    receive(&a, 1, 1);            receive(&a, 1, 0);  // DEADLOCK! Nobody sent anything!
    send(&b, 1, 1);               send(&b, 1, 0);
    ```

---

## 4. Non-Blocking Message-Passing Operations

To squeeze out maximum performance, **non-blocking** operations return to the program **immediately**, *before* it is safe to modify the data buffer.

* **How it works:**
  1. Call non-blocking `send` or `receive` $\rightarrow$ returns right away.
  2. Do **useful computation** that does *not* touch `sendbuf` (or `recvbuf`) while the message transfers in the background!
  3. Call a **check-status / wait** operation later to confirm the transfer is finished before touching the buffer.

* **Non-Buffered Non-Blocking:**
  * Sender posts a pending send and immediately continues computing. When the receiver posts `receive`, the transfer runs (ideally handled by DMA hardware so CPU time is almost completely overlapped!).
* **Buffered Non-Blocking:**
  * Sender starts a DMA copy into a system buffer and returns immediately. Once the DMA finishes, the user buffer is safe again—reducing the time window where the buffer is unsafe to touch.

![Figure 6.4: Non-blocking non-buffered send and receive operations](./images/fig_6_4_nonblocking_nonbuffered.png)

### Summary Comparison: Blocking vs. Non-Blocking

| Protocol Type | When `send`/`recv` Returns | Risk of Buffer Corruption | Main Advantage | Main Disadvantage |
|:---|:---|:---|:---|:---|
| **Blocking Non-Buffered** | After handshake + transfer complete | None | Zero buffer memory/copy overhead | High idle time & easy deadlocks |
| **Blocking Buffered** | After copying to system buffer (`send`) | None | Eliminates sender idle time | Buffer copy cost & finite buffer overflow |
| **Non-Blocking (Buffered / Non-Buffered)** | **Immediately** (before transfer finishes) | **Yes** (if user edits buffer before `wait`) | Overlaps communication with computation | Harder to code; must track status/`wait` |
