# <img src="https://img.icons8.com/color/48/000000/memory-slot.png" height="30"/> **Memory Allocation**

Memory allocation refers to the process of assigning memory spaces to processes and programs during their execution. Efficient memory allocation is crucial for system performance and resource management.

---

## 🛠️ **Types of Memory Allocation**

### **1. Contiguous Allocation**
- **Definition**: Allocates a single contiguous block of memory for a process.
- **Advantages**:
  - Simple implementation.
  - Low overhead for address translation.
- **Disadvantages**:
  - Prone to fragmentation.
  - Hard to utilize memory efficiently.

### **2. Non-Contiguous Allocation**
- **Definition**: Divides memory into blocks that can be allocated non-contiguously.
- **Advantages**:
  - Reduces fragmentation.
  - Easier to manage varying process sizes.
- **Disadvantages**:
  - Overhead for address translation.

---

## 📚 **Memory Allocation Techniques**

### **Contiguous Allocation Techniques**

#### a. **Fixed Partitioning**
- Divides memory into fixed-size partitions.
- **Advantages**: Simple to implement.
- **Disadvantages**: Internal fragmentation.

#### b. **Dynamic Partitioning**
- Allocates partitions dynamically based on process size.
- **Advantages**: Reduces internal fragmentation.
- **Disadvantages**: External fragmentation.

---

### **Non-Contiguous Allocation Techniques**

#### a. **Paging**
- Divides memory into fixed-size pages and maps them to physical frames.
- **Advantages**:
  - Eliminates external fragmentation.
  - Simplifies memory management.
- **Disadvantages**:
  - Adds overhead for address translation.

#### b. **Segmentation**
- Divides memory into variable-size segments based on logical divisions.
- **Advantages**:
  - Easier to map to program structure.
- **Disadvantages**:
  - Prone to external fragmentation.

```mermaid
graph LR
A[Paging: Pages] --> B[Physical Memory: Frames]
C[Segmentation: Segments] --> D[Physical Memory: Blocks]
```

---

## 🔍 **Fragmentation**

### **1. Internal Fragmentation**
- Occurs when allocated memory is larger than required.

### **2. External Fragmentation**
- Occurs when free memory is scattered, making it unusable for large allocations.

**Solution**: Techniques like paging and compaction can mitigate fragmentation.

---

## 🌟 **Why Efficient Memory Allocation Matters**

1. **System Performance**: Ensures processes have adequate memory to execute efficiently.
2. **Resource Utilization**: Maximizes the use of available memory.
3. **Scalability**: Supports systems with diverse and dynamic workloads.

---

Ready to dive deeper? Explore **[Paging](Paging.md)** to understand how memory is divided into pages and frames!