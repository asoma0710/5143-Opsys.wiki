# <img src="https://img.icons8.com/color/48/000000/puzzle.png" height="30"/> **Segmentation**

**Segmentation** is a memory management technique where memory is divided into variable-sized segments. Each segment represents a logical unit of a program, such as functions, arrays, or data structures.

---

## 🛠️ **Key Concepts**

### **1. Segments**
- **Definition**: Logical divisions of a program based on its structure.
- **Examples**: Code segment, data segment, stack segment.

### **2. Segment Table**
- Stores the base address and limit (size) of each segment.
- Used for translating logical addresses to physical addresses.

```mermaid
graph TD
A[Logical Address: Segment Number + Offset] --> B[Segment Table]
B --> C[Physical Address: Base + Offset]
```

---

## 🔄 **How Segmentation Works**

1. The CPU generates a logical address consisting of:
   - **Segment Number**: Index in the segment table.
   - **Offset**: Location within the segment.
2. The segment table maps the segment number to a base address in physical memory.
3. The offset is added to the base address to obtain the physical address.

---

## 📚 **Advantages of Segmentation**

1. **Logical Representation**:
   - Segments correspond to logical divisions of a program.
2. **Efficient Memory Use**:
   - Variable-sized segments reduce internal fragmentation.
3. **Protection and Sharing**:
   - Segments can be protected or shared independently.

---

## ❌ **Disadvantages of Segmentation**

1. **External Fragmentation**:
   - Free memory is scattered, making it harder to allocate large segments.
2. **Complexity**:
   - Requires additional hardware for address translation.

---

## 🔍 **Example**

### **Given**:
- Logical Address: Segment 2, Offset 200.
- Segment Table:
  | Segment | Base Address | Limit |
  |---------|--------------|-------|
  | 0       | 1000         | 500   |
  | 1       | 2000         | 800   |
  | 2       | 3000         | 600   |

### **Steps**:
1. Use the segment number (2) to find the base address (3000).
2. Add the offset (200) to the base address.
3. Physical Address = 3000 + 200 = 3200.

---

## 🌟 **Comparison with Paging**

| **Aspect**       | **Paging**                       | **Segmentation**                  |
|------------------|----------------------------------|------------------------------------|
| **Division**     | Fixed-size pages                | Variable-size segments            |
| **Address**      | Page Number + Offset            | Segment Number + Offset           |
| **Fragmentation**| Internal Fragmentation          | External Fragmentation            |
| **Representation**| No logical program structure    | Reflects logical program structure|

---

## 📖 **Segmentation in Practice**

- Used in **x86 Real Mode** for dividing memory into segments such as code, data, and stack.
- Forms the basis for **protected mode** in modern CPUs.

Continue exploring memory management with **[Page Replacement Algorithms](Page-Replacement-Algorithms.md)**!
