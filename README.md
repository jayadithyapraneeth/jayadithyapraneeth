# Hi, I'm Machavarapu Jayadithya Praneeth 🚀

**Java Systems Engineer | Java 21 Core Specialist | Low-Latency Architecture**

I don't just write code; I engineer **performance-critical backend systems** from scratch. My focus is on close-to-the-metal Java optimization, lock-free concurrency models, and raw TCP/IP networking—avoiding heavy framework overhead to maximize hardware saturation.

---

## ⚡ Engineering Execution Matrix

| **System** | **Architecture** | **Benchmark Achieved** | **Key Engineering Primitive** |
| :--- | :--- | :--- | :--- |
| **FinTech Transaction Core** | **Raw Java 21** (No Spring) | **1,000+ TPS** (1GB RAM) | **Zero-GC Hot-Path**, LMAX Disruptor Ring Buffer, Custom WAL |
| **Adaptive Socket Middleware** | **TCP/IP** (Multithreaded) | **22 MB/s** (Dual-Stream) | 3-Thread Decoupled Arch, Manual Handshake Protocol |
| **Agri-Waste Platform** | **Jakarta Servlets** (REST) | **< 200ms** API Latency | Strict Frontend/Backend Decoupling, JSON Validation |
| **TSRBank Simulator** | **Core Servlets** (Legacy) | **100% ACID** Compliance | Manual Session Tracking, Native JDBC Batching |

---

## 🛠️ Deep Dive: Production-Grade Implementations

### 1. Distributed High-Concurrency FinTech Engine (The "Hot Path")
*Designed to solve the 'Stop-the-World' Garbage Collection pauses in financial exchanges.*
*   **The Bottleneck:** Standard Java Queues block threads. Standard ORMs (Hibernate) trash memory.
*   **The Solution:**
    *   Implemented a **Lock-Free Ring Buffer** using `AtomicLong` cursors (LMAX Disruptor pattern).
    *   Used **Object Pooling** to pre-allocate transaction events, ensuring **Zero-Allocation** on the execution path.
    *   **Result:** Sustained **1,000+ TPS** on a `t3.micro` (1GB RAM) instance. Scalable to **10,000+ TPS** on production hardware.

### 2. Adaptive Full-Duplex Socket Middleware
*Designed to prevent data interleaving in raw TCP streams.*
*   **The Bottleneck:** Blocking I/O sockets freeze the control thread while waiting for large file payloads.
*   **The Solution:**
    *   Architected a **3-Socket / 3-Thread Topology**: (1) Auth & Signal, (2) Upload Stream, (3) Download Stream.
    *   Built a **Manual Handshake Protocol** to synchronize state without locking the main event loop.
    *   **Result:** Stable **22 MB/s** throughput with zero signal-packet corruption.

---

## 💻 Tech Stack & Tools
*   **Languages:** Java 21 (Virtual Threads, Atomic Primitives), SQL, Python.
*   **Core Logic:** Multithreading, CAS (Compare-And-Swap), Memory Alignment, ByteBuffers.
*   **Data & Persistence:** MySQL 8.0 (ACID Triggers), HikariCP, JDBC Batching, Write-Ahead Logs (WAL).
*   **Infrastructure:** AWS EC2, Apache Tomcat 10, Render.

---
[LinkedIn](www.linkedin.com/in/jayadithya-praneeth-machavarapu-094a892b6) | [Email](mailto:machavarapujayadithyapraneeth@gmail.com)
