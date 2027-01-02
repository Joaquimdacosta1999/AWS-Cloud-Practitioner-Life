# ⚡ Joaquim's Rapid Revision Summary: Cloud Introduction
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

---

## Overview 

New services can be provisioned quickly, without the upfront fixed expense. This allows enterprises, start-ups, small and medium-sized businesses, and customers in the public sector to access the building blocks they need to respond quickly to changing business requirements.

## 1. Visual Exam Decision Tree
Use this flowchart during practice tests when analyzing scenario questions:

```mermaid
flowchart LR
    Q{What is the scenario?} -->|User asks for data| C[Client-Server Model:<br/>Request → Validate → Respond]
    Q -->|Traffic spikes & drops| E[Elasticity:<br/>Provision & Deprovision]
    Q -->|Buying servers upfront| O[On-Premises Flaw:<br/>Over-Provisioning Waste]
    Q -->|Choosing server specs| W[Workload-Specific:<br/>Match CPU/RAM to Task]

    style Q fill:#ff9900,stroke:#232f3e,color:#000
```

---

## 2. Core Takeaways at a Glance
* **Client-Server Handshake:** Clients initiate requests; AWS virtual servers validate credentials and return responses.
* **Pay-As-You-Go:** Eliminate upfront capital expenses (**CapEx**). Spin up resources when needed and stop paying the moment you deprovision them.
* **Right-Sized Compute:** Pick specialized instance families (Compute, Memory, Storage, or General Purpose) rather than a one-size-fits-all machine.

---

## 🔑 Key Exam Vocabulary
* **Provisioning:** Allocating and starting up AWS resources on demand.
* **Deprovisioning:** Shutting down and releasing cloud resources to stop billing immediately.
* **Elasticity:** Automatically expanding and shrinking capacity to match live workload traffic.
* **Over-Provisioning:** Buying excess physical hardware for peak loads that sits idle during quiet periods.

---

## 🔗 Navigation
* 🏠 **Topic Overview:** [README.md](./README.md)
* 📘 **Deep-Dive Notes:** [Welcome to AWS Cloud Practitioner Essentials.md](./Welcome%20to%20AWS%20Cloud%20Practitioner%20Essentials.md)
* 🧪 **Practice Lab:** [20 Scenario Exercises](./Exercises.md)
* ➡️ **Next Section:** [2 - The AWS Cloud](../2%20-%20The%20AWS%20Cloud/README.md)
* 📖 **AWS Service Bible Wiki:** [01. Introduction & What is Cloud Computing](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/01-Introduction-and-What-is-Cloud-Computing)
