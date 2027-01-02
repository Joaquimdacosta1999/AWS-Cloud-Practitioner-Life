# 🧠 Module 1 — Topic 4: Practice Exercises

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

> **Howzit! Ready to test your knowledge?**  
> Below are **20 CLF-C02 scenario, multiple-choice, and true/false questions** designed to catch common exam traps around **Security OF the Cloud** vs. **Security IN the Cloud**. Try answering each question before expanding the hidden solution!

---

## 🗺️ Quick Reference Map

```mermaid
flowchart LR
    SRM["🛡️ Shared Responsibility Model"] --> Cust["👤 Customer: Security IN the Cloud<br/>(Data, IAM, Guest OS, Patching, Firewalls)"]
    SRM --> Shared["🤝 Shared Controls<br/>(Patch Mgmt, Config Mgmt, Training)"]
    SRM --> AWS["☁️ AWS: Security OF the Cloud<br/>(Hardware, Facilities, Network, Hypervisor)"]

    style SRM fill:#232F3E,stroke:#FF9900,stroke-width:2px,color:#fff
    style Cust fill:#1B660F,stroke:#fff,color:#fff
    style Shared fill:#37475A,stroke:#FF9900,color:#fff
    style AWS fill:#FF9900,stroke:#232F3E,color:#000
```

---

## 📝 Practice Questions (1–20)

### 1. Multiple Choice — Operating System Patching on EC2
A startup company is running an application on Amazon EC2 in `af-south-1` (Cape Town). A critical security update is released for the guest operating system (OS). Who is responsible for applying this security patch?
- **A.** AWS, because the virtual machine runs on AWS hardware.
- **B.** The OS vendor, through automatic hypervisor injection.
- **C.** The customer (startup company), because customers manage their guest OS.
- **D.** AWS Support, once a ticket is opened.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: C**  
**Explanation:** Under the AWS Shared Responsibility Model, customers retain 100% control over their guest operating systems on Amazon EC2. AWS has no back door into your OS and cannot apply OS-level patches for you.
</details>

---

### 2. True / False — Golden Rule of Shared Responsibility
**True or False:** AWS is responsible for **Security IN the Cloud**, while the customer is responsible for **Security OF the Cloud**.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** **Exam Trap!** It is the exact opposite: **AWS** is responsible for **Security OF the Cloud** (physical infrastructure, network, hypervisor), and the **Customer** is responsible for **Security IN the Cloud** (data, IAM, guest OS, applications).
</details>

---

### 3. Scenario — The Home Builder Analogy
In the AWS Skill Builder course analogy, AWS is compared to a construction company that builds a house with strong walls, solid doors, and high-quality locks, while you are the homeowner. What does **locking the front door when you leave** represent in AWS?
- **A.** Installing biometric scanners at AWS data centers.
- **B.** Configuring Security Groups, IAM permissions, and access controls for your resources.
- **C.** Maintaining redundant backup generators in an Availability Zone.
- **D.** Isolating hypervisors on physical host servers.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B**  
**Explanation:** AWS builds the secure foundation (walls and locks), while you—the homeowner—must close and lock the doors by configuring network firewalls (Security Groups/NACLs) and IAM access policies.
</details>

---

### 4. Multiple Choice — AWS Responsibilities
Which of the following tasks is strictly **AWS's responsibility** under the Shared Responsibility Model?
- **A.** Configuring client-side encryption for files uploaded to Amazon S3.
- **B.** Creating and rotating IAM user credentials.
- **C.** Securing physical access to data centers with perimeter guards and biometric locks.
- **D.** Configuring inbound firewall rules on a Security Group.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: C**  
**Explanation:** Physical security of data centers, hardware disposal, and environmental controls are core parts of **Security OF the Cloud**, managed 100% by AWS.
</details>

---

### 5. True / False — Back-Door Access to Customer OS
**True or False:** If AWS detects a critical security vulnerability in your EC2 instance's Linux kernel, AWS engineers can log into your instance using a master administrative key to patch it for you.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** AWS does **not** have a back door into your operating system, nor does AWS keep copies of your SSH/encryption login keys. AWS can notify the account owner of known vulnerabilities, but only you can deploy patches to your OS.
</details>

---

### 6. Scenario — Data Access & Encryption in Healthcare
A South African medical aid provider stores sensitive patient health records in AWS to comply with **POPIA**. They configure strict IAM permissions and encrypt all records. Even if an administrator accidentally misconfigured a storage policy ("leaving the front door open"), why would unauthorized users still be unable to read the patient files?
- **A.** AWS automatically blocks all public internet traffic to South African accounts.
- **B.** Because the data is encrypted, unauthorized viewers only see unreadable encrypted content without the decryption keys.
- **C.** AWS manually reviews every file download request.
- **D.** Hypervisor isolation deletes unencrypted files automatically.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B**  
**Explanation:** Encrypting your data acts like locking valuables inside a safe inside your house—even if the front door is accidentally left open, anyone without the key only sees unreadable encrypted data.
</details>

---

### 7. Multiple Choice — Hypervisor Layer Ownership
Which party is responsible for securing the **virtualization / hypervisor layer** to ensure that one customer's EC2 instances cannot access another customer's workloads on the same physical host?
- **A.** The customer launching the EC2 instance.
- **B.** AWS.
- **C.** A third-party auditing firm.
- **D.** Both the customer and AWS equally.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B (AWS)**  
**Explanation:** Tenant isolation at the virtualization/hypervisor layer is part of **Security OF the Cloud** and is strictly managed by AWS.
</details>

---

### 8. Scenario — Shifting Responsibility with Managed Services
A company migrates its self-managed MySQL database from an **Amazon EC2** instance to **Amazon RDS** (a managed database service). How does this change responsibilities under the Shared Responsibility Model?
- **A.** AWS now takes over managing and patching the underlying OS and database engine, while the customer still manages data, encryption, and user access.
- **B.** AWS now owns the customer's database records and manages application-level user permissions.
- **C.** The customer is now responsible for physical server maintenance.
- **D.** There is no change; the customer must still SSH into the RDS host to patch the OS.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: A**  
**Explanation:** Moving from Infrastructure-as-a-Service (EC2) to a managed service (RDS) shifts OS and database patching to AWS, while customer data, access permissions, and encryption always remain with the customer.
</details>

---

### 9. True / False — Shared Controls
**True or False:** **Patch Management**, **Configuration Management**, and **Awareness & Training** are examples of **Shared Controls** where both AWS and the customer have responsibilities at their respective layers.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: True**  
**Explanation:** AWS patches and configures underlying infrastructure and trains AWS staff, while customers patch and configure their own guest OS/apps and train their own employees.
</details>

---

### 10. Multiple Choice — Customer Data Ownership
Regardless of whether you use Amazon EC2, Amazon RDS, Amazon S3, or AWS Lambda, who is ALWAYS responsible for **Customer Data** (deciding what data is stored, who can access it, and how access is granted or revoked)?
- **A.** AWS
- **B.** The Customer
- **C.** AWS Managed Services
- **D.** The local telecommunications provider

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B (The Customer)**  
**Explanation:** Customer data sits at the very top of the Shared Responsibility stack and is **always** 100% owned and controlled by the customer across every AWS service.
</details>

---

### 11. Scenario — Public vs. Private S3 Data
An e-commerce retailer in Johannesburg stores public product photos in one Amazon S3 bucket so any shopper on the internet can view them, and stores internal tax documents in a second S3 bucket restricted to two finance managers. Which party controls these access permissions?
- **A.** AWS automatically classifies product photos as public and tax files as private.
- **B.** The customer configures the bucket policies and IAM permissions to grant, manage, or revoke access.
- **C.** AWS Support configures S3 bucket permissions upon creation.
- **D.** Only root account holders at AWS can modify S3 visibility.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B**
**Explanation:** Under **Security IN the Cloud**, the customer always controls data classification, IAM policies, and Amazon S3 bucket permissions to decide what is public vs. private.
</details>

---

### 12. Multiple Choice — AWS Physical Security ("Security OF the Cloud")
Which of the following tasks is **100% AWS's responsibility** under the Shared Responsibility Model?
- **A.** Configuring IAM password policies for company employees
- **B.** Guarding physical data center perimeters, HVAC cooling, and decommissioning failed physical hard drives
- **C.** Patching the Linux guest operating system on an Amazon EC2 instance
- **D.** Encrypting sensitive customer credit card numbers before uploading to S3

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — Guarding physical data center perimeters, HVAC cooling, and decommissioning failed physical hard drives**  
**Explanation:** Everything physical—facilities, power, cooling, hardware maintenance, and storage media disposal—belongs to AWS (*Security OF the Cloud*).
</details>

---

### 13. Scenario — Patching on EC2 vs. Amazon RDS
A company runs one application on **Amazon EC2** (self-managed PostgreSQL) and another on **Amazon RDS** (managed PostgreSQL). Who is responsible for patching the underlying operating system in each case?
- **A.** AWS patches the OS for both EC2 and RDS.
- **B.** The customer patches the guest OS on EC2; AWS patches the underlying OS on RDS.
- **C.** The customer patches the OS for both EC2 and RDS.
- **D.** Neither party patches operating systems in the cloud.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — The customer patches the guest OS on EC2; AWS patches the underlying OS on RDS.**  
**Explanation:** Moving from IaaS (**EC2**) to a managed service (**RDS**) shifts underlying OS and database engine patching to AWS—while data, IAM, and encryption remain the customer's responsibility.
</details>

---

### 14. True / False — Shared Controls
**True or False:** Patch Management, Configuration Management, and Awareness & Training are examples of **Shared Controls** that apply to both AWS and the customer (in different layers).

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: True**  
**Explanation:** Both AWS and the customer perform these controls in their respective layers: AWS patches physical host infrastructure and trains AWS employees, while the customer patches guest OS/apps and trains their own staff.
</details>

---

### 15. Scenario — VPC Security Groups & Firewalls
A developer accidentally opens port `22` (SSH) to `0.0.0.0/0` in an Amazon EC2 Security Group, exposing an instance to brute-force login attempts. Who is responsible for fixing this firewall configuration?
- **A.** AWS Security Operations
- **B.** The Customer
- **C.** The local ISP
- **D.** AWS Billing Support

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — The Customer**  
**Explanation:** Network and firewall configuration inside your VPC (Security Groups, NACLs, route tables) is part of **Security IN the Cloud** and is 100% the customer's responsibility.
</details>

---

### 16. Multiple Choice — Hypervisor & Virtualization Layer
Who is responsible for securing and patching the **virtualization layer (hypervisor)** that isolates different customers' Amazon EC2 instances running on shared physical hardware?
- **A.** Each customer on the host
- **B.** AWS (*Security OF the Cloud*)
- **C.** Third-party antivirus vendors
- **D.** The guest operating system kernel

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — AWS (*Security OF the Cloud*)**  
**Explanation:** AWS owns and secures the physical host hardware, host OS, and hypervisor/virtualization layer so tenant workloads remain strictly isolated.
</details>

---

### 17. Scenario — Regulatory Compliance (POPIA / GDPR)
A South African e-commerce company deploys its web app on AWS in `af-south-1`. The CTO argues, *"Because AWS data centers are ISO 27001 and SOC 2 certified, our app is automatically POPIA compliant."* Is the CTO right?
- **A.** Yes — AWS certifications automatically cover all customer applications.
- **B.** No — compliance is shared; AWS certifies the underlying cloud infrastructure, while the customer must design and secure their application and data handling to meet POPIA.
- **C.** Yes — as long as the app uses Amazon S3.
- **D.** No — AWS has no compliance certifications.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — No — compliance is shared**  
**Explanation:** **Exam Trap!** Inheriting AWS infrastructure compliance controls reduces your audit burden, but it never replaces your responsibility to secure customer data and meet application-level regulations.
</details>

---

### 18. Multiple Choice — Abstracted Services (Amazon S3 & AWS Lambda)
When using abstracted services like **Amazon S3** or **AWS Lambda**, which security responsibilities STILL belong strictly to the customer?
- **A.** Physical server racks and cooling
- **B.** Host OS patching and hardware replacement
- **C.** Customer data, encryption settings, IAM access permissions, and application code
- **D.** Fiber-optic cabling between Availability Zones

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: C — Customer data, encryption settings, IAM access permissions, and application code**  
**Explanation:** Even with serverless/abstracted services where AWS manages the entire OS and runtime, **customer data and access control (IAM)** never leave the customer's responsibility.
</details>

---

### 19. True / False — AWS Back-Door Access to Customer EC2 Instances
**True or False:** If AWS detects an unpatched vulnerability in your Windows Server running on Amazon EC2, AWS engineers will automatically log into your EC2 instance and install the patch for you.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** AWS has **no back-door access** into your guest operating system or data. AWS may notify you of security advisories, but only you can log in and patch your EC2 guest OS.
</details>

---

### 20. Multiple Choice — The House Analogy
In Joaquim's House Analogy for the Shared Responsibility Model, AWS is the home builder who constructs strong walls, roof, and door locks (*Security OF the Cloud*). What represents the customer's role (*Security IN the Cloud*)?
- **A.** Pouring the concrete foundation
- **B.** Locking the front door, deciding who gets keys (IAM), and securing valuables in a safe (encryption)
- **C.** Maintaining the municipal power substation
- **D.** Manufacturing the steel locks

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — Locking the front door, deciding who gets keys (IAM), and securing valuables in a safe (encryption)**  
**Explanation:** Strong infrastructure alone doesn't protect an unlocked door—AWS builds the secure foundation, and you control access and data protection inside your environment.
</details>

---

## 🔗 Navigation
* 🏠 **Topic Overview:** [README.md](./README.md)
* 📘 **Deep-Dive Notes:** [The AWS Shared Responsibility Model Lesson.md](./The%20AWS%20Shared%20Responsibility%20Model%20Lesson.md)
* ⚡ **Rapid Revision:** [Summary.md](./Summary.md)
* ⬅️ **Previous Topic:** [Introduction to AWS Global Infrastructure](../Introduction%20to%20AWS%20Global%20Infrastructure/README.md)
* ➡️ **Next Section:** [3 - Cloud in Real Life](../../3%20-%20Cloud%20in%20Real%20Life/README.md)
* 📖 **AWS Service Bible Wiki:** [04. Global Infrastructure, Security & Compliance](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/04-Global-Infrastructure-and-Security-Compliance)
