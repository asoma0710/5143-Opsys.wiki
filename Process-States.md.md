# <img src="https://img.icons8.com/color/48/000000/state-transition.png" height="30"/> **Process States**

A process goes through various states during its lifecycle. These states help the operating system manage process scheduling, execution, and resource allocation efficiently.

---

## 🔄 **What are Process States?**

Process states represent the status of a process at a given moment. The operating system transitions processes between states based on system conditions and resource availability.

---

## 🛠 **Key Process States**

### 1. **New**
- **Description**: The process is being created.
- **Action**: Resources are being allocated.
- **Example**: A user opens a new application.

### 2. **Ready**
- **Description**: The process is ready to execute and waiting for CPU allocation.
- **Action**: The process is placed in the ready queue.
- **Example**: An application is loaded but not yet running.

### 3. **Running**
- **Description**: The process is being executed by the CPU.
- **Action**: Instructions are executed, and the program performs tasks.
- **Example**: A user’s word processor actively processing input.

### 4. **Waiting**
- **Description**: The process is waiting for an event (e.g., I/O operation) to complete.
- **Action**: The process is moved to a waiting queue.
- **Example**: A process waiting for a file to be read.

### 5. **Terminated**
- **Description**: The process has completed its execution.
- **Action**: Resources are released.
- **Example**: A user closes an application.

---

## 🎥 **Visualizing Process State Transitions**

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready
    Ready --> Running
    Running --> Terminated
    Running --> Waiting
    Waiting --> Ready
```

---

## 📜 **Transitions Between States**

### **Key Transitions**:
| **Transition**               | **Description**                                    |
|------------------------------|---------------------------------------------------|
| **New → Ready**              | Process creation complete, ready for execution.  |
| **Ready → Running**          | CPU scheduler selects the process for execution. |
| **Running → Waiting**        | Process requests I/O or an event.                |
| **Waiting → Ready**          | Event completes, process re-enters ready queue.  |
| **Running → Terminated**     | Process finishes execution.                      |

---

## 🔍 **Why Process States Matter?**

- **Efficient Scheduling**: The OS uses process states to decide which process gets CPU time.
- **Resource Management**: Prevents resource conflicts by managing transitions.
- **Error Handling**: Helps in diagnosing and resolving system issues.

---

Ready to learn more? Continue to **[Context Switching](Context-Switching.md)**!
