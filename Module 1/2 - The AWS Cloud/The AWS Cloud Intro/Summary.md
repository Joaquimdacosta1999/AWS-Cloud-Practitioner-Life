# ⚡ Rapid Revision Sheet: What is Cloud Computing?

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

> **Purpose:** Use this 2-page cheat sheet right before practice tests or exam day to lock in the definitions, dates, and deployment models from Lesson 1.

---

## 📌 1. One-Sentence Definition
**Cloud computing** is the **on-demand delivery** of **IT resources** **over the internet** with **pay-as-you-go pricing**.

| Keyword | Exam Meaning |
| :--- | :--- |
| **On-demand** | Provision/deprovision in seconds; no sales reps, no long-term contracts. |
| **IT resources** | Compute (EC2), storage (S3), databases, networking, analytics. |
| **Over the internet** | Remote browser/API management from anywhere. |
| **Pay-as-you-go** | Zero upfront hardware CapEx; stop paying the instant you delete resources. |

---

## 🕰️ 2. Key AWS Milestones to Know
* **2003:** Amazon realizes its internal scaling tools can be offered as a service to other businesses.
* **November 2004:** First public AWS service launches — **Amazon Simple Queue Service (SQS)**.
* **2006:** Launch of **Amazon S3** (storage) and **Amazon EC2** (compute).

---

## 🧭 3. Exam Decision Tree: Choosing a Deployment Model

```mermaid
flowchart LR
    Q[Exam Scenario Clue] --> C1{100% in AWS / Cloud-Native?}
    C1 -- Yes --> R1[☁️ Cloud-Based]
    C1 -- No --> C2{100% Local Data Center / Virtualization?}
    C2 -- Yes --> R2[🖥️ On-Premises]
    C2 -- No --> C3{Local Compliance + Cloud Bursting / Multi-Cloud?}
    C3 -- Yes --> R3[🔄 Hybrid]

    style R1 fill:#FF9900,color:#000
    style R2 fill:#545B64,color:#fff
    style R3 fill:#1E8900,color:#fff
```

---

## 📊 4. Deployment Models Comparison Matrix

| Attribute | ☁️ Cloud-Based | 🖥️ On-Premises | 🔄 Hybrid |
| :--- | :--- | :--- | :--- |
| **Where hardware lives** | AWS Data Centers | Your own building / co-located facility | Both local data center & AWS |
| **Upfront hardware cost** | None ($0 CapEx) | High upfront hardware purchase | Mixed (existing local + pay-as-you-go cloud) |
| **Best Exam Use Case** | Startups, fast scaling, migrating apps fully to cloud | Ultra-low local latency, dedicated on-site hardware | Regulatory/data residency rules + seasonal cloud scaling |
| **Key Exam Note** | Build new or migrate existing apps | Uses virtualization, still considered legacy IT | Includes **multi-cloud** architectures |

---

## 🎯 5. Last-Second Memory Hooks
* **Need 2,000 TB today and 0 TB tomorrow?** $\rightarrow$ **Amazon S3 + Pay-as-you-go**.
* **Charity/Bank must keep sensitive records in-country, but needs cloud scaling for seasonal spikes?** $\rightarrow$ **Hybrid deployment**.
* **Why do AWS data centers exist?** $\rightarrow$ To house physical servers with **redundant power, cooling, and security** so customers don't have to manage infrastructure.

---

## 🔗 Navigation
* 🏠 **Topic Overview:** [README.md](./README.md)
* 📘 **Deep-Dive Notes:** [The AWS Cloud.md](./The%20AWS%20Cloud.md)
* 🧪 **Practice Lab:** [20 Scenario Exercises](./Exercises.md)
* ➡️ **Next Topic:** [Benefits of the AWS Cloud](../Benefits%20of%20the%20AWS%20Cloud/README.md)
* 📖 **AWS Service Bible Wiki:** [03. Cloud Deployment Models](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/03-Types-of-Cloud-Computing-Deployment-Models)
