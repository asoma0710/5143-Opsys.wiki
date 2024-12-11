# <img src="https://img.icons8.com/color/48/000000/synchronize.png" height="30"/> **Semaphores and Mutexes**

**Semaphores** and **Mutexes** are key synchronization tools used to manage concurrent processes or threads in an operating system, ensuring proper access to shared resources.

---

## 🔑 **What is a Semaphore?**

- A **semaphore** is an integer variable used for signaling between processes.
- It is often used to control access to a finite number of resources.

### 🛠️ **Types of Semaphores**
1. **Counting Semaphore**:
   - Value can range over an unrestricted domain.
   - Useful for managing a pool of resources (e.g., printers).
2. **Binary Semaphore**:
   - Value is either 0 or 1.
   - Functions like a mutex.

### 💡 **Semaphore Operations**
1. **Wait (P)**:
   - Decreases the semaphore value.
   - Blocks the process if the value is less than 0.
2. **Signal (V)**:
   - Increases the semaphore value.
   - Wakes up a blocked process if one exists.

---

## 🔐 **What is a Mutex?**

- A **mutex (mutual exclusion)** is a lock that allows only one thread or process to access a critical section.
- It is simpler than a semaphore and always binary (locked/unlocked).

---

## 📊 **Difference Between Semaphore and Mutex**

| **Aspect**       | **Semaphore**                  | **Mutex**                      |
|------------------|-------------------------------|--------------------------------|
| **Ownership**    | Not owned by a specific thread | Owned by the locking thread    |
| **Type**         | Can be counting or binary      | Always binary                  |
| **Usage**        | Synchronization between threads | Mutual exclusion in critical sections |

---

## 💡 **Example**

### Semaphore Example:
```python
semaphore = Semaphore(3)  # Maximum of 3 processes can access

def process_task():
    semaphore.acquire()   # Wait (P)
    # Critical section
    semaphore.release()   # Signal (V)
