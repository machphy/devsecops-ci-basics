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

# 26-27 December: Deep Attack Scenarios

## Topics

- Real-world DDoS investigation
- Suspicious traffic analysis
- Wireshark and tcpdump
- BGP route hijacking
- Complex troubleshooting scenarios

## Packet investigation

Start by defining a time window and affected target, then compare normal and
abnormal traffic patterns.

```bash
# Display packet counts and protocol details
tcpdump -nn -r capture.pcap

# Capture DNS traffic on an interface
tcpdump -nn -i eth0 port 53

# Capture SYN packets only
tcpdump -nn -i eth0 'tcp[tcpflags] & tcp-syn != 0'
```

Useful Wireshark filters include:

- `tcp.flags.syn == 1 && tcp.flags.ack == 0`
- `dns`
- `icmp`
- `http.request`
- `ip.addr == 203.0.113.10`

## Deep investigation checklist

- Establish the source, destination, protocol, and time window.
- Identify packet-rate, bandwidth, connection, or application anomalies.
- Compare victim, upstream, firewall, load balancer, and application logs.
- Verify whether traffic is spoofed, reflected, amplified, or application-driven.
- Measure mitigation impact and watch for fallback or secondary attack paths.
- Preserve packet captures and logs as evidence.

## BGP route hijacking

Monitor origin changes, unexpected route announcements, route flapping,
unexpected AS paths, and regional traffic shifts. Validate announcements through
RPKI and ROA checks and coordinate with the upstream provider or NOC during
containment.
