# 17-19 December: Networking Fundamentals

## Topics

- TCP/IP
- UDP
- ICMP
- DNS
- DHCP
- NAT
- BGP
- ASN
- Routing
- OSI model
- Subnetting
- TCP three-way handshake

## TCP vs UDP

Both TCP and UDP operate at the transport layer. They use port numbers to deliver
packets to the correct application process.

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Retransmits lost packets | Does not retransmit |
| Ordering | Preserves segment order | No delivery order guarantee |
| Header overhead | Higher | Lower |
| Common uses | HTTPS, SSH, DNS over TCP | DNS, DHCP, video streaming, VoIP |

### TCP three-way handshake

1. The client sends `SYN`.
2. The server replies with `SYN-ACK`.
3. The client completes the connection with `ACK`.

In Wireshark, use `tcp.flags.syn == 1` to inspect connection attempts.

### UDP

UDP sends datagrams without a handshake. It is faster and more efficient, but the
application must handle lost, duplicated, or out-of-order data when required.

### Security considerations

- A missing `ACK` or many half-open connections can indicate network problems or
  SYN flooding.
- UDP reflection and amplification attacks abuse services that return larger
  responses than the request.
- Allow only required ports in firewall and cloud security group rules.
- Prefer encrypted protocols; UDP itself does not provide confidentiality or
  authentication.

# 20-21 December: L3/L4/L7 Attacks

## Topics

- SYN flood
- UDP flood
- ICMP flood
- HTTP flood
- DNS amplification
- DDoS investigation and mitigation

# 24-25 December: Incident Response and Troubleshooting

## Topics

- Incident lifecycle and prioritization
- L1/L2/L3 escalation
- Customer communication
- SLA management
- Runbooks and incident tickets
- Root Cause Analysis (RCA) and incident reporting
- Linux and Bash commands

## Escalation workflow

1. **L1** validates the alert, gathers initial evidence, and applies a runbook.
2. **L2** investigates recurring or higher-impact incidents and coordinates
   containment.
3. **L3** performs specialist analysis and recommends permanent remediation.
4. Use severity, impact, urgency, and SLA status to set escalation priority.

An escalation should include timestamps, affected scope, symptoms, actions taken,
supporting evidence, the current owner, and the next required action.

## Incident communication

- Communicate impact and scope without assumptions.
- Provide frequent, time-bound updates.
- Separate confirmed facts from hypotheses.
- Record every customer-facing update in the incident ticket.
- Meet SLA targets for acknowledgement, updates, resolution, and closure.

## Linux and Bash troubleshooting

```bash
ip addr                         # Inspect network interfaces and addresses
ip route                        # Inspect routing entries
ss -tunap                       # Inspect listening ports and active connections
ping -c 4 8.8.8.8               # Test basic IP reachability
traceroute example.com          # Inspect the network path
dig example.com                 # Query DNS records
tcpdump -ni eth0                # Capture packets on an interface
journalctl -xe                  # Inspect recent system service errors
```

## RCA and incident reporting

Document the timeline, detection method, impact, containment, recovery,
root-cause evidence, contributing factors, and corrective actions. RCA should
identify preventive controls and assign measurable follow-up work rather than
only naming a single human error.

# 26 December: Deep Attack Scenarios

## Topics

- Real-world DDoS investigation
- Suspicious traffic analysis
- Wireshark and tcpdump

## 1. Real-world DDoS investigation

A DDoS investigation starts with impact and safety: identify which service is
degraded, confirm the affected regions and timestamps, and determine whether
the change is a traffic attack or an ordinary capacity or application failure.
Do not block a large address range until the traffic has been validated.

Build one timeline from the following sources:

- Edge, WAF, load-balancer, and firewall counters
- Origin CPU, memory, queue, connection, and HTTP status metrics
- ISP or transit bandwidth and flow telemetry
- DNS and CDN logs
- Customer reports and ticket timestamps

| Observed signal | Possible interpretation | Next check |
|---|---|---|
| SYN rate rises while SYN-ACK and ACK counts do not | SYN flood or incomplete connection flood | TCP handshakes and SYN retransmits |
| UDP bandwidth rises with small request and large response sizes | Reflection or amplification | Destination/port and source ASN |
| Many requests share the same URI but originate from varied IPs | HTTP flood or bot campaign | Request rate, user agent, cookies, and edges |
| Application latency rises with normal network throughput | Application bottleneck or upstream dependency | Queues, threads, database, and external APIs |
| Traffic rises only in one region | Regional routing issue or localized attack | Geo/PoP and BGP data |

Investigate at a fixed time window, for example 14:00–14:15 UTC, and keep
raw and normalized timestamps. Capture a baseline before the spike and compare
the packet rate, bytes per packet, top sources, top destinations, protocols,
ports, HTTP methods, response codes, and ASNs.

```bash
# Top source IPs in a packet capture
tcpdump -nn -r capture.pcap 2>/dev/null | awk '{print $3}' | sort | uniq -c | sort -nr | head

# Count SYNs, SYN-ACKs, ACKs, DNS, and HTTP packets
tcpdump -nn -r capture.pcap 'tcp[tcpflags] & tcp-syn != 0' | wc -l
tcpdump -nn -r capture.pcap 'tcp[tcpflags] & (tcp-syn|tcp-ack) == (tcp-syn|tcp-ack)' | wc -l
tcpdump -nn -r capture.pcap port 53 | wc -l
tcpdump -nn -r capture.pcap port 80 | wc -l

# Create a short, bounded capture for an interface
sudo tcpdump -s 0 -i eth0 -w /tmp/incident.pcap -G 300 -W 1

# Inspect service health and listening state
ss -s
ss -tunap
systemctl --failed
journalctl --since "2026-01-01 14:00:00" --until "2026-01-01 14:15:00"
```

Packet capture should be limited to the incident scope, retained according to
policy, and reviewed for credentials or personal data before sharing.

## 2. Suspicious traffic analysis

Suspicious traffic is not automatically malicious. Validate whether it is
expected by the application, customer, source network, protocol, and time.
Use at least two independent indicators before drawing a conclusion.

Good indicators include:

- A sudden increase from one source or ASN with no matching customer change
- Spoofed source addresses or inconsistent source geography
- Traffic to a closed or unexpected service port
- SYN-only handshakes, repeated retries, or a large reset rate
- UDP responses much larger than requests
- Impossible user-agent/header combinations
- Repeated POST or login attempts from rotating sources
- Unexpected long-lived connections or data egress

Useful Wireshark filters include:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.reset == 1
dns
icmp
http.request
http.response.code >= 500
tcp.stream == 4
ip.addr == 203.0.113.10
tcp.analysis.retransmission
tcp.analysis.lost_segment
```

For a suspicious PCAP, follow this sequence:

1. Confirm packet and capture timestamps.
2. View protocol hierarchy and conversations.
3. Identify top sources, destinations, ports, and ASNs.
4. Inspect representative SYN, DNS, HTTP, or ICMP packets.
5. Reconstruct a TCP stream for application context.
6. Compare the pattern with baseline traffic and known customer behaviour.
7. Record the confidence level and evidence gaps.

## 3. Wireshark and tcpdump workflow

Use tcpdump for a quick capture or remote server workflow. Use Wireshark for
protocol analysis, stream reconstruction, and visual comparison.

```bash
# Read a capture and resolve neither names nor ports
tcpdump -nn -r capture.pcap

# Capture bounded DNS traffic
sudo tcpdump -s 0 -nn -i eth0 -w dns.pcap 'udp port 53'

# Capture packets for one host
sudo tcpdump -nn -i eth0 host 203.0.113.10

# Capture the first 100 packets of SYN traffic
sudo tcpdump -nn -i eth0 -c 100 'tcp[tcpflags] & tcp-syn != 0'
```

If a packet capture is unavailable, use flow logs and control-plane counters.
Absence of packets in the capture is evidence only about that capture point:
it does not prove an upstream or downstream device saw nothing.

# 27 December: Routing and Complex Troubleshooting

## Topics

- BGP route hijacking
- Complex troubleshooting scenarios

## 4. BGP route hijacking

A BGP route hijacking is suspected when a provider's route visibility changes
unexpectedly: for example, a new origin AS, a shorter or more-specific prefix,
an unusual AS path, or a regional loss of reachability.

Validate it with:

- Looking glass and routing table queries
- Internet routing monitoring such as BGPRouteView or RIPE RIS
- RPKI origin validation and ROA status
- Autonomous system ownership and IRR records
- Provider and upstream route export data

```bash
# Inspect DNS and network reachability
dig +trace example.com
whois -h whois.radb.net -- '-i origin AS64500'

# Trace reachability from a Linux host
traceroute -n example.com
mtr -n -r -c 30 example.com
```

During a suspected hijack:

1. Confirm the affected prefix and the legitimate origin AS.
2. Check RPKI validity and whether the new path is more specific.
3. Notify the upstream provider, transit NOC, and prefix owner.
4. Ask for prefix filtering, route review, and traffic statistics.
5. Apply local routing workarounds only if they are approved and reversible.
6. Preserve routing feeds and timestamps for RCA.
7. Continue monitoring for origin changes and traffic recovery.

Do not assume every route change is a hijack. Maintenance, misconfiguration,
traffic engineering, or a provider routing fault can produce similar symptoms.

## 5. Complex troubleshooting scenarios

Use a divide-and-conquer approach and change only one variable at a time.

```text
Client
  -> DNS
  -> Edge/CDN/WAF
  -> Load balancer
  -> Firewall/security group
  -> Application
  -> Database/cache/dependencies
```

For a slow or failing service, isolate which layer loses or delays the request:

```bash
# DNS and latency
dig example.com
curl -vkI --resolve example.com:443:<expected-ip> https://example.com/

# Repeated network test
mtr -n -r -c 30 example.com

# HTTP timing breakdown
curl -o /dev/null -s -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total}\n' https://example.com/

# Check local resources
top
free -h
df -h
vmstat 1 10
```

For a partial outage:

- Compare affected and unaffected regions, ISPs, devices, and applications.
- Check both success and failure percentages.
- Verify DNS answers and TTL/propagation state.
- Review TLS, firewall, NAT, route, and upstream policy changes.
- Correlate application logs with edge and network timestamps.
- Test a known-good request or synthetic transaction.
- Roll back only a change that is linked to the incident and is safe to reverse.
- Continue observation after mitigation for recurrence.

## 6. Investigation and handoff template

Every severe investigation should document:

```text
Incident ID:
Start and confirmation time:
Affected service and regions:
Customer impact:
Current severity:
Detection source:
Confirmed facts:
Unconfirmed hypotheses:
Traffic/packet indicators:
Mitigation applied:
Mitigation result:
Rollback plan:
Owner and next action:
Next update time:
Evidence locations:
```

Use a fact/hypothesis split in customer and internal updates. State a
mitigation as a control applied to protect availability; do not present it as
proof of the attack type or root cause.

## 7. Interview-ready answer

> I begin a DDoS investigation by confirming scope and impact, defining a
> time window, and correlating edge, network, origin, and application data.
> I compare traffic against a baseline and classify the packet or request
> pattern before applying a reversible mitigation. I validate mitigation
> effectiveness with both network metrics and customer-visible health. If
> routing anomalies are involved, I check route origin and RPKI data and
> coordinate with the upstream provider. I preserve evidence, communicate
> confirmed facts separately from hypotheses, and document a timeline and
> follow-up actions.

# 28-31 December: Secure Infrastructure and Monitoring

## Topics

- Secure network architecture
- Linux system hardening
- Microsoft Windows hardening
- Active Directory hardening
- Network device hardening
- Network security protocols
- Virtualization and containers
- Cloud security fundamentals
- Auditing and monitoring

## Secure network architecture

Use segmentation and least-privilege access between systems and trust zones.
Common controls include VLAN or subnet isolation, firewall policy, private
application tiers, restricted management networks, and secure jump hosts.

Design the architecture around identity, exposure, data classification, and
failure containment. Public ingress should pass through controlled edge
services, while internal services should not be reachable unless required.

## System hardening

### Linux

- Use a supported distribution and keep packages patched.
- Remove unnecessary services and packages.
- Restrict SSH authentication and management access.
- Enable disk and log protections and least-privilege service accounts.
- Use file-integrity monitoring and centralized audit logs.
- Apply firewall rules and SELinux or AppArmor controls where available.

### Windows

- Maintain supported builds and regular patching.
- Enable Microsoft Defender and application-control policies.
- Restrict local administrator membership and remote management.
- Use security baselines, audit policies, Credential Guard, and secure boot.
- Monitor Windows Event Logs and PowerShell activity.

## Active Directory hardening

- Protect Domain Admin and Enterprise Admin memberships.
- Use tiered administration and separate privileged workstations.
- Require multifactor authentication for privileged access.
- Disable or restrict NTLM, legacy protocols, and insecure delegation.
- Review service accounts and identify privileged, stale, or over-provisioned
  identities.
- Monitor authentication anomalies, replication changes, group changes, and
  Domain Controller events.

## Network device and protocol hardening

- Replace default credentials and restrict management interfaces.
- Prefer SSH, HTTPS, SNMPv3, and signed configuration updates.
- Disable unused ports, protocols, Telnet, HTTP management, and unnecessary
  services.
- Use centralized configuration, version control, backups, and change review.
- Protect routing, DNS, DHCP, and time synchronization from unauthorized changes.
- Apply NTP authentication and DNSSEC or secure resolvers where appropriate.

## Virtualization and container security

Keep hypervisor and container runtimes patched. Separate tenant workloads,
restrict privileged containers, use minimal images, sign or verify artifacts,
and enforce resource and network controls.

Container monitoring should collect workload identity, image provenance,
runtime behavior, Kubernetes API audit events, network flows, and
pod/container events.

## Cloud security fundamentals

Apply least-privilege IAM, organization-level guardrails, private service
endpoints, encryption, centralized logging, secrets management, and workload
identity. Review public storage, security groups, identity policies, and
management-plane exposure continuously.

Enable cloud audit logs such as activity, control-plane, and data-plane logs.
Send security events to a central SIEM or log platform and test alert detection
and response workflows.
