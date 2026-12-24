# **24–25 December: Incident Response and Troubleshooting**
Cloud, ye section tumhare Cloudflare Response Engineer interview ke liye bahut important hai. Ismein interviewer tumhari **real SOC experience, incident-handling approach, technical troubleshooting, customer communication aur ownership** evaluate kar sakta hai.

Tum already Airtel Digital mein QRadar monitoring, alert investigation, CrowdStrike endpoint investigation aur Cortex XSOAR automation par kaam karte ho. Isliye hum concepts ko SOC ke real-world workflow se connect karenge.

Aaj hum sirf definitions nahi padhenge. Har topic mein:

- Concept and terminology.
- Practical SOC workflow.
- Real-world examples.
- Interview-ready answers.
- Troubleshooting commands.
- Scenario-based questions.

# **Part 1: Incident Response Fundamentals**

## **1. What is Incident Response?**
**Incident Response (IR)** ek structured process hai jiske through organization security incidents ko identify, investigate, contain, eradicate aur recover karti hai.

Simple example:

Maan lo Cloudflare ke ek enterprise customer ki website par DDoS attack ho raha hai.

- Website slow ho gayi.
- Traffic suddenly increase ho gaya.
- WAF aur network monitoring mein alerts aa rahe hain.
- Legitimate users website access nahi kar paa rahe.
Response Engineer ka kaam hoga incident validate karna, attack understand karna, mitigation apply karna, customer ko update dena aur service recover hone tak monitor karna.

## **Incident Response Lifecycle**
[Cybersecurity Interview: Master Questions & Answers 2026](https://images.openai.com/static-rsc-4/8meUrwNfSdqq3wCgkaZliPQ0BnuaZCEg23jjNdxTEPxPxaU-ippWdTT-FzcYNOQ7l46pjFsLLx-dbhCwYY226n3LjkvnEIR6_qdhxkN7NQKDPf0wRh970tXesrkhwD7gLuyIIGCD-mnMd3vIjsdPHzCdFjxv4n6FDIe4ilIyJJw?purpose=inline)[lockedinai.com](https://www.lockedinai.com/blog/cybersecurity-interview-questions-answers-comprehensive-guide?utm_source=chatgpt.com)

Incident response ke main stages:

1. **Preparation**

Incident ke liye pehle se ready rehna.

- Security tools configure karna.
- Runbooks maintain karna.
- Escalation contacts ready rakhna.
- Monitoring and alerting setup.
- Incident response team responsibilities define karna.
2. **Detection and Analysis**

Incident identify aur validate karna.

- Alert investigate karna.
- Logs analyse karna.
- False positive vs true positive determine karna.
- Severity and impact assess karna.
- Attack vector identify karna.
3. **Containment**

Incident ka impact limit karna.

- Malicious IP block karna, where appropriate.
- WAF rules apply karna.
- Rate limiting enable karna.
- Affected endpoint isolate karna, if justified.
- Network segmentation or access restriction.
4. **Eradication**

Root cause remove karna.

- Malicious files remove karna.
- Vulnerability patch karna.
- Compromised credentials revoke karna.
- Persistence mechanisms remove karna.
5. **Recovery**

Normal operation restore karna.

- Service restore karna.
- System functionality validate karna.
- Monitoring continue karna.
- Confirm legitimate users can access services.
6. **Lessons Learned**

Incident se learning lena.

- RCA prepare karna.
- Detection gaps identify karna.
- Runbook update karna.
- Rules improve karna.
- Preventive measures implement karna.
**Interview question: Explain the incident response lifecycle.**

> Incident response is a structured process for handling security incidents. It includes preparation, detection and analysis, containment, eradication, recovery and lessons learned. The objective is to identify the incident, minimise its impact, restore normal operations and prevent similar incidents in the future.

# **Part 2: L1 / L2 / L3 Escalation**
Important operational concept
Ye concept tumhare current Airtel SOC experience se directly connected hai.

### **L1 – First Level Support / SOC Analyst**
L1 generally first point of contact hota hai.

Responsibilities:

- Monitor SIEM alerts.
- Initial alert triage.
- Validate security events.
- Identify true positives and false positives.
- Collect initial evidence.
- Follow predefined runbooks.
- Create incident tickets.
- Escalate complex incidents to L2.
**Example:**

QRadar mein suspicious login alert generate hota hai.

L1 analyst:

1. Alert timestamp check karega.
2. Source IP identify karega.
3. Username verify karega.
4. Login failure count check karega.
5. Related events correlate karega.
6. Suspicious activity confirm hone par escalate karega.

### **L2 – Advanced Investigation**
L2 team deeper technical investigation karti hai.

Responsibilities:

- Advanced log correlation.
- Endpoint investigation.
- Network traffic analysis.
- Attack vector identification.
- Incident scope assessment.
- Advanced containment.
- L1 analyst ko technical guidance.
**Example:**

L1 ne suspicious login activity detect ki.

L2:

- CrowdStrike telemetry check karega.
- Endpoint activity investigate karega.
- VPN logs analyse karega.
- User behaviour compare karega.
- Account compromise possibility assess karega.

### **L3 – Expert / Engineering Level**
L3 generally highly complex issues handle karta hai.

Responsibilities:

- Advanced technical troubleshooting.
- Product-level investigation.
- Engineering changes.
- Complex infrastructure issues.
- Detection logic improvements.
- Root cause analysis for difficult incidents.
**Example:**

Cloudflare WAF ek specific application traffic pattern ko incorrectly block kar raha hai, aur standard rule tuning se issue resolve nahi ho raha.

L3/engineering team:

- WAF processing behaviour investigate karegi.
- Rule-engine behaviour examine karegi.
- Potential product bug identify karegi.
- Engineering-level remediation propose karegi.

## **L1 vs L2 vs L3 comparison**

Area | L1 | L2 | L3

Alert monitoring | Primary | Support | As needed

Initial triage | Yes | Advanced | Complex cases

Log analysis | Basic | Advanced | Deep technical

Incident investigation | Initial | Detailed | Expert

Containment | Approved actions | Advanced actions | Complex remediation

Product debugging | No | Limited | Yes

Escalation | To L2 | To L3 | Engineering / specialist

**Typical escalation flow**

**L1 – Detect and triage**

Validate alert and collect evidence.
Escalate if beyond L1 scope
**L2 – Investigate and contain**

Deep technical analysis and mitigation.
Escalate unresolved complex issue
**L3 – Expert remediation**

Engineering-level diagnosis and resolution.

### **Very important interview point**
Escalation ka matlab responsibility chhod dena nahi hota.

L1 analyst ko incident ka ownership aur documentation maintain karna chahiye, according to the team's process, even after escalation.

### **When should you escalate?**

- Incident severity is beyond your authorization.
- Customer impact is increasing.
- Mitigation is not working.
- SLA is at risk.
- Advanced technical expertise is needed.
- Potential critical infrastructure compromise.
- Product-level issue or bug is suspected.

### **Interview question: What is the difference between L1, L2 and L3?**

> L1 is responsible for monitoring, initial triage and identifying suspicious activity. L2 performs deeper investigation, correlation and advanced incident handling. L3 handles complex technical issues, product-level troubleshooting and engineering-related remediation. Escalation ensures the incident reaches the appropriate expertise while maintaining ownership and proper communication.

