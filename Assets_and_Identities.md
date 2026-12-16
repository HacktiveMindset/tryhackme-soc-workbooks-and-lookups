# Lesson 2: Assets and Identities | TryHackMe SOC Analyst Training

Learn **Assets and Identities in Cybersecurity** from an L1 SOC Analyst perspective. This guide explains IT assets, asset inventory, digital identities, service accounts, authentication, and authorization with practical SOC investigation scenarios and beginner-friendly examples.

Understanding assets and identities helps Security Operations Center (SOC) analysts identify affected devices, determine account ownership, investigate suspicious logins, and understand the potential impact of security incidents.

## 📌 Overview

In a Security Operations Center (SOC), analysts investigate security alerts involving different users, computers, servers, applications, and service accounts.

Before investigating an alert, an L1 SOC Analyst needs to understand:

- Which asset is involved?
- Who owns the affected device?
- Which user account is involved?
- Which department uses the device?
- Is the affected asset business-critical?
- Is the identity authorized to access the resource?

These details help analysts understand the context of a security alert and make better investigation decisions.

## 📚 Table of Contents

1. [What Are Assets in Cybersecurity?](#1-what-are-assets-in-cybersecurity)
2. [What Is Asset Inventory?](#2-what-is-asset-inventory)
3. [What Is Identity in Cybersecurity?](#3-what-is-identity-in-cybersecurity)
4. [Authentication vs Authorization](#4-authentication-vs-authorization)
5. [Importance of Assets and Identities in SOC](#5-importance-of-assets-and-identities-in-soc)
6. [Practical SOC Investigation Scenario](#6-practical-soc-investigation-scenario)
7. [L1 SOC Analyst Investigation Workflow](#7-l1-soc-analyst-investigation-workflow)
8. [Lesson 2 Quiz](#8-lesson-2-quiz)
9. [Important Points to Remember](#9-important-points-to-remember)
10. [Interview Questions and Answers](#10-interview-questions-and-answers)
11. [Summary](#11-summary)
12. [Next Lesson](#12-next-lesson)
13. [References](#13-references)

---

## 1. What Are Assets in Cybersecurity?

### Definition

In cybersecurity, an **asset** is any resource that an organization owns, manages, or uses and needs to protect from security threats.

Assets are valuable to an organization because they store information, support business operations, provide services, or enable communication.

### Examples of Cybersecurity Assets

| Asset Type | Examples | Why It Needs Protection |
|---|---|---|
| Endpoints | Laptops, desktops | Store user information and access company resources. |
| Servers | Web servers, database servers | Host applications and important business data. |
| Network Devices | Routers, switches | Manage communication between devices. |
| Security Devices | Firewalls, IDS/IPS | Help protect organizational networks. |
| Cloud Resources | Virtual machines, cloud storage | Host applications and store organizational data. |
| Applications | Business applications, web applications | Process business information and user requests. |
| Databases | SQL databases, customer databases | Store sensitive and important information. |

### Simple Real-World Example

Imagine a company with:

- 100 employee laptops.
- 10 servers.
- 5 network switches.
- 2 firewalls.
- Cloud-hosted applications.
- Customer databases.

All these resources are organizational assets that need appropriate security protection.

### Interview Answer: What Is an Asset?

"An asset is any hardware, software, or digital resource that an organization owns or uses and needs to protect from security threats."

---

## 2. What Is Asset Inventory?

### Definition

**Asset Inventory** is a centralized record containing information about the IT assets used or managed by an organization.

It helps IT and security teams identify devices, understand their ownership, track their details, and determine their importance to business operations.

### Example of Asset Inventory

| Hostname | IP Address | Owner | Department |
|---|---|---|---|
| PC-101 | 192.168.1.10 | Rahul | HR |
| PC-102 | 192.168.1.20 | Amit | Finance |
| SRV-01 | 192.168.1.50 | IT Team | IT |

### Understanding the Columns

| Field | Meaning |
|---|---|
| Hostname | Name assigned to a computer or device. |
| IP Address | Network address used to identify a device. |
| Owner | Person or team responsible for the asset. |
| Department | Business department using the asset. |

### Why Is Asset Inventory Important for SOC Analysts?

Suppose the SIEM generates the following alert:

**Alert: Suspicious PowerShell Execution**

```text
Alert Name: Suspicious PowerShell Execution
Hostname: PC-102
IP Address: 192.168.1.20
```

As an L1 SOC Analyst, you check the asset inventory to identify:

1. Who owns PC-102?
2. Which department uses this computer?
3. Is this device business-critical?
4. Who should be contacted?
5. Is the device managed by the organization's IT team?

### SOC Investigation Example

The asset inventory shows:

```text
Hostname: PC-102
IP Address: 192.168.1.20
Owner: Amit
Department: Finance
```

Now the analyst understands that the affected machine belongs to the Finance department.

This information helps determine the possible business impact and identify the appropriate person or team for further investigation.

### Additional Asset Information

A more detailed asset inventory may contain:

- Hostname
- IP address
- MAC address
- Asset ID
- Device owner
- Department
- Operating system
- Device type
- Location
- Asset criticality
- Business function
- Security management status

**Important:** Asset inventory information should be kept updated. Old IP addresses, changed ownership, or retired devices can lead to incorrect investigation conclusions.

---

## 3. What Is Identity in Cybersecurity?

### Definition

In cybersecurity, an **identity** represents a user, device, application, or service that can be recognized by an organization's systems.

An identity is used to establish who or what is requesting access to a resource.

### Examples of Digital Identities

| Identity Type | Example | Explanation |
|---|---|---|
| User Account | `rahul@company.com` | Identifies an employee. |
| Employee ID | `EMP101` | Identifies an employee within the organization. |
| Computer Account | `PC-101$` | Represents a computer account in environments such as Active Directory. |
| Service Account | `svc-backup` | Account used by an application or service to perform tasks. |

### 3.1 User Account

A user account represents an individual who accesses organizational resources.

Example:

```text
Username: rahul@company.com
Employee ID: EMP101
Department: HR
```

SOC analysts may investigate user accounts when they receive alerts involving:

- Multiple failed login attempts.
- Suspicious login locations.
- Unusual login times.
- Privilege changes.
- Unauthorized access attempts.

### 3.2 Employee ID

An employee ID is a unique identifier assigned to an employee within an organization.

Example:

```text
Employee Name: Rahul
Employee ID: EMP101
Department: HR
```

It can help correlate identity records with employee information, depending on the organization's systems.

### 3.3 Computer Account

A computer account represents a device within an identity management system.

Example:

```text
Computer Account: PC-101$
```

In Microsoft Active Directory environments, computer accounts commonly end with a dollar sign (`$`).

Computer accounts allow domain-joined computers to authenticate and communicate with domain resources.

### 3.4 Service Account

A **Service Account** is an account used by an application, background service, or automated process to access resources and perform specific tasks.

Example:

```text
Service Account: svc-backup
Purpose: Automated backup operations
```

Why are service accounts important?

- They allow services to run without requiring an employee to log in manually.
- They support automated processes.
- They can be assigned specific permissions.
- They help separate application activities from normal employee accounts.

**SOC Security Consideration:**

Service accounts should follow the principle of least privilege. Unusual service account logins, unexpected interactive logins, or unauthorized permission changes may indicate suspicious activity.

---

## 4. Authentication vs Authorization

These two concepts are important in identity and access management.

### What Is Authentication?

**Authentication** is the process of verifying the identity of a user, device, or service.

It answers:

**"Who are you?"**

Example:

An employee enters their username and password to access a company application.

The system verifies the credentials to determine whether the employee is who they claim to be.

### What Is Authorization?

**Authorization** determines what an authenticated identity is allowed to access or perform.

It answers:

**"What are you allowed to do?"**

Example:

An HR employee may access employee records, while a Finance employee may access financial records.

### Authentication vs Authorization Comparison

| Authentication | Authorization |
|---|---|
| Verifies identity. | Determines access permissions. |
| Answers: Who are you? | Answers: What can you access? |
| Happens before access permissions are enforced. | Usually follows successful authentication. |
| Example: Username and password verification. | Example: Permission to access a database. |

### Simple Real-World Example

Imagine entering an office building.

1. At the entrance, you show your ID card.
2. Security verifies your identity.
3. You enter the building.
4. Your access card allows you to enter only authorized departments.

Here:

- Showing and verifying your ID = Authentication.
- Accessing authorized departments = Authorization.

**Important:** Authentication does not automatically mean that a user has permission to access every resource.

---

## 5. Importance of Assets and Identities in SOC

Assets and identities help SOC analysts understand the context of security alerts.

Consider the following alert:

### Security Alert: Multiple Failed Login Attempts

```text
Alert Name: Suspicious Login
Activity: Multiple Failed Login Attempts

Username: admin01
Source IP: 192.168.1.100
Hostname: SRV-01
Department: Finance
```

An L1 SOC Analyst should investigate the following:

| Investigation Question | Purpose |
|---|---|
| Who owns the account? | Identify the person or team responsible for the identity. |
| Is this a normal login location? | Determine whether the source IP is expected. |
| Is SRV-01 a critical server? | Understand the possible business impact. |
| Are there successful logins after failures? | Identify whether access may have succeeded. |
| Is this activity expected? | Determine whether the behavior is legitimate. |

### Why Is This Investigation Important?

Multiple failed login attempts may indicate:

- Incorrect password entry.
- An employee forgetting their password.
- An automated application using outdated credentials.
- A brute-force attempt.
- Password spraying.
- An unauthorized access attempt.

The analyst should investigate the context before deciding whether the activity is malicious.

---

## 6. Practical SOC Investigation Scenario

### Scenario: Suspicious Login Activity

Imagine that you are working as an L1 SOC Analyst.

Your SIEM generates an alert:

```text
Alert: Multiple Failed Login Attempts

Username: admin01
Source IP: 192.168.1.100
Hostname: SRV-01
Department: Finance

Severity: High
```

### Step 1: Identify the User

Check the organization's identity records.

Find:

- Account owner.
- Account type.
- Department.
- Account status.
- Assigned privileges.

### Step 2: Identify the Affected Asset

Check the asset inventory.

Find:

- Hostname.
- IP address.
- Device owner.
- Operating system.
- Asset criticality.

### Step 3: Investigate the Source IP

Determine whether the source IP belongs to:

- An employee workstation.
- An administrator's computer.
- An internal server.
- An authorized system.
- An unknown device.

### Step 4: Review Authentication Logs

Check:

- Failed login events.
- Successful login events.
- Login timestamps.
- Source IP addresses.
- Account lockout events.
- Authentication methods.

### Step 5: Check for Successful Logins

Determine whether successful authentication occurred after the failed attempts.

A successful login following repeated failures requires additional investigation, but does not automatically confirm account compromise.

### Step 6: Collect Evidence

Document:

- Alert ID.
- Username.
- Source IP.
- Hostname.
- Failed login timestamps.
- Successful login records, if any.
- Account ownership.
- Asset information.
- Investigation findings.

### Step 7: Determine the Verdict

| Investigation Finding | Possible Action |
|---|---|
| Employee confirms incorrect password attempts | Document and close according to SOC policy. |
| Authorized application uses outdated credentials | Coordinate with the application owner. |
| Repeated attempts from an unknown source | Escalate for further investigation. |
| Suspicious successful login is identified | Escalate immediately according to incident response procedures. |
| Insufficient evidence | Continue investigation or seek assistance. |

**Remember:** Never conclude that an account is compromised based only on failed login attempts. Correlate authentication events, identity information, asset details, and other available evidence.

---

## 7. L1 SOC Analyst Investigation Workflow

The following workflow demonstrates how an L1 analyst can use asset and identity information during alert investigation.

```mermaid
flowchart TD
    A["Security Alert Generated"] --> B["Identify Username and Hostname"]
    B --> C["Check Identity Information"]
    C --> D["Check Asset Inventory"]
    D --> E["Review Authentication Logs"]
    E --> F["Check Source IP and Login History"]
    F --> G["Collect Investigation Evidence"]
    G --> H{"Determine Verdict"}
    H -->|Expected Activity| I["Document and Close"]
    H -->|Suspicious Activity| J["Escalate to L2 SOC"]
    H -->|Insufficient Evidence| K["Continue Investigation"]
```

### Key Responsibilities of an L1 SOC Analyst

1. Identify the affected user and device.
2. Verify account ownership.
3. Check asset inventory.
4. Understand the importance of the affected system.
5. Review authentication activity.
6. Identify unusual login behavior.
7. Collect relevant evidence.
8. Document investigation findings.
9. Escalate suspicious incidents according to SOC procedures.

---

## 8. Lesson 2 Quiz

Test your knowledge of Assets and Identities in Cybersecurity.

### Q1. What is an asset inventory?

A. List of IT resources  
B. List of passwords  
C. Antivirus software  
D. Firewall configuration  

**Correct Answer: A — List of IT resources.**

Explanation: Asset inventory contains information about organizational IT assets, such as computers, servers, network devices, and their ownership.

### Q2. What identifies the owner of an affected laptop?

A. Network cable  
B. Asset inventory  
C. Browser cache  
D. DNS only  

**Correct Answer: B — Asset inventory.**

Explanation: Asset inventory records device ownership and other asset information.

### Q3. What is a service account?

A. A physical server  
B. An account used by an application or service  
C. A personal laptop  
D. A firewall  

**Correct Answer: B — An account used by an application or service.**

Explanation: Service accounts allow applications and background services to authenticate and perform specific tasks.

### Q4. What does authentication mean?

A. Checking identity  
B. Giving permissions  
C. Deleting accounts  
D. Blocking IPs  

**Correct Answer: A — Checking identity.**

Explanation: Authentication verifies the identity of a user, device, or service.

### Quiz Answer Key

| Question | Correct Option | Answer |
|---|---|---|
| Q1 | A | List of IT resources |
| Q2 | B | Asset inventory |
| Q3 | B | An account used by an application or service |
| Q4 | A | Checking identity |

---

## 9. Important Points to Remember

| Concept | Key Point |
|---|---|
| Asset | Any organizational resource that needs protection. |
| Asset Inventory | Centralized record of IT assets. |
| Identity | Digital representation of a user, device, or service. |
| User Account | Represents an individual user. |
| Employee ID | Identifies an employee within an organization. |
| Computer Account | Represents a computer in a domain environment. |
| Service Account | Used by applications and services. |
| Authentication | Verifies identity. |
| Authorization | Determines access permissions. |
| SOC Investigation | Uses asset and identity information to understand security alerts. |

### Quick Revision

- **Asset:** What resource needs protection?
- **Asset Inventory:** Which device is involved, and who owns it?
- **Identity:** Who or what is requesting access?
- **Service Account:** Which account is being used by an application or service?
- **Authentication:** Who are you?
- **Authorization:** What are you allowed to access?

---

## 10. Interview Questions and Answers

### Q1. What is an asset in cybersecurity?

An asset is any hardware, software, or digital resource that an organization owns or uses and needs to protect from security threats.

### Q2. What is asset inventory?

Asset inventory is a centralized record of organizational IT resources, including computers, servers, network devices, IP addresses, and ownership information.

### Q3. Why is asset inventory important for SOC analysts?

It helps SOC analysts identify affected devices, determine ownership, understand department information, and assess the potential business impact of security alerts.

### Q4. What is an identity in cybersecurity?

An identity is a digital representation of a user, device, application, or service that can be recognized by an organization's systems.

### Q5. What is a service account?

A service account is an account used by an application or background service to authenticate and perform automated tasks.

### Q6. What is the difference between authentication and authorization?

Authentication verifies who a user is, whereas authorization determines what resources or actions that user is permitted to access.

### Q7. What is a computer account?

A computer account represents a device in an identity management environment such as Microsoft Active Directory. It allows the computer to authenticate and communicate with domain resources.

### Q8. Why are assets and identities important in SOC operations?

They help analysts identify affected systems and users, understand account ownership, determine system criticality, and investigate suspicious activities more effectively.

### Q9. What would you do if you received an alert for multiple failed login attempts?

I would identify the affected account, check its ownership and permissions, investigate the source IP, review authentication logs, check for successful logins, collect evidence, and escalate if suspicious activity is identified.

### Q10. Can a service account be compromised?

Yes. If a service account's credentials are exposed or misused, attackers may use it to access organizational resources. Service accounts should have restricted permissions and be monitored for unusual activity.

---

## 11. Summary

In this lesson, we learned about assets and identities from an L1 SOC Analyst perspective.

### Topics Covered

- Definition and examples of cybersecurity assets.
- Asset inventory and its importance.
- User accounts and employee identities.
- Computer accounts and service accounts.
- Authentication and authorization.
- Suspicious login investigation.
- Practical SOC alert triage.
- Evidence collection and escalation.

### Main Learning

An L1 SOC Analyst should understand both the affected asset and the identity involved in a security alert.

Knowing the device alone is not enough. Analysts also need to understand who owns the device, which account is involved, what permissions it has, and whether the observed activity is expected.

---

## 12. Next Lesson: Network Diagrams

The next lesson will focus on understanding corporate network infrastructure and how SOC analysts use network diagrams during security investigations.

### Upcoming Topics

- Introduction to network diagrams.
- Internal and external networks.
- IP addresses and subnets.
- Firewalls and routers.
- Network segmentation.
- Identifying suspicious source and destination IP addresses.
- Understanding network communication during SOC investigations.

**Learning Path:**

SOC Fundamentals → Workbooks and Lookups → Assets and Identities → Network Diagrams → Practical SOC Investigation.

---

## 13. References

- [TryHackMe – SOC Workbooks and Lookups](https://tryhackme.com/room/socworkbookslookups)
- [Microsoft Learn – Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/)
- [Microsoft Learn – Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- [NIST – Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)

---

**Training Track:** TryHackMe SOC Workbooks and Lookups  
**Lesson:** 02 – Assets and Identities  
**Difficulty:** Beginner  
**Focus:** L1 SOC Analyst | Cybersecurity | Asset Management | Identity Investigation | Alert Triage
