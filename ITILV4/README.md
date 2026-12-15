# 📘 ITIL 4 – Interview Questions & Answers

![ITIL](https://img.shields.io/badge/Framework-ITIL%204-blue)
![ITSM](https://img.shields.io/badge/Domain-ITSM-green)
![Support](https://img.shields.io/badge/Role-L1%20%2F%20L2%20Support-orange)
![Status](https://img.shields.io/badge/Status-Learning-brightgreen)

A collection of ITIL interview preparation notes covering IT Service Management (ITSM), ticketing tools, SLA, incident management, problem management and change enablement.

🎯 **Suitable for:** IT Helpdesk | Desktop Support | Service Desk | L1/L2 Technical Support

---

## 📑 Table of Contents

- [ITIL Fundamentals](#itil-fundamentals)
- [Ticketing Tools and Priorities](#ticketing-tools-and-priorities)
- [Incident and Problem Management](#incident-and-problem-management)
- [Service Management Concepts](#service-management-concepts)
- [Change Enablement](#change-enablement)
- [Escalation and Ticket Lifecycle](#escalation-and-ticket-lifecycle)
- [Quick Revision](#quick-revision)

---

<a id="itil-fundamentals"></a>
## 📚 ITIL Fundamentals

### 1. What is ITIL?

**ITIL stands for Information Technology Infrastructure Library.** It is a framework of best practices for IT Service Management (ITSM).

It helps organizations deliver quality IT services, reduce downtime, improve customer satisfaction and manage IT operations efficiently.

💡 **Example:** Managing incidents, service requests, problems and changes in an IT support environment.

### 2. What is the ITIL version you are using?

I am familiar with **ITIL 4** concepts, including Incident Management, Problem Management, Service Request Management, Change Enablement and Service Level Management.

### 3. What is SLA?

**SLA stands for Service Level Agreement.** It is an agreement between a service provider and a customer that defines expected service quality, response time, resolution time and service availability.

| Priority | Severity | Response Time | Target Resolution Time |
| :--- | :--- | :--- | :--- |
| 🔴 P1 | Critical | 15 minutes | 4 hours |
| 🟠 P2 | High | 30 minutes | 8 hours |
| 🟡 P3 | Medium | 1 hour | 24 hours |
| 🟢 P4 | Low | 4 hours | 48 hours |

> **Note:** These are illustrative SLA targets. Actual timings depend on the organization and its customer agreements.

### 4. What is OLA?

**OLA stands for Operational Level Agreement.** It is an internal agreement between different support teams within an organization to help achieve SLA targets.

💡 **Example:** The Service Desk escalates a network issue to the Network team within 15 minutes, and the Network team investigates within the agreed time.

### 5. What are the different modules of ITIL?

**ITIL V3 – Five service lifecycle stages**

| Stage | Purpose |
| :--- | :--- |
| Service Strategy | Planning IT services based on business requirements |
| Service Design | Designing IT services and processes |
| Service Transition | Implementing new or modified services |
| Service Operation | Managing day-to-day IT operations |
| Continual Service Improvement (CSI) | Continuously improving service quality |

**ITIL 4 – Six Service Value Chain activities**

- Plan
- Improve
- Engage
- Design and Transition
- Obtain/Build
- Deliver and Support

ITIL 4 introduces the **Service Value System (SVS)** and has **34 management practices**, categorized into General Management, Service Management and Technical Management practices.

---

<a id="ticketing-tools-and-priorities"></a>
## 🎫 Ticketing Tools and Priorities

### 6. What are ticketing tools?

Ticketing tools are software applications used to create, track, assign, escalate, manage and resolve IT support tickets.

They help maintain incident history, monitor SLA compliance and improve IT support efficiency.

### 7. Which ticketing tool or Remedy tool are you using in your office?

I am familiar with **ServiceNow** and ticketing workflows, including logging incidents and service requests, assigning tickets to appropriate support teams, monitoring SLA targets, escalating issues and documenting resolutions.

### 8. What are the different types of ticket priority levels?

| Priority | Severity | Response Time | Target Resolution Time |
| :--- | :--- | :--- | :--- |
| 🔴 P1 | Critical | 15 minutes | 4 hours |
| 🟠 P2 | High | 30 minutes | 8 hours |
| 🟡 P3 | Medium | 1 hour | 24 hours |
| 🟢 P4 | Low | 4 hours | 48 hours |

> Priority is determined by impact and urgency. SLA timings are examples and vary by organization.

---

<a id="incident-and-problem-management"></a>
## 🛠️ Incident and Problem Management

### 9. What is an Incident?

An incident is an unplanned interruption to an IT service or a reduction in the quality of an IT service.

💡 **Examples:** Outlook not opening, internet not working, computer not starting or an application crashing.

### 10. What is Incident Management?

Incident Management is the practice of restoring normal service operations as quickly as possible and minimizing the impact on business operations.

💡 **Example:** If a user's Outlook is not working, troubleshoot the issue and restore email access as quickly as possible.

### 11. What is Problem Management?

Problem Management is the practice of identifying and managing the root causes of actual or potential incidents to prevent recurrence and minimize their impact.

💡 **Example:** If Outlook repeatedly crashes for multiple employees, the Problem Management team investigates the underlying cause and works towards a permanent solution.

| Incident Management | Problem Management |
| :--- | :--- |
| Restores service quickly | Identifies and manages root causes |
| Focuses on immediate issues | Focuses on prevention |
| May provide a temporary solution | Works towards long-term solutions |
| Minimizes downtime | Reduces recurring incidents |

---

<a id="service-management-concepts"></a>
## 🧩 Service Management Concepts

### 12. What is Demand Management?

Demand Management involves understanding, anticipating and managing customer demand for IT services. It helps organizations ensure that sufficient resources and capacity are available to meet business requirements.

💡 **Example:** If a company plans to recruit 100 employees, the IT team anticipates requirements for additional laptops, Microsoft 365 licenses, email accounts and network resources.

### 13. What is Service Portfolio?

A Service Portfolio is a complete collection of IT services managed by a service provider throughout their lifecycle.

### 14. What is Service Catalog?

A Service Catalog is a structured list of IT services available to users or customers.

### 15. What are the four Ps of Service Design?

ITIL V3 uses the **Four Ps of Service Design**. ITIL 4 uses the **Four Dimensions of Service Management**.

| ITIL V3 – Four Ps | ITIL 4 – Four Dimensions |
| :--- | :--- |
| People | Organizations and People |
| Products | Information and Technology |
| Partners | Partners and Suppliers |
| Processes | Value Streams and Processes |

### 16. What is a Service Request?

A Service Request is a formal request from a user for an agreed service, information, access or a standard service action.

💡 **Examples:** Password reset, software installation, new laptop request, mailbox access and license assignment.

### 17. What is the difference between Incident, Problem and Known Error (KE)?

| Term | Definition |
| :--- | :--- |
| Incident | An unplanned interruption or reduction in service quality |
| Problem | A cause or potential cause of one or more incidents |
| Known Error | A problem that has been analyzed but has not yet been resolved |

---

<a id="change-enablement"></a>
## 🔄 Change Enablement

### 18. What is RFC?

**RFC stands for Request for Change.** It is a formal proposal to make a change to an IT service, application or infrastructure.

An RFC typically contains:

- Change description and business justification
- Impact and risk assessment
- Implementation plan
- Rollback plan
- Required approvals

💡 **Examples:** Upgrading Microsoft Office applications, replacing a network switch or modifying an Exchange Online mail flow rule.

**CAB (Change Advisory Board):** A group that advises on change assessment and authorization where applicable.

### 19. What is Change Management?

Change Management, called **Change Enablement** in ITIL 4, ensures that IT changes are properly assessed, authorized and implemented while minimizing risks and service disruptions.

### 20. What are the different types of changes?

| Change Type | Description | Example |
| :--- | :--- | :--- |
| Standard Change | Low-risk, routine, pre-authorized change | Approved routine software installation |
| Normal Change | Requires appropriate assessment and authorization | Server upgrade |
| Emergency Change | Urgent change requiring expedited assessment and authorization | Critical security vulnerability fix |

---

<a id="escalation-and-ticket-lifecycle"></a>
## 🚀 Escalation and Ticket Lifecycle

### 21. What is Escalation?

Escalation is the process of involving a higher support level or management when an issue cannot be resolved at the current level or requires additional attention.

### 22. What are the different ticket statuses?

A typical ticket lifecycle includes:

```mermaid
flowchart LR
    A[New] --> B[Assigned] --> C[In Progress] --> E[Resolved] --> F[Closed]
    C --> D[On Hold]
    D --> C
```

### 23. What is the difference between Response Time and Resolution Time?

- **Response Time:** The time taken to respond to a ticket.
- **Resolution Time:** The time taken to resolve the reported issue, according to the applicable SLA rules.

---

<a id="quick-revision"></a>
## ⚡ Quick Revision

| Concept | Key Point |
| :--- | :--- |
| ITIL | Best practices for IT service management |
| SLA | Agreement with the customer |
| OLA | Internal agreement between support teams |
| Incident Management | Restore service quickly |
| Problem Management | Manage causes and prevent recurrence |
| Service Request | Request for an agreed service |
| Known Error | Analyzed but unresolved problem |
| RFC | Request for Change |
| Change Enablement | Assess and authorize changes while managing risk |
| Escalation | Involve appropriate support or management |
| ITIL 4 | Six value chain activities, four dimensions, 34 practices |

---

## 🎯 About This Repository

This repository is part of my ongoing learning and interview preparation in IT Service Management, Microsoft 365 and IT technical support.

⭐ If you find these notes helpful, consider starring the repository.

> These are personal learning notes focused on ITIL 4, with selected ITIL V3 comparisons. They are not official ITIL documentation or a record of production experience.
