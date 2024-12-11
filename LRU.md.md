# <img src="https://img.icons8.com/color/48/000000/history.png" height="30"/> **Least Recently Used (LRU) Page Replacement**

The **Least Recently Used (LRU)** page replacement algorithm selects the page that has not been used for the longest time for replacement. It is a practical approximation of the optimal algorithm.

---

## 🔄 **How LRU Works**

1. Maintain a record of page usage.
2. When a page fault occurs and memory is full:
   - Replace the page that was least recently used.
3. Update the usage record for every page reference.

---

## 📚 **Advantages of LRU**

1. **Usage-Based**:
   - Takes into account actual page usage patterns.
2. **Better Performance**:
   - Minimizes page faults compared to FIFO.

---

## ❌ **Disadvantages of LRU**

1. **Overhead**:
   - Tracking usage history requires additional data structures.
2. **Complexity**:
   - Can be more computationally expensive than simpler algorithms.

---

## 🔍 **Example**

### **Scenario**:
- Pages: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`
- Frames: `3`

### **Steps**:

| **Step** | **Pages in Memory** | **Page Fault?** | **Replaced Page** |
|----------|----------------------|-----------------|-------------------|
| `1`      | `1`                 | Yes             | -                 |
| `2`      | `1, 2`              | Yes             | -                 |
| `3`      | `1, 2, 3`           | Yes             | -                 |
| `4`      | `2, 3, 4`           | Yes             | `1`               |
| `1`      | `3, 4, 1`           | Yes             | `2`               |
| `2`      | `4, 1, 2`           | Yes             | `3`               |
| `5`      | `1, 2, 5`           | Yes             | `4`               |
| `1`      | `1, 2, 5`           | No              | -                 |
| `2`      | `1, 2, 5`           | No              | -                 |
| `3`      | `2, 5, 3`           | Yes             | `1`               |
| `4`      | `5, 3, 4`           | Yes             | `2`               |
| `5`      | `3, 4, 5`           | Yes             | `5`               |

**Total Page Faults**: `9`

---

## 🛠️ **Implementation**

```python
from collections import OrderedDict

def lru_page_replacement(pages, frames):
    memory = OrderedDict()
    page_faults = 0

    for page in pages:
        if page not in memory:
            if len(memory) == frames:
                memory.popitem(last=False)  # Remove the least recently used page
            page_faults += 1
            memory[page] = True  # Add the new page
        else:
            memory.move_to_end(page)  # Mark page as recently used
        print(f"Memory: {list(memory.keys())}")

    return page_faults

# Example Usage
pages = [1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5]
frames = 3
faults = lru_page_replacement(pages, frames)
print(f"Total Page Faults: {faults}")
```

---

## 🌟 **Key Takeaways**

- LRU is effective for workloads with predictable access patterns.
- Requires additional data structures like a linked list or OrderedDict.
- Explore **[Optimal Replacement](Optimal.md)** to see the theoretical best-case algorithm!
