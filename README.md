# SOC Workbooks and Lookups | TryHackMe SOC Analyst Training

Learn **SOC Workbooks and Lookups** from a beginner's perspective with practical Security Operations Center (SOC) investigation examples. This guide explains how L1 SOC Analysts use investigation workbooks, asset inventories, network diagrams, SIEM, EDR, and threat intelligence to perform structured security alert triage.

## 📌 Overview

**SOC Workbooks and Lookups** is a cybersecurity learning topic focused on helping SOC analysts investigate security alerts using organizational resources and predefined investigation procedures.

In a real-world Security Operations Center, analysts receive multiple security alerts every day. Investigating each alert without a structured process can lead to missed evidence, inconsistent investigations, and delayed incident response.

SOC workbooks help analysts follow a consistent investigation process.

### Topics Covered

- Introduction to SOC Workbooks
- Security Operations Center (SOC) fundamentals
- Asset Inventory
- Network Diagrams
- Security Alert Triage
- False Positive and Escalation
- Practical L1 SOC Analyst Scenarios
- Interview Questions and Answers

## 📚 Table of Contents

1. [Introduction to SOC Workbooks](#1-introduction-to-soc-workbooks)
2. [Important SOC Terminology](#2-important-soc-terminology)
3. [What Is Asset Inventory?](#3-what-is-asset-inventory)
4. [What Is a Network Diagram?](#4-what-is-a-network-diagram)
5. [Practical SOC Investigation Scenario](#5-practical-soc-investigation-scenario)
6. [L1 SOC Analyst Investigation Workflow](#6-l1-soc-analyst-investigation-workflow)
7. [Lesson 1 Quiz](#7-lesson-1-quiz)
8. [Important Points to Remember](#8-important-points-to-remember)
9. [Interview Questions and Answers](#9-interview-questions-and-answers)
10. [Summary](#10-summary)

---

## 1. Introduction to SOC Workbooks

### What Is a SOC Workbook?

A **SOC Workbook** is a predefined investigation guide or collection of procedures that helps Security Operations Center analysts investigate security alerts in a structured and consistent way.

It tells an analyst:

- What information to collect.
- Which systems and resources to check.
- What investigation steps to follow.
- How to collect and document evidence.
- When to close an alert or escalate it to a higher-level analyst.

**Simple Example:**

Imagine you are working as an L1 SOC Analyst and receive a high-severity security alert.

**Security Alert: Suspicious PowerShell Execution**

| Alert Details | Information |
|---|---|
| Alert Name | Suspicious PowerShell Execution |
| Severity | High |
| User | employee01 |
| Hostname | DESKTOP-101 |
| Process | powershell.exe |
| Parent Process | winword.exe |
| Source | Downloaded document |

### How Should an L1 SOC Analyst Investigate This Alert?

An L1 SOC Analyst should follow a structured investigation process.

**Step 1: Assign the Alert**

- Assign the alert to yourself or the responsible analyst.
- Review its severity and available details.
- Record the alert ID and timestamp.

**Step 2: Identify the Affected User and Machine**

- Identify the user associated with the alert.
- Find the hostname and IP address.
- Check the asset inventory for device ownership and department.

**Step 3: Investigate the Process Tree**

Check the relationship between processes.

Example:

```text
winword.exe
    |
    └── powershell.exe
```

Why is this suspicious?

Microsoft Word normally opens documents. If a document launches PowerShell unexpectedly, it may indicate malicious activity, such as a malicious macro or script execution.

However, this behavior alone does not confirm an attack.

**Step 4: Check File and URL Reputation**

- Investigate suspicious files.
- Check file hashes using approved threat intelligence resources.
- Examine suspicious URLs and domains.
- Review available antivirus or EDR detections.

**Step 5: Verify User Activity**

- Check whether the user opened the document.
- Review relevant authentication and endpoint logs.
- Contact the user through approved organizational procedures if necessary.

**Step 6: Collect Evidence**

Collect relevant information such as:

- Alert ID.
- Timestamp.
- Hostname.
- Username.
- Source and destination IP addresses.
- Process details.
- File hash.
- Relevant event logs.
- Investigation findings.

**Step 7: Decide the Verdict**

Based on the collected evidence:

- **True Positive:** The activity represents a genuine security threat.
- **False Positive:** The alert does not represent a genuine threat.
- **Escalation:** More investigation or higher-level expertise is required.

> Important: A suspicious parent-child process relationship is an investigation indicator, not sufficient proof of malware.

### Why Are SOC Workbooks Important?

| Benefit | Explanation |
|---|---|
| Consistency | Analysts follow a common investigation process. |
| Faster Investigation | Predefined steps reduce unnecessary delays. |
| Better Documentation | Evidence and findings are recorded systematically. |
| Reduced Errors | Important investigation steps are less likely to be missed. |
| Knowledge Sharing | Junior analysts can follow procedures created by experienced analysts. |

---

## 2. Important SOC Terminology

The following terms are commonly used during SOC alert investigation and incident response.

| Term | Full Form | Simple Explanation |
|---|---|---|
| SIEM | Security Information and Event Management | Collects and analyzes security logs from different systems. |
| EDR | Endpoint Detection and Response | Monitors endpoint activity and helps detect and investigate threats. |
| Asset Inventory | — | A record of organizational IT assets, including computers, servers, and devices. |
| Network Diagram | — | A visual representation of network devices and their connections. |
| Threat Intelligence | — | Information about potential or known cyber threats, such as malicious IPs, domains, and file hashes. |
| Alert Triage | — | Initial investigation to determine the nature and priority of a security alert. |
| Escalation | — | Forwarding an alert or incident to a higher-level analyst or specialized team. |
| False Positive (FP) | — | An alert that does not represent the suspected malicious activity. |

### SIEM vs EDR

| SIEM | EDR |
|---|---|
| Collects and correlates logs from multiple sources. | Monitors endpoint activities. |
| Provides centralized security monitoring. | Provides endpoint-level detection and investigation. |
| Can identify suspicious activity across an organization. | Can investigate processes, files, and endpoint behavior. |
| Example: Microsoft Sentinel. | Example: Microsoft Defender for Endpoint. |

---

## 3. What Is Asset Inventory?

### Definition

**Asset Inventory** is a centralized record containing information about an organization's IT assets, such as computers, servers, laptops, network devices, and other technology resources.

It helps SOC analysts identify which device generated an alert and determine who owns or manages that device.

### Example of Asset Inventory

| Hostname | IP Address | Owner | Department |
|---|---|---|---|
| PC-101 | 192.168.1.10 | Rahul | HR |
| PC-102 | 192.168.1.11 | Amit | Finance |
| SRV-01 | 192.168.1.50 | IT Team | Server |

### Why Is Asset Inventory Important for SOC Analysts?

Suppose a SIEM alert reports suspicious activity from:

```text
Source IP: 192.168.1.50
```

The SOC analyst checks the asset inventory and discovers:

```text
Hostname: SRV-01
IP Address: 192.168.1.50
Owner: IT Team
Department: Server Infrastructure
```

Now the analyst understands that the suspicious activity originated from an organizational server rather than an ordinary employee workstation.

This context helps determine the potential business impact and investigation priority.

### Important Information in Asset Inventory

- Hostname
- IP address
- MAC address
- Device owner
- Department
- Operating system
- Device type
- Criticality
- Location
- Business function

> **Real-world use case:** If a suspicious login occurs on a critical database server, asset inventory helps the SOC analyst identify the server owner and business importance before escalating the incident.

---

## 4. What Is a Network Diagram?

### Definition

A **Network Diagram** is a visual representation of an organization's network infrastructure. It shows how different network devices and systems are connected.

It may include:

- Computers and laptops.
- Servers.
- Routers.
- Switches.
- Firewalls.
- Internal networks.
- External connections.
- Network security zones.

### Example: Basic Corporate Network Diagram

```mermaid
flowchart TD
    A["Internet"] --> B["Firewall"]
    B --> C["Core Router"]
    C --> D["Internal Switch"]
    D --> E["HR Department"]
    D --> F["Finance Department"]
    D --> G["Server Network"]
    G --> H["Database Server"]
    G --> I["Application Server"]
```

### Why Does a SOC Analyst Need a Network Diagram?

A network diagram helps analysts understand the organization's network structure.

| Investigation Requirement | How Network Diagram Helps |
|---|---|
| Identify network segments | Shows which devices belong to different networks. |
| Understand device connections | Shows how systems communicate. |
| Locate security devices | Identifies firewalls, routers, and other network components. |
| Identify critical servers | Helps understand where important systems are located. |
| Investigate suspicious traffic | Helps determine whether network communication is expected. |
| Understand network boundaries | Helps distinguish internal and external network zones. |

### Real-World Example

Suppose an alert reports:

```text
Source IP: 192.168.1.100
Destination IP: 192.168.1.50
```

The analyst checks the network diagram to understand whether these systems belong to the same internal network or communicate across different network segments.

This provides useful context for further investigation.

---

## 5. Practical SOC Investigation Scenario

### Scenario: Port Scanning Detected

Imagine that your SIEM generates the following security alert:

**Alert Details**

```text
Alert Name: Port Scanning Detected

Source IP: 192.168.1.100
Destination IP: 192.168.1.50

Ports:
22
80
443
3389
```

### What Is Port Scanning?

Port scanning is a technique used to identify open or accessible network ports on a target system.

Attackers may use port scanning during reconnaissance to identify potentially exposed services.

However, legitimate administrators and vulnerability scanners also perform port scanning for security assessments.

### What Do These Ports Represent?

| Port | Common Service | Purpose |
|---|---|---|
| 22 | SSH | Secure remote administration |
| 80 | HTTP | Standard web communication |
| 443 | HTTPS | Encrypted web communication |
| 3389 | RDP | Remote Desktop access |

### How Should an L1 SOC Analyst Investigate?

**Step 1: Check Asset Inventory**

Identify the owner and hostname of:

- Source IP: `192.168.1.100`
- Destination IP: `192.168.1.50`

**Step 2: Check the Network Diagram**

Understand:

- Whether both IP addresses belong to internal networks.
- Which network segments are involved.
- Whether the destination is a critical server.

**Step 3: Identify the Source Device**

Determine whether the source IP belongs to:

- An employee workstation.
- An IT administrator's machine.
- A vulnerability scanner.
- An authorized security testing system.

**Step 4: Check for Authorized Scanning**

Verify whether the source device is an approved Nessus or other vulnerability scanner.

Do not assume the activity is legitimate simply because a scanning tool is installed.

**Step 5: Review EDR and SIEM Logs**

Look for additional suspicious activity, such as:

- Unusual process execution.
- Suspicious authentication attempts.
- Unexpected outbound connections.
- Related security alerts.
- Evidence of unauthorized access.

**Step 6: Collect Evidence**

Document:

- Source IP.
- Destination IP.
- Scanned ports.
- Event timestamps.
- Source device owner.
- Relevant logs.
- Findings from the investigation.

**Step 7: Determine the Verdict**

| Finding | Possible Action |
|---|---|
| Confirmed authorized vulnerability scan | Document and close according to SOC policy. |
| Unknown source with suspicious activity | Escalate for further investigation. |
| Incomplete evidence | Continue investigation or request assistance. |
| Confirmed malicious activity | Follow incident response procedures and escalate immediately. |

> Important: The presence of port scanning does not automatically mean that the system has been compromised.

---

## 6. L1 SOC Analyst Investigation Workflow

A structured investigation process helps L1 analysts investigate alerts consistently.

```mermaid
flowchart TD
    A["Security Alert Generated"] --> B["Assign and Review Alert"]
    B --> C["Identify User and Host"]
    C --> D["Check Asset Inventory"]
    D --> E["Review Network Diagram"]
    E --> F["Investigate SIEM and EDR Logs"]
    F --> G["Collect Evidence"]
    G --> H{"Determine Verdict"}
    H -->|False Positive| I["Document and Close"]
    H -->|Suspicious or Confirmed Threat| J["Escalate to L2 / Incident Response"]
    H -->|Insufficient Evidence| K["Continue Investigation"]
```

### Key Responsibilities of an L1 SOC Analyst

1. Monitor incoming security alerts.
2. Review alert severity and available evidence.
3. Identify affected users and devices.
4. Use organizational resources to investigate.
5. Collect and document evidence.
6. Identify false positives and suspicious activity.
7. Escalate incidents according to organizational procedures.

---

## 7. Lesson 1 Quiz

Test your understanding of SOC Workbooks and Lookups.

### Q1. What is the main purpose of a SOC workbook?

A. Store passwords  
B. Provide structured investigation steps  
C. Block all network traffic  
D. Create user accounts  

**Correct Answer: B — Provide structured investigation steps.**

Explanation: A SOC workbook provides predefined procedures that help analysts investigate security alerts consistently.

### Q2. Where would you check the owner of an affected computer?

A. Asset Inventory  
B. DNS Cache  
C. Firewall Rules  
D. Browser History  

**Correct Answer: A — Asset Inventory.**

Explanation: Asset inventory contains information about organizational devices, including ownership and department details.

### Q3. Which resource shows how devices are connected in a corporate network?

A. EDR  
B. SIEM  
C. Network Diagram  
D. Antivirus  

**Correct Answer: C — Network Diagram.**

Explanation: Network diagrams visually represent network devices, connections, and infrastructure.

### Q4. An alert is generated, but the investigation finds no real threat. What is it called?

A. True Positive  
B. False Positive  
C. Data Exfiltration  
D. Escalation  

**Correct Answer: B — False Positive.**

Explanation: A false positive is an alert that does not represent the suspected malicious activity.

### Lesson 1 Result

**Score: 4/4**

All four questions answered correctly.

---

## 8. Important Points to Remember

| Concept | Remember This |
|---|---|
| SOC Workbook | Provides structured investigation procedures. |
| SIEM | Collects and analyzes security logs. |
| EDR | Monitors endpoint activities. |
| Asset Inventory | Identifies organizational assets and their owners. |
| Network Diagram | Shows network structure and connections. |
| Threat Intelligence | Provides information about potential threats. |
| Alert Triage | Helps determine the nature and priority of alerts. |
| False Positive | Alert does not represent the suspected threat. |
| Escalation | Transfers an investigation to a higher-level team. |

### Quick Revision

- **SOC Workbook =** What steps should I follow?
- **Asset Inventory =** Which device is this, and who owns it?
- **Network Diagram =** Where is this device connected?
- **SIEM =** What security events have been recorded?
- **EDR =** What happened on the endpoint?
- **Threat Intelligence =** Is this indicator associated with known threats?

---

## 9. Interview Questions and Answers

### Q1. What is a SOC workbook?

A SOC workbook is a predefined investigation guide that helps SOC analysts follow structured procedures while investigating security alerts.

### Q2. Why is asset inventory important in SOC operations?

Asset inventory helps analysts identify affected devices, their owners, departments, operating systems, and business importance.

### Q3. What is the difference between an asset inventory and a network diagram?

Asset inventory provides detailed information about individual IT assets, while a network diagram visually shows how network devices and systems are connected.

### Q4. What is alert triage?

Alert triage is the initial process of reviewing and prioritizing security alerts to determine whether they require further investigation or escalation.

### Q5. Why should an L1 SOC Analyst check the asset inventory?

To identify the affected device, its owner, department, and criticality, which helps determine the potential impact of an alert.

### Q6. What is a false positive?

A false positive is an alert that indicates suspicious activity, but investigation determines that the suspected malicious activity did not occur.

### Q7. What is escalation in SOC?

Escalation is the process of forwarding an alert or security incident to a higher-level analyst or specialized team when additional expertise or investigation is required.

### Q8. Why is a network diagram useful during a security investigation?

It helps analysts understand network connectivity, identify network segments, locate critical systems, and investigate suspicious communication.

### Q9. What would you do if you received a port scanning alert?

I would identify the source and destination IP addresses, check asset inventory, review the network diagram, identify whether scanning is authorized, examine relevant SIEM and EDR logs, collect evidence, and escalate if suspicious activity is identified.

### Q10. Does port scanning always indicate an attack?

No. Port scanning can be performed by attackers, network administrators, and authorized vulnerability scanners. The analyst must investigate the context before deciding the verdict.

---

## 10. Summary

In this lesson, we learned how SOC workbooks and organizational resources help L1 SOC Analysts perform structured security alert investigations.

The most important concepts covered were:

- SOC workbooks and their role in alert investigation.
- SIEM and EDR fundamentals.
- Asset inventory and device ownership identification.
- Network diagrams and network connectivity.
- Port scanning investigation.
- Evidence collection and alert triage.
- False positives and escalation procedures.

**Main Learning:**

An effective L1 SOC Analyst should not close or escalate an alert based only on its name or severity. The analyst should investigate the available evidence, understand the affected assets, verify the activity, and follow the organization's investigation procedures.

---

## 📖 Learning Resources

- [TryHackMe – SOC Workbooks and Lookups](https://tryhackme.com/room/socworkbookslookups)
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
