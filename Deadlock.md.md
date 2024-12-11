# <img src="https://img.icons8.com/color/48/000000/synchronize.png" height="30"/> **Deadlock**

A **deadlock** occurs when two or more processes are unable to proceed because they are each waiting for resources held by the other processes. It is a significant issue in operating system process synchronization.

---

## 🔄 **Conditions for Deadlock**

A deadlock can occur if the following four conditions hold simultaneously:

1. **Mutual Exclusion**:
   - At least one resource must be held in a non-shareable mode.
2. **Hold and Wait**:
   - A process holding one resource is waiting to acquire additional resources held by other processes.
3. **No Preemption**:
   - A resource can only be released voluntarily by the process holding it.
4. **Circular Wait**:
   - A set of processes are waiting in a circular chain.

---

## 📋 **Example of Deadlock**

### Scenario:
1. **Process A** locks Resource 1 and requests Resource 2.
2. **Process B** locks Resource 2 and requests Resource 1.
3. Neither process can proceed.

```plaintext
Process A: Resource 1 -> waits for Resource 2
Process B: Resource 2 -> waits for Resource 1
