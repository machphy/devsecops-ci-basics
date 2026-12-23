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
