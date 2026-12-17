<div align="center">

<img width="100%" alt="Sohan Sahu - Java Backend Developer" src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:0B1220,50:102A43,100:087EBA&text=Sohan%20Sahu&fontSize=58&fontColor=FFFFFF&fontAlignY=45&desc=JAVA%20BACKEND%20DEVELOPER%20%7C%20SPRING%20BOOT%20%7C%20POSTGRESQL&descSize=15&descAlignY=65" />

### Building secure, reliable and maintainable backend systems.

*Correctness first. Security by design. Engineering with purpose.*

<a href="https://linkedin.com/in/sohan-sahu-90a176229"><img src="https://img.shields.io/badge/LinkedIn-Connect-0E7490?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="mailto:sohansahu134589@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-0E7490?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1117" alt="Email" /></a>
<a href="https://github.com/Sohan5002"><img src="https://img.shields.io/badge/GitHub-Portfolio-0E7490?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="GitHub" /></a>

**Java Backend Developer · Backend Engineer · SDE-1**

Bengaluru, India

</div>

## Sohan Sahu: Java Backend Developer

Java 21 · Spring Boot · Spring Security · Hibernate / JPA · PostgreSQL · JWT · REST APIs. Building **PayFlow**, a microservices-oriented payment system, as my primary engineering project.

| At a glance | |
| --- | --- |
| **Targeting** | Java Backend Developer · Backend Engineer · SDE-1 · Associate Software Engineer |
| **Primary stack** | Java 21, Spring Boot, Spring Security, Hibernate / JPA, PostgreSQL, Maven |
| **Featured project** | [PayFlow](https://github.com/Sohan5002/PayFlow): payment system, under active development (Auth and Wallet foundations built) |
| **Current role** | Junior Analyst, Deduce Technologies (data quality and validation) |
| **Education** | B.Tech Information Technology, 2025 |
| **Location** | Bengaluru, India |
| **Contact** | [LinkedIn](https://linkedin.com/in/sohan-sahu-90a176229) · [sohansahu134589@gmail.com](mailto:sohansahu134589@gmail.com) |

---

## 01 / ENGINEERING PROFILE

I'm an Information Technology graduate currently working as a **Junior Analyst at Deduce Technologies** and developing my skills toward Java Backend Engineering.

My primary engineering focus is building backend applications using **Java 21, Spring Boot, Spring Security and PostgreSQL**.

I am particularly interested in:

- Secure authentication and authorization.
- REST API design and backend architecture.
- Database integrity and transactional systems.
- Service-to-service communication.
- Writing maintainable and testable code.

I believe good backend engineering is not just about making an API work — it is about making it secure, predictable and reliable.

<details>
<summary><b>Professional background</b></summary>

<br>

- B.Tech in Information Technology — Technocrats Institute of Technology (2021–2025)
- Junior Analyst — Deduce Technologies, Bengaluru (April 2026–Present)
- Primary language — Java 21
- Current engineering project — PayFlow

</details>

---

## 02 / TECHNOLOGY STACK

<div align="center">

**BACKEND ENGINEERING**

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,maven&theme=dark" alt="Java, Spring, Hibernate and Maven" />

**DATABASES & INFRASTRUCTURE**

<img src="https://skillicons.dev/icons?i=postgres,mysql,docker,git,github&theme=dark" alt="PostgreSQL, MySQL, Docker, Git and GitHub" />

**DEVELOPMENT TOOLS**

<img src="https://skillicons.dev/icons?i=idea,postman&theme=dark" alt="IntelliJ IDEA and Postman" />

</div>

<br>

| Category                | Technologies                            |
| ----------------------- | --------------------------------------- |
| Language                | Java 21                                 |
| Backend                 | Spring Boot, Spring Security, REST APIs |
| Persistence             | Hibernate, JPA                          |
| Security                | JWT Authentication                      |
| Database                | PostgreSQL, MySQL                       |
| Build & Version Control | Maven, Git, GitHub                      |
| Tools                   | IntelliJ IDEA, Docker, Postman          |

<sub>Technologies are listed according to actual implementation and working knowledge; not all represent production-level expertise.</sub>

---

## 03 / FEATURED ENGINEERING PROJECT

<div align="center">

<a href="https://github.com/Sohan5002/PayFlow"><img src="https://img.shields.io/badge/PROJECT-PAYFLOW-0EA5E9?style=for-the-badge&logo=github&logoColor=white" alt="PayFlow project" /></a>

# PayFlow

### Backend Payment System

A Java and Spring Boot based payment-system project with a microservices-oriented architecture.

<sub>Currently under active development · Not production-ready</sub>

</div>

### Architecture at a glance

```mermaid
flowchart TD
    Client([Client / API Consumer])

    Auth["Auth Service<br/>In Progress"]
    Wallet["Wallet Service<br/>In Progress"]

    Common[["PayFlow Common<br/>Shared Security Components"]]

    AuthDB[(Auth PostgreSQL)]
    WalletDB[(Wallet PostgreSQL)]

    Transaction["Transaction Service<br/>Planned"]
    Ledger["Ledger Service<br/>Planned"]
    Kafka["Kafka<br/>Not Implemented"]

    Client --> Auth
    Client --> Wallet

    Auth --> AuthDB
    Wallet --> WalletDB

    Auth -. "JWT / Service Token" .-> Wallet

    Common -.-> Auth
    Common -.-> Wallet

    Wallet -.-> Transaction
    Transaction -.-> Ledger
    Transaction -.-> Kafka

    classDef implemented fill:#0E7490,stroke:#67E8F9,color:#FFFFFF
    classDef progress fill:#102A43,stroke:#F59E0B,color:#FFFFFF
    classDef planned fill:#202833,stroke:#64748B,color:#CBD5E1,stroke-dasharray:5 5
    classDef missing fill:#202020,stroke:#B91C1C,color:#FCA5A5,stroke-dasharray:2 4

    class Common implemented
    class Auth,Wallet,AuthDB,WalletDB progress
    class Transaction,Ledger planned
    class Kafka missing
```

<sub>Legend: cyan = implemented · amber = in progress · grey dashed = planned · red dashed = not implemented.</sub>

### Implementation progress

| Component                              | Current status                                      |
| -------------------------------------- | --------------------------------------------------- |
| Auth Service                           | In progress                                         |
| JWT authentication foundation          | Implemented; final verification pending             |
| Service-to-service security foundation | Implemented; final verification pending             |
| Shared Common Module                   | Implemented                                         |
| PostgreSQL integration                 | Configured                                          |
| Wallet entities and repositories       | Implemented                                         |
| Wallet security configuration          | Initial configuration; runtime verification pending |
| Wallet business logic and APIs         | Under development                                   |
| Transaction Service                    | Planned                                             |
| Ledger Service                         | Planned                                             |
| Kafka integration                      | Not implemented                                     |

### Engineering concepts being explored

- RSA-based JWT authentication.
- User identity and service identity separation.
- Shared security configuration.
- Relational database modelling.
- Wallet ownership and transaction integrity.
- Service boundaries and backend API design.

**Technology:** Java 21 · Spring Boot · Spring Security · JWT · Hibernate / JPA · PostgreSQL · Maven

<div align="center">

<a href="https://github.com/Sohan5002/PayFlow"><img src="https://img.shields.io/badge/EXPLORE%20PAYFLOW-View%20Source-0284C7?style=for-the-badge&logo=github&logoColor=white" alt="Explore PayFlow source code" /></a>

</div>

---

## 04 / ENGINEERING FUNDAMENTALS

| Foundation                   | Areas of focus                                        |
| ---------------------------- | ----------------------------------------------------- |
| Data Structures & Algorithms | Problem solving, complexity analysis                  |
| Object-Oriented Programming  | Encapsulation, abstraction, inheritance, polymorphism |
| DBMS                         | SQL, relational modelling, transactions               |
| Operating Systems            | Processes, threads, memory and concurrency            |
| Computer Networks            | HTTP, APIs, client-server communication               |

---

## 05 / CURRENT ENGINEERING FOCUS

<div align="center">

| Focus area | Direction                                  |
| :--------: | ------------------------------------------ |
|   **01**   | Java problem solving and implementation    |
|   **02**   | Spring Boot backend development            |
|   **03**   | JWT authentication and authorization       |
|   **04**   | Database transactions and data consistency |
|   **05**   | Testing, Docker and deployment             |

</div>

---

## 06 / PROFESSIONAL EXPERIENCE

**Junior Analyst — Deduce Technologies**

<sub>Bengaluru, India · April 2026 – Present</sub>

- Perform structured data cleaning, mapping and validation.
- Work on POI categorization and data quality assurance.
- Follow client-specific data standards and quality workflows.
- Use SQL and Python occasionally for data-related tasks.

My current role has strengthened my attention to data accuracy, validation and systematic problem-solving — skills I also value in backend engineering.

### Education

**B.Tech, Information Technology**

Technocrats Institute of Technology

<sub>2021–2025 · CGPA: 7.5</sub>

---

## 07 / GITHUB ACTIVITY

<div align="center">

<a href="https://github.com/Sohan5002"><img height="170" src="https://github-readme-stats.vercel.app/api?username=Sohan5002&show_icons=true&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=22D3EE&text_color=C9D1D9&hide=contribs" alt="GitHub statistics" /></a>
<a href="https://github.com/Sohan5002"><img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sohan5002&layout=compact&hide_border=true&bg_color=0D1117&title_color=38BDF8&text_color=C9D1D9&langs_count=6" alt="Most used programming languages" /></a>

</div>

---

## 08 / LET'S CONNECT

I'm interested in opportunities where I can contribute to backend engineering, solve meaningful technical problems and grow alongside experienced engineers.

<div align="center">

<a href="https://linkedin.com/in/sohan-sahu-90a176229">LinkedIn</a> ·
<a href="mailto:sohansahu134589@gmail.com">Email</a> ·
<a href="https://github.com/Sohan5002">GitHub</a>

<br><br>

*Building with purpose. Learning through implementation. Improving every day.*

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:087EBA,100:0B1220&height=100&section=footer" />

</div>
