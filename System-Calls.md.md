# <img src="https://img.icons8.com/color/48/000000/console.png" height="30"/> **System Calls**

**System Calls** are the interface between user programs and the operating system. They provide a way for programs to request services such as file manipulation, process control, or memory management from the OS.

---

## 🔄 **How System Calls Work**

1. **User Mode to Kernel Mode Transition**:
   - When a program makes a system call, the CPU switches from user mode to kernel mode.
2. **Execution in Kernel Mode**:
   - The OS executes the requested service in kernel mode, where it has full access to hardware and system resources.
3. **Return to User Mode**:
   - Once the service is completed, the CPU switches back to user mode.

---

## 📜 **Categories of System Calls**

### **1. Process Control**
- Examples:
  - `fork()`: Creates a new process.
  - `exec()`: Executes a new program.
  - `exit()`: Terminates a process.

### **2. File Management**
- Examples:
  - `open()`: Opens a file.
  - `read()`: Reads data from a file.
  - `write()`: Writes data to a file.
  - `close()`: Closes a file.

### **3. Device Management**
- Examples:
  - `ioctl()`: Controls device behavior.
  - `read()`: Reads data from a device.
  - `write()`: Writes data to a device.

### **4. Information Maintenance**
- Examples:
  - `getpid()`: Retrieves the process ID.
  - `getuid()`: Retrieves the user ID.
  - `gettimeofday()`: Retrieves the current time.

### **5. Communication**
- Examples:
  - `pipe()`: Creates an inter-process communication channel.
  - `send()`: Sends data over a network socket.
  - `recv()`: Receives data over a network socket.

---

## 🌟 **Advantages of System Calls**

1. **Resource Access**:
   - Provides programs access to system resources in a controlled manner.
2. **Abstraction**:
   - Hides hardware complexities from user programs.
3. **Security**:
   - Ensures that programs can only perform authorized operations.

---

## ❌ **Challenges in System Calls**

1. **Overhead**:
   - Frequent transitions between user mode and kernel mode can reduce performance.
2. **Complexity**:
   - Debugging system calls can be difficult due to their low-level nature.

---

## 🛠️ **Applications of System Calls**

| **Use Case**              | **Example**                          |
|---------------------------|--------------------------------------|
| Process Creation          | OS shell creating a new process     |
| File Operations           | Editing files in a text editor      |
| Networking                | Web servers handling HTTP requests  |
| Inter-Process Communication | Chat applications using sockets    |

---

## 🖼️ **Visual Representation**

```mermaid
graph TD
A[User Program] -->|Makes System Call| B[System Call Interface]
B -->|Switch to Kernel Mode| C[Operating System Kernel]
C -->|Performs Task| D[Hardware or Resource]
D -->|Return Response| A
```

---

## 📖 **Explore More**
- **[Kernel](Kernel-and-System-Calls.md)**
- **[Process Management](Processes-and-Threads.md)**
