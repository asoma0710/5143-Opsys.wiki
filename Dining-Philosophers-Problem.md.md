# <img src="https://img.icons8.com/color/48/000000/dining-room.png" height="30"/> **Dining Philosophers Problem**

The **Dining Philosophers Problem** is a classic synchronization problem that illustrates the challenges of resource sharing and deadlock prevention in concurrent systems.

---

## 📜 **Problem Statement**

- **Scenario**: Five philosophers are sitting around a circular table. Each has a plate of spaghetti. They share five forks, one between each pair of philosophers.
- **Goal**: Each philosopher alternates between eating and thinking. To eat, they need two forks (one on their left and one on their right).

### **Challenges**:
1. Avoiding deadlock, where all philosophers hold one fork and wait indefinitely for another.
2. Preventing starvation, ensuring every philosopher gets a chance to eat.

---

## 🚦 **Key Conditions**

- **Fork Sharing**: Philosophers share forks with their neighbors.
- **Mutual Exclusion**: Only one philosopher can use a fork at a time.
- **Fairness**: No philosopher should starve.

---

## 🔄 **Dining Philosophers Workflow**

```mermaid
graph TD
A[Philosopher 1] -->|Picks Left Fork| B[Philosopher 2]
B -->|Picks Right Fork| C[Philosopher 3]
C -->|Eats| A
```

---

## 🛠 **Solution Using Semaphores**

Semaphores can coordinate fork usage to ensure mutual exclusion and prevent deadlocks.

### Variables:
- **`forks[]`**: Array of semaphores representing forks.
- **`mutex`**: Ensures safe access to shared resources.

### Semaphore Solution:
```python
from threading import Thread, Semaphore
import time

# Initialize semaphores
num_philosophers = 5
forks = [Semaphore(1) for _ in range(num_philosophers)]

# Philosopher function
def philosopher(id):
    while True:
        print(f"Philosopher {id} is thinking.")
        time.sleep(1)

        # Pick up forks
        forks[id].acquire()
        forks[(id + 1) % num_philosophers].acquire()

        print(f"Philosopher {id} is eating.")
        time.sleep(2)

        # Put down forks
        forks[(id + 1) % num_philosophers].release()
        forks[id].release()

# Start philosopher threads
threads = [Thread(target=philosopher, args=(i,)) for i in range(num_philosophers)]

for thread in threads:
    thread.start()

for thread in threads:
    thread.join()
```

---

## 🌟 **Key Points**

1. **Deadlock Avoidance**: By carefully acquiring and releasing forks, we avoid circular waiting.
2. **Fairness**: Every philosopher eventually gets to eat.
3. **Efficient Resource Sharing**: Forks are shared without unnecessary blocking.

---

## 📖 **Real-World Examples**

- **Database Access**: Multiple transactions competing for shared resources.
- **Network Traffic**: Managing bandwidth among multiple users or devices.

---

Explore the next synchronization problem: **[Critical Section](Critical-Section.md)**!