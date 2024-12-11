# <img src="https://img.icons8.com/color/48/000000/replace.png" height="30"/> **Page Replacement Algorithms**

When the system runs out of available physical memory frames, it swaps out pages from memory to make space for new pages. **Page Replacement Algorithms** determine which pages to replace while optimizing performance.

---

## 🛠️ **Key Concepts**

### **1. Page Fault**
- Occurs when a process references a page not present in physical memory.
- The OS must load the required page, potentially replacing an existing one.

### **2. Optimal Page Replacement**
- **Goal**: Replace the page that will not be used for the longest time in the future.
- **Advantages**: Yields the lowest page fault rate.
- **Disadvantages**: Requires future knowledge, making it impractical in real systems.

---

## 🔄 **Common Algorithms**

### **1. First-In-First-Out (FIFO)**
- Replaces the oldest page in memory.
- **Example**:
  - Pages: 1, 2, 3, 4 (Capacity: 3)
  - Reference String: 1, 2, 3, 4
  - Page Faults: 4

```mermaid
graph TD
A[Oldest Page] --> B[Replaced First]
```

### **2. Least Recently Used (LRU)**
- Replaces the page that has not been used for the longest time.
- **Example**:
  - Pages: 1, 2, 3, 4 (Capacity: 3)
  - Reference String: 1, 2, 1, 3, 4
  - Page Faults: 4

```mermaid
graph TD
A[Least Recently Used] --> B[Replaced]
```

### **3. Clock (Second Chance)**
- Uses a circular queue and a "use" bit to give pages a second chance before replacement.
- **Steps**:
  1. Check the "use" bit of the oldest page.
  2. If 0, replace the page.
  3. If 1, clear the bit and move to the next page.

### **4. Random Replacement**
- Randomly selects a page to replace.
- **Advantages**:
  - Simple to implement.
- **Disadvantages**:
  - Can lead to suboptimal performance.

---

## 📈 **Comparison of Algorithms**

| **Algorithm**         | **Advantages**                                | **Disadvantages**                             |
|-----------------------|----------------------------------------------|---------------------------------------------|
| **FIFO**              | Simple and easy to implement.                | May replace frequently used pages.          |
| **LRU**               | Approximates optimal replacement.             | Requires additional tracking data.          |
| **Clock**             | Efficient and fair.                          | Slightly more complex than FIFO.            |
| **Random**            | Easy to implement.                           | May replace critical pages.                 |
| **Optimal**           | Minimizes page faults.                        | Impractical without future knowledge.       |

---

## 🔍 **Example: FIFO**

### **Given**:
- Page Reference String: 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0
- Frame Capacity: 3

### **Steps**:
1. Insert pages into frames sequentially.
2. Replace the oldest page when frames are full.

| Reference | Frames        | Page Fault |
|-----------|---------------|------------|
| 7         | 7             | Yes        |
| 0         | 7, 0          | Yes        |
| 1         | 7, 0, 1       | Yes        |
| 2         | 0, 1, 2       | Yes        |
| 0         | 0, 1, 2       | No         |
| 3         | 1, 2, 3       | Yes        |

---

## 🌟 **Applications**

- **Operating Systems**: Efficiently manage virtual memory.
- **Databases**: Optimize caching mechanisms.
- **Web Browsers**: Cache management to handle web pages.

Explore further memory management techniques like **[Thrashing](Thrashing.md)** to understand challenges in excessive page replacement scenarios!
