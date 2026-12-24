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


# **Part 3: Customer Communication**
Critical for Cloudflare Response Engineer
Cloudflare role mein tumhe enterprise customers ke saath active incidents ke during communicate karna padega.

Technical knowledge important hai, lekin customer ko incident samjhana bhi equally important hai.

## **1. Customer communication ke principles**

### **A. Be clear**
Customer ko simple language mein explain karo.

Avoid:

> We are experiencing anomalous TCP SYN behaviour with asymmetric packet flow and potential volumetric saturation.
Better:

> We are observing an unusually high volume of connection requests, which may be affecting your service availability.

### **B. Be accurate**
Agar root cause confirm nahi hua, toh speculation mat karo.

Incorrect:

> Your server has definitely been compromised.
Better:

> We are investigating unusual traffic patterns. We have not yet confirmed the root cause.

### **C. Be timely**
Customer ko agreed communication schedule ke according update dena.

Even if there is no major change, provide a meaningful update.

### **D. Show ownership**
Customer ko feel hona chahiye ki incident actively investigate ho raha hai.

### **E. Explain impact**
Customer ko clearly batao:

- What happened?
- What is affected?
- What are we doing?
- What is the current status?
- What is the next update?

## **2. Incident communication structure**
Remember this structure:

**Acknowledge → Impact → Investigation → Action → Next Update**

Example:

> We acknowledge the reported service disruption. Our monitoring indicates an increase in unusual traffic targeting your application. We are currently analysing the traffic patterns and reviewing the appropriate mitigation options. We will continue monitoring the service and provide another update by [time].

## **3. Different customer situations**

Situation | How to communicate

Incident detected | Acknowledge and explain initial findings

Investigation ongoing | Share confirmed observations

Mitigation applied | Explain action and current impact

Issue unresolved | Explain blockers and escalation

Service recovered | Confirm recovery and monitoring

Incident closed | Share summary and next steps

## **4. Handling an angry customer**
Imagine customer says:

> Our website has been down for 30 minutes. Why has your team not fixed it?
Incorrect response:

> This is not our fault. Please wait.
Correct response:

> I understand the impact this is having on your business, and I apologise for the disruption. Our team is actively investigating the issue. We have identified unusual traffic patterns and are evaluating mitigation measures. I will keep you informed of our progress and share the next update by [time].
**Interview answer:**

> I would remain calm and professional, acknowledge the customer's concern and avoid making assumptions. I would communicate confirmed findings, explain the actions being taken and provide a clear next-update timeline. My focus would be to maintain transparency, demonstrate ownership and resolve the issue while following the SLA.


# **Part 4: SLA Management**

## **1. What is SLA?**
SLA = Service Level Agreement.

SLA is a formal agreement between a service provider and customer that defines expected service standards and commitments.

It may include:

- Response time.
- Resolution targets.
- Availability.
- Support hours.
- Escalation procedures.
- Communication frequency.
Example:

A customer support contract might specify a critical incident acknowledgement target of 15 minutes.

This means the team needs to acknowledge the incident within the agreed timeframe.

**Important:** Response time and resolution time are different.

Term | Meaning

Response time | Time taken to acknowledge/respond

Resolution time | Time taken to resolve the issue

Availability | Percentage of time service is available

Escalation time | Time within which issue must be escalated

Update frequency | How frequently customer receives updates

## **2. SLA priority and severity**
Generally, organizations use severity categories such as:

Severity | Example | Priority

P1 / Critical | Major service outage | Highest

P2 / High | Significant service degradation | High

P3 / Medium | Limited functionality affected | Normal

P4 / Low | Minor issue or information request | Lower

Exact definitions and time targets depend on the customer contract and internal policy.

## **3. How to prioritize multiple incidents?**
Suppose tumhare paas 3 alerts hain:

- Incident A: Enterprise customer's website unavailable.
- Incident B: Suspicious login attempts on one account.
- Incident C: Low-severity malware detection on a test endpoint.
Prioritization should consider:

1. Business impact.
2. Security severity.
3. Scope of affected systems/users.
4. Exploitation status.
5. SLA deadlines.
6. Availability of mitigation.
A reasonable initial approach is to prioritize the customer outage, while ensuring the other incidents are assigned and monitored rather than ignored.

## **4. SLA breach kya hota hai?**
Jab agreed service commitment meet nahi hota, usse SLA breach kaha ja sakta hai.

Example:

- Required acknowledgement: 15 minutes.
- Actual acknowledgement: 30 minutes.
If the contract's clock and conditions apply, this may be an SLA breach.

### **SLA breach prevent kaise karenge?**

- Monitor incident timers.
- Prioritize based on severity and impact.
- Escalate early.
- Maintain clear ownership.
- Use incident queues and dashboards.
- Provide timely customer updates.
- Perform proper shift handovers.

### **Interview question: How do you manage multiple critical incidents?**

> I would first assess each incident based on business impact, severity, affected services and SLA requirements. I would prioritise the most critical customer-impacting incident, ensure other incidents are assigned and tracked, and escalate when additional support is needed. I would continuously monitor SLA timers and maintain communication with affected customers.


# **Part 5: Runbooks and Incident Tickets**
Important operational knowledge

## **1. What is a Runbook?**
Runbook ek documented, step-by-step operational guide hota hai jo analysts ko particular incident ya technical issue handle karne mein help karta hai.

Simple language mein:

**Runbook = What to check + How to investigate + What action to take + When to escalate.**

Example: Linux server par repeated SSH login failures detect hue.

SOC runbook mein ye steps ho sakte hain:

1. Alert timestamp check karo.
2. Source IP identify karo.
3. Username identify karo.
4. Failed login count check karo.
5. Successful login ke evidence correlate karo.
6. Check karo IP known malicious hai ya nahi.
7. Approved policy ke according block/escalate karo.
8. Incident ticket update karo.

## **2. Runbook vs Playbook**
Dono similar hain, lekin difference samjho.

Runbook | Playbook

Step-by-step operational instructions | Broader response strategy/workflow

Usually focused on a specific task | Can cover multiple investigation stages

Can be manual | Can be manual or automated

Defines what analyst should do | Defines how response should proceed

Example:

- Runbook: How to investigate SSH brute-force alerts.
- Playbook: Complete compromised-account response workflow, including investigation, containment, credential reset and recovery.
Cortex XSOAR mein automated playbooks use kiye ja sakte hain.

## **3. What is an Incident Ticket?**
Incident ticket ek official record hai jisme security incident ki details, investigation, actions aur resolution document kiye jaate hain.

Ticket tools ke examples:

- ServiceNow.
- Jira Service Management.
- Internal SOC ticketing platforms.

## **4. What should an incident ticket contain?**

## **Example incident ticket**
**INC-2026-00125**

P1 – Critical

**Title**

Unusual high-volume HTTP traffic affecting customer website.
**Incident details**

- Customer: Example Enterprise
- Affected service: Web application
- Detection source: WAF / monitoring alert
- First observed: 10:30 UTC
- Status: Investigating
**Evidence**
- Increased HTTP requests per second.
- Multiple suspicious request patterns.
- Elevated application response latency.
**Investigation**
- Traffic baseline compared.
- Affected endpoints identified.
- Legitimate versus suspicious traffic reviewed.
**Actions**
- Relevant WAF events reviewed.
- Targeted rate-limiting policy evaluated/applied as authorised.
- Traffic and application health monitored.
**Communication**
- Customer acknowledged.
- Next update scheduled.
**Ownership**
- Assigned analyst/team.
- Escalation contact.
- Next action and due time.

### **Important incident ticket fields**

Field | Purpose

Incident ID | Unique identification

Title | Short description

Severity | Impact level

Timestamp | Event timeline

Source | Detection source

Affected assets | Systems/services impacted

Evidence | Logs, IPs, events

Actions | Steps performed

Status | Current progress

Owner | Responsible analyst

Escalation | Team/person assigned

Resolution | Final outcome

## **5. Incident ticket statuses**
Common workflow:

**1**

**New**

Incident created.

**2**

**Assigned**

Owner/team assigned.

**3**

**Investigating**

Evidence and impact being analysed.

**4**

**Mitigating**

Containment or remediation in progress.

**5**

**Resolved**

Service or security issue addressed.

**6**

**Closed**

Documentation and closure completed.

Actual ticket status names vary between organizations.

### **What is a good incident handover?**
Suppose tumhari shift finish ho rahi hai aur incident abhi active hai.

Next analyst ko ye information do:

- Current incident status.
- What happened and when.
- Investigation already completed.
- Evidence collected.
- Mitigation already applied.
- What remains unresolved.
- Customer communication status.
- SLA deadline and next update time.
- Next recommended action.
**Interview answer:**

> A runbook provides documented steps for handling a specific operational or security scenario, while an incident ticket records the incident, evidence, investigation, actions and resolution. I would keep tickets accurate and updated throughout the incident lifecycle. During shift handover, I would communicate the current status, completed actions, pending tasks, SLA deadlines and next steps to ensure continuity.


# **Part 6: RCA – Root Cause Analysis**
Very important

## **1. What is RCA?**
RCA = Root Cause Analysis.

RCA ek structured investigation hai jiska objective incident ke actual underlying cause ko identify karna hota hai.

Important difference:

- Symptom: Website slow ho gayi.
- Incident: Website availability affected.
- Root cause: Underlying technical issue jiski wajah se availability affect hui.
Example:

Website slow hai.

Possible causes:

- DDoS attack.
- Database overload.
- Network congestion.
- Application bug.
- Infrastructure failure.
Sirf website slow hone ko root cause nahi keh sakte. Evidence collect karke actual cause establish karna padega.

## **2. RCA ka objective**

- Root cause identify karna.
- Contributing factors identify karna.
- Business impact understand karna.
- Corrective action define karna.
- Future recurrence prevent karna.

## **3. RCA investigation steps**

1. **Define the incident**

What happened? Which services were affected?
2. **Build the timeline**

When did the incident start, when was it detected and when was it mitigated?
3. **Collect evidence**

SIEM alerts, firewall logs, WAF events, server logs, network telemetry and monitoring metrics.
4. **Identify the root cause**

Determine what actually caused the incident, using evidence.
5. **Identify contributing factors**

Weak controls, missing monitoring, configuration issues or delayed detection.
6. **Define corrective and preventive actions**

Fix the issue and reduce the likelihood of recurrence.

## **4. Five Whys technique**
Ye RCA ki popular technique hai.

Example:

**Problem:** Website unavailable.

1. Why? Application server overloaded tha.
2. Why? Bahut saari requests aa rahi thi.
3. Why? Automated traffic ne expensive API endpoint target kiya.
4. Why? Endpoint par suitable rate limiting nahi thi.
5. Why? API protection policy mein endpoint-specific threshold configured nahi tha.
Potential root cause: Endpoint-specific abuse protection ki missing configuration.

Preventive actions:

- Endpoint-specific rate limiting.
- API monitoring.
- Detection rule improvement.
- Load testing.
- Runbook update.
Note: Five Whys investigation aid hai; final RCA ko logs aur technical evidence se support karna zaroori hai.

## **5. RCA report format**

Section | What to include

Incident summary | What happened

Timeline | Important timestamps

Business impact | Services/users affected

Detection | How incident was identified

Root cause | Actual underlying cause

Contributing factors | Other conditions

Response actions | Containment and remediation

Recovery | How service restored

Preventive actions | Long-term improvements

## **6. RCA vs Incident Report**

RCA | Incident report

Focuses on why it happened | Documents what happened

Identifies root cause | Documents timeline and impact

Explains contributing factors | Records response and actions

Recommends prevention | Records outcome and resolution

### **Interview answer: What is RCA?**

> Root Cause Analysis is the process of identifying the underlying reason an incident occurred. I would build an accurate incident timeline, review logs and monitoring data, identify the actual cause and contributing factors, and recommend corrective and preventive actions. The objective is not only to resolve the incident but also to prevent recurrence.

