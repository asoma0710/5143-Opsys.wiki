# <img src="https://img.icons8.com/color/48/000000/swap.png" height="30"/> **Page Replacement Algorithms**

Page replacement algorithms are critical in virtual memory management. They decide which page to replace when a page fault occurs and physical memory is full.

---

## 📜 **What is a Page Fault?**

A **page fault** occurs when the required page is not in the physical memory. The operating system must:
1. Locate the page in secondary storage.
2. Bring it into physical memory.
3. Replace an existing page if memory is full.

---

## 🔄 **Common Page Replacement Algorithms**

### **1. First-In-First-Out (FIFO)**
- Replaces the oldest page in memory.
- **Advantages**:
  - Simple and easy to implement.
- **Disadvantages**:
  - May replace frequently used pages.

#### **Example**:
```text
Pages: 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5
Frames: 3
FIFO Replacement: 1 -> 2 -> 3 -> Replace 4 -> Replace 1 -> ...
```

### **2. Least Recently Used (LRU)**
- Replaces the page that has not been used for the longest time.
- **Advantages**:
  - Good approximation of optimal replacement.
- **Disadvantages**:
  - High overhead to track usage history.

#### **Example**:
```text
Pages: 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5
Frames: 3
LRU Replacement: 1 -> 2 -> 3 -> Replace 4 -> Keep 1 -> ...
```

### **3. Optimal Page Replacement (OPT)**
- Replaces the page that will not be used for the longest time in the future.
- **Advantages**:
  - Minimizes page faults.
- **Disadvantages**:
  - Requires future knowledge, impractical in real systems.

#### **Example**:
```text
Pages: 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5
Frames: 3
OPT Replacement: 1 -> 2 -> 3 -> Replace 4 -> Replace 5 -> ...
```

### **4. Clock (Second Chance)**
- Uses a circular queue to give pages a "second chance" before replacement.
- **Advantages**:
  - Efficient approximation of LRU.
- **Disadvantages**:
  - Overhead in maintaining the circular queue.

#### **Steps**:
1. Check the reference bit of the page at the pointer.
2. If `0`, replace it.
3. If `1`, reset the bit and move the pointer to the next page.

---

## 🛠 **Performance Comparison**

| **Algorithm**   | **Page Faults** | **Efficiency**  | **Ease of Implementation** |
|------------------|-----------------|-----------------|----------------------------|
| **FIFO**        | High            | Low             | Easy                       |
| **LRU**         | Moderate        | Moderate        | Moderate                   |
| **OPT**         | Low             | High            | Difficult                  |
| **Clock**       | Moderate        | High            | Moderate                   |

---

## 🌟 **Why Page Replacement Algorithms Matter**

1. **Improves Performance**:
   - Reduces page faults, enhancing system responsiveness.
2. **Efficient Memory Utilization**:
   - Ensures optimal use of limited physical memory.
3. **Adaptability**:
   - Different algorithms suit different workloads.

---

Ready to dive deeper? Explore the individual algorithms like **[First-In-First-Out (FIFO)](FIFO.md)** or **[Least Recently Used (LRU)](LRU.md)**!
