# Computer Networks (Part 2)

## Lecture Topics Covered
- Review of the TCP/IP and OSI models
- Internet / Network Layer (IP, IPv4, CIDR, NAT, routing, BGP)
- Transport Layer (TCP, UDP, common attacks)
- Application Layer (HTTP, HTTPS, TLS, SSH, DNS, DHCP, email, FTP, SMB)
- Network security (firewalls, VPNs, Tor)
- Network troubleshooting and security tools (ping, traceroute, ip, ss, dig, Wireshark, nmap)

---

## 1. Review: Network Layers

### OSI vs TCP/IP

| OSI Model | TCP/IP Model |
|---|---|
| 7. Application | Application |
| 6. Presentation | Not separate |
| 5. Session | Not separate |
| 4. Transport | Transport |
| 3. Network | Internet |
| 2. Data Link | Link |
| 1. Physical | Not separate |

### Link Layer
- Handles **node-to-node delivery** on the same network.
- Uses MAC (hardware) addresses.
- Examples: Ethernet, Wi-Fi, Bluetooth, USB, NFC.

---

## 2. Internet / Network Layer

### What Guarantees Does IP Offer?

IP provides **best-effort delivery**.

It does NOT guarantee:
- Packet delivery.
- Packets arriving in order.
- Delivery within a specific time.
- A guaranteed bandwidth or data rate.
- Protection against eavesdropping or modification.

IP is responsible for trying to deliver packets, but other protocols or security mechanisms must provide additional guarantees.

### Network Layer Functions

The network layer delivers packets between devices across networks.

Its main functions are:

1. **Addressing:** Devices have IP addresses.
2. **Packetization:** Data is divided into packets.
3. **Routing:** Packets are directed from source to destination.

### IP Datagram

An IP datagram consists of:
- **IP header:** Contains information needed to deliver the packet.
- **Payload:** Usually contains a transport-layer packet.

Important IPv4 header fields:
- Version
- Header Length (IHL)
- Type of Service
- Total Length
- Identification
- Flags and Fragment Offset
- Time to Live (TTL)
- Protocol
- Header Checksum
- Source Address
- Destination Address

### IPv4 Addresses

- IPv4 addresses are **32 bits** long.
- Written as four decimal octets separated by dots.
- Each octet has a value from 0 to 255.

Example:

`10.137.0.18`

Each number represents 8 bits.

An IP address contains:
- **Network portion:** Identifies the network.
- **Host portion:** Identifies a device within that network.

The boundary between these portions is determined by the subnet mask or CIDR prefix.

### CIDR – Classless Inter-Domain Routing

CIDR uses `/number` notation to indicate how many bits belong to the network portion.

Example: `10.137.0.18/28`

- 28 network bits.
- 4 host bits.
- Subnet mask: `255.255.255.240`.
- Total addresses: \(2^4 = 16\).
- Normally 14 usable host addresses.
- One network address and one broadcast address.

For this example:

| Type | Address |
|---|---|
| Given address | 10.137.0.18 |
| Network address | 10.137.0.16 |
| Broadcast address | 10.137.0.31 |
| Usable host range | 10.137.0.17–10.137.0.30 |

**Important:** `10.137.0.18/28` belongs to `10.137.0.16/28`, NOT `10.137.0.0/28`.

General formula:

- Number of addresses = \(2^{32-\text{prefix}}\)
- Normally usable hosts = total addresses − 2

Exceptions mentioned in the lecture:
- `/31` uses both addresses.
- `/32` represents one host.

### Reserved IPv4 Addresses

| Address range | Purpose |
|---|---|
| `127.0.0.1` (`127/8`) | Localhost / loopback |
| `10.0.0.0/8` | Private network |
| `172.16.0.0/12` | Private network |
| `192.168.0.0/16` | Private network |
| `224.0.0.0`–`239.255.255.255` | Multicast |
| `255.255.255.255` | Limited local broadcast |

Private and reserved addresses are not directly routable on the public Internet.

### NAT – Network Address Translation

NAT allows multiple devices on a private network to share one public IP address.

Example:
- Router public IP: `203.0.113.5`
- Host B private IP: `192.168.1.11`
- Host B sends traffic from port `51515` to a web server on port `80`.

The router changes the source address and port:

| Side | Source address |
|---|---|
| LAN | `192.168.1.11:51515` |
| WAN | `203.0.113.5:50001` |

The router stores this mapping in a **NAT table**.

When the response arrives, the router checks the table and forwards it to the correct internal device.

#### NAT: Security and Usability

Advantages:
- Many devices can share one public IPv4 address.
- Unsolicited incoming connections normally have no mapping to an internal device.

Disadvantages:
- Makes direct end-to-end connections harder (P2P, VoIP, self-hosted services).
- External systems see the gateway address rather than the individual device.
- NAT mappings are stateful and can be cleared after a reboot.

Important:
- **NAT is NOT a firewall.**
- It forwards traffic that matches an existing mapping.
- A connection initiated by a user, such as clicking a phishing link, is still solicited traffic.
- UPnP and NAT-PMP allow applications to request port forwarding.
- CGNAT means multiple customers share an address, making port forwarding difficult or impossible.

### Packet Switching

- Data is divided into packets.
- Packets can travel along different paths through the network.
- The receiver reassembles the packets.

Packets do not necessarily follow the same route.

### Routing: One Hop at a Time

A router:
1. Reads the destination IP address.
2. Looks up the destination in its **forwarding table**.
3. Sends the packet to the next hop.
4. The next router repeats the process.

A router does not need to know the complete path to the destination.

#### Routing vs Forwarding

- **Routing:** Learns or calculates paths and updates routing information.
- **Forwarding:** Uses the forwarding table to send individual packets.

Routes can be:
- Learned through routing protocols.
- Configured manually as static routes.

#### Longest Prefix Match

When multiple routes match an address, the router chooses the most specific matching prefix.

Example:

| Route | Meaning |
|---|---|
| `10.0.0.0/8` | Broad network |
| `10.1.1.0/24` | More specific network |

Destination `10.1.1.7` uses `10.1.1.0/24` because `/24` is more specific than `/8`.

### BGP – Border Gateway Protocol

BGP is used to exchange routing information between **Autonomous Systems (AS)**.

An Autonomous System is a network or group of networks under one administrative control.

Important concepts:
- BGP announcements claim that an AS can reach a particular IP prefix.
- Other routers use these announcements to decide where to send traffic.
- Route selection depends on policy, peering agreements, transit agreements, price and politics — not necessarily the most efficient physical path.
- BGP does not inherently prove that an AS owns the prefix it announces.

#### BGP Hijacking

A BGP hijack happens when an AS announces a prefix it should not be announcing.

A more specific prefix can attract traffic because of **longest prefix match**.

Example from the lecture:
- In 2008, Pakistan Telecom announced `208.65.153.0/24`, a more specific prefix inside YouTube's `208.65.152.0/22`.
- Its upstream provider passed the announcement on.
- YouTube became unreachable worldwide for approximately two hours.

#### RPKI

**Resource Public Key Infrastructure (RPKI)** helps verify which Autonomous Systems are authorized to originate IP prefixes.

It helps protect against BGP hijacking, but deployment is only partial.

---

## 3. Transport Layer

The transport layer provides end-to-end communication between processes or programs.

It uses **port numbers** to identify applications.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Handshake | Three-way handshake | No handshake |
| State | Keeps connection state | No connection state |
| Delivery | Reliable delivery | No delivery guarantee |
| Ordering | Maintains ordered delivery | No ordering guarantee |
| Speed | More overhead | Less overhead |
| Examples | HTTP, SMTP, SSH | DNS, streaming, VoIP |

### TCP Three-Way Handshake

TCP establishes a connection before data is transmitted.

1. Client sends `SYN`.
2. Server responds with `SYN-ACK`.
3. Client responds with `ACK`.

The connection is then established.

### Transport Layer Attacks

#### SYN Flooding (TCP)

- An attacker sends many TCP SYN requests.
- The server creates half-open connections.
- The attacker does not complete the handshakes.
- The server's connection state table fills up.
- Legitimate clients may be refused connections.

**Defence:** SYN cookies.

#### Source Spoofing (UDP)

- UDP has no handshake to verify the sender.
- An attacker can forge the source IP address.
- A small request can produce a large response.
- The response is sent to the spoofed victim.

This can be used in reflection and amplification attacks.

**Defences:**
- Ingress filtering (BCP 38).
- Avoid operating open resolvers.

**Key idea:** These attacks abuse features that the protocols need to function.

---

## 4. Application Layer

The application layer contains protocols used by applications and services.

### HTTP – Hypertext Transfer Protocol

- Default port: **80**.
- Uses a request-and-response model.
- A request contains a method and other information.
- A response contains a status code and other information.
- HTTP is stateless; cookies are commonly used to maintain session state.

HTTP without TLS sends information in cleartext:
- URLs
- Headers
- Cookies
- Request and response bodies

Anyone able to observe the traffic may read or modify it.

#### Cookies and Session Security

A session cookie can function like a password.

If an attacker steals a valid session cookie, they may be able to use the victim's session.

Also:
- Hidden website paths are not necessarily inaccessible.
- A page does not need to be linked from another page to be accessible.

**Defence:** Use HTTPS.

### HTTPS

- Default port: **443**.
- HTTPS is HTTP protected by TLS.
- It provides encrypted communication.

### TLS – Transport Layer Security

TLS operates between the application and TCP.

It can protect protocols such as:
- HTTP
- SMTP
- IMAP

TLS provides:
1. **Confidentiality:** Prevents outsiders from reading the protected payload.
2. **Integrity:** Helps detect modification of protected data.
3. **Authentication:** Helps verify the identity of the server.

Important limitations:
- TLS hides the payload, but not the connection itself.
- IP addresses, ports, byte counts and timing remain visible.
- A valid certificate does not mean a website is honest or safe.
- A firewall may not be able to inspect the contents of an HTTPS connection.

### TLS Handshake

The lecture describes the TLS handshake as follows:

1. **ClientHello:** The client sends supported versions and cipher suites, a random value, the server name (SNI), and its key share.
2. **ServerHello:** The server sends the selected suite, its random value, its certificate and certificate chain, and its key share.
3. **Secure connection:** Both sides establish the same shared key and can communicate securely.

The lecture notes that the client's key share allows the connection to be established after one round trip in this handshake; older versions required two.

### Telnet vs SSH

| Feature | Telnet | SSH |
|---|---|---|
| Default port | 23 | 22 |
| Encryption | No | Yes |
| Security | Sends data in cleartext | Encrypted communication |
| Usage | Legacy remote administration | Secure remote administration |

**Telnet:**
- Obsolete but still found on older routers and IoT devices.
- Sends passwords and other information in cleartext.

**SSH (Secure Shell):**
- Encrypted replacement for Telnet.
- Commonly uses key-pair authentication.
- Also provides the basis for SCP and SFTP.

Example:

```bash
ssh user@host
```

### Hardening SSH

Recommended security measures:

- **Use keys instead of passwords:** `PasswordAuthentication no`
- **Disable root login:** `PermitRootLogin no`
- **Restrict accounts:** Use `AllowUsers`.
- **Slow password guessing:** Use fail2ban and rate limits.
- **Restrict network access:** Use firewall rules.
- **Expose less:** Use a management network or jump host instead of exposing SSH directly to the public Internet.

### DNS – Domain Name System

- Default port: **53**.
- Converts domain names into IP addresses.
- Allows people to use names instead of remembering IP addresses.

Example:

```bash
dig ru.is
```

A DNS resolver:
1. Checks its cache.
2. If necessary, performs DNS lookups starting from the root.
3. Returns the answer.

#### DNS Security Risks

The lecture highlights that DNS is commonly:
- Based on UDP.
- Unencrypted by default.
- Without authentication by default.

Attacks include:
- **DNS cache poisoning:** Inserting false DNS information into a resolver's cache.
- **DNS tunnelling:** Using DNS traffic to carry other data.
- **DNS amplification:** Abusing large DNS responses.
- **Typosquatting:** Registering misleading domain names similar to legitimate ones.

### DHCP – Dynamic Host Configuration Protocol

- Uses ports **67 and 68**.
- Automatically provides network configuration to devices.

DHCP can provide:
- IP address.
- Default gateway.
- DNS servers.
- Network mask.

#### Rogue DHCP

DHCP does not authenticate the server by default.

An attacker can operate a rogue DHCP server and respond before the legitimate server.

The attacker may give a victim a malicious default gateway, allowing a **Man-in-the-Middle (MITM)** attack.

### Email Protocols

| Protocol | Purpose |
|---|---|
| SMTP | Sending email |
| IMAP | Retrieving and managing email |
| POP3 | Retrieving email |

#### SMTP
- Used to send email.
- Messages travel from client to server and potentially between servers.
- TLS (SMTPS or STARTTLS) protects the connection.

However, the sender's identity is not automatically proven just because a message contains a particular `From:` address.

#### IMAP and POP3
- Used to retrieve email.
- Users log in to access their mailbox.
- TLS is commonly used to protect the connection.
- Stolen login credentials can give attackers access to email.

#### Email Authentication: SPF, DKIM and DMARC

These are DNS-based mechanisms used to help receivers check whether email is authorized to come from a domain.

- **SPF:** Identifies which servers are authorized to send email for a domain.
- **DKIM:** Uses a digital signature to help verify message integrity and domain association.
- **DMARC:** Defines how receivers should handle messages that fail authentication checks and provides reporting.

**Important:** The `From:` header alone does not prove who sent an email.

### File Sharing: FTP and SMB

#### FTP – File Transfer Protocol

- Uses ports **20 and 21**.
- Port 21 handles control.
- Port 20 is traditionally used for data.
- Standard FTP does not encrypt traffic.

Use SFTP or FTPS instead.

#### SMB – Server Message Block

- Default port: **445**.
- Used for network file sharing.
- SMB is a binary protocol.

Security risks:
- NTLM authentication can be relayed to another server.
- SMBv1 has serious security vulnerabilities and has been associated with remote code execution.

Examples of malware or attacks associated with SMBv1:
- EternalBlue
- WannaCry
- NotPetya

Defences:
- Disable SMBv1.
- Require SMB signing.
- Block port 445 at the network boundary.
- Use SFTP instead of insecure FTP.

### Interacting with Network Services

Some protocols can be tested using command-line clients.

Example: Connecting to an SMTP service:

```bash
telnet mail.server.com 25
```

The lecture demonstrates commands such as:

```text
HELO attacker
MAIL FROM: <boss@corp.com>
RCPT TO: <victim@corp.com>
DATA
Subject: Example
Message body
.
QUIT
```

SMB can be explored with `smbclient`:

```bash
# List available shares
smbclient -L //10.0.0.5 -N

# Connect to a share
smbclient //10.0.0.5/C$ -U admin
```

---

## 5. Network Security

### Packet Filtering Firewalls

A packet-filtering firewall controls traffic at a network boundary.

It compares packet headers against an **Access Control List (ACL)**.

Rules can consider:
- Source IP address.
- Destination IP address.
- Source and destination ports.
- Protocol.
- Connection state.

Possible actions:
- `ALLOW`
- `DROP`

Example ACL:

| Source | Port | Destination | Action |
|---|---|---|---|
| Any | 443 | web | ALLOW |
| Admin | 22 | web | ALLOW |
| Any | 445 | Any | DENY |
| Any | Any | Any | DENY |

#### Default Deny

The final rule blocks everything that has not already been allowed.

This follows the principle of allowing only explicitly permitted traffic.

#### Firewall Limitations

A packet-filtering firewall may allow HTTPS traffic on port 443 without knowing which website or application request is inside the encrypted connection.

An application-layer firewall is needed to inspect application-level content.

### VPN – Virtual Private Network

A VPN creates an encrypted tunnel between a device and a VPN gateway.

Benefits:
- Protects traffic on the path between the device and the VPN gateway.
- Useful on hotel Wi-Fi or when protecting traffic from the local ISP.
- Changes the public source address seen by destinations.

Limitations:
- Does not provide complete anonymity.
- The VPN operator can see the destinations being accessed.
- Does not protect a compromised device.
- A provider's "no logs" statement is a claim that requires trust.

**Key idea:** A VPN moves trust from the local network or ISP to the VPN provider. Trust does not disappear.

### Tor

Tor routes traffic through multiple relays to help hide the user's original IP address from the destination.

Benefits:
- The website sees the Tor exit relay's address rather than the user's original address.

Limitations:
- Does not protect against an observer able to monitor both ends of the connection.
- Does not protect anonymity if the user identifies themselves, for example by logging into a personal account.

### VPN vs Tor

| VPN | Tor |
|---|---|
| Encrypted tunnel to a VPN gateway | Traffic routed through multiple relays |
| VPN provider becomes a trusted intermediary | Destination sees the exit relay |
| Changes the visible source IP | Hides the original IP from the destination |
| Does not provide complete anonymity | Does not guarantee complete anonymity |

---

## 6. Network and Security Tools

These tools are useful for diagnosing networks, identifying services and examining traffic.

### Connectivity and Routing

| Tool | Purpose | Example |
|---|---|---|
| `ping` | Tests reachability and measures round-trip time (RTT) using ICMP | `ping ru.is` |
| `traceroute` | Shows the path packets take to a destination | `traceroute ru.is` |
| `tracert` | Windows equivalent of traceroute | `tracert ru.is` |

Traceroute works by incrementing the packet's TTL to reveal routers along the path.

### Network Interfaces and Routes

| Tool | Purpose | Example |
|---|---|---|
| `ip addr` | Displays IP addresses, masks and MAC addresses | `ip addr show` |
| `ip route` | Displays the kernel routing table and default gateway | `ip route` |
| `ip neigh` | Displays the ARP/neighbour cache | `ip neigh` |

Windows PowerShell equivalents:

| Linux | PowerShell |
|---|---|
| `ip addr` | `Get-NetIPAddress` |
| `ip route` | `Get-NetRoute` |
| `ip neigh` | `Get-NetNeighbor` |

### Sockets and DNS

| Tool | Purpose | Example |
|---|---|---|
| `ss` | Displays socket statistics and listening ports | `ss -tunlp` |
| `dig` | Detailed DNS lookup | `dig ru.is MX` |
| `nslookup` | Simple DNS lookup | `nslookup ru.is` |

Useful `ss` options:

```bash
ss -tunlp
```

- `-t`: TCP
- `-u`: UDP
- `-n`: Numeric addresses and ports
- `-l`: Listening sockets
- `-p`: Show associated processes

### Packet Capture and Network Scanning

| Tool | Purpose |
|---|---|
| Wireshark | Graphical packet capture and analysis |
| tcpdump | Command-line packet capture |
| tshark | Command-line Wireshark analysis |
| nmap | Network discovery and port scanning |

Examples:

```bash
# Capture traffic on port 80
tcpdump -i eth0 port 80

# Filter HTTP POST requests in tshark
tshark -Y "http.request.method == POST"
```

### Nmap

Nmap is used for network discovery and service enumeration.

The lecture distinguishes three different questions:

**1. Which hosts are present?**

```bash
nmap -sn 10.137.0.0/28
```

- Discovers which addresses respond.
- Does not perform a port scan.
- The `/28` network has 14 normally usable host addresses.

**2. Which common ports are open on one host?**

```bash
nmap -sV 10.137.0.5
```

- Scans common ports.
- Attempts to identify the services and their versions.

**3. Which ports are open across the full port range?**

```bash
nmap -sV -p- 10.137.0.5
```

- `-p-` scans all ports.
- `-sV` attempts to identify the services and versions.

**Important:** Unauthorized network scanning can be a criminal offence. Only scan systems and networks when you have explicit permission.

### Talking to Network Services

| Tool | Purpose | Example |
|---|---|---|
| `curl` | Sends HTTP requests from the command line | `curl -I https://ru.is` |
| `ftp` | Connects to an FTP server | `ftp 10.137.0.5` |
| `smbclient` | Lists and accesses SMB shares | `smbclient -L //10.137.0.5 -N` |
| `telnet` | Connects to text-based services | `telnet 10.137.0.5 25` |
| `nc` | Connects to network services | `nc -v 10.137.0.5 1883` |
| `mosquitto_sub` | Subscribes to MQTT topics | `mosquitto_sub -h 10.137.0.5 -t '#' -v` |

**Security note:** Default credentials such as `admin:admin` or passwords printed in manuals are a common vulnerability.

---