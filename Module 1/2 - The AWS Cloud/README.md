# ☁️ Module 1: The AWS Cloud — What is Cloud Computing?

![Progress](https://img.shields.io/badge/Progress-Module%201%20of%2011-blue?style=for-the-badge)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC__Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)
[![AWS Skill Builder](https://img.shields.io/badge/AWS-Skill%20Builder-FF9900?style=for-the-badge)](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7)


> **I’m Joaquim.** Welcome to my **AWS Cloud Practitioner (CLF-C02)** learning log. In this section, I break down the core definition of cloud computing, how Amazon evolved from an online bookstore into a global cloud pioneer, and how businesses choose between **Cloud**, **On-Premises**, and **Hybrid** deployments.

---

## 📊 Section Progress & Navigation

| File | Purpose | Study Time | Status |
| :--- | :--- | :--- | :--- |
| 📄 **[README.md](README.md)** | High-level dashboard & learning map | 3 mins | ✅ Done |
| 📘 **[What-is-Cloud-Computing.md](./The%20AWS%20Cloud.md)** | Deep-dive notes, analogies & exam traps | 15 mins | ✅ Done |
| ⚡ **[Summary-Revision.md](./Summary.md)** | Rapid 2-page CLF-C02 exam cheat sheet | 5 mins | ✅ Done |
| 🧠 **[Practice-Questions.md](./Exercises.md)** | 20 scenario-based questions with hidden answers | 20 mins | ✅ Done |

---

## 🗺️ How This Lesson Connects to the Bigger Picture

```mermaid
flowchart LR
    A[🏢 Early 2000s Amazon.com<br/>Internal Scaling Challenges] --> B[💡 2003–2006 AWS Launch<br/>SQS, S3 & EC2]
    B --> C[☁️ Core Cloud Definition<br/>On-Demand + Internet + Pay-As-You-Go]
    C --> D{🎯 Deployment Strategy}
    D --> E[☁️ Cloud-Based<br/>All-in on AWS]
    D --> F[🖥️ On-Premises<br/>Private Data Center]
    D --> G[🔄 Hybrid<br/>Best of Both Worlds]

    style C fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:#000
    style D fill:#232F3E,stroke:#FF9900,stroke-width:2px,color:#fff
```

---

## 🎯 Core Learning Objectives
* **Define cloud computing** using the four official AWS pillars.
* **Trace AWS's origin story** from internal e-commerce tooling to public cloud services.
* **Compare and contrast** the three cloud deployment models: **Cloud**, **On-Premises**, and **Hybrid**.

---

## 💡 Joaquim’s Top 3 Takeaways
1. **Cloud isn't magic—it's someone else's data center:** Every file in Amazon S3 or virtual server in EC2 still lives on physical hardware with redundant power, cooling, and security. You just rent it via your browser instead of buying it upfront.
2. **Elasticity saves cash:** Just like topping up prepaid electricity or mobile data instead of buying a power station, **pay-as-you-go** means you stop paying the second you delete or deprovision resources.
3. **Hybrid is the real-world default for big enterprises:** Many South African banks and local charities keep sensitive data on-premises for strict POPIA/data residency compliance while bursting to AWS for heavy analytics or seasonal traffic spikes.

---

⬅️ **Previous:** [Module 1 Introduction](../1%20-%20Welcome%20to%20AWS%20Cloud%20Practitioner%20Essentials/) | ➡️ **Next:** [Benefits of the AWS Cloud](../)
