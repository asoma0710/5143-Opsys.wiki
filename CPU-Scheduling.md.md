# **CPU Scheduling**

**CPU Scheduling** is a fundamental aspect of operating systems that determines which process gets to use the CPU and for how long. Efficient scheduling optimizes system performance and ensures fair resource allocation among processes.

---

## 🔄 **What is CPU Scheduling?**

- **Definition**: The process of determining which process in the ready queue should be allocated the CPU.
- **Purpose**: 
  - Maximizes CPU utilization.
  - Minimizes response time and waiting time.
  - Provides fairness among processes.

---

## 📋 **Scheduling Objectives**

1. **Maximize Throughput**:
   - Increase the number of processes completed per unit of time.

2. **Minimize Waiting Time**:
   - Reduce the time a process spends in the ready queue.

3. **Minimize Turnaround Time**:
   - Lower the total time taken for a process to execute and exit.

4. **Fairness**:
   - Ensure all processes get a chance to execute.

---

## 🛠 **Types of Scheduling Algorithms**

### 1. **First-Come, First-Served (FCFS)**
   - Processes are executed in the order they arrive.
   - **Advantages**: Simple and easy to implement.
   - **Disadvantages**: Can cause the "convoy effect," where longer processes delay shorter ones.

### 2. **Shortest Job Next (SJN)**
   - Executes the process with the shortest burst time first.
   - **Advantages**: Reduces average waiting time.
   - **Disadvantages**: Requires knowledge of burst time beforehand.

### 3. **Priority Scheduling**
   - Executes processes based on priority.
   - **Advantages**: Ensures important tasks are handled first.
   - **Disadvantages**: Can lead to **starvation** of lower-priority processes.

### 4. **Round Robin (RR)**
   - Each process gets a fixed time slice (quantum).
   - **Advantages**: Fair and provides quick response time.
   - **Disadvantages**: Frequent context switching can cause overhead.

### 5. **Multi-Level Queue Scheduling**
   - Segregates processes into multiple queues based on priority or type.
   - **Advantages**: Specializes scheduling for different process categories.
   - **Disadvantages**: Requires careful queue management.

### 6. **Multi-Level Feedback Queue Scheduling (MLFQ)**
   - Allows processes to move between queues based on their behavior.
   - **Advantages**: Dynamic and adapts to process needs.
   - **Disadvantages**: Complex to implement.

---

## 🎥 **Visualizing Scheduling**

### Round Robin Scheduling
```mermaid
graph TD;
    A[Process 1] --> B[CPU];
    B -->|Switch| C[Process 2];
    C -->|Time Quantum| B;
```

### Multi-Level Feedback Queue
```mermaid
graph TD;
    A[Process Enters Queue] --> B[Queue 1 High Priority];
    B -->|Exceeds Quantum| C[Queue 2 Lower Priority];
    C -->|Exceeds Quantum| D[Queue 3 Lowest Priority];
```

---

## 📊 **Comparison of Algorithms**

| **Algorithm**      | **Best Use Case**           | **Drawbacks**                 |
|--------------------|----------------------------|------------------------------|
| **FCFS**           | Batch Systems              | Convoy Effect                |
| **SJN**            | Known Burst Times          | Starvation of Longer Jobs    |
| **Priority**       | Critical Tasks             | Starvation of Low Priorities |
| **Round Robin**    | Time-Sharing Systems       | Overhead of Context Switching |
| **MLFQ**           | General-Purpose Systems    | Complexity of Implementation |

---

## 🔄 **Key Metrics in Scheduling**

1. **CPU Utilization**:
   - Percentage of time the CPU is actively working.

2. **Throughput**:
   - Number of processes completed per unit time.

3. **Waiting Time**:
   - Total time a process spends in the ready queue.

4. **Turnaround Time**:
   - Total time taken for a process to execute and exit.

5. **Response Time**:
   - Time from process submission to the first response.

---

Continue to learn about **[Scheduling Algorithms](Scheduling-Algorithms.md)** to dive deeper into specific methods and their implementations!
