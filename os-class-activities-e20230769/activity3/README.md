# Class Activity 3 — Socket Communication & Multithreading

- **Student Name:** HAO Ratha
- **Student ID:** e20230769
- **Group** I4-GIC-A

---

## Task 1: TCP Socket Communication (C)

### Compilation & Execution

![Socket exchange](screenshots/task1_socket_exchange.png)

### Answers

1. **Role of `bind()` / Why client doesn't call it:**
   > `bind()` attaches the server socket to a known IP address and port (8080), so clients know where to connect. The client doesn't need a fixed port, because the kernel gives it a free temporary port when it calls `connect()`.

2. **What `accept()` returns:**
   > A new file descriptor for the connection with one client. The original server socket only listens, while the new one sends and receives data.

3. **Starting client before server:**
   > Nothing is listening on the port, so `connect()` fails with `connect: Connection refused`.

4. **What `htons()` does:**
   > It converts a 16-bit number from host byte order to network byte order (big-endian). x86 is little-endian, so without it port 8080 (0x1F90) would be read as 36895 (0x901F).

5. **Socket call sequence diagram:**

```text
SERVER                                CLIENT
socket()
bind()
listen()
accept()  (waits)                     socket()
   |        <--- TCP handshake --->   connect()
read()      <-------- message ------  send()
send()      -------- response ----->  read()
close()                               close()
```

---

## Task 2: POSIX Threads (C)

### Output — Without Mutex (Race Condition) and With Mutex (Correct)

![Threads output](screenshots/task2_threads_output.png)

### Answers

1. **What is a race condition?**
   > It happens when the result depends on the timing of threads that use shared data without synchronization. `shared_counter++` is three steps (read, add, write), so two threads can overwrite each other's updates and increments are lost. It may not happen on every run.

2. **What does `pthread_mutex_lock()` do?**
   > It locks the mutex, and any other thread that tries to lock it must wait. Only one thread at a time can update the counter
, so no increment is lost.

3. **Removing `pthread_join()`:**
   > The main thread no longer waits for the workers. It may print the result before they finish, giving a wrong counter, and unfinished threads are killed when the process exits. Thread IDs may print as garbage because the argument points to `main`'s stack.

4. **Thread vs Process:**
   > A process has its own address space. Threads run inside a process and share its code, global data, heap, open files and signal handlers. Each thread has its own thread ID, registers, program counter, stack and signal mask.

---

## Task 3: Java Multithreading

### ThreadDemo, RunnableDemo and PoolDemo Output

![Java threading](screenshots/task3_java_output.png)

### Answers

1. **Thread vs Runnable:**
   > Extending `Thread` makes the class itself a thread. `Runnable` only defines the task, which is given to a thread or pool. `Runnable` is usually preferred, because Java allows only one superclass and it keeps the task separate from the thread.

2. **Pool size limiting concurrency:**
   > `newFixedThreadPool(2)` creates only two worker threads. The other four tasks wait in a queue until a worker is free.

3. **`thread.join()` in Java:**
   > It makes the calling thread wait for another thread to finish. Without it, `ThreadDemo` prints "all threads finished" while the workers are still running. The JVM still waits for them before exiting.

4. **ExecutorService advantages:**
   > It reuses threads, limits how many run at once, queues extra tasks, returns results through `Future` and shuts down cleanly.

---

## Task 4: Observing Threads

The output below is from a test environment with 1 CPU core. Replace it with your own.

### Linux — `ps -eLf` Output

```text
root  739  497  739  0  5  02:29 ?  00:00:00 ./threads_observe
root  739  497  741  0  5  02:29 ?  00:00:00 ./threads_observe
root  739  497  742  0  5  02:29 ?  00:00:00 ./threads_observe
root  739  497  743  0  5  02:29 ?  00:00:00 ./threads_observe
root  739  497  744  0  5  02:29 ?  00:00:00 ./threads_observe
```

### Linux — htop Thread View

![htop threads](screenshots/task4_htop_threads.png)

### Linux — htop Kernel Threads (tree view, `kthreadd`)

![htop kernel threads](screenshots/task4_htop_kernel_threads.png)

### Linux — Kernel Threads (commands)

![kernel threads](screenshots/task4_kernel_threads.png)

```text
$ ps -L -o pid,lwp,nlwp,psr,stat,comm -p 739
  PID   LWP NLWP PSR STAT COMMAND
  739   739    5   0 Sl   threads_observe
  739   741    5   0 Sl   threads_observe
  739   742    5   0 Sl   threads_observe
  739   743    5   0 Sl   threads_observe
  739   744    5   0 Sl   threads_observe

$ ps --ppid 2 -o pid,ppid,psr,comm   (selected lines)
    3     2   0 pool_workqueue_release
    9     2   0 kworker/0:0-events
   14     2   0 ksoftirqd/0
   15     2   0 rcu_preempt
```

### Windows — Task Manager

![Task Manager threads](screenshots/task4_taskmanager_threads.png)

### Answers

1. **LWP column meaning:**
   > LWP (Light Weight Process) is the kernel's thread ID. Threads of one process share the PID but have different LWPs.

2. **/proc/PID/task/ count:**
   > 5 entries (739, 741, 742, 743, 744), matching 1 main thread and 4 workers.

3. **Extra Java threads:**
   > Besides the main thread and 3 workers, the JVM creates garbage collector, JIT compiler, VM, Reference Handler, Finalizer and Signal Dispatcher threads, among others. Task Manager showed [fill in] threads.

4. **Linux vs Windows thread viewing:**
   > Linux (`ps`, `/proc`) gives more detail, including each thread's ID, state and CPU core. The Task Manager Details tab shows only the number of threads.

5. **kthreadd and three kernel threads:**
   > `kthreadd` (PID 2) is the kernel thread that creates other kernel threads. Three of its children are `ksoftirqd/0`, `rcu_preempt` and `kworker/0:0-events`. Their parent PID is 2, they have no user address space, and `ps -ef` shows them in square brackets.

6. **TID equal to PID, NLWP and cores:**
   > The main thread's ID equals the PID (739). NLWP is 5. All threads ran on core 0.

7. **`H` and `K` in htop:**
   > `H` shows or hides user threads, so without it you may not see the individual workers. `K` shows or hides kernel threads, so without it you may not see `kthreadd` and its children.

---

## Reflection

> The most interesting part was that the race condition did not appear on every run, even though the code was wrong. This shows that testing alone cannot prove a multithreaded program is safe. Seeing each thread with its own ID showed me that the Linux kernel schedules threads individually. Sockets showed how two separate processes can communicate by following the right order of calls.
