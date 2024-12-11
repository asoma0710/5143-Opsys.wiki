# <img src="https://img.icons8.com/color/48/000000/alarm.png" height="30"/> **Interrupts**

Interrupts are signals sent to the CPU by hardware or software to indicate that an immediate action is required. They enable efficient management of processes by allowing the CPU to respond to high-priority events without polling devices continuously.

---

## 🔄 **How Interrupts Work**

1. **Signal Generation**:
   - Hardware devices or software generate an interrupt signal.
2. **Interrupt Handler Invocation**:
   - The CPU pauses its current task and executes the corresponding interrupt handler (ISR - Interrupt Service Routine).
3. **Task Resumption**:
   - After the ISR completes, the CPU resumes its previous task.

---

## 📜 **Types of Interrupts**

### **1. Hardware Interrupts**
- Triggered by hardware devices (e.g., keyboard, mouse, disk).
- Example: A keyboard interrupt when a key is pressed.

### **2. Software Interrupts**
- Triggered by programs or the operating system.
- Example: A system call (e.g., `read()`, `write()`).

### **3. Exceptions**
- Triggered by errors or special conditions during program execution.
- Example: Divide-by-zero or invalid memory access.

---

## 🌟 **Importance of Interrupts**

1. **Efficiency**:
   - Reduces CPU idle time by eliminating the need for continuous polling.
2. **Responsiveness**:
   - Ensures timely response to critical events.
3. **Concurrency**:
   - Enables the system to manage multiple tasks simultaneously.

---

## ⚙️ **Interrupt Handling Process**

1. **Interrupt Request**:
   - Device or software sends an interrupt signal to the CPU.
2. **Interrupt Acknowledgment**:
   - The CPU acknowledges the interrupt and pauses the current process.
3. **ISR Execution**:
   - The CPU executes the specific ISR for the interrupt.
4. **Return to Execution**:
   - The CPU restores the previous task's state and resumes execution.

---

## 🛠️ **Real-World Examples**

| **Interrupt**         | **Example**                           |
|------------------------|---------------------------------------|
| Timer Interrupt        | Scheduling tasks in multitasking.    |
| I/O Interrupt          | Notifying data transfer completion.  |
| Hardware Failure       | Handling a power failure or crash.   |
| Software Interrupt     | Switching between user and kernel mode. |

---

## 🖼️ **Visual Representation**

```mermaid
graph LR
A[Interrupt Request] -->|Signal Sent| B[CPU Acknowledgment]
B --> C[Interrupt Service Routine]
C --> D[Resume Task]
```

---

## 📖 **Explore More**
- **[Device Drivers](Device-Drivers.md)**
- **[I/O Management](IO_Management.md)**
