# 🧠 Module 1 — Topic 3: Practice Exercises

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

## Introduction to AWS Global Infrastructure (20 Exam-Style Questions)

> **Howzit! Ready to test your knowledge?**  
> Below are **20 CLF-C02 scenario, multiple-choice, and true/false questions** designed to catch common exam traps. Try answering each one before expanding the hidden solution!

---

## 🗺️ Quick Reference Map

```mermaid
flowchart LR
    R["🌍 AWS Region<br/>(Min. 3 AZs)"] --> AZ1["🏢 AZ 1<br/>(1+ Data Centers)"]
    R --> AZ2["🏢 AZ 2<br/>(1+ Data Centers)"]
    R --> AZ3["🏢 AZ 3<br/>(1+ Data Centers)"]
    AZ1 <-->|"Low-Latency Fiber"| AZ2
    AZ2 <-->|"Low-Latency Fiber"| AZ3

    style R fill:#232F3E,stroke:#FF9900,stroke-width:2px,color:#fff
    style AZ1 fill:#1B660F,stroke:#fff,color:#fff
    style AZ2 fill:#1B660F,stroke:#fff,color:#fff
    style AZ3 fill:#1B660F,stroke:#fff,color:#fff
```

---

## 📝 Practice Questions (1–20)

### 1. Multiple Choice — High Availability Design
A Cape Town fintech startup is launching a payment API on AWS. They want to ensure that if a localized power failure or municipal fiber cut occurs, the API remains operational with minimal downtime. Which deployment strategy should they use?
- **A.** Deploy two EC2 instances inside the same Availability Zone (`af-south-1a`).
- **B.** Deploy EC2 instances across at least two Availability Zones (`af-south-1a` and `af-south-1b`) behind a Load Balancer.
- **C.** Rely on AWS to automatically migrate a single EC2 instance to another AZ during an outage.
- **D.** Store all application code in a single Amazon S3 bucket in `af-south-1`.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B**  
**Explanation:** Deploying across multiple Availability Zones inside a Region protects against localized outages (power, flood, fiber cut). AWS does **not** automatically move a single EC2 instance to another AZ—you must architect for Multi-AZ high availability.
</details>

---

### 2. True / False — Data Center Ratio
**True or False:** Every AWS Availability Zone consists of strictly one physical data center.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** **Exam Trap!** An Availability Zone is made up of **one or more** discrete data centers, each equipped with redundant power, networking, and connectivity.
</details>

---

### 3. Scenario — Data Residency & Compliance
A healthcare provider in Johannesburg must comply with South Africa's **POPIA** regulations, which mandate that patient medical records remain physically inside South Africa. They notice that `us-east-1` (N. Virginia) is cheaper than `af-south-1` (Cape Town). Which Region must they select?
- **A.** `us-east-1` (N. Virginia) to optimize cloud costs.
- **B.** `eu-west-1` (Ireland) because GDPR is stricter than POPIA.
- **C.** `af-south-1` (Cape Town) to satisfy legal compliance and data governance.
- **D.** Any Region, because AWS automatically stores backups in the customer's home country.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: C**  
**Explanation:** When choosing an AWS Region, **Compliance and Data Governance always take top priority** over pricing or latency.
</details>

---

### 4. Multiple Choice — Minimum AZ Count
According to AWS Global Infrastructure design, what is the minimum number of physically separate Availability Zones within an AWS Region?
- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 5

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: C (3)**  
**Explanation:** Every modern AWS Region consists of **a minimum of three** physically separate Availability Zones to guarantee multi-zone redundancy. *(Note: Best practice for your own app deployment is at least 2 AZs, while AWS builds at least 3 AZs per Region).*
</details>

---

### 5. True / False — Automatic Cross-Region Replication
**True or False:** By default, AWS automatically replicates all data you upload to `af-south-1` (Cape Town) into `eu-west-1` (Ireland) for disaster recovery.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** **Exam Trap!** Because of strict data sovereignty and compliance laws, AWS **never** moves or replicates your data outside your chosen Region unless you explicitly configure it.
</details>

---

### 6. Scenario — High Availability vs. Fault Tolerance
A global stock exchange requires its core trading engine to continue processing transactions with **zero interruption and zero downtime**, even if multiple underlying hardware components fail simultaneously. Which architectural principle describes this requirement?
- **A.** Elasticity
- **B.** Fault Tolerance
- **C.** Vertical Scaling
- **D.** Cost Optimization

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B (Fault Tolerance)**  
**Explanation:** **High Availability** minimizes downtime (brief failover), whereas **Fault Tolerance** designs redundancy into every layer so the system continues operating with **zero interruption** even when multiple components fail.
</details>

---

### 7. Multiple Choice — Region Selection Factors
Which of the following is **NOT** one of the four primary factors AWS recommends when selecting an AWS Region?
- **A.** Compliance with data governance and legal requirements
- **B.** Proximity to end users (latency)
- **C.** Availability of specific AWS services and features
- **D.** Number of AWS certified engineers living in that city

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: D**  
**Explanation:** The 4 Region selection factors are: **Compliance**, **Proximity/Latency**, **Available Services**, and **Pricing**.
</details>

---

### 8. Scenario — The Coffee Shop Analogy
In the AWS Skill Builder course analogy, a barista spills a latte over the cash register, shorting out the electricity in one coffee shop branch, while customers walk down the street to another branch. What does **a single coffee shop branch** represent in AWS?
- **A.** An AWS Edge Location
- **B.** An Availability Zone
- **C.** An AWS Region
- **D.** An IAM User

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B (An Availability Zone)**  
**Explanation:** One coffee shop = one AZ (vulnerable to a localized incident). Multiple shops across the city = Multi-AZ deployment inside a Region.
</details>

---

### 9. True / False — AZ Physical Proximity
**True or False:** Availability Zones within the same Region are built inside the exact same building to keep network latency low.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** AZs are separated by **meaningful physical distance** (up to ~100 km / 60 miles) on separate flood plains and power grids so a single local disaster cannot destroy multiple AZs. They achieve low latency via dedicated, high-speed encrypted fiber interconnects.
</details>

---

### 10. Scenario — Service Availability Delay
A developer wants to test a brand-new generative AI feature released by AWS yesterday, but cannot find it in the console while logged into `af-south-1` (Cape Town). What is the most likely reason?
- **A.** Their internet browser cache is full.
- **B.** Not all AWS services and new features launch in every Region on Day 1.
- **C.** `af-south-1` only supports storage services.
- **D.** The developer needs to enable Multi-Region mode first.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B**  
**Explanation:** AWS rolls out new services and specialized hardware instances in select Regions first before expanding globally—which is why **Available Services** is one of the 4 Region selection pillars.
</details>

---

### 11. Multiple Choice — Pricing Variations
A company has no compliance restrictions and has users distributed globally. They want to deploy a stateless batch-processing job in whichever Region offers the lowest compute pricing. Why do AWS prices vary between Regions?
- **A.** AWS charges higher prices in Regions with more Availability Zones.
- **B.** Local operating costs such as electricity, cooling, real estate, and taxes vary by geographic location.
- **C.** Regions closer to the equator receive discounted cooling rates.
- **D.** Older Regions are always more expensive than newer Regions.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B**  
**Explanation:** Regional pricing differences reflect local infrastructure costs—power, cooling, land, and local tax regulations.
</details>

---

### 12. True / False — Automatic App Resilience
**True or False:** Simply launching a single virtual server (EC2) inside an AWS Region automatically makes your application Highly Available because AWS builds resilient infrastructure.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** **Exam Trap!** AWS provides the *capability* for High Availability, **but you must architect for it**. A single EC2 instance in a single AZ is a single point of failure.
</details>

---

### 13. Scenario — Synchronous Database Replication
A financial payments platform needs synchronous, ultra-low-latency database replication between a primary database and a standby replica so a local power outage never causes data loss. Where should the primary and standby replicas be placed?
- **A.** In two different AWS Regions on different continents
- **B.** In two separate Availability Zones (Multi-AZ) within the same AWS Region
- **C.** On the same physical server inside a single Availability Zone
- **D.** Inside an Amazon CloudFront Edge Location

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — In two separate Availability Zones (Multi-AZ) within the same AWS Region**  
**Explanation:** Availability Zones inside the same Region are connected by high-bandwidth, ultra-low-latency, encrypted private fiber—making synchronous replication fast while maintaining physical isolation.
</details>

---

### 14. Multiple Choice — Defining an Availability Zone
Which statement accurately describes an AWS **Availability Zone (AZ)**?
- **A.** A single physical server rack inside a customer's office
- **B.** One or more discrete data centers with redundant power, networking, and connectivity within an AWS Region
- **C.** A geographic continent containing multiple AWS Regions
- **D.** A caching server used only for static website images

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — One or more discrete data centers with redundant power, networking, and connectivity within an AWS Region**  
**Explanation:** **Exam Trap!** Never assume `1 AZ = 1 data center`. An AZ can consist of one *or more* discrete data centers, physically separated from other AZs in the Region.
</details>

---

### 15. Scenario — High Availability vs. Fault Tolerance
A streaming platform runs active-active web servers across 3 Availability Zones so that even if an entire AZ fails, the remaining 2 AZs absorb 100% of traffic with **zero interruption** to viewers. What architectural property does this represent?
- **A.** Single-AZ deployment
- **B.** Fault Tolerance
- **C.** Cold backup recovery
- **D.** CapEx over-provisioning

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — Fault Tolerance**  
**Explanation:** **High Availability** minimizes downtime (brief failover), whereas **Fault Tolerance** designs redundancy so the system continues operating with **zero interruption** during a component failure.
</details>

---

### 16. Multiple Choice — Top Region Selection Factor
A South African government agency must store citizen identity records strictly within South Africa's borders by law, even though another AWS Region overseas offers slightly lower compute pricing. Which Region selection factor takes top priority?
- **A.** Pricing
- **B.** Compliance with data governance and legal requirements
- **C.** Number of Edge Locations
- **D.** Developer preference

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — Compliance with data governance and legal requirements**  
**Explanation:** Among the 4 Region selection factors (Compliance, Proximity/Latency, Available Services, Pricing), **legal and data residency compliance always comes first**—never break the law to save on compute costs.
</details>

---

### 17. True / False — Automatic Cross-Region Replication
**True or False:** AWS automatically copies your customer data to other AWS Regions worldwide as a backup without asking you.

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: False**  
**Explanation:** AWS **never** moves or replicates your customer data outside the AWS Region(s) you choose unless you explicitly configure cross-Region replication—this guarantees customer control over data sovereignty.
</details>

---

### 18. Scenario — Proximity & Latency
A gaming studio in Cape Town notices that players in South Africa experience 190ms latency when connecting to servers in `us-east-1` (N. Virginia). What is the most direct architectural fix?
- **A.** Add more RAM to the `us-east-1` servers
- **B.** Deploy game servers in the **Africa (Cape Town) `af-south-1`** Region closer to local players
- **C.** Move the database to a single Availability Zone in `us-east-1`
- **D.** Disable encryption on network traffic

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — Deploy game servers in the Africa (Cape Town) `af-south-1` Region**  
**Explanation:** Physical distance drives network latency. Deploying compute in a Region geographically close to end-users dramatically lowers round-trip delay.
</details>

---

### 19. Multiple Choice — Service Availability Across Regions
Before selecting an AWS Region for a brand-new generative AI workload, an architect checks whether Amazon Bedrock is available in that Region. Which of the 4 Region selection factors is she evaluating?
- **A.** Compliance
- **B.** Proximity to customers
- **C.** Available services and features within a Region
- **D.** Physical security guards

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: C — Available services and features within a Region**  
**Explanation:** Not every newly launched AWS service or feature is immediately available in every AWS Region, so architects verify service availability before committing to a Region.
</details>

---

### 20. Multiple Choice — Physical Separation of Availability Zones
Why are Availability Zones within an AWS Region separated by meaningful physical distance (up to ~100 km / 60 miles) rather than placed in the same building?
- **A.** To force customers to pay higher cross-Region transfer fees
- **B.** So localized disasters like floods, power grid failures, or fires cannot take down multiple AZs simultaneously, while staying close enough for low-latency synchronous replication
- **C.** Because AWS cannot connect buildings closer than 100 km
- **D.** To prevent customers from using Multi-AZ architectures

<details>
<summary>Click to see answer</summary>

✅ **Correct Answer: B — So localized disasters cannot take down multiple AZs simultaneously, while staying close enough for low-latency synchronous replication**  
**Explanation:** AZ spacing balances **physical fault isolation** (independent flood plains, power grids, fiber) with **low-latency private networking** for Multi-AZ high availability.
</details>

---

## 🔗 Navigation
* 🏠 **Topic Overview:** [README.md](./README.md)
* 📘 **Deep-Dive Notes:** [AWS Global Infrastructure Lesson.md](./AWS%20Global%20Infrastructure%20Lesson.md)
* ⚡ **Rapid Revision:** [Summary.md](./Summary.md)
* ⬅️ **Previous Topic:** [Benefits of the AWS Cloud](../Benefits%20of%20the%20AWS%20Cloud/README.md)
* ➡️ **Next Topic:** [The AWS Shared Responsibility Model](../The%20AWS%20Shared%20Responsibility%20Model/README.md)
* 📖 **AWS Service Bible Wiki:** [04. Global Infrastructure, Security & Compliance](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/04-Global-Infrastructure-and-Security-Compliance)
