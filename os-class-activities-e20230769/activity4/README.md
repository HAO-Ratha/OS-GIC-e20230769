# Class Activity 4 — Shared File API

- **Student Name:** [HAO Ratha]
- **Student ID:** [e20230769]
- **Partner Name:** [ubuntu 20]
- **Partner Student ID:** [...]
- **Server Machine Owner:** [ratha]
- **Server IP Address:** [172.29.89.85]

---

## Task 1: C++ Before Mutex

![C++ before mutex](screenshots/cpp_before_mutex.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 2
- **What happened:** The server handled each client in its own thread. The threads read the old score (0) before any of them wrote the new one, so they all wrote 1 and the other updates were lost.

---

## Task 2: C++ After Mutex

![C++ after mutex](screenshots/cpp_after_mutex.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 20
- **What changed after adding mutex:** Only one thread at a time can read, increase and write the score. Other threads wait, so no update is lost.

---

## Task 3: Java Before Synchronized

![Java before synchronized](screenshots/java_before_synchronized.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 4
- **What happened:** As in C++, several threads read the same old value during the 200 ms delay and overwrote each other's result.

---

## Task 4: Java After Synchronized

![Java after synchronized](screenshots/java_after_synchronized.png)

- **Expected score after 20 total client requests:** 20
- **Actual score:** 20
- **What changed after adding synchronized:** `updateScore` now runs in one thread at a time, so each update starts from the latest value.

---

## Questions

1. **Why should clients send requests to the server instead of writing the file directly?**
   > The server is the single point that controls the file. It can apply synchronization and checks in one place, and clients do not need access to the file.

2. **Why does the server still have a race condition before mutex or `synchronized`?**
   > It creates one thread per client. These threads share the file, and their read, increment and write steps can overlap.

3. **In the C++ fixed version, what does `std::lock_guard<std::mutex>` protect?**
   > The critical section in `update_score`: reading the file, increasing the score and writing it back. It locks `file_mutex` and unlocks it automatically when the function ends.

4. **In the Java fixed version, what does `synchronized` protect?**
   > The whole `updateScore` method. Because the method is static, the lock belongs to the `ScoreServerSync` class, so only one thread in this server can run it at a time.

5. **Why is the final score expected to be 20?**
   > There are 10 requests from Student A and 10 from Student B. Each adds 1 to a starting score of 0, and with synchronization none is lost.

6. **What could happen if two separate servers update the same file at the same time?**
   > Updates could be lost or the file read while half written. A mutex or `synchronized` only works inside one process, so a shared lock such as a file lock (`flock` in C++, `FileLock` in Java) or a single server would be needed.

---

## Reflection

Both fixes follow the same idea: only one thread may run the critical section at a time. C++ uses a mutex object with `std::lock_guard`, while Java builds the lock into the language with `synchronized`. This activity showed me that having a server is not enough to protect a shared resource if the server itself uses many threads.
