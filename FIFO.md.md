# <img src="https://img.icons8.com/color/48/000000/first.png" height="30"/> **First-In-First-Out (FIFO) Page Replacement**

The **First-In-First-Out (FIFO)** algorithm is one of the simplest page replacement strategies. It replaces the oldest page in memory when a new page needs to be loaded.

---

## 🔄 **How FIFO Works**

1. Maintain a queue to track the order of page arrivals.
2. When a page fault occurs and memory is full, replace the page at the front of the queue.
3. Add the new page to the back of the queue.

---

## 📚 **Advantages of FIFO**

1. **Simplicity**: Easy to implement using a basic queue structure.
2. **Low Overhead**: Does not require tracking access patterns.

---

## ❌ **Disadvantages of FIFO**

1. **Belady's Anomaly**:
   - Increasing the number of frames can sometimes increase page faults.
2. **Ignores Usage**:
   - May evict frequently used pages, leading to inefficient performance.

---

## 🔍 **Example**

### **Scenario**:
- Pages: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`
- Frames: `3`

### **Steps**:

| **Step** | **Pages in Memory** | **Page Fault?** |
|----------|----------------------|-----------------|
| `1`      | `1`                 | Yes             |
| `2`      | `1, 2`              | Yes             |
| `3`      | `1, 2, 3`           | Yes             |
| `4`      | `2, 3, 4`           | Yes             |
| `1`      | `3, 4, 1`           | Yes             |
| `2`      | `4, 1, 2`           | Yes             |
| `5`      | `1, 2, 5`           | Yes             |
| `1`      | `1, 2, 5`           | No              |
| `2`      | `1, 2, 5`           | No              |
| `3`      | `2, 5, 3`           | Yes             |
| `4`      | `5, 3, 4`           | Yes             |
| `5`      | `3, 4, 5`           | Yes             |

**Total Page Faults**: `9`

---

## 🛠️ **Implementation**

```python
from collections import deque

def fifo_page_replacement(pages, frames):
    memory = deque(maxlen=frames)  # Create a fixed-size queue
    page_faults = 0

    for page in pages:
        if page not in memory:
            page_faults += 1
            memory.append(page)  # Add the new page
        print(f"Memory: {list(memory)}")

    return page_faults

# Example Usage
pages = [1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5]
frames = 3
faults = fifo_page_replacement(pages, frames)
print(f"Total Page Faults: {faults}")
```

---

## 🌟 **Key Takeaways**

- FIFO is simple but not always efficient.
- Use for understanding basic page replacement.
- Consider alternatives like **LRU** for better performance in practical scenarios.

Continue learning with **[Least Recently Used (LRU)](LRU.md)**!
