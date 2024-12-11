# <img src="https://img.icons8.com/color/48/000000/process.png" height="30"/> **Processes and Threads**

Processes and threads are fundamental concepts in operating systems. They define how tasks are executed and managed, enabling efficient multitasking and resource allocation.

---

## 📄 **What is a Process?**

A **process** is an instance of a program in execution. It contains the program code, data, and system resources required for its operation.

### **Characteristics of a Process**:
| **Aspect**            | **Details**                                      |
|-----------------------|-------------------------------------------------|
| **Program Counter**   | Tracks the address of the next instruction.     |
| **Memory**            | Includes code, data, stack, and heap segments.  |
| **State**             | Ready, Running, Waiting, Terminated, etc.       |

---

## 🧵 **What is a Thread?**

A **thread** is the smallest unit of execution within a process. A process can have multiple threads, sharing the same resources but executing independently.

### **Characteristics of a Thread**:
| **Aspect**            | **Details**                                     |
|-----------------------|-------------------------------------------------|
| **Shared Resources**  | Threads share code, data, and open files.       |
| **Independent Stack** | Each thread has its own stack.                  |
| **Faster Context Switch** | Switching between threads is quicker than processes. |

---

## 🔄 **Process vs. Thread**

| **Aspect**          | **Process**                       | **Thread**                          |
|---------------------|-----------------------------------|-------------------------------------|
| **Execution**       | Independent                       | Dependent on parent process         |
| **Resource Sharing**| Separate memory and resources     | Shared memory and resources         |
| **Overhead**        | Higher                            | Lower                               |
| **Context Switching**| Slower                           | Faster                              |

```mermaid
graph LR
A[Process] -->|Contains| B[Threads]
B --> T1[Thread 1]
B --> T2[Thread 2]
```

---

## 🛠 **How Processes and Threads Work Together**

- A single process can have multiple threads executing different parts of the program concurrently.
- Threads within the same process share the same memory space, enabling faster communication.
- Processes enable isolation, while threads enhance efficiency.

### Example: Web Browser
- **Process**: One process for rendering the webpage.
- **Threads**: Multiple threads for rendering, downloading, and user input.

---

## 📜 **States of a Process**

1. **New**: Process is being created.
2. **Ready**: Process is waiting to be executed.
3. **Running**: Process is being executed.
4. **Waiting**: Process is waiting for an event (e.g., I/O operation).
5. **Terminated**: Process has finished execution.

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready
    Ready --> Running
    Running --> Waiting
    Waiting --> Ready
    Running --> Terminated
```

---

## 🔍 **Why Use Threads?**

- **Efficiency**: Threads require fewer resources than processes.
- **Concurrency**: Threads enable simultaneous execution of tasks.
- **Scalability**: Multithreaded applications perform better on multicore processors.

---

Ready to explore more? Dive into the next section on **[Process States](Process-States.md)**!
