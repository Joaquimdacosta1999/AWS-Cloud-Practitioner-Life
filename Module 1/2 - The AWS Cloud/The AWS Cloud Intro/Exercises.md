# 🧠 Practice Lab: Scenario Questions (What is Cloud Computing?)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)


Test your understanding of **Lesson 1: What is Cloud Computing?** before moving on to the next module. Try to answer each question in your head before clicking to reveal the explanation!

```mermaid
flowchart LR
    A[📖 Read Scenario] --> B[🔍 Spot Exam Keywords]
    B --> C[🎯 Pick Answer]
    C --> D[✅ Reveal & Review Trap]
    style D fill:#2EA44F,color:#fff
```

---

## 🧪 Practice Questions

### Question 1 (Official Knowledge Check)
You work for a local charity organization in South Africa. Your organization has sensitive donor data that must remain within the country for compliance reasons. However, you also need a solution that can scale quickly to handle seasonal spikes in demand during year-end fundraising. You decide to keep on-premises resources for compliance and use cloud-based resources for dynamic scaling. Which type of cloud deployment does this situation describe?
* A. On-premises deployment
* B. Public cloud deployment
* C. Hybrid deployment
* D. Data-compliance deployment

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: C. Hybrid deployment**

**Why:** A **hybrid deployment** connects on-premises infrastructure (used here to satisfy local data residency/compliance rules) with cloud-based resources (used for dynamic seasonal scaling). *Note: "Data-compliance deployment" is a made-up distractor.*
</details>

---

### Question 2
Which statement accurately reflects the official AWS definition of cloud computing?
* A. Buying dedicated physical servers and hosting them in a shared co-location facility
* B. The on-demand delivery of IT resources over the internet with pay-as-you-go pricing
* C. Virtualizing local office servers using resource management software
* D. Signing annual fixed-capacity contracts to reserve data center floor space

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. The on-demand delivery of IT resources over the internet with pay-as-you-go pricing**

**Why:** Memorize this exact four-part phrase for the CLF-C02 exam: **on-demand delivery**, **IT resources**, **over the internet**, and **pay-as-you-go pricing**.
</details>

---

### Question 3
Which AWS service was launched first in November 2004, marking the beginning of AWS's public cloud infrastructure offerings?
* A. Amazon Elastic Compute Cloud (Amazon EC2)
* B. Amazon Simple Storage Service (Amazon S3)
* C. Amazon Simple Queue Service (Amazon SQS)
* D. Amazon Relational Database Service (Amazon RDS)

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: C. Amazon Simple Queue Service (Amazon SQS)**

**Why:** **Exam Trap!** Most candidates guess EC2 or S3, which launched in **2006**. AWS's very first public infrastructure service was **Amazon SQS** in **November 2004**.
</details>

---

### Question 4
A Cape Town media agency needs 2,000 TB of temporary storage to process raw 4K video footage for a two-week international film festival. Once the festival ends, they will delete all the files. How does AWS's pay-as-you-go pricing model benefit them?
* A. They get free unlimited storage for projects under 30 days
* B. They must sign a 1-year contract, but get a discounted monthly rate
* C. They can upload the files to Amazon S3 immediately and stop paying as soon as they delete the files
* D. They must call an AWS sales representative to deprovision the storage drives

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: C. They can upload the files to Amazon S3 immediately and stop paying as soon as they delete the files**

**Why:** With on-demand, pay-as-you-go cloud storage (like Amazon S3), there are no contracts or sales calls required—the moment you delete the files, billing stops.
</details>

---

### Question 5
**True or False:** Deploying virtual machines inside a company-owned building using virtualization and resource management software is considered a **cloud-based deployment**.

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: False**

**Why:** Even when using virtualization tools, deploying resources inside your own facility is an **on-premises deployment** (often called a private cloud), which does not provide the full elasticity or pay-as-you-go benefits of cloud computing.
</details>

---

### Question 6
A Johannesburg e-commerce startup builds a brand-new mobile shopping app consisting of virtual servers, databases, and networking components hosted 100% on AWS. Which deployment model is this?
* A. Hybrid deployment
* B. On-premises deployment
* C. Cloud-based deployment
* D. Co-located deployment

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: C. Cloud-based deployment**

**Why:** In a **cloud-based deployment**, all parts of the application are built in or migrated to the cloud.
</details>

---

### Question 7
Why might an organization deliberately choose an **on-premises deployment** over a cloud-based deployment?
* A. To eliminate upfront hardware investments
* B. To obtain dedicated local resources and ultra-low latency
* C. To avoid managing redundant power and cooling
* D. To scale storage instantly without provisioning

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. To obtain dedicated local resources and ultra-low latency**

**Why:** While on-premises lacks cloud agility, it is still chosen when workloads require dedicated on-site resources or ultra-low local latency. Options A, C, and D are benefits of the *cloud*.
</details>

---

### Question 8
According to the AWS Cloud Practitioner Essentials course, how are **multi-cloud deployments** categorized?
* A. As on-premises deployments
* B. As hybrid deployments
* C. As co-location deployments
* D. Multi-cloud deployments are prohibited on AWS

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. As hybrid deployments**

**Why:** AWS explicitly notes that multi-cloud architectures (combining different cloud environments) can also be considered **hybrid deployments**.
</details>

---

### Question 9
What primary problem in the early 2000s led Amazon to create Amazon Web Services?
* A. Amazon wanted to sell consumer laptops online
* B. Amazon's internal IT team had to build standardized, scalable tools to keep up with rapid growth on Amazon.com
* C. Government regulators forced Amazon to split its retail website from its warehouses
* D. Amazon needed a way to replace the public internet

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. Amazon's internal IT team had to build standardized, scalable tools to keep up with rapid growth on Amazon.com**

**Why:** In 2003, Amazon employees realized the standardized infrastructure tools they built to scale Amazon.com would be valuable to other companies facing similar scaling headaches.
</details>

---

### Question 10
Which physical features are built into AWS data centers to ensure continuous, reliable operation? (Choose 2)
* A. Redundant power supplies
* B. Public walk-in customer lobbies
* C. Cooling systems and physical security measures
* D. Customer-owned server racks

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: A and C**

**Why:** AWS data centers are specialized buildings designed with **redundant power, cooling, and strict security measures** so applications stay secure and online continuously.
</details>

---

### Question 11
**True or False:** To manage your AWS cloud infrastructure, you must install proprietary hardware terminals in your office.

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: False**

**Why:** Because AWS delivers resources **over the internet**, all you need is an internet connection and a web browser to log into your AWS Account and manage infrastructure from anywhere in the world.
</details>

---

### Question 12
What does the term **"on-demand delivery"** mean in cloud computing?
* A. Hardware is shipped to your office within 24 hours of ordering
* B. Customers can access compute and storage within seconds and scale up or down as needed without lengthy provisioning
* C. An AWS engineer manually configures every server you request
* D. Resources are only available during standard business hours

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. Customers can access compute and storage within seconds and scale up or down as needed without lengthy provisioning**

**Why:** On-demand eliminates weeks-long procurement and setup cycles—resources appear in seconds when needed.
</details>

---

### Question 13
Before cloud computing existed, what were the ONLY two ways businesses could run enterprise applications?
* A. In their own data centers or co-located with other customers in a shared facility
* B. On mobile phones or public Wi-Fi routers
* C. Using Amazon S3 or Amazon EC2
* D. Through satellite internet or offline floppy disks

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: A. In their own data centers or co-located with other customers in a shared facility**

**Why:** Before cloud computing, companies had to either build and maintain their own physical data centers or rent rack space in a third-party colocation facility—both requiring heavy upfront hardware investment.
</details>

---

### Question 14
A Cape Town bank must keep its legacy mainframe database inside its own Johannesburg data center due to strict regulatory rules, while launching a new customer-facing mobile app on AWS that connects securely to that database. Which deployment model is this?
* A. Cloud-based deployment
* B. On-premises (private cloud) deployment
* C. Hybrid deployment
* D. Serverless-only deployment

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: C. Hybrid deployment**

**Why:** A **hybrid deployment** connects cloud-based AWS resources to existing on-premises infrastructure, allowing organizations to keep regulated or legacy systems local while leveraging AWS scalability.
</details>

---

### Question 15
True or False: An on-premises deployment never uses virtualization or resource management tools.
* A. True
* B. False

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. False**

**Why:** **Exam Trap!** On-premises (private cloud) deployments frequently use virtualization and resource management tools to maximize server utilization—they are still classified as on-premises because the organization owns and manages the physical hardware.
</details>

---

### Question 16
A brand-new e-commerce startup builds its entire web storefront, database, and analytics pipeline natively on AWS with zero physical servers in its office. Which deployment model is the startup using?
* A. On-premises deployment
* B. Hybrid deployment
* C. Cloud-based deployment
* D. Colocation deployment

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: C. Cloud-based deployment**

**Why:** In a **cloud-based (all-in) deployment**, every part of the application runs in the cloud—either built natively on AWS or migrated completely from existing infrastructure.
</details>

---

### Question 17
Which four core elements make up AWS's official definition of cloud computing?
* A. On-demand delivery, IT resources, over the internet, pay-as-you-go pricing
* B. Long-term hardware leases, private fiber, fixed monthly fees, manual racking
* C. Free servers, unlimited storage, local LAN cables, annual contracts
* D. Physical servers, diesel generators, security guards, upfront CapEx

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: A. On-demand delivery, IT resources, over the internet, pay-as-you-go pricing**

**Why:** Memorize the exact CLF-C02 definition: *Cloud computing is the on-demand delivery of IT resources over the internet with pay-as-you-go pricing.*
</details>

---

### Question 18
How did Amazon Web Services (AWS) originally come into existence?
* A. Amazon acquired a legacy telecom data center provider in 2015.
* B. Amazon solved its own internal infrastructure scaling bottlenecks for Amazon.com and realized other businesses faced the same problem.
* C. AWS was created as a government-only supercomputing network.
* D. AWS started strictly as a consumer email service.

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. Amazon solved its own internal infrastructure scaling bottlenecks for Amazon.com and realized other businesses faced the same problem.**

**Why:** Building standardized, API-driven infrastructure to scale Amazon.com globally led to launching AWS so external developers and enterprises could consume the same building blocks on demand.
</details>

---

### Question 19
A healthcare company is migrating 50 applications to AWS over 18 months. During the transition, 20 applications run on AWS while 30 remain in the company's local data center with a secure network bridge between them. Which deployment model describes this transition state?
* A. Cloud-based
* B. Hybrid
* C. On-premises only
* D. Edge-only

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: B. Hybrid**

**Why:** Phased migrations where workloads temporarily span both on-premises data centers and AWS are a classic **hybrid deployment** use case on CLF-C02.
</details>

---

### Question 20
Why is "pay-as-you-go pricing" compared to a household electricity utility bill?
* A. You pay a fixed price regardless of how much compute you use.
* B. You must build your own power plant before turning on a light.
* C. You consume IT resources when needed and pay only for what you actually use, stopping charges when you switch resources off.
* D. You can only use AWS during off-peak night hours.

<details>
<summary>Click to see answer</summary>

**✅ Correct Answer: C. You consume IT resources when needed and pay only for what you actually use, stopping charges when you switch resources off.**

**Why:** Just like flipping off a light switch stops your electricity meter, stopping or terminating on-demand AWS resources stops compute billing.
</details>

---

## 🔗 Navigation
* 🏠 **Topic Overview:** [README.md](./README.md)
* 📘 **Deep-Dive Notes:** [The AWS Cloud.md](./The%20AWS%20Cloud.md)
* ⚡ **Rapid Revision:** [Summary.md](./Summary.md)
* ➡️ **Next Topic:** [Benefits of the AWS Cloud](../Benefits%20of%20the%20AWS%20Cloud/README.md)
* 📖 **AWS Service Bible Wiki:** [03. Cloud Deployment Models](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/03-Types-of-Cloud-Computing-Deployment-Models)
