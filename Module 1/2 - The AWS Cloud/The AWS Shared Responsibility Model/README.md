# 🛡️ Module 1 — Topic 4: The AWS Shared Responsibility Model

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

> **Howzit! I'm Joaquim.** Welcome to my study hub for **The AWS Shared Responsibility Model**.  
> When moving to the cloud, security isn't a one-sided job—it's a partnership. Just like a builder constructs a house with solid walls and strong locks, **AWS secures the cloud infrastructure**, while **you, the homeowner, are responsible for locking your doors and protecting everything inside**.

---

## 🎯 Lesson Objectives Checklist
- [x] Describe and differentiate between **customer responsibilities**, **AWS responsibilities**, and **shared responsibilities** in the AWS Cloud.
- [x] Describe the core components of the **AWS Shared Responsibility Model** (*Security OF the Cloud* vs. *Security IN the Cloud*).
- [x] Understand how responsibility shifts depending on the AWS service model used (IaaS vs. Managed Services).

---

## 📂 Topic Repository Files

| File | Purpose | Est. Read Time |
| :--- | :--- | :--- |
| 📄 **[`README.md`](./README.md)** | Topic dashboard, visual responsibility split, and navigation *(You are here)* | 2 mins |
| 📘 **[`The AWS Shared Responsibility Model Lesson.md`](./The%20AWS%20Shared%20Responsibility%20Model%20Lesson.md)** | Full architectural stack breakdown, house analogy, service shifts & Exam Traps | 10 mins |
| ⚡ **[`Summary.md`](./Summary.md)** | 2-page rapid revision cheat sheet & responsibility decision tree | 4 mins |
| 🧠 **[`Exercises.md`](./Exercises.md)** | 20 CLF-C02 scenario questions with hidden `<details>` answers | 15 mins |

---

## 🗺️ Shared Responsibility Flow & Stack Split

```mermaid
flowchart TD
    SRM["🛡️ AWS Shared Responsibility Model<br/>(A Partnership for Cloud Security)"]

    SRM --> Customer["👤 CUSTOMER: Security IN the Cloud<br/>(Data, IAM, OS Patching, Firewall Rules)"]
    SRM --> Shared["🤝 SHARED CONTROLS<br/>(Patch Management, Config Management, Awareness)"]
    SRM --> AWS["☁️ AWS: Security OF the Cloud<br/>(Hardware, Facilities, Network, Hypervisor)"]

    Customer --> C1["🔐 Customer Data & Client-Side Encryption"]
    Customer --> C2["🖥️ Guest OS, Applications & Identity (IAM)"]
    Customer --> C3["🌐 Network Traffic & Security Groups"]

    AWS --> A1["🏢 Physical Data Centers & Environmental Controls"]
    AWS --> A2["🔌 Compute, Storage, Database & Network Hardware"]
    AWS --> A3["⚙️ Virtualization / Hypervisor Isolation Layer"]

    style SRM fill:#232F3E,stroke:#FF9900,stroke-width:2px,color:#fff
    style Customer fill:#1B660F,stroke:#fff,stroke-width:1.5px,color:#fff
    style Shared fill:#37475A,stroke:#FF9900,stroke-width:1.5px,color:#fff
    style AWS fill:#FF9900,stroke:#232F3E,stroke-width:1.5px,color:#000
```

---

## 💡 Joaquim's Core Takeaways
1. **OF vs. IN is the Golden Rule:** AWS is responsible for **Security OF the Cloud** (physical data centers, hardware, network, and hypervisor). You are responsible for **Security IN the Cloud** (your data, access permissions, applications, and guest OS).
2. **No Back Doors into Your OS:** AWS cannot log into your EC2 operating system or install OS security patches for you—just like a home builder doesn't keep a spare key to lock your front door when you leave.
3. **You Own Your Data & Encryption:** Whether complying with South Africa's **POPIA** or locking down sensitive financial records, you control who accesses your data, how permissions are granted/revoked, and whether client-side/server-side encryption is enabled.

---

⬅️ **Previous:** [Introduction to AWS Global Infrastructure](../Introduction%20to%20AWS%20Global%20Infrastructure/README.md) | 🏠 **Section Hub:** [2 - The AWS Cloud](../README.md) | ➡️ **Next:** [3 - Cloud in Real Life](../../3%20-%20Cloud%20in%20Real%20Life/README.md) | 📖 **Wiki:** [04. Global Infra & Compliance](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/04-Global-Infrastructure-and-Security-Compliance)
