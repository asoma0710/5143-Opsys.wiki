# <img src="https://img.icons8.com/color/48/000000/server-cluster.png" height="30"/> **Distributed Systems**

**Distributed Systems** consist of multiple interconnected computers that work together to achieve a common goal. These systems share resources, coordinate tasks, and appear to users as a single cohesive system.

---

## 🔄 **Characteristics of Distributed Systems**

1. **Resource Sharing**:
   - Shared access to hardware, software, and data.
2. **Transparency**:
   - Users perceive the system as a single entity.
   - Types of transparency:
     - **Access Transparency**: Hides resource access methods.
     - **Location Transparency**: Hides the physical location of resources.
     - **Replication Transparency**: Hides duplication of resources.
3. **Fault Tolerance**:
   - The system continues functioning despite hardware or software failures.
4. **Concurrency**:
   - Supports multiple tasks executing simultaneously.

---

## 📜 **Types of Distributed Systems**

### **1. Client-Server Systems**
- Centralized servers provide resources and services to clients.
- Example: Web servers and browsers.

### **2. Peer-to-Peer Systems**
- All nodes act as both clients and servers, sharing resources equally.
- Example: BitTorrent.

### **3. Distributed Databases**
- Data is stored across multiple servers but appears as a single database.
- Example: Google Cloud Spanner.

### **4. Distributed File Systems**
- Files are stored across multiple locations but accessed as a unified system.
- Example: Hadoop HDFS.

---

## 🌟 **Advantages of Distributed Systems**

1. **Scalability**:
   - Easily add or remove nodes to meet demand.
2. **Fault Tolerance**:
   - Redundancy ensures the system remains operational during failures.
3. **Resource Sharing**:
   - Efficient utilization of system-wide resources.

---

## ❌ **Challenges in Distributed Systems**

1. **Complexity**:
   - Requires sophisticated algorithms for coordination and communication.
2. **Security**:
   - Shared resources increase the risk of breaches.
3. **Latency**:
   - Network delays can affect performance.

---

## 🛠️ **Applications of Distributed Systems**

| **Application**          | **Example**                      |
|---------------------------|----------------------------------|
| Online Retail            | Amazon                          |
| Cloud Storage            | Google Drive, Dropbox           |
| Social Networks          | Facebook, Instagram             |
| Big Data Processing      | Apache Hadoop, Apache Spark     |

---

## 🖼️ **Visual Representation**

```mermaid
graph LR
A[User Request] -->|Sent to| B[Load Balancer]
B -->|Distributes Load| C[Node 1]
B --> C[Node 2]
B --> C[Node 3]
C -->|Process Request| D[Database]
```

---

## 📖 **Explore More**
- **[Virtualization](Virtualization.md)**
- **[Cloud Computing](Cloud-Computing.md)**
