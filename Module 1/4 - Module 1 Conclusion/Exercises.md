# 🧪 Active Recall Lab: 20 Scenario-Based Practice Questions

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

**Topic:** Module 1 Conclusion: Assessment & Module Summary (CLF-C02)

Howzit! I’m Joaquim. Passive reading doesn't pass certifications—active recall does. Below are 20 scenario-based CLF-C02 practice questions covering everything in Module 1: the client-server model, cloud computing and pay-as-you-go pricing, deployment models, the six advantages of the cloud, AWS Global Infrastructure, the Shared Responsibility Model, and Cloud in Real Life. Try to answer each one before expanding the solution!

---

## 🧭 Quick Mental Map Before You Start

```mermaid
flowchart LR
    M1[Module 1 Concepts] --> DEF[Cloud Definition and Pay-As-You-Go]
    M1 --> DM[Deployment Models: Cloud, On-Premises, Hybrid]
    M1 --> BEN[Six Advantages of the Cloud]
    M1 --> GI[Regions and Availability Zones]
    M1 --> SRM[Shared Responsibility: OF vs IN the Cloud]
```

---

### Question 1 (Multiple Choice — Client-Server Model)
A developer is explaining how a mobile banking app retrieves a customer's balance from a backend hosted on AWS. Which statement BEST describes the client-server model?
* **A.** The server sends data to the client before the client makes any request.
* **B.** The client sends a request to the server, and the server processes the request and sends back a response.
* **C.** The client performs all processing, and the server only stores data.
* **D.** The client-server model has been replaced by cloud computing.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** In the client-server model, the client initiates a request and the server processes it and returns a response. Cloud computing builds on this model by offering scalable server resources over the internet.
* 🚨 **Exam Trap:** A server does not push a response before the client requests it, and it must validate the request first.
</details>

---

### Question 2 (Multiple Choice — Cloud Computing Definition)
A finance manager at a small business likes the reliability of the cloud but worries about fixed costs. Which statement BEST defines cloud computing and addresses this concern?
* **A.** Cloud computing requires buying dedicated servers and building a private data center.
* **B.** Cloud computing is only website hosting and offers no cost advantage.
* **C.** Cloud computing removes hardware purchases but charges significant fixed monthly fees.
* **D.** Cloud computing is the on-demand delivery of IT resources over the internet with pay-as-you-go pricing, which helps reduce fixed costs.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** D
* 🧠 **Explanation:** AWS defines cloud computing as the on-demand delivery of IT resources over the internet with pay-as-you-go pricing. You pay for what you consume instead of paying fixed costs for hardware you own.
</details>

---

### Question 3 (True / False — Pay-As-You-Go Billing)
**True or False:** When you stop and terminate an on-demand AWS resource that you no longer need, you continue paying a fixed monthly fee for it until the end of the billing cycle.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** False
* 🧠 **Explanation:** With pay-as-you-go pricing, you pay only for what you consume. When you deprovision an on-demand resource, you stop paying for it.
</details>

---

### Question 4 (Multiple Choice — Deployment Models)
A government agency wants to keep complete control over its core IT infrastructure, but plans to use AWS for specific applications. Which deployment model is BEST?
* **A.** Cloud-based
* **B.** On-premises
* **C.** Hybrid
* **D.** Compliance

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** C
* 🧠 **Explanation:** A hybrid deployment connects on-premises infrastructure with cloud resources. The agency keeps control of core systems on-site while using AWS for specific applications.
* 🚨 **Exam Trap:** If a scenario mentions keeping control AND using the cloud, choose hybrid rather than on-premises.
</details>

---

### Question 5 (Scenario — Cloud-Based Deployment)
A Cape Town fintech startup builds a new mobile payments app entirely on AWS from day one, with no servers in its office. Which deployment model does this describe?
* **A.** On-premises
* **B.** Hybrid
* **C.** Cloud-based
* **D.** Private cloud

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** C
* 🧠 **Explanation:** A cloud-based deployment runs all applications in the cloud, either by migrating existing applications or by designing new ones to run in the cloud.
</details>

---

### Question 6 (Multiple Choice — On-Premises Deployment)
Which statement about an on-premises deployment is correct?
* **A.** It cannot use virtualization.
* **B.** Resources are deployed in the organization's own data center, often using virtualization and resource management tools.
* **C.** It is the same as a cloud-based deployment.
* **D.** It always uses pay-as-you-go pricing from AWS.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** On-premises deployment means resources run in the organization's own data center. It can use virtualization and resource management tools, and it is sometimes called a private cloud.
* 🚨 **Exam Trap:** On-premises does not mean there is no virtualization.
</details>

---

### Question 7 (Multiple Choice — Six Advantages)
A large enterprise wants to reduce the operational overhead of managing its own physical infrastructure, such as racking servers, power, and cooling. Which advantage of the AWS Cloud BEST matches this goal?
* **A.** Increase speed and agility
* **B.** Stop spending money running and maintaining data centers
* **C.** Benefit from massive economies of scale
* **D.** Stop guessing capacity

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** Stop spending money running and maintaining data centers is about handing the undifferentiated heavy lifting of physical infrastructure to AWS so teams can focus on customers.
</details>

---

### Question 8 (Multiple Choice — Economies of Scale)
Why can AWS offer lower pay-as-you-go prices than most companies could achieve by buying hardware on their own?
* **A.** AWS charges customers a fixed fee regardless of usage.
* **B.** AWS aggregates usage from hundreds of thousands of customers, achieving massive economies of scale.
* **C.** AWS requires customers to sign long-term hardware leases.
* **D.** AWS only serves large enterprises.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** By aggregating usage from a huge number of customers, AWS achieves higher economies of scale, which translates into lower pay-as-you-go prices.
</details>

---

### Question 9 (Scenario — Stop Guessing Capacity)
A South African online retailer used to buy enough servers for its busiest sales day, leaving most of them idle for the rest of the year. Which advantage of the cloud solves this problem?
* **A.** Stop guessing capacity
* **B.** Go global in minutes
* **C.** Benefit from massive economies of scale
* **D.** Trade variable expense for upfront expense

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** A
* 🧠 **Explanation:** Stop guessing capacity means you provision resources to match demand and scale up or down as needed, instead of over-provisioning for peak traffic.
</details>

---

### Question 10 (Multiple Choice — Speed and Agility)
A development team wants to test a new idea and needs servers within minutes instead of waiting weeks for hardware. Which advantage of the cloud does this describe?
* **A.** Increase speed and agility
* **B.** Stop spending money running and maintaining data centers
* **C.** Trade upfront expense for variable expense
* **D.** Go global in minutes

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** A
* 🧠 **Explanation:** Increase speed and agility means new IT resources are available in minutes, so teams can experiment, fail fast, and innovate quickly.
</details>

---

### Question 11 (Scenario — Trade Upfront Expense for Variable Expense)
A Johannesburg startup wants to launch a web application without spending money on servers and data center equipment before launch. Which advantage of the cloud BEST describes moving from upfront capital expense to paying only for what it consumes?
* **A.** Trade upfront expense for variable expense
* **B.** Increase speed and agility
* **C.** Go global in minutes
* **D.** Stop guessing capacity

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** A
* 🧠 **Explanation:** Trading upfront expense for variable expense means paying only when you consume resources, and only for how much you consume, instead of investing in data centers and servers up front.
</details>

---

### Question 12 (Scenario — Go Global in Minutes)
A Cape Town SaaS company wants to serve customers in London and New York with low latency, without leasing data centers overseas. Which advantage of the cloud BEST describes this?
* **A.** Stop guessing capacity
* **B.** Go global in minutes
* **C.** Benefit from massive economies of scale
* **D.** Stop spending money running and maintaining data centers

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** Go global in minutes means deploying applications in multiple AWS Regions around the world in minutes, placing them closer to users and reducing latency.
</details>

---

### Question 13 (Multiple Choice — Regions and Availability Zones)
Which statement BEST describes the difference between AWS Regions and Availability Zones?
* **A.** A Region is a single data center, and an Availability Zone consists of multiple data centers.
* **B.** An Availability Zone spans multiple Regions.
* **C.** A Region is a geographical location that contains three or more Availability Zones, and an Availability Zone is a distinct location within a Region that contains one or more discrete data centers.
* **D.** An Availability Zone is a geographical location that contains three or more Regions.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** C
* 🧠 **Explanation:** A Region is a geographic area with three or more Availability Zones. Each Availability Zone consists of one or more discrete data centers with redundant power, networking, and connectivity.
* 🚨 **Exam Trap:** Never choose an option that reverses the hierarchy or says 1 AZ always equals exactly 1 data center.
</details>

---

### Question 14 (True / False — Availability Zones)
**True or False:** An AWS Availability Zone always consists of exactly one physical data center building.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** False
* 🧠 **Explanation:** An Availability Zone consists of one or more discrete data centers with redundant power, networking, and connectivity.
</details>

---

### Question 15 (Multiple Choice — Benefits of Global Infrastructure (Select TWO))
A company is launching a web application for users around the world and wants it to perform well and remain reliable using AWS Global Infrastructure. Which TWO benefits BEST apply?
* **A.** High availability
* **B.** Ease of use
* **C.** Cost savings
* **D.** Fault tolerance

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** A and D
* 🧠 **Explanation:** Deploying across multiple Availability Zones and Regions lets an application stay available when one location fails, providing high availability and fault tolerance.
* 🚨 **Exam Trap:** Ease of use and cost savings are general cloud benefits, but the reliability benefits of Global Infrastructure are high availability and fault tolerance.
</details>

---

### Question 16 (Scenario — Multi-AZ High Availability)
A mobile banking API in `af-south-1` (Cape Town) must stay available if a local power failure affects one data center location. What is the MOST cost-effective best practice?
* **A.** Run the API on one large server in a single Availability Zone.
* **B.** Deploy the API across at least two Availability Zones within `af-south-1`.
* **C.** Deploy the API in every AWS Region worldwide.
* **D.** Ask AWS to move the servers to another country.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** Deploying across multiple Availability Zones within a Region provides high availability and fault tolerance, because AZs are physically separated and have independent power and networking.
* 🚨 **Exam Trap:** Multi-Region is not required just to survive a failure in one AZ.
</details>

---

### Question 17 (Multiple Choice — Physical Infrastructure Security)
A finance company wonders whether it needs staff to secure the physical infrastructure of its cloud resources. Which statement is correct?
* **A.** AWS is responsible for securing the physical infrastructure, and the company can focus on securing its data and applications in the cloud.
* **B.** The company has no security responsibility in the cloud.
* **C.** The company shares responsibility with AWS for securing the physical infrastructure.
* **D.** The company is fully responsible for securing the physical data centers.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** A
* 🧠 **Explanation:** AWS is responsible for Security OF the Cloud, including physical data center security. The customer is responsible for Security IN the Cloud, such as data, applications, and access controls.
</details>

---

### Question 18 (Multiple Choice — Customer Responsibilities (Select TWO))
Based on the AWS Shared Responsibility Model, which TWO tasks are the customer's responsibility?
* **A.** Physical security of data centers
* **B.** Managing operating system (OS) patches
* **C.** Encrypting client-side data
* **D.** Networking and infrastructure hardware maintenance

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B and C
* 🧠 **Explanation:** The customer manages the guest operating system, including OS patches on Amazon EC2, and is responsible for protecting and encrypting its data, including client-side encryption. Physical security and infrastructure hardware maintenance belong to AWS.
* 🚨 **Exam Trap:** On managed services such as Amazon RDS, AWS handles underlying OS and database engine patching, but the customer still owns the data and access.
</details>

---

### Question 19 (True / False — Compliance)
**True or False:** Because AWS data centers hold compliance certifications, a customer's application running on AWS is automatically compliant with regulations such as POPIA.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** False
* 🧠 **Explanation:** AWS compliance certifications cover the infrastructure of the cloud. The customer is still responsible for configuring its applications, data handling, encryption, and access controls to meet its own compliance requirements.
</details>

---

### Question 20 (Scenario — Cloud in Real Life)
A Seattle-based e-commerce company finds that shoppers in Europe and Asia experience slow checkout because all of its servers are in North America. Which approach BEST improves performance for those shoppers?
* **A.** Add more CPU to the existing servers in North America.
* **B.** Deploy the application in AWS Regions closer to European and Asian customers, such as `eu-west-1` and `ap-southeast-1`.
* **C.** Move all servers into one Availability Zone.
* **D.** Keep all servers in North America and ask customers to use a faster browser.

<details>
<summary>Click to see answer</summary>

* ✅ **Correct Answer:** B
* 🧠 **Explanation:** Deploying in Regions closer to users reduces the physical network distance and therefore latency. In the Cloud in Real Life case study, the company expands to `eu-west-1` (Ireland) and `ap-southeast-1` (Singapore).
</details>

---

## 🔗 Navigation

* 🏠 **Topic Overview:** [Topic README.md](./README.md)
* 📚 **Full Lesson Breakdown:** [Deep-Dive Lesson Notes](./Module%201%20Conclusion.md)
* ⚡ **Rapid Revision:** [Condensed Summary](./Summary.md)
* ⬅️ **Previous Topic:** [Cloud in Real Life](../3%20-%20Cloud%20in%20Real%20Life/README.md)
* 📖 **AWS Service Bible Wiki:** [Part I — Cloud Foundations (Ch. 01–04)](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki)
