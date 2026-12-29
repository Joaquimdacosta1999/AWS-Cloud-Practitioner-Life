# ⚡ Joaquim's Rapid Revision Summary: Cloud Introduction

**Last Updated:** December 28, 2026  

---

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

