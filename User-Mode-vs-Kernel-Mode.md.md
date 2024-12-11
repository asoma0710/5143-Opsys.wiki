# <img src="https://img.icons8.com/color/48/000000/split.png" height="30"/> **User Mode vs Kernel Mode**

Understanding the distinction between **User Mode** and **Kernel Mode** is fundamental to grasping how operating systems manage processes and resources securely and efficiently. These two modes define the level of access a program has to the system's hardware and resources.

---

## 🕵️ **What is User Mode?**

- **Definition**: A restricted execution mode in which applications run without direct access to hardware or critical system resources.
- **Purpose**: Protect the system from malicious or accidental interference by user programs.

### **Characteristics of User Mode:**
| **Aspect**          | **Details**                                         |
|---------------------|-----------------------------------------------------|
| **Access Level**    | Limited (No direct hardware access).                |
| **Execution Scope** | Applications and user-level processes.              |
| **Crash Impact**    | Affects only the process; system remains unaffected. |
| **Examples**        | Text editors, web browsers, user applications.      |

---

## 🛡️ **What is Kernel Mode?**

- **Definition**: A privileged execution mode where the operating system kernel operates, allowing unrestricted access to hardware and system resources.
- **Purpose**: Provide essential services such as process management, memory management, and device control.

### **Characteristics of Kernel Mode:**
| **Aspect**          | **Details**                                         |
|---------------------|-----------------------------------------------------|
| **Access Level**    | Full access to hardware and critical resources.      |
| **Execution Scope** | Kernel processes and system-level tasks.            |
| **Crash Impact**    | Can crash the entire system if errors occur.         |
| **Examples**        | System calls, interrupt handling, device drivers.   |

---

## 🔄 **How Modes Switch During Execution**

A computer operates in **User Mode** by default, switching to **Kernel Mode** only when a privileged operation is required. This transition is achieved through **system calls** or **interrupts**.

```mermaid
graph TD
A[User Application] -->|System Call| B[Kernel Mode]
B -->|Return Result| A
```

### Example: Opening a File
1. The application (running in **User Mode**) requests the file using a system call.
2. The operating system kernel switches to **Kernel Mode** to access the file system.
3. Once the file is retrieved, the system switches back to **User Mode**.

---

## 🚦 **Comparison of User Mode vs Kernel Mode**

| **Aspect**        | **User Mode**                      | **Kernel Mode**                   |
|-------------------|------------------------------------|-----------------------------------|
| **Access Level**  | Restricted                         | Full                              |
| **Execution**     | Applications                      | Kernel-level tasks               |
| **Crash Impact**  | Limited to application             | System-wide crash possible       |
| **Privileges**    | No direct hardware interaction     | Full hardware interaction        |

```mermaid
stateDiagram-v2
    [*] --> UserMode: Start in User Mode
    UserMode --> KernelMode: System Call or Interrupt
    KernelMode --> UserMode: Task Completed
```

---

## 💡 **Why Have Two Modes?**

### **Advantages of User Mode:**
- Protects critical resources.
- Ensures system stability by isolating applications.

### **Advantages of Kernel Mode:**
- Provides complete control over hardware.
- Enables efficient resource management and multitasking.

---

## 🛠 **How Operating Systems Use Modes**

- **Windows**: Uses **Ring 0** for Kernel Mode and **Ring 3** for User Mode.
- **Linux**: Implements similar rings for access control.
- **macOS**: Leverages Kernel Mode for core operations and User Mode for applications.

---

Ready to explore deeper? Continue to **[Bootstrapping Process](Bootstrapping-Process.md)**!
