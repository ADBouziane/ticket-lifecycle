<p align="center">
  <img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

# osTicket - Ticket Lifecycle Examples
This project demonstrates realistic ticket lifecycles in osTicket.  
Three example tickets were created, escalated, and resolved to simulate real-world IT support scenarios.

---

## Video Demonstration
- [YouTube: osTicket Ticket Lifecycle Examples](https://youtu.be/o_tktGEfY10)

---

## Environments and Technologies Used
- Microsoft Azure (Windows 10 VM)  
- osTicket (Open-Source Help Desk Ticketing System)  
- IIS, PHP, MySQL (from previous setup)  

---

## Operating Systems Used
- Windows 10 (21H2)  

---

## Ticket Lifecycle Examples

### 1) Critical Banking Outage
- **End-user:** Lisa submits ticket: *“entire online banking system is down”*  
- **Agent (Sam):** Observes properties (priority, department, SLA, assignment).  
- Updates ticket:  
  - SLA → **Sev-A (1hr, 24/7)**  
  - Department → **SysAdmins / Online Banking**  
  - Help Topic → **Business Critical Outage**  
- **Escalation:** Ticket assigned to Joe (SysAdmins).  
- **Resolution:** Joe documents troubleshooting, updates ticket, and resolves issue.  

<p><img src="images/1.1.png" width="80%" alt="Ticket created by Lisa (placeholder)"/></p>  
<p><img src="images/1.2.png" width="80%" alt="Agent Sam triages ticket (placeholder)"/></p>  
<p><img src="images/1.3.png" width="80%" alt="Escalated to Joe and resolved (placeholder)"/></p>  
<br />

---

### 2) Accounting Software Issue
- **End-user:** Ema submits ticket: *“accounting department needs Adobe upgrade, broken”*  
- **Agent (Sam):** Reviews and clarifies — only 2 users impacted.  
- Updates ticket:  
  - SLA → **Sev-C (4hr, 24/7)**  
  - Department → **Support**  
- **Resolution:** Sam uses internal notes for troubleshooting, applies fix (restart), documents solution, and resolves ticket.  

<p><img src="images/2.1.png" width="80%" alt="Ticket created by Ema (placeholder)"/></p>  
<p><img src="images/2.2.png" width="80%" alt="Agent Sam triages and sets SLA (placeholder)"/></p>  
<p><img src="images/2.3.png" width="80%" alt="Ticket resolved and documented (placeholder)"/></p>  
<br />

---

### 3) Executive Hardware Failure
- **End-user:** Lisa submits ticket: *“CFO’s laptop will no longer turn on”*  
- **Agent (Sam):** Sets Priority → Emergency, SLA → **Sev-B (business hours)**  
- Troubleshoots issue, identifies faulty charger, replaces hardware.  
- **Resolution:** Documents fix, communicates update, closes ticket.  

<p><img src="images/3.1.png" width="80%" alt="Ticket created by Lisa (placeholder)"/></p>  
<p><img src="images/3.2.png" width="80%" alt="Agent Sam triages CFO ticket (placeholder)"/></p>  
<p><img src="images/3.3.png" width="80%" alt="Resolved and documented (placeholder)"/></p>  
<br />

## All Tickets Closed

<p><img src="images/4.png" width="80%" alt="All tickets closed (placeholder)"/></p>  

And these are all the problems solved — every ticket has been worked to completion and closed in the system.  


---

## Observations on Workflow
- **SLA Management:** Correctly applied Sev-A and Sev-B response times.  
- **Escalation:** Tickets can be reassigned to restricted departments/teams (visibility rules demonstrated).  
- **Documentation Discipline:** Used internal vs external notes for clarity.  
- **Communication:** End-users are updated automatically (via email integration in most ticketing systems).  
- **Real-World Parallels:**  
  - Ticket intake can come from web, phone, chat, or in-person.  
  - Creating tickets for *all work done* is critical for metrics and accountability.  

---

## ✅ Final Result
- Demonstrated realistic IT support workflows.  
- Showed ability to manage SLAs, escalations, and ticket resolution.  
- Highlighted best practices for communication and documentation.  

---

## 🤳 Connect with me
<a href="https://www.linkedin.com/in/abdel-b-893256362/">
  <img align="left" alt="Abdel | LinkedIn" width="22px" src="https://img.icons8.com/ios-filled/50/FFFFFF/linkedin.png" />
</a>
<a href="https://www.linkedin.com/in/abdel-b-893256362/">LinkedIn</a>
