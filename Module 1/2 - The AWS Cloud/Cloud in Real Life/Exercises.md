# 🧪 Active Recall Lab: 20 Scenario-Based Practice Questions

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC__Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

**Topic:** Cloud in Real Life: Infrastructure and Shared Responsibility (CLF-C02)

Howzit! I’m Joaquim. Passive reading doesn't pass certifications—active recall does. Below are 20 scenario-based CLF-C02 practice questions mixing multiple-choice, true/false, and real-world architecture challenges (including South African e-commerce and banking scenarios). Try to answer each one before expanding the solution!

---

## 🧭 Quick Mental Map Before You Start

```mermaid
flowchart LR
    Goal[Business Requirement] --> L[Low Global Latency / Data Residency]
    Goal --> HA[High Availability / Fault Tolerance]
    Goal --> SEC[Security & Compliance]
    L --> R[Multi-Region]
    HA --> AZ[Multi-AZ - Min 2 AZs]
    SEC --> OF[AWS: Security OF the Cloud]
    SEC --> IN[Customer: Security IN the Cloud]
```

---

### Question 1 (Multiple Choice — Core Architecture)
A Seattle-based e-commerce company notices that shoppers in Europe and Asia experience sluggish page loads during checkout because all servers are hosted in North America. Which AWS architectural strategy directly solves this problem?
* **A.** Increase the CPU and RAM of the existing servers in North America.
* **B.** Deploy identical application stacks across multiple AWS Regions closer to European and Asian customers.
* **C.** Move all servers into a single Availability Zone with higher network bandwidth.
* **D.** Ask AWS Support to physically move the customer's servers to London and Singapore.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** The further compute infrastructure is from end-users, the higher the network latency. Deploying applications into AWS Regions physically closer to customers (such as `eu-west-1` in Ireland and `ap-southeast-1` in Singapore) reduces network travel distance and speeds up response times.
* 🚨 **Exam Trap:** Vertical scaling (Option A) improves server processing speed, not the physical speed-of-light delay across undersea fiber cables.
</details>

---

### Question 2 (Multiple Choice — Resiliency)
A South African mobile banking app running in `af-south-1` (Cape Town) must remain operational with zero downtime even if a localized power grid failure or severe storm knocks out a data center facility. What is the most cost-effective AWS best practice to achieve this?
* **A.** Deploy the application across at least two Availability Zones (Multi-AZ) within `af-south-1`.
* **B.** Deploy the application in `af-south-1` and `ap-southeast-1` (Singapore).
* **C.** Purchase backup diesel generators and ship them to the AWS Cape Town facility.
* **D.** Run a single large server in `af-south-1a` and back it up manually every Sunday.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** A
* 🧠 **Explanation:** Deploying across multiple Availability Zones (Multi-AZ) inside a single Region provides high availability and fault tolerance. Because AZs are physically separated with independent power, cooling, and networking, an outage in one AZ allows automatic failover to another AZ.
* 🚨 **Exam Trap:** You do not need expensive Multi-Region replication (Option B) just to survive a single data center outage—Multi-AZ is the standard answer for HA and fault tolerance.
</details>

---

### Question 3 (True / False — Shared Responsibility)
**True or False:** Because AWS data centers hold PCI-DSS compliance certifications, an online retailer running its payment application on AWS is automatically PCI-DSS compliant without doing any additional security configuration.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** False
* 🧠 **Explanation:** Under the AWS Shared Responsibility Model, AWS's compliance certifications only cover the underlying physical infrastructure (*Security OF the Cloud*). The retailer is still responsible for configuring encryption, IAM access controls, network firewalls, and application-level security (*Security IN the Cloud*) to achieve full PCI-DSS compliance.
</details>

---

### Question 4 (Scenario — Startup Strategy)
A 4-person startup in Johannesburg builds an AI-powered weather and crop-monitoring platform and wants to serve farmers across Southern Africa, Europe, and Southeast Asia immediately upon launch without taking on massive upfront debt. How does AWS Global Infrastructure uniquely enable this?
* **A.** AWS lends the startup physical servers to install in local farming co-ops.
* **B.** AWS provides pre-built global Regions on a pay-as-you-go (OpEx) model, eliminating upfront Capital Expenditure (CapEx) for building data centers.
* **C.** AWS automatically translates the startup's code into every local language at no cost.
* **D.** AWS requires a 5-year upfront lease before granting access to Regions outside Africa.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** As highlighted in the *Cloud in Real Life* case study, AWS lays the global infrastructure groundwork in advance. Startups can deploy globally in minutes using variable operational expense (OpEx) instead of massive upfront capital investment (CapEx), leveling the playing field against large enterprises.
</details>

---

### Question 5 (Multiple Choice — Shared Responsibility Boundary)
In the global e-commerce scenario, which of the following tasks is AWS's responsibility (*Security OF the Cloud*)?
* **A.** Configuring password complexity and MFA for the company's store administrators.
* **B.** Encrypting customer credit card numbers stored in the database.
* **C.** Installing biometric access controls, security guards, and physical locks on data center doors.
* **D.** Patching the guest operating system and web server software running on virtual instances.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** C
* 🧠 **Explanation:** Physical security of data centers—including biometric scanners, guards, perimeter fencing, and physical hardware—belongs strictly to AWS (*Security OF the Cloud*). Options A, B, and D are customer responsibilities (*Security IN the Cloud*).
</details>

---

### Question 6 (Multiple Choice — Terminology)
Which term describes a system's ability to continue operating uninterrupted even when an underlying infrastructure component (such as an entire Availability Zone) fails?
* **A.** Low Latency
* **B.** Fault Tolerance
* **C.** Data Sovereignty
* **D.** Vertical Scaling

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** Fault tolerance is the built-in capability of a system to continue functioning without interruption when one or more components fail—achieved in AWS by replicating workloads across multiple Availability Zones with automatic failover.
</details>

---

### Question 7 (True / False — Availability Zones)
**True or False:** One AWS Availability Zone (AZ) always corresponds to exactly one single physical data center building.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** False
* 🧠 **Explanation:** An Availability Zone consists of **one or more discrete data centers**, each equipped with redundant power, networking, and connectivity, housed in separate facilities.
* 🚨 **Exam Trap:** Never select an answer stating that "1 AZ = 1 data center."
</details>

---

### Question 8 (Scenario — Data Residency & Compliance)
A Cape Town health-tech startup must comply with South Africa's POPIA regulations, which require sensitive patient records to remain physically stored within South African borders. Which AWS architectural choice satisfies this requirement?
* **A.** Deploy the database exclusively inside the `af-south-1` (Cape Town) Region.
* **B.** Enable automatic replication across all global AWS Regions for maximum speed.
* **C.** Store the data in `eu-west-1` (Ireland) because it has the most Availability Zones.
* **D.** Rely on AWS to automatically move data based on where doctors log in.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** A
* 🧠 **Explanation:** Customers retain full control over which AWS Region(s) store their data. Selecting `af-south-1` (Cape Town) ensures data stays inside South Africa unless the customer explicitly configures cross-Region replication.
</details>

---

### Question 9 (Multiple Choice — Operational Efficiency)
Why does adopting the AWS Shared Responsibility Model allow an e-commerce company's engineering team to innovate faster?
* **A.** AWS writes and deploys all of the company's frontend checkout code.
* **B.** Engineers no longer spend time managing physical data center security, hardware maintenance, and cooling, freeing them to focus on customer-facing features and application security.
* **C.** AWS eliminates the need for the company to ever manage user permissions or firewalls.
* **D.** AWS automatically resolves all software bugs in the retailer's mobile app.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** Offloading undifferentiated heavy lifting—like physical locks, server rack repairs, and power redundancy—to AWS allows internal teams to focus on higher-value business logic and securing their customer data.
</details>

---

### Question 10 (Multiple Choice — Regions in the Case Study)
In the *Cloud in Real Life* global e-commerce case study, which two specific AWS Regions did Alan mention as examples for expanding into Europe and Asia?
* **A.** `eu-central-1` (Frankfurt) and `ap-northeast-1` (Tokyo)
* **B.** `eu-west-1` (Ireland) and `ap-southeast-1` (Singapore)
* **C.** `eu-west-2` (London) and `ap-south-1` (Mumbai)
* **D.** `us-east-1` (N. Virginia) and `af-south-1` (Cape Town)

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
