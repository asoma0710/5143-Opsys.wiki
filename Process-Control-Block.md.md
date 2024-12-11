
# <img src="https://img.icons8.com/color/48/000000/system-task.png" height="30"/> **Process Control Block (PCB)**

The **Process Control Block (PCB)** is a critical data structure used by operating systems to manage and track processes. It stores all essential information about a process, enabling efficient scheduling and execution.

---

## 📋 **What is a PCB?**

- **Definition**: The PCB is a data structure maintained by the operating system for each process.
- **Purpose**: Tracks process-specific details to ensure proper execution and resource allocation.

---

## 🛠 **Key Components of a PCB**

### 1. **Process Identification**
- **Process ID (PID)**: A unique identifier for the process.
- **Parent Process ID (PPID)**: Identifies the parent process.

### 2. **Process State**
- Tracks whether the process is **New**, **Ready**, **Running**, **Waiting**, or **Terminated**.

### 3. **Program Counter**
- Stores the address of the next instruction to execute.

### 4. **CPU Registers**
- Saves the current values of the process's CPU registers for context switching.

### 5. **Memory Management Information**
- **Base and Limit Registers**: Define the memory allocated to the process.
- **Page Tables**: Manage virtual memory.

### 6. **I/O Information**
- Tracks files and devices associated with the process.

### 7. **Scheduling Information**
- **Priority**: Determines the process’s importance.
- **Scheduling Queues**: Indicates the queue where the process resides.

### 8. **Accounting Information**
- Tracks CPU usage, execution time, and other statistics.

---

## 🎥 **Visualizing a PCB**

```mermaid
graph TD
    A[Process Control Block] -->|Stores| B[Process ID (PID)]
    A --> C[Process State]
    A --> D[Program Counter]
    A --> E[CPU Registers]
    A --> F[Memory Information]
    A --> G[Scheduling Info]
    A --> H[I/O Info]
    A --> I[Accounting Info]
```

---

## 🔄 **How the PCB Works**

1. **Process Creation**:
   - A PCB is created when a new process is initialized.

2. **Context Switching**:
   - The PCB saves the process’s state, allowing the OS to switch between processes efficiently.

3. **Process Termination**:
   - The PCB is removed, and resources are released when the process ends.

```mermaid
sequenceDiagram
    participant OS
    participant PCB
    participant Process
    OS ->> PCB: Create PCB
    Process ->> PCB: Update State
    OS ->> PCB: Save State During Context Switch
    OS ->> PCB: Delete PCB on Termination
```

---

## 📜 **Importance of PCB**

- **Efficient Process Management**: Allows the OS to manage multiple processes effectively.
- **Context Switching**: Enables the OS to pause and resume processes seamlessly.
- **Resource Allocation**: Tracks resources assigned to each process.

---

Continue to learn about **[Context Switching](Context-Switching.md)** for a deeper understanding of how the OS manages multiple processes!
