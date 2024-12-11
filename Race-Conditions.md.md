# <img src="https://img.icons8.com/color/48/000000/synchronize.png" height="30"/> **Deadlock**

A **deadlock** is a situation where two or more processes are stuck, waiting for resources held by each other, and none can proceed. This creates a system stall, rendering the involved processes unresponsive.

---

## 🔄 **Conditions for Deadlock**

For a deadlock to occur, all the following four conditions must hold simultaneously:

1. **Mutual Exclusion**:
   - At least one resource must be held in a mode where only one process can use it at a time.

2. **Hold and Wait**:
   - A process holding at least one resource is waiting to acquire additional resources held by other processes.

3. **No Preemption**:
   - Resources cannot be forcibly taken from processes; they must release them voluntarily.

4. **Circular Wait**:
   - A set of processes exists such that each process is waiting for a resource held by the next process in the chain, forming a cycle.

---

## 📊 **Visualizing Deadlock**

### Resource Allocation Graph

![Resource Allocation Graph](https://img.icons8.com/color/48/000000/graph.png)

A graph representation where:
- **Circles** represent processes (P1, P2, etc.).
- **Squares** represent resources (R1, R2, etc.).
- **Arrows**:
  - From process to resource: Request.
  - From resource to process: Allocation.

Example:

```plaintext
P1 → R1 → P2 → R2 → P1
