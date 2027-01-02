# ⚡ Module 1 — Topic 3: Condensed Summary

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

## Introduction to AWS Global Infrastructure (Rapid Revision Sheet)

> **Howzit! Need a 4-minute refresher before a practice test?**  
> This cheat sheet distills **AWS Global Infrastructure** down to the exact definitions, architectural rules, and decision trees tested on the **CLF-C02** exam.

---

## 🔑 1. Core Definitions at a Glance

| Term | One-Line Exam Definition | Key Technical Fact |
| :--- | :--- | :--- |
| **AWS Region** | A physical geographic area around the world where AWS clusters data centers (e.g., `af-south-1`). | Contains a **minimum of 3** Availability Zones; completely isolated from other Regions. |
| **Availability Zone (AZ)** | One or more discrete data centers with redundant power, networking, and connectivity within a Region. | Separated by kilometres (up to ~100 km) for disaster isolation; linked by ultra-low-latency private fiber. |
| **AWS Data Center** | The physical, high-security building housing servers, storage, and networking hardware. | An AZ = **1 or more** data centers (never assume 1 AZ = 1 data center). |
| **High Availability (HA)** | Keeping applications accessible with **minimal downtime** when a component fails. | Achieved by deploying across **at least 2 AZs** (e.g., Load Balancer + Multi-AZ). |
| **Fault Tolerance (FT)** | Designing a system to keep operating with **zero interruption** even if multiple components fail. | Active-active redundancy built into every layer; higher cost than basic HA. |

---

## 🌳 2. AWS Region Selection Decision Tree

When an exam question asks *"Which Region should a company choose?"*, follow this exact priority order:

```mermaid
flowchart TD
    Start(["🎯 Need to Choose an AWS Region"]) --> Q1{"1. Are there legal or data<br/>residency laws (POPIA / GDPR)?"}
    
    Q1 -->|Yes| A1["✅ Pick the Region inside that<br/>country/jurisdiction (e.g., af-south-1)"]
    Q1 -->|No| Q2{"2. Where are your<br/>end users located?"}
    
    Q2 --> A2["📍 Shortlist Regions closest to<br/>users to minimize latency"]
    A2 --> Q3{"3. Do all shortlisted Regions<br/>support required AWS services?"}
    
    Q3 -->|No| A3["🧰 Eliminate Regions missing<br/>the required service/feature"]
    Q3 -->|Yes| Q4{"4. Multiple Regions still qualify?"}
    A3 --> Q4
    
    Q4 -->|Yes| A4["💰 Pick the Region with the<br/>lowest pricing (e.g., us-east-1)"]
    Q4 -->|No| Final(["🚀 Deploy in Selected Region"])
    A1 --> Final
    A4 --> Final

    style Start fill:#232F3E,stroke:#FF9900,stroke-width:2px,color:#fff
    style Final fill:#1B660F,stroke:#fff,stroke-width:2px,color:#fff
    style Q1 fill:#37475A,stroke:#FF9900,color:#fff
    style Q2 fill:#37475A,stroke:#FF9900,color:#fff
    style Q3 fill:#37475A,stroke:#FF9900,color:#fff
    style Q4 fill:#37475A,stroke:#FF9900,color:#fff
```

---

## ⚖️ 3. Quick Architecture Rules (Do vs. Don't)

* **DO** deploy production workloads across **multiple Availability Zones** inside a Region to protect against localized outages (power failures, floods, fiber cuts).
* **DO** deploy across **multiple Regions** if your business requires global low latency or disaster recovery from a massive regional event.
* **DON'T** assume AWS replicates your data between Regions automatically—**you** control cross-Region replication (crucial for data sovereignty).
* **DON'T** put everything in a single AZ—if that AZ experiences an issue, your application goes offline.

---

## 🎯 4. 30-Second Exam Memory Hooks

1. **Coffee Shop Rule:** 1 shop = 1 AZ (a spilled latte shuts you down). Multiple shops across the city = Multi-AZ (customers walk down the street, business keeps running).
2. **Region Formula:** `1 AWS Region` → typically `3+ Availability Zones` → `1+ Discrete Data Centers per AZ`.
3. **Top Priority Rule:** **Compliance always beats cost.** Never pick a cheaper Region if it violates data residency laws.
4. **Shared Responsibility Tie-In:** AWS builds the resilient physical Global Infrastructure, **but you** are responsible for architecting your apps to use multiple AZs.

---

## 🔗 Navigation
* 🏠 **Topic Overview:** [README.md](./README.md)
* 📘 **Deep-Dive Notes:** [AWS Global Infrastructure Lesson.md](./AWS%20Global%20Infrastructure%20Lesson.md)
* 🧪 **Practice Lab:** [20 Scenario Exercises](./Exercises.md)
* ➡️ **Next Topic:** [The AWS Shared Responsibility Model](../The%20AWS%20Shared%20Responsibility%20Model/README.md)
* 📖 **AWS Service Bible Wiki:** [04. Global Infrastructure, Security & Compliance](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/04-Global-Infrastructure-and-Security-Compliance)
