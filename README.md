# Hi, I'm Jayadithya Praneeth 👋

### Software Engineer | Backend & Application Development | Java

I'm a Computer Science and Engineering undergraduate at **Rajiv Gandhi University of Knowledge and Technologies (RGUKT)**, graduating in 2027.

I enjoy exploring how software systems work, understanding real-world problems and turning ideas into practical applications. My primary interests are **backend engineering, database architecture, application development, concurrency and network communication**.

My projects range from business-oriented web applications and Android development to transaction-processing systems and socket-programming research.

I'm looking for Software Engineering Internships and Graduate Software Developer opportunities where I can contribute, learn and grow through practical engineering.

---

## 💼 Internship Experience

### Android Application Development Intern — UPTOSKILLS

**Duration:** 3 Months

**Status:** Ongoing · To be completed on 05-Jan-2027

**Key Project: PharmaOS — B2B Pharmaceutical Trading & Supply Management Platform**

- Served as the Junior Team Lead and backend-responsible candidate during the internship.
- Independently led and implemented the project to meet the approaching delivery deadline, taking responsibility for the overall application development.
- Designed and developed the Java 21 Spring Boot backend, REST APIs, PostgreSQL database schema, and database-level business logic.
- Implemented core pharmaceutical procurement workflows, including FEFO-based inventory reservation, multi-seller checkout, order fulfilment, and returns management.
- Worked with AI-assisted Android application development to integrate the application with the backend.

**Project repository:** [PharmaOS](https://github.com/jayadithyapraneeth/PharmaOS)



---

## 🛠️ Technical Skills

**Programming:** Java, SQL, Python, C

**Backend Development:** Spring Boot, Jakarta Servlets, JDBC, JPA/Hibernate, REST APIs, DTOs, Repositories, Projections

**Databases:** PostgreSQL, MySQL, SQLite, relational database design, ACID transactions, triggers, foreign-key relationships, connection pooling

**Concurrency & Networking:** Java Multithreading, Synchronization, Ring Buffers, TCP/IP, Socket Programming, Java NIO, Client-Server Architecture

**Application Development:** Android SDK, Android Development with Java, Services, Broadcast Receivers, SQLite

**Tools & Platforms:** Git, GitHub, Maven, Eclipse, Android Studio, DBeaver, Apache Tomcat, AWS EC2, AWS RDS

---

## 🚀 Featured Projects
### 1. Distributed High-Concurrency FinTech Transaction Engine
**Java 21 · Jakarta Servlets · JDBC · MySQL · HikariCP · AWS EC2 · ApacheBench**

Designed and iteratively optimized a Java-based financial transaction-processing engine with an engineering target of **10,000 complete transactions per second**, investigating transaction durability, concurrent request acceptance, database throughput, and resource utilization.

- **Transaction durability and recovery:** Implemented file-backed transaction journaling in V3/V4, recording transactions before subsequent processing and scanning the journal during server initialization to identify and recover incomplete transactions after restarts.
- **Concurrent transaction processing:** Experimented with asynchronous processing using `LinkedBlockingQueue` and a custom bounded ring buffer. The V5 ring buffer uses 10,000 preallocated slots and producer backpressure, making incoming transactions wait when the buffer is full rather than allowing unbounded queue growth.
- **Database performance optimization:** Experimented with DBCP and HikariCP connection pooling, transaction-object reuse, and JDBC batching to investigate database round-trip overhead, memory allocation, and processing throughput.
- **Performance benchmarking:** Conducted iterative ApacheBench load tests across multiple architectural versions using AWS EC2 and MySQL, including a local MySQL deployment sharing the EC2 instance's limited compute resources.
- **Measured results:** Recorded a peak of approximately **5,191 HTTP requests/second** in a V3 experiment and approximately **1,000+ transactions/second** in the final V5 deployment on an AWS EC2 t3.micro instance (1 vCPU, 1 GB RAM). Higher-load experiments exposed CPU, memory, and database-capacity constraints.

The project strengthened my understanding of the trade-offs between request acceptance, durable transaction handling, asynchronous processing, database bottlenecks, and high-concurrency system design.

**Repository:** [High-Concurrency FinTech Engine — GitHub](https://github.com/jayadithyapraneeth/HighConcurrenyFinTechEngine)

---

### 2. PharmaOS — Pharmaceutical Supply Chain & Procurement Platform
**Java 21 · Spring Boot · PostgreSQL · Spring Data JPA · REST APIs · Android · Railway**

**Project context:** UPTOSKILLS Android Application Development Internship

**Development:** Independently developed

A pharmaceutical trading platform designed around the actual relationships between manufacturers, pharmaceutical brands and stockists.

Rather than following a conventional marketplace model, I designed the application's central workflows and engineered the backend for a pharmaceutical supply-chain platform connecting raw-material manufacturers, medicine brands, and pharmaceutical stockists.


- **Domain and workflow design:** Proposed a role-based supply-chain model in which manufacturers supply pharmaceutical raw materials, brands procure ingredients and sell finished formulations, and stockists discover medicines through generic composition, dosage form, and strength rather than brand names alone.
- **Backend engineering:** Designed and implemented the Spring Boot backend, including REST APIs, JPA entities, repositories, DTOs, projections, and service-layer workflows for product discovery, procurement, inventory, grouped checkout, order fulfilment, and returns.
- **Database architecture:** Personally designed the PostgreSQL schema, custom data types, relationships, constraints, and triggers. Developed complex database-side business logic using PL/pgSQL functions invoked through triggers, with AI assistance in adapting the implementation to PostgreSQL's function-and-trigger model.
- **Inventory and transaction workflows:** Implemented batch-level stock reservation using FEFO (First Expiry, First Out), pessimistic database locking, and seller-specific order-package processing. Database triggers coordinate inventory transitions during fulfilment, while separate return workflows preserve package-level status independence.
- **Android application direction:** Independently defined the application's screens, activities, and functional requirements, directing AI-assisted generation of the Android application. The mobile client communicates with the Spring Boot backend through REST APIs.
- **Deployment and verification:** Deployed the backend on Railway and documented a 12-stage manual testing process covering the four user roles, procurement, multi-seller checkout, fulfilment, and returns.

**My primary ownership:** Product-domain workflow design, Java backend, PostgreSQL database architecture, and technical direction of the AI-assisted Android application.

**Repositories:** [Full project monorepo](https://github.com/jayadithyapraneeth/PharmaOS) · [Backend source](https://github.com/jayadithyapraneeth/PharmaOS_Backend) · [Frontend source](https://github.com/jayadithyapraneeth/PharmaOS_Andriod_Application_Frontend)

**Live backend:** [PharmaOS API](https://pharmaosbackend-production.up.railway.app/)

---

### 3. Mind Reminder — AI-Assisted Spaced-Repetition Learning Application
**Original:** Java · Android SDK · SQLite · Local GGUF LLM  
**Enhanced:** Kotlin · Jetpack Compose · Room · WorkManager · Android

Designed and initially developed an Android application that helps students retain academic material through scheduled revisions and locally generated AI summaries. Subsequently directed an extensive AI-assisted redesign, introducing a more structured architecture, improved study workflows and additional productivity features.

- **Spaced-repetition system:** Designed an automatic Day 1 / 3 / 7 / 14 revision cycle. The application tracks revision completion, identifies due and overdue topics, and encourages consistent study habits without requiring users to manage schedules manually.
- **Original Android and AI implementation:** Independently developed the original Java-based Android application, using SQLite for persistent topic and revision data. Integrated an on-device GGUF language model to generate concise study summaries and extract structured information such as assignments, pending tasks and subjects.
- **AI-assisted architectural redesign:** Directed the development of a separate Kotlin and Jetpack Compose version while preserving the original 74 project files as a checksum-verified reference. Defined the upgraded architecture around Room persistence, repository-based data access, domain-level scheduling logic and WorkManager-based background processing.
- **AI workflow and resource management:** Specified a serialized, application-scoped AI processing queue, configurable summary-generation behavior, smart prompt selection and model lifecycle controls. Retained an offline-first approach without mandatory authentication or cloud services.
- **Study and productivity features:** Defined AI-generated digests for newly added and revision-due topics, configurable reminders, a home-screen widget with pinned-topic support, multi-image topic attachments, per-image study captions, sharing, copying and backup/restore workflows.
- **Testing and iterative refinement:** Used device testing to identify and guide fixes for UI responsiveness, scrolling, image-caption behavior, dialog layout and topic-management interactions. Refined the interface around one-handed operation and a habit-focused revision experience.

**My contribution:** Original Java application development and local AI integration; product, UX and architectural decisions for the enhanced version; and iterative testing and technical direction of its AI-assisted implementation.

**Repository:** [Mind Reminder — GitHub](https://github.com/jayadithyapraneeth/Revise-Revise-Don-t-Forget)  
The repository preserves both the original Java implementation and the enhanced Kotlin version, alongside architecture documentation.

---

### 4. Adaptive Full-Duplex Client–Server Communication Architecture
**Java · TCP Sockets · Multithreading · Client–Server Architecture · Concurrent File Transfer**

Designed and implemented an adaptive, full-duplex client–server communication architecture using Java TCP sockets. The system separates authentication, text signalling, and multimedia transfer into distinct channels, with adaptive server-side thread creation to support overlapping uploads and downloads without interrupting text communication.

- **Three-channel communication design:** Separated temporary authentication, persistent text signalling, and persistent multimedia transfer into three TCP sockets. The text channel carries chat messages, commands, acknowledgements, and coordination signals, while file metadata and binary content travel through the multimedia channel.
- **Adaptive concurrency mechanism:** Designed a per-client server-side thread model in which the primary multimedia handler manages file transfers and creates a temporary third thread when an overlapping operation arrives. A manual handshake over the text channel coordinates thread creation, allowing an upload to proceed while a download is active, or a download while an upload is active.
- **Stream coordination and safety:** Designed the thread-assignment rules to prevent competing readers or writers from interfering with the multimedia stream. The persistent signalling channel remains independent of file-transfer operations, so text communication does not have to wait for a large file transfer to finish.
- **Functional concurrency verification:** Ran the server and two separate clients on the same computer and tested small-file upload/download overlap. Verified that the appropriate third thread was created in both supported overlap conditions. These tests validated the adaptive mechanism; concurrent-transfer throughput was not measured.
- **File-transfer performance experiments:** Measured individual client-to-server transfers across six file sizes, from 65 MB to 1,961 MB, under online and offline mobile-hotspot conditions. The documentation records approximately 19–21 MB/s for large files in online-hotspot tests and 11–18 MB/s in offline-hotspot tests. I also observed transfer rates of up to approximately 40 MB/s in informal LAN testing; this was not part of the documented hotspot benchmark set.
- **Distributed deployment concept:** Developed a Private Virtual LAN (PVLN) deployment approach using VPN connectivity, allowing geographically separated clients to communicate through private virtual network addresses rather than requiring all devices to share a physical LAN.

**My contribution:** Architecture design, Java socket implementation, adaptive thread coordination, protocol signalling, and experimental testing.

**Experimental boundary:** The reported throughput figures are from individual transfers. Simultaneous upload/download was functionally tested with small files, but no concurrent-throughput benchmark was recorded.

Repository: [Socket-Based Wireless Communication Hub — GitHub](https://github.com/jayadithyapraneeth/Socket-Based_Wireless_Communication_Hub)

---

### 5. FarmDregs — Agricultural Waste E-Commerce Platform
**Java 21 · Spring Boot · Spring Data JPA · MySQL · REST APIs · HTML · CSS · JavaScript · Jakarta Mail**

Led the development of an agricultural-waste e-commerce platform that connects farmers directly with industrial buyers. The platform enables farmers to list agricultural by-products and biomass, while industries can discover available materials, compare farmer-specific prices and quantities, and place orders.

- **Product concept and workflow design:** Helped shape a direct farmer-to-industry marketplace for agricultural waste, with farmers as suppliers and industries as buyers. Led the project and defined the application workflows and frontend requirements in collaboration with the team.
- **Backend architecture and migration:** Primarily developed the backend, initially using Java Servlets and JDBC, then independently migrated the application to Spring Boot. Established a REST-oriented separation between frontend and backend, using controllers, services, JPA entities, repositories, DTOs, and projections.
- **Database architecture and integrity:** Designed the MySQL schema, relationships, constraints, and database triggers. Implemented database-side synchronization between individual farmer listings and the aggregated inventory catalogue, including stock and price updates when listings are added, modified, or removed.
- **Order and inventory workflows:** Implemented buyer order placement, farmer-specific order records, order-status management, and cancellation workflows. Used database triggers to coordinate inventory changes with order lifecycle transitions, helping maintain consistency between orders and available stock.
- **Account and email workflows:** Developed buyer and farmer registration flows with temporary registration records and OTP-based email verification. Implemented account recovery and password-reset workflows, along with order-related email notifications using Jakarta Mail / Spring Mail.
- **Frontend collaboration:** Coordinated frontend requirements and page workflows with teammates responsible for frontend implementation, integrating their HTML, CSS, and JavaScript work with the backend APIs.

**My contribution:** Team leadership, product and workflow design, primary backend development, Spring Boot migration, REST API architecture, MySQL schema and trigger design, and email-based account workflows.

**Scope clarification:** The application supports order placement and lifecycle management, but does not include an integrated payment gateway. Razorpay integration was considered as a future extension.

This project gave me practical experience in team leadership, API-based application architecture, database integrity and migrating an existing application to a modern backend framework.

Repository: [FarmDregs V2 — Spring Boot](https://github.com/jayadithyapraneeth/FarmDregs-V2-SpringBoot)

---

### 6. TSRBank — Servlet-Based Banking Management System
**Java 21 · Jakarta Servlets · JDBC · MySQL · HTML · CSS · JavaScript · Apache Tomcat**

Developed a Java Servlet-based banking simulation application that models customer banking operations and administrative workflows. The project was my first substantial experience building a dynamic Java web application and integrating a servlet-based backend with a relational database.

- **Backend development and ownership:** Primarily designed and implemented the backend, including the Java Servlet classes, request handling, session-based state management, and JDBC integration with MySQL. My backend contribution covered the application's core functionality.
- **Customer account workflows:** Implemented customer registration with temporary application records and an administrative approval process. Account credentials are generated as part of the approval workflow, with a mandatory password-change step during the first login.
- **Banking operations:** Developed customer-facing functionality for balance inquiry, fund transfers, deposit and withdrawal workflows, and transaction-history viewing. Implemented database operations to update account balances and record transfer details.
- **Administrative operations:** Implemented employee-facing workflows for reviewing customer applications, approving or rejecting registrations, assisting with customer transactions, and reviewing customer and transaction information.
- **Loan and insurance applications:** Developed application workflows covering personal, mortgage, student, and automobile loans, along with life, home, and vehicle insurance.
- **Database integration:** Designed and integrated the MySQL database through JDBC, using SQL queries and prepared statements to persist customer information, credentials, transactions, and application records.
- **Web application integration:** Connected the servlet backend with HTML, CSS, and JavaScript interfaces and configured the application for local deployment on Apache Tomcat.

My contribution: Primary backend implementation, Java Servlet development, JDBC/database integration, and implementation of the application's core banking workflows. The project was completed in a college team setting; the repository's formal team attribution reflects institutional accountability rather than equal backend contribution.

TSRBank represents the beginning of my practical software-development journey—from understanding how a webpage communicates with a Java application to building database-driven application workflows.

Repository: [TSRBank — GitHub](https://github.com/jayadithyapraneeth/TSR_Bank)

---

## 🔬 Research & Technical Writing

### An Adaptive Socket-Based Client–Server Architecture for Coordinated Full-Duplex Communication

**Research area:** Java Networking · TCP Sockets · Multithreading · Adaptive Communication

Independently investigated and documented an adaptive client–server communication architecture that organises socket connections and server-side threads to support coordinated, uninterrupted Text and Multimedia communication. The research focuses on how distinct communication paths and adaptive thread handling can manage messaging, file transfers, and overlapping bidirectional operations.

**Research focus:**
- Role-based organisation of socket connections for authentication, text signalling, and multimedia/file transfer, accounting for their distinct lifecycles.
- Adaptive server-side thread creation and assignment according to the current file-transfer state.
- A manual handshake mechanism for coordinating communication and thread-handling operations.
- Maintaining uninterrupted signalling and data-transfer workflows during overlapping upload and download operations.
- System-state modelling and experimental evaluation of individual file transfers under different hotspot network conditions.

**Manuscript status:** Unpublished research manuscript. Reviewed and appreciated by the project mentor. The manuscript is being retained for potential further academic development and journal submission.

---

## 🎓 Education

**B.Tech — Computer Science and Engineering**

Rajiv Gandhi University of Knowledge and Technologies (RGUKT), Ongole

Expected Graduation: 2027

CGPA: 8.01 / 10

---

## 🏅 Certifications & Achievements

- **NPTEL — Object-Oriented Software Development Using UML, Java and Patterns:** Elite, 72%.
- **TCS iON NQT — IT:** 2081.70 / 3000; Advanced Programming score: 73.81%.
- **1st Place — Project Expo, ORNATE'25:** Adaptive Full-Duplex Socket Middleware Project,
    Rajiv Gandhi University of Knowledge and Technologies, Ongole Campus, Academic Year 2024–25.

---

## 📌 Areas of Interest

- Backend engineering and database architecture.
- Financial transaction processing and distributed systems.
- Concurrency, networking and client-server communication.
- Application development and practical problem-solving.
- Exploring engineering approaches and turning ideas into working software.

---

## 🤝 Let's Connect

I'm open to connecting with developers, engineers, recruiters and people working on interesting software projects.

- **GitHub:** [github.com/jayadithyapraneeth](https://github.com/jayadithyapraneeth)
- **LinkedIn:** [open - LinkedIn profile](http://www.linkedin.com/in/jayadithya-praneeth-machavarapu-094a892b6)
- **Email:** [mail to - Jayadithya](mailto:machavarapujayadithyapraneeth@gmail.com)
