# <img src="https://img.icons8.com/color/48/000000/best-seller.png" height="30"/> **Optimal Page Replacement**

The **Optimal Page Replacement** algorithm replaces the page that will not be used for the longest period in the future. It provides the theoretical minimum number of page faults but requires future knowledge, making it impractical for real-world use.

---

## 🔄 **How Optimal Works**

1. Identify the page that will not be used for the longest time in the future.
2. Replace this page when a page fault occurs.

---

## 📚 **Advantages of Optimal Replacement**

1. **Minimal Page Faults**:
   - Guarantees the best performance by definition.
2. **Benchmark**:
   - Used as a standard to compare other algorithms.

---

## ❌ **Disadvantages of Optimal Replacement**

1. **Impractical**:
   - Requires future knowledge, which is not available in real scenarios.
2. **Non-Implementable**:
   - Serves only as a theoretical benchmark.

---

## 🔍 **Example**

### **Scenario**:
- Pages: `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2`
- Frames: `3`

### **Steps**:

| **Step** | **Pages in Memory** | **Page Fault?** | **Replaced Page** |
|----------|----------------------|-----------------|-------------------|
| `7`      | `7`                 | Yes             | -                 |
| `0`      | `7, 0`              | Yes             | -                 |
| `1`      | `7, 0, 1`           | Yes             | -                 |
| `2`      | `0, 1, 2`           | Yes             | `7`               |
| `0`      | `0, 1, 2`           | No              | -                 |
| `3`      | `1, 2, 3`           | Yes             | `0`               |
| `0`      | `0, 2, 3`           | Yes             | `1`               |
| `4`      | `0, 3, 4`           | Yes             | `2`               |
| `2`      | `2, 3, 4`           | Yes             | `0`               |
| `3`      | `2, 3, 4`           | No              | -                 |
| `0`      | `0, 3, 4`           | Yes             | `2`               |
| `3`      | `0, 3, 4`           | No              | -                 |
| `2`      | `2, 3, 4`           | Yes             | `0`               |

**Total Page Faults**: `9`

---

## 🛠️ **Implementation**

```python
def optimal_page_replacement(pages, frames):
    memory = []
    page_faults = 0

    for i, page in enumerate(pages):
        if page not in memory:
            if len(memory) < frames:
                memory.append(page)
            else:
                future_uses = []
                for mem_page in memory:
                    if mem_page in pages[i+1:]:
                        future_uses.append(pages[i+1:].index(mem_page))
                    else:
                        future_uses.append(float('inf'))

                to_replace = future_uses.index(max(future_uses))
                memory[to_replace] = page

            page_faults += 1
        print(f"Memory: {memory}")

    return page_faults

# Example Usage
pages = [7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2]
frames = 3
faults = optimal_page_replacement(pages, frames)
print(f"Total Page Faults: {faults}")
```

---

## 🌟 **Key Takeaways**

- Optimal replacement is a benchmark, not a practical algorithm.
- Useful for comparing the efficiency of other page replacement strategies.

Explore **[Clock Replacement](Clock.md)** for a practical approximation of LRU and Optimal!
