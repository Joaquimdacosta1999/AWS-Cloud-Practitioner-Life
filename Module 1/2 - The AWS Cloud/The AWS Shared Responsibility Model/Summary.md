# ⚡ Module 1 — Topic 4: Condensed Summary

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)


## The AWS Shared Responsibility Model 

> **Howzit!** Need a 4-minute refresher before a practice test?  
> This cheat sheet distills **The AWS Shared Responsibility Model** down to the exact boundaries, service shifts, and decision trees tested on the **CLF-C02** exam.

---

## 🔑 1. Core Concepts & Key Terms

| Concept / Layer | Owner | Exam-Ready Definition |
| :--- | :---: | :--- |
| **Security OF the Cloud** | **AWS** | Protecting physical data centers, hardware, global fiber network, and hypervisor virtualization isolation. |
| **Security IN the Cloud** | **Customer** | Protecting customer data, IAM permissions, encryption, applications, firewall rules, and guest operating systems. |
| **Shared Controls** | **Both** | Practices shared across different stack layers: **Patch Management**, **Configuration Management**, and **Awareness & Training**. |
| **Customer Data** | **Customer** | Always 100% owned and controlled by the customer—regardless of which AWS service is used. |
| **Hypervisor Isolation** | **AWS** | Ensures virtual machines belonging to different AWS customers on the same physical server remain completely isolated. |

---

## 🌳 2. Exam Responsibility Decision Tree

When a CLF-C02 question asks **"Who is responsible for..."**, follow this priority tree:

```mermaid
flowchart TD
    A["❓ Who is responsible for this security task?"] --> B{"Is it physical hardware, data center,<br/>global network, or hypervisor?"}
    B -- Yes --> C["☁️ AWS<br/>(Security OF the Cloud)"]
    B -- No --> D{"Is it a Managed / Abstract Service<br/>(RDS, Lambda, S3, DynamoDB)?"}
    D -- "No (IaaS / EC2)" --> E["👤 CUSTOMER<br/>(Guest OS, Firewall, IAM, Encryption, Data)"]
    D -- Yes --> F{"Is it underlying OS patching<br/>or physical server maintenance?"}
    F -- Yes --> C
    F -- "No (Data, IAM, Access, Encryption)" --> G["👤 CUSTOMER<br/>(Security IN the Cloud)"]
```

---

## 📊 3. Rapid Responsibility Matrix

| Security Task | AWS | Customer |
| :--- | :---: | :---: |
| Physical data center guards, perimeter fencing & biometric locks | ✅ | ❌ |
| Physical storage media decommissioning & hardware disposal | ✅ | ❌ |
| Hypervisor & host OS patching on physical infrastructure | ✅ | ❌ |
| Guest OS patching & local user accounts on Amazon EC2 | ❌ | ✅ |
| Configuring Security Groups, Network ACLs (NACLs) & VPC routing | ❌ | ✅ |
| Granting, managing, and revoking IAM & S3 bucket access | ❌ | ✅ |
| Client-side encryption & managing encryption keys | ❌ | ✅ |
| Training internal developers & staff on cloud security | ❌ | ✅ |

---

## 🎯 4. 30-Second Exam Takeaways

1. **The House Analogy:** AWS builds strong walls and locks (**OF** the cloud). You close and lock the front door, decide who gets a key, and put valuables in a safe (**IN** the cloud).
2. **No Back Doors:** AWS has zero back-door access into your EC2 OS—if a vulnerability is found in your OS, AWS can notify you, but only you can apply the patch.
3. **Service Shifts Only Change Infrastructure Duties:** Moving from EC2 to RDS or Lambda shifts OS/database patching to AWS, but customer data, IAM permissions, and encryption remain 100% yours.
4. **Compliance is Shared:** AWS certifies infrastructure compliance (ISO 27001, SOC 2), but you are responsible for making sure your workloads comply with laws like **POPIA**, **GDPR**, or **HIPAA**.

---

⬅️ **Deep-Dive Notes:** [The AWS Shared Responsibility Model Lesson.md](./The%20AWS%20Shared%20Responsibility%20Model%20Lesson.md) | 🏠 **Topic Overview:** [README.md](./README.md) | ➡️ **Practice Lab:** [Exercises.md](./Exercises.md) | 📖 **Wiki:** [04. Global Infra & Compliance](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/04-Global-Infrastructure-and-Security-Compliance)