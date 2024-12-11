# <img src="https://img.icons8.com/color/48/000000/schedule.png" height="30"/> **Scheduling Algorithms**

Scheduling algorithms are the techniques used by the operating system to allocate the CPU to various processes in a system. Different algorithms are designed to achieve different objectives, such as minimizing waiting time or ensuring fairness.

---

## 🔄 **Types of Scheduling Algorithms**

### 1. **First-Come, First-Served (FCFS)**
- **Description**: Executes processes in the order they arrive.
- **Use Case**: Simple systems without stringent time constraints.
- **Advantages**:
  - Easy to implement.
  - Intuitive.
- **Drawbacks**:
  - Can cause the **convoy effect**, where long processes delay shorter ones.

![FCFS Example](https://img.icons8.com/external-flat-juicy-fish/60/null/external-schedule-time-management-flat-flat-juicy-fish.png)

---

### 2. **Shortest Job Next (SJN)**
- **Description**: Executes the process with the shortest burst time first.
- **Use Case**: Systems where burst time is predictable.
- **Advantages**:
  - Minimizes average waiting time.
- **Drawbacks**:
  - Can lead to **starvation** of long processes.
  - Requires prior knowledge of burst time.

![SJN Example](https://img.icons8.com/external-flat-juicy-fish/60/null/external-timer-time-management-flat-flat-juicy-fish.png)

---

### 3. **Priority Scheduling**
- **Description**: Executes processes based on priority.
- **Use Case**: Systems requiring prioritization, like real-time systems.
- **Advantages**:
  - Critical processes are handled first.
- **Drawbacks**:
  - Can cause **starvation** of low-priority processes.
- **Solution**: Implement aging to increase the priority of waiting processes.

![Priority Scheduling](https://img.icons8.com/external-flaticons-lineal-color-flat-icons/60/null/external-priority-project-management-flaticons-lineal-color-flat-icons.png)

---

### 4. **Round Robin (RR)**
- **Description**: Each process gets a fixed time slice (quantum).
- **Use Case**: Time-sharing systems.
- **Advantages**:
  - Fair.
  - Ensures all processes get CPU time.
- **Drawbacks**:
  - Overhead due to frequent context switching.

![Round Robin Example](https://img.icons8.com/external-flat-juicy-fish/60/null/external-time-management-time-management-flat-flat-juicy-fish.png)

---

### 5. **Multi-Level Queue Scheduling**
- **Description**: Divides processes into multiple queues based on priority or type.
- **Use Case**: Systems with different process categories, such as real-time and batch jobs.
- **Advantages**:
  - Specialized scheduling for different queues.
- **Drawbacks**:
  - Rigidity, as processes cannot move between queues.

![Multi-Level Queue](https://img.icons8.com/external-flat-juicy-fish/60/null/external-multiple-files-time-management-flat-flat-juicy-fish.png)

---

### 6. **Multi-Level Feedback Queue (MLFQ)**
- **Description**: Allows processes to move between queues based on their behavior.
- **Use Case**: General-purpose systems requiring dynamic scheduling.
- **Advantages**:
  - Adaptive and flexible.
- **Drawbacks**:
  - Complex to implement.

![MLFQ Example](https://img.icons8.com/external-flat-juicy-fish/60/null/external-feedback-project-management-flat-flat-juicy-fish.png)

---

## 📊 **Comparison of Algorithms**

| **Algorithm**      | **Best Use Case**           | **Advantages**                 | **Drawbacks**                  |
|--------------------|----------------------------|-------------------------------|--------------------------------|
| **FCFS**           | Batch Systems              | Easy to implement             | Convoy Effect                  |
| **SJN**            | Predictable Burst Times    | Low Average Waiting Time      | Starvation of Longer Jobs      |
| **Priority**       | Real-Time Systems          | Handles Critical Tasks First  | Starvation of Low Priorities   |
| **Round Robin**    | Time-Sharing Systems       | Fair Time Allocation          | High Context Switching Overhead|
| **MLFQ**           | General-Purpose Systems    | Dynamic and Flexible          | Complex Implementation         |

---

## 🔄 **Metrics for Evaluation**

1. **CPU Utilization**: Percentage of time the CPU is actively working.
2. **Throughput**: Number of processes completed per unit time.
3. **Turnaround Time**: Total time taken for a process to execute and exit.
4. **Waiting Time**: Time spent waiting in the ready queue.
5. **Response Time**: Time from process submission to first response.

---

Continue to explore **[Synchronization and Concurrency](Synchronization-and-Concurrency.md)** to learn about managing simultaneous processes effectively!
