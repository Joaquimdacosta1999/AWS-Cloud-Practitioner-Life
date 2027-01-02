# 🧠 Joaquim's 20-Question Practice Lab: Cloud Introduction

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Joaquim%20Costa-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/joaquim-costa-145503187/)
[![X](https://img.shields.io/badge/X-@JC____Official__-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/JC__Official_)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/jf_da_costa)
[![GitHub](https://img.shields.io/badge/GitHub-Joaquimdacosta1999-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joaquimdacosta1999)

Use the architecture diagram below as a visual hint while working through the 20 scenarios. Click **"Click to see answer"** under each question to reveal the solution.

```mermaid
flowchart LR
    Client([📱 Client]) -->|1. Request| Gate{🔐 Server Validation}
    Gate -->|Authorized ✅| Work[⚙️ Process & Respond]
    Gate -->|Denied ❌| Block[🚫 Reject Request]
```

---

## 🧪 Practice Questions

### Question 1
You open an app on your phone to check local rain radar patterns in South Africa. In the client-server model, what role does your smartphone app play?
* A) The virtual server
* B) The client
* C) The storage bucket
* D) The billing console

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — The client**  
Your mobile app initiates communication by sending a request for weather data to a server.
</details>

---

### Question 2
In the AWS Skill Builder coffee shop metaphor, Morgan acts as the barista checking payment before preparing a triple mocha. What technical action does checking payment represent?
* A) Resource deprovisioning
* B) Validating permissions and request legitimacy
* C) Over-provisioning hardware
* D) Cold storage archiving

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Validating permissions and request legitimacy**  
Before returning data, a server verifies that the client's request is valid and authorized.
</details>

---

### Question 3
A café launches a popular drink and keeps 10 baristas on shift all day even though afternoon hours are quiet. What traditional IT problem does this illustrate?
* A) Elastic auto-scaling
* B) Over-provisioning and paying for idle capacity
* C) Serverless computing
* D) Multi-region replication

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Over-provisioning and paying for idle capacity**  
Staffing or buying servers for peak demand leaves expensive resources idle during slow periods.
</details>

---

### Question 4
When you deprovision an AWS virtual server after finishing a test lab, when does AWS stop charging you for that compute resource?
* A) At the end of the fiscal year
* B) Immediately upon deprovisioning
* C) After a 30-day notice period
* D) Only after closing your AWS account

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Immediately upon deprovisioning**  
AWS charges only for active consumption; billing stops the moment you release the resource.
</details>

---

### Question 5
Which cloud principle allows an application to automatically launch extra virtual servers during a traffic surge and remove them when demand drops?
* A) Elasticity
* B) Static hosting
* C) Manual patching
* D) Monolithic architecture

<details>
<summary>Click to see answer</summary>

**✅ Answer: A — Elasticity**  
Elasticity dynamically matches running compute capacity to real-time workload demand.
</details>

---

### Question 6
What is the exact sequence of steps in a standard client-server transaction?
* A) Server validates → Client requests → Server responds
* B) Client sends request → Server validates permissions → Server returns response
* C) Server sends response → Client checks payment → Server shuts down
* D) Client provisions server → Server deletes database → Connection closes

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Client sends request → Server validates permissions → Server returns response**  
Every interaction starts with a client request, followed by server validation and response delivery.
</details>

---

### Question 7
Why does AWS provide multiple compute instance families instead of one universal virtual server configuration?
* A) Because different workloads require different balances of CPU, memory, and storage
* B) Because single servers cannot connect to mobile devices
* C) To force customers to buy extra backup drives
* D) To restrict how many clients can connect per hour

<details>
<summary>Click to see answer</summary>

**✅ Answer: A — Because different workloads require different balances of CPU, memory, and storage**  
Matching specialized hardware to the workload improves performance and lowers cost.
</details>

---

### Question 8
A coffee shop uses an espresso machine for shots, a blender for iced drinks, and an oven for pastries. Which AWS concept does this mirror?
* A) Identity federation
* B) Workload-specific compute selection
* C) On-premises disaster recovery
* D) Global DNS caching

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Workload-specific compute selection**  
Just like specialized café equipment, AWS lets you pick compute instances engineered for specific tasks.
</details>

---

### Question 9
What does **"provisioning"** mean in AWS?
* A) Deleting expired log files
* B) Allocating and launching cloud resources so they are ready for use
* C) Canceling a support subscription
* D) Unplugging physical servers in a data center

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Allocating and launching cloud resources so they are ready for use**  
Provisioning refers to spinning up virtual servers, storage, or databases on demand.
</details>

---

### Question 10
An unauthorized user attempts to download private medical X-rays from an AWS server without valid credentials. How does the server respond?
* A) Delivers the file and sends a warning email later
* B) Rejects the request during the permission validation step
* C) Provisions a larger server automatically
* D) Reboots the user's web browser

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Rejects the request during the permission validation step**  
Servers enforce access rules before fulfilling any request.
</details>

---

### Question 11
An online ticket platform expects 25x normal traffic for a 3-hour concert sale. What is the most cost-effective AWS approach?
* A) Keep 25x server capacity running all year long
* B) Provision extra compute instances right before the sale and deprovision them afterward
* C) Buy physical servers and install them in an office closet
* D) Disable permission checks to speed up page loads

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Provision extra compute instances right before the sale and deprovision them afterward**  
Scaling up only during the 3-hour window ensures you pay for peak capacity only when needed.
</details>

---

### Question 12
In the AWS Skill Builder coffee shop example, what does the barista represent in cloud architecture?
* A) A customer's laptop
* B) An AWS virtual server
* C) A home Wi-Fi router
* D) A power generator

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — An AWS virtual server**  
The barista acts as the virtual server processing and fulfilling incoming requests.
</details>

---

### Question 13
You are deploying a massive in-memory database that requires ultra-high RAM capacity for real-time analytics. Which AWS compute family should you choose?
* A) Memory-optimized instances
* B) Basic static file storage
* C) Single-core legacy hardware
* D) Print spooler servers

<details>
<summary>Click to see answer</summary>

**✅ Answer: A — Memory-optimized instances**  
Memory-optimized instances deliver high RAM-to-CPU ratios for data-intensive in-memory workloads.
</details>

---

### Question 14
In a traditional on-premises data center, what happens to power and cooling costs when physical servers sit idle overnight?
* A) The utility company waives the electricity bill
* B) The business still pays to power, cool, and house the idle machines
* C) The physical servers turn into cloud credits
* D) The manufacturer refunds half the purchase price

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — The business still pays to power, cool, and house the idle machines**  
Physical infrastructure incurs fixed overhead costs regardless of whether traffic is high or low.
</details>

---

### Question 15
In the coffee shop analogy, Alan walks up to the counter and asks for a caffeinated beverage. Which component does Alan represent?
* A) The Server
* B) The Client
* C) The Cloud Provider
* D) The Firewall

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — The Client**  
The customer initiating an order represents the client making a request.
</details>

---

### Question 16
How does migrating from an on-premises data center to AWS transform IT spending?
* A) Shifts from pay-as-you-go to massive upfront hardware purchases
* B) Shifts from heavy upfront hardware investments to paying only for consumed resources
* C) Eliminates all cloud bills globally
* D) Forces businesses to pre-pay five years in advance

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — Shifts from heavy upfront hardware investments to paying only for consumed resources**  
AWS replaces upfront capital expenses with variable, usage-based billing.
</details>

---

### Question 17
True or False: In a client-server model, a server can serve requests from many different clients rather than being permanently tied to one user.
* A) True
* B) False

<details>
<summary>Click to see answer</summary>

**✅ Answer: A — True**  
Servers are built to authenticate and respond to requests from thousands of clients.
</details>

---

### Question 18
Which statement best reflects AWS's core capacity philosophy introduced in Module 1?
* A) "Pre-pay for maximum capacity five years in advance."
* B) "Provision resources right when you need them, and deprovision them as soon as you don't."
* C) "Run every application on one identical server size."
* D) "Keep unused servers running year-round in case traffic returns."

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — "Provision resources right when you need them, and deprovision them as soon as you don't."**  
Elasticity and pay-as-you-go billing mean you scale compute up for demand and release it immediately afterward so you never pay for idle capacity.
</details>

---

### Question 19
A South African online ticket platform runs a flash sale for a stadium concert. Traffic spikes 20× for two hours and then returns to baseline. Which AWS advantage prevents the company from paying for those extra servers for the rest of the year?
* A) Physical server over-provisioning
* B) On-demand provisioning and immediate deprovisioning (Elasticity)
* C) Purchasing a 5-year colocation rack lease
* D) Running all workloads on one oversized server permanently

<details>
<summary>Click to see answer</summary>

**✅ Answer: B — On-demand provisioning and immediate deprovisioning (Elasticity)**  
With AWS, you scale capacity up during the 2-hour flash sale and deprovision the extra instances immediately afterward—billing stops the moment resources are released.
</details>

---

### Question 20
In the AWS Skill Builder coffee shop analogy, why does the shop use an espresso machine, a milk steamer, and a blender instead of one generic appliance for every drink?
* A) To illustrate that AWS offers specialized compute instance families optimized for different workloads (CPU, memory, storage, general purpose)
* B) Because cloud servers can only run one line of code at a time
* C) Because AWS requires customers to buy physical appliances before creating an account
* D) To show that clients must bypass server validation

<details>
<summary>Click to see answer</summary>

**✅ Answer: A — To illustrate that AWS offers specialized compute instance families optimized for different workloads**  
Right-sizing compute on AWS means matching the instance type (General Purpose, Compute-Optimized, Memory-Optimized, Storage-Optimized) to the specific application workload.
</details>

---

## 🔗 Navigation
* 🏠 **Topic Overview:** [README.md](./README.md)
* 📘 **Deep-Dive Notes:** [Welcome to AWS Cloud Practitioner Essentials.md](./Welcome%20to%20AWS%20Cloud%20Practitioner%20Essentials.md)
* ⚡ **Rapid Revision:** [Summary.md](./Summary.md)
* ➡️ **Next Section:** [2 - The AWS Cloud](../2%20-%20The%20AWS%20Cloud/README.md)
* 📖 **AWS Service Bible Wiki:** [01. Introduction & What is Cloud Computing](https://github.com/Joaquimdacosta1999/AWS-Cloud-Practitioner-Life/wiki/01-Introduction-and-What-is-Cloud-Computing)
