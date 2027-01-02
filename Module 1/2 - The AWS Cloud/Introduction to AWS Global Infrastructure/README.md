# 🌍 Module 1 — Topic 3: Introduction to AWS Global Infrastructure

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)


> **Howzit! I'm Joaquim.** Welcome to my study hub for **Introduction to AWS Global Infrastructure**. "The cloud" isn't magic floating in the sky—it's massive, hyper-secure physical engineering on the ground. In this lesson, I break down how AWS organizes its physical hardware into **Data Centers**, **Availability Zones (AZs)**, and **Regions** (including our very own **Africa (Cape Town) `af-south-1`** Region) to deliver **High Availability** and **Fault Tolerance**.

---

## 🎯 Lesson Objectives Checklist

- [x] Define **AWS Data Centers**, **Availability Zones (AZs)**, and **AWS Regions**.
- [x] Understand how physical isolation and low-latency fiber interconnects prevent single points of failure.
- [x] Explain the architectural benefits of **High Availability** and **Fault Tolerance**.
- [x] Master the 4 key factors for selecting an AWS Region (Compliance, Latency, Services, Pricing).

---

## 📂 Topic Repository Files

| File | Purpose | Est. Read Time |
| :--- | :--- | :--- |
| 📄 **[`README.md`](./README.md)** | Topic dashboard, visual architecture map, and navigation *(You are here)* | 2 mins |
| 📘 **[`AWS Global Infrastructure Lesson.md`](./AWS%20Global%20Infrastructure%20Lesson.md)** | Full architectural breakdown, South African scenarios, Mermaid diagrams & Exam Traps | 10 mins |
| ⚡ **[`Summary.md`](./Summary.md)** | 2-page rapid revision cheat sheet & Region selection decision tree | 4 mins |
| 🧠 **[`Exercises.md`](./Exercises.md)** | 20 CLF-C02 scenario questions with hidden `<details>` answers | 15 mins |

---

## 🗺 Global Infrastructure Hierarchy

```mermaid
flowchart TD
    G[🌐 AWS Global Infrastructure] --> R1[🇿🇦 AWS Region: Africa Cape Town<br/>af-south-1]
    G --> R2[🇪🇺 AWS Region: Europe Ireland<br/>eu-west-1]
    
    R1 --> AZ1[🏢 Availability Zone 1<br/>af-south-1a]
    R1 --> AZ2[🏢 Availability Zone 2<br/>af-south-1b]
    R1 --> AZ3[🏢 Availability Zone 3<br/>af-south-1c]
    
    AZ1 <-->|Ultra-Low Latency<br/>Encrypted Fiber| AZ2
    AZ2 <-->|Ultra-Low Latency<br/>Encrypted Fiber| AZ3
    
    AZ1 --> DC1[🖥️ Discrete Data Center A]
    AZ1 --> DC2[🖥️ Discrete Data Center B]

    style G fill:#232F3E,stroke:#FF9900,stroke-width:2px,color:#fff
    style R1 fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#000
    style R2 fill:#37475A,stroke:#FF9900,stroke-width:1px,color:#fff
    style AZ1 fill:#1B660F,stroke:#fff,stroke-width:1px,color:#fff
    style AZ2 fill:#1B660F,stroke:#fff,stroke-width:1px,color:#fff
    style AZ3 fill:#1B660F,stroke:#fff,stroke-width:1px,color:#fff
```

---

## 💡 Joaquim's Core Takeaways

1. **Physical Isolation = Survival:** Availability Zones inside a Region are separated by meaningful physical distance (up to ~100 km / 60 miles) on independent flood plains and power grids—crucial in South Africa when thinking about grid stability—yet close enough for synchronous replication.
2. **Design for Failure:** AWS builds resilient infrastructure, **but High Availability isn't automatic for your app**. If you deploy a single EC2 instance in one AZ, a localized failure still takes you down. Multi-AZ is your best friend.
3. **Data Sovereignty Matters:** Choosing a Region like `af-south-1` (Cape Town) isn't just about fast ping times for local users; it's often a strict legal requirement under laws like **POPIA** (Protection of Personal Information Act).

---

⬅️ **Previous:** [Benefits of the AWS Cloud](../Benefits%20of%20the%20AWS%20Cloud/README.md) | 🏠 **Section Hub:** [2 - The AWS Cloud](../README.md) | ➡️ **Next:** [The AWS Shared Responsibility Model](../The%20AWS%20Shared%20Responsibility%20Model/README.md) | 📖 **Wiki:** [04. Global Infra & Compliance](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/04-Global-Infrastructure-and-Security-Compliance)
