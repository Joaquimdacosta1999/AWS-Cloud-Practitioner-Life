# Welcome to AWS Cloud Practitioner Essentials

**Module:** [Module 1 - Introduction to the Cloud](../README.md)  
**Topic:** [Module 1 Introduction](README.md)  
**Date Studied:** 2026-12-28

## Learning Objective
- Describe the client-server model at a fundamental level.

![Client-server coffee shop analogy](../images/AWS‍‌‌‌‌%20Cloud‍‍‍‍%20Practitioner‌‌‌‌‌‍%20Essentials.‍‌‍‌‌‌.png)

## Core Concepts

### 1. The Client-Server Model
- **Client:** The user or application sending a request (customer ordering coffee).
- **Server:** Validates permissions and the request, then sends a response (barista checking payment and making the drink; in AWS, a virtual server).
- **Flow:** Client sends request → Server validates permissions → Server returns response.

### 2. Pay Only for What You Use (Elasticity)
- On-premises data centers require over-provisioning for peak demand, leaving idle capacity during quiet hours.
- On AWS, you provision resources when demand rises and deprovision them when demand drops — you stop paying immediately.

[![Watch: Welcome to AWS Cloud Practitioner Essentials (7:46)](../images/welcome-video-thumbnail.png)](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7)

### 3. Workload-Specific Compute
- Just as a coffee shop uses different machines for different drinks, AWS provides different compute instance types tailored to specific workloads.

## Knowledge Check
**Question:** In the coffee shop analogy (barista = server, customer = client), which scenario best describes the client-server model?  
**Answer:** **D** — The customer places an order with the barista, and the barista prepares the coffee and hands it back (client places request, server responds).

## Further Reading & Videos
- [AWS Cloud Practitioner Essentials (Skill Builder)](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7)

<<<<<<< HEAD
```mermaid
sequenceDiagram
    participant C as Customer (Client)
    participant S as Barista (AWS Virtual Server)
    C->>S: 1. Sends request (orders coffee)
    S->>S: 2. Validates permissions & payment
    S-->>C: 3. Returns response (delivers coffee)
```
=======
>>>>>>> 87559f3 (Add Module 1 README.me)
