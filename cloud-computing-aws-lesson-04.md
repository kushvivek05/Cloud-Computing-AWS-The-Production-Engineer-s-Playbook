# Cloud Computing & AWS – The Production Engineer's Playbook

> **CHAPTER 01 · CLOUD COMPUTING FUNDAMENTALS**
>
> # Lesson 04: Cloud Computing Architecture & Networking Fundamentals

This lesson explains how computers, servers, applications, and cloud services communicate over networks. It is especially relevant to backend developers working with PHP APIs, Node.js services, MySQL, Redis, WebSockets, and AWS.

![Computer networking overview](images/01_computer_networking_overview.png)

## 1. What is Computer Networking?

Computer networking is the process of connecting two or more computing devices so they can exchange data and share resources. Devices include computers, physical servers, virtual machines, containers, routers, switches, cloud infrastructure, and mobile devices.

### Example: PHP application and MySQL

```text
User Browser
     | HTTP Request
     v
PHP Application Server
     | MySQL Protocol
     v
MySQL Database Server
     | Query Result
     v
PHP Application Server
     | HTTP Response
     v
User Browser
```

Networking determines which devices can communicate, how data travels, which services are internet-accessible, which ports and protocols are allowed, how traffic reaches its destination, and how communication is secured.

## 2. Understanding IP Addresses

An IP address (Internet Protocol address) is a logical address assigned to a network interface so devices can communicate over an IP network.

### 2.1 IPv4

IPv4 uses a 32-bit address, usually represented as four decimal octets.

```text
192.168.1.10
11000000.10101000.00000001.00001010
```

Each octet ranges from 0 to 255.

### 2.2 IPv6

IPv6 uses 128-bit addresses represented in hexadecimal notation.

```text
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

![IPv4 compared with IPv6](images/02_ipv4_vs_ipv6.png)

| Factor | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Example | `192.168.1.10` | `2001:db8::1` |
| Address availability | Limited | Extremely large |
| NAT usage | Common | Often unnecessary for address conservation |
| Header | Variable length | Fixed base header |

### 2.3 Public IP Address

A public IP address is globally routable on the internet, subject to firewall and network configuration.

Example: `203.0.113.10` is a documentation-only address, not a real public server.

**Production scenario:** An AWS EC2 instance may have a public IPv4 address. Users can potentially access it if it has appropriate subnet routing, security-group rules, host firewall rules, and a service listening on the expected port. A public IP alone does not guarantee reachability.

### 2.4 Private IP Address

A private IP address is used within private networks and is not globally routable on the public internet.

| Private range | CIDR |
|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` |

Example:

```text
Application Server: 10.0.1.10
Database Server:    10.0.2.20
Redis Server:       10.0.3.30
```

These systems can communicate over their private network when routing and security rules permit it.

![Public IP compared with private IP](images/03_public_vs_private_ip.png)

| Public IP | Private IP |
|---|---|
| Globally routable | Used within private networks |
| Internet-facing communication | Internal communication |
| Must be globally unique while assigned | Can be reused across separate private networks |
| Example: `8.8.8.8` | Example: `10.0.1.10` |

A private IP does not automatically make a machine secure. Internal access must also be controlled.

## 3. Subnet Masks and CIDR

CIDR stands for Classless Inter-Domain Routing. It represents IP address ranges using an address and prefix length.

```text
192.168.1.0/24
```

- `192.168.1.0` is the network address.
- `/24` means the first 24 bits represent the network portion.
- The remaining 8 bits represent the host portion.

### 3.1 Understanding `/24`

```text
IPv4 address length = 32 bits
Network bits        = 24
Host bits           = 8
Total addresses     = 2^8 = 256
```

The range is `192.168.1.0` through `192.168.1.255`. In a traditional IPv4 subnet, the first address is the network address and the last is the broadcast address, leaving 254 conventional host addresses.

![CIDR and subnetting example](images/04_cidr_subnetting.png)

| CIDR | Total IPv4 addresses | Traditional usable hosts |
|---|---:|---:|
| `/8` | 16,777,216 | 16,777,214 |
| `/16` | 65,536 | 65,534 |
| `/24` | 256 | 254 |
| `/25` | 128 | 126 |
| `/26` | 64 | 62 |
| `/27` | 32 | 30 |
| `/28` | 16 | 14 |
| `/30` | 4 | 2 |

These conventional usable-host calculations do not apply to every cloud networking implementation.

### 3.2 Practical subnet example

Suppose your organization has `10.0.0.0/16`. You can divide it into:

```text
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
10.0.4.0/24
```

Each `/24` contains 256 IPv4 addresses.

Example application segmentation:

```text
VPC: 10.0.0.0/16

Public Subnet:             10.0.1.0/24
Private Application Subnet: 10.0.2.0/24
Private Database Subnet:    10.0.3.0/24
```

Subnets help organize resources and control network access.

## 4. MAC Addresses

A MAC (Media Access Control) address is a link-layer address associated with a network interface. It is commonly represented as six hexadecimal pairs.

```text
00:1A:2B:3C:4D:5E
```

An IP address is used for logical addressing and routing; a MAC address is used for communication on a local network link.

![IP address compared with MAC address](images/05_ip_vs_mac_address.png)

| IP Address | MAC Address |
|---|---|
| Logical network address | Link-layer interface address |
| Used by IP routing | Used in local network frame delivery |
| Can change with network configuration | Associated with a network interface |
| IPv4 or IPv6 | Ethernet/Wi-Fi MAC format |

For IPv4, ARP (Address Resolution Protocol) commonly discovers a local link-layer address. For IPv6, Neighbor Discovery Protocol performs related functions.

## 5. Network Ports

An IP address identifies a network interface or destination host, while a port identifies a communication endpoint on that host.

Think of a server as an office building:
- IP address = Building address.
- Port = Department or service inside the building.

![Common networking ports](images/06_network_ports.png)

| Port | Protocol / Service | Purpose |
|---:|---|---|
| 20/21 | FTP | File transfer |
| 22 | SSH | Secure remote login |
| 25 | SMTP | Email transfer |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web traffic |
| 110 | POP3 | Email retrieval |
| 123 | NTP | Time synchronization |
| 143 | IMAP | Email retrieval |
| 443 | HTTPS | Secure web traffic |
| 3306 | MySQL | Database communication |
| 5432 | PostgreSQL | Database communication |
| 6379 | Redis | Cache communication |
| 8080 | Common alternative HTTP port | Web/application testing |
| 3000 | Common development port | Node.js development |

Port numbers are conventional defaults, not permanent restrictions on which application can use a port.

Example:

```text
Public IP: 203.0.113.10
HTTP:      http://203.0.113.10:80
SSH:       ssh ubuntu@203.0.113.10
```

Never expose every application port publicly. HTTP/HTTPS may be public; SSH should be restricted to trusted administrators; MySQL and Redis should generally be reachable only from authorized application systems.

## 6. Network Protocols – TCP and UDP

A protocol defines rules that network devices follow when communicating. Two important transport-layer protocols are TCP and UDP.

### 6.1 TCP

TCP (Transmission Control Protocol) is connection-oriented. It provides reliable delivery mechanisms, ordered byte-stream communication, error detection, retransmission, flow control, and congestion control.

![TCP compared with UDP](images/07_tcp_vs_udp.png)

### TCP three-way handshake

![TCP three-way handshake](images/08_tcp_three_way_handshake.png)

1. **SYN:** Client requests a connection.
2. **SYN-ACK:** Server acknowledges and responds.
3. **ACK:** Client acknowledges. The connection is established.

```text
Client                         Server
  | -------- SYN --------------> |
  | <------ SYN + ACK ---------- |
  | -------- ACK --------------> |
  |       Connection Ready       |
```

Common TCP uses include HTTP/1.1, HTTP/2, HTTPS over TCP, SSH, MySQL, PostgreSQL, and SMTP.

### 6.2 UDP

UDP (User Datagram Protocol) is connectionless. It does not establish a connection before sending data and does not guarantee delivery, ordering, or retransmission at the transport layer.

Advantages include low protocol overhead and no connection handshake. Common uses include DNS queries in many configurations, video/audio streaming, online gaming, real-time communication, and QUIC (used by HTTP/3).

| Factor | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | No delivery guarantee |
| Ordering | Preserves byte-stream order | No ordering guarantee |
| Retransmission | Supported | Not provided by UDP itself |
| Overhead | Generally higher | Generally lower |
| Examples | HTTP/1.1, SSH, MySQL | DNS, RTP, QUIC |

TCP is not simply "slow" and UDP is not automatically "fast." The right protocol depends on application requirements and network conditions.

## 7. DNS – Domain Name System

DNS translates human-readable domain names into IP addresses and provides other records used by network services.

![DNS domain name resolution](images/09_dns_resolution.png)

For `www.example.com`, a simplified lookup works like this:

1. Browser or operating system checks available DNS caches.
2. If no usable cached answer exists, a DNS resolver is queried.
3. The resolver may query DNS hierarchy components if necessary.
4. The authoritative DNS server provides the relevant record.
5. The resolver returns the answer to the client.
6. The system can connect to the resolved destination.

Recursive resolvers perform much of this work and cache responses according to DNS TTL values.

### Important DNS record types

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Maps one hostname to another hostname |
| MX | Defines mail exchange servers |
| TXT | Stores text information, often for verification and email security |
| NS | Identifies authoritative name servers |
| PTR | Supports reverse DNS lookup |
| SRV | Defines service location information |

In AWS, Amazon Route 53 can host DNS records and provide routing policies.

### Useful DNS commands

```bash
# Resolve a domain
nslookup google.com

# Detailed DNS query
dig google.com

# Query IPv4 address records
dig A google.com

# Query IPv6 address records
dig AAAA google.com

# Query mail exchange records
dig MX google.com

# Trace DNS resolution hierarchy
dig +trace google.com
```

## 8. HTTP and HTTPS

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and servers.

### 8.1 HTTP request-response cycle

![HTTP request and response lifecycle](images/10_http_vs_https.png)

For `https://myapplication.com/users`:

1. Browser resolves the domain using DNS.
2. Browser establishes the required network connection.
3. Browser sends an HTTP request.
4. Web server receives the request.
5. Backend application processes the request.
6. Backend may query the database.
7. Server sends an HTTP response.
8. Browser renders the result.

### 8.2 HTTP request structure

```http
GET /api/users HTTP/1.1
Host: myapplication.com
Accept: application/json
Authorization: Bearer TOKEN
```

An HTTP request generally contains a method, request target, HTTP version, headers, and optional body.

### Common HTTP methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Submit data or create resources |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without a response body |
| OPTIONS | Discover communication options |

### 8.3 HTTP response

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": true,
  "message": "Users fetched successfully"
}
```

### Common HTTP status codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### 8.4 HTTPS

HTTPS is HTTP communication secured using TLS (Transport Layer Security). It provides:

1. **Encryption:** Protects data from being read by unauthorized parties in transit.
2. **Integrity:** Helps detect unauthorized modification of data in transit.
3. **Authentication:** Allows the client to verify the server's identity through certificates.

HTTP commonly uses port 80; HTTPS commonly uses port 443.

**Production scenario:** A debt collection application handles customer information, payment details, authentication tokens, and account information. HTTPS protects sensitive information while it travels between browser and application server.

**Best practice:** Use valid TLS certificates, redirect HTTP traffic to HTTPS where appropriate, and maintain secure TLS configurations.

## 9. Routers and Routing Tables

A router is a networking device or logical network function that forwards IP packets between different networks. It examines destination IP addresses and uses routing information to determine where packets should go next.

![Router compared with switch](images/11_router_vs_switch.png)

Example networks:

```text
Network A: 192.168.1.0/24
Network B: 192.168.2.0/24
```

A router connects these networks and forwards packets toward the destination when an appropriate route exists.

A routing table contains information used to determine where packets should be forwarded.

| Destination | Next Hop |
|---|---|
| `192.168.1.0/24` | Local network |
| `192.168.2.0/24` | `192.168.1.1` |
| `0.0.0.0/0` | Default gateway |

`0.0.0.0/0` is the default IPv4 route. Traffic that does not match a more specific route can use the default gateway.

### Useful Linux routing commands

```bash
# Display routing table
ip route

# Show network interfaces and IP addresses
ip addr

# Show routing information for a destination
ip route get 8.8.8.8

# Display neighbor table
ip neigh
```

## 10. Network Switches

A network switch connects devices within a local area network (LAN). It forwards Ethernet frames using MAC address information.

![Switch connecting devices in a LAN](images/11_router_vs_switch.png)

Example office network:
- 10 developer computers.
- 3 application servers.
- 2 database servers.
- 1 network printer.

A switch can connect these devices within the local network.

| Router | Switch |
|---|---|
| Connects different IP networks | Connects devices within a LAN |
| Primarily uses IP routing | Layer 2 switching uses MAC addresses |
| Routes packets | Forwards frames |
| Often connects LAN to WAN | Often connects devices within a LAN |

Modern switches can also perform Layer 3 routing.

## 11. NAT – Network Address Translation

NAT modifies IP address information as packets pass through a network device. A common use is allowing multiple private-network devices to access the internet through one public IPv4 address.

Example private network:

```text
Laptop 1: 192.168.1.10
Laptop 2: 192.168.1.11
Laptop 3: 192.168.1.12
```

A router can translate private source addresses into its public address. For multiple simultaneous connections, it generally uses different transport-layer ports. This common form is called Port Address Translation (PAT).

![NAT private devices sharing public IP through router](images/12_nat_network_address_translation.png)

### Why is NAT useful?

- Allows private IPv4 devices to access external networks.
- Reduces the need for every internal device to have a public IPv4 address.
- Supports many simultaneous connections through address and port translation.

### NAT in AWS

AWS provides NAT Gateway. It allows resources in a private subnet to initiate connections to supported external destinations without requiring those resources to have public IP addresses.

For example, a private EC2 application server can download operating-system updates through a NAT Gateway in a public subnet.

**Important:** A NAT Gateway is not a general-purpose inbound connection path to private instances. It does not make those instances directly accessible from the internet.

## 12. Firewalls

A firewall controls network traffic based on defined rules. It can evaluate source IP, destination IP, port, protocol, connection state, and, depending on firewall type, application-level information.

![Firewall protecting application server](images/13_firewall_overview.png)

Example production access policy:

| Service | Port | Access |
|---|---:|---|
| HTTP | 80 | Public |
| HTTPS | 443 | Public |
| SSH | 22 | Administrator IPs only |
| MySQL | 3306 | Application servers only |
| Redis | 6379 | Authorized application services only |

### Types of firewalls

1. Network firewall – Controls traffic at the network boundary.
2. Host-based firewall – Controls traffic on an individual machine.
3. Web Application Firewall (WAF) – Helps protect web applications against HTTP-level threats.
4. Stateful firewall – Tracks connection state when evaluating traffic.

### Linux firewall tools

On Ubuntu, you may encounter UFW:

```bash
# Check firewall status
sudo ufw status

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP
sudo ufw allow 80/tcp

# Allow HTTPS
sudo ufw allow 443/tcp

# Deny MySQL from unrestricted access
sudo ufw deny 3306/tcp
```

Be careful when changing firewall rules over SSH. Confirm administrative access remains allowed before enabling or modifying a firewall.

## 13. Putting Networking Concepts Together

Consider a browser accessing a web application with a public application server and private database server.

![End-to-end application networking flow](images/14_end_to_end_flow.png)

### Request lifecycle

1. User enters the domain name.
2. DNS resolves the domain.
3. Client establishes a network connection.
4. Firewall rules determine whether traffic is allowed.
5. HTTP or HTTPS request reaches the web server.
6. Application server processes the request.
7. Application communicates with MySQL over a private IP and TCP port 3306.
8. Database returns the query result.
9. Application sends an HTTP response to the user.

Networking includes addressing, routing, name resolution, transport protocols, application protocols, security, and traffic control.

## 14. AWS Networking Preview – Introduction to VPC

Amazon VPC (Virtual Private Cloud) is a logically isolated virtual network where you can launch AWS resources.

![AWS VPC networking overview](images/15_aws_vpc_overview.png)

A VPC allows you to control:
- IP address ranges.
- Subnets.
- Route tables.
- Internet connectivity.
- Network access controls.
- Network segmentation.

### Example VPC architecture

```text
VPC: 10.0.0.0/16

Public Subnet:
10.0.1.0/24

Private Application Subnet:
10.0.2.0/24

Private Database Subnet:
10.0.3.0/24
```

| Subnet | Resource |
|---|---|
| Public | Application Load Balancer |
| Private Application | EC2 application servers |
| Private Database | RDS MySQL |

### Public subnet

A subnet is considered public when its associated route table has a route to an Internet Gateway. Resources also need appropriate addressing and security configuration to communicate directly with the internet.

### Private subnet

A private subnet does not have a direct route to an Internet Gateway for internet access. Resources can communicate through other permitted routes, such as a NAT Gateway for outbound internet connectivity.

### Important AWS networking components

| Component | Purpose |
|---|---|
| VPC | Isolated virtual network |
| Subnet | Divides a VPC IP range |
| Internet Gateway | Enables internet connectivity for appropriately routed VPC resources |
| NAT Gateway | Enables outbound connectivity from private subnets |
| Route Table | Determines where network traffic is directed |
| Security Group | Stateful virtual firewall for supported resources |
| Network ACL | Stateless subnet-level traffic filter |
| Elastic IP | Static public IPv4 address allocated to your AWS account |

## 15. Essential Networking Commands for Backend Developers

### 15.1 IP and network interface commands

```bash
# Display IP addresses
ip addr

# Display network interfaces
ip link

# Display routing table
ip route

# Show network interface statistics
ip -s link

# Display DNS configuration
cat /etc/resolv.conf
```

### 15.2 Connectivity commands

```bash
# Test connectivity
ping google.com

# Trace network route
traceroute google.com

# Alternative route tracing
tracepath google.com

# Check whether a server port is reachable
nc -vz example.com 443

# Check DNS resolution
nslookup google.com
```

### 15.3 Port and connection commands

```bash
# Display listening TCP and UDP ports
sudo ss -tuln

# Display listening ports with process information
sudo ss -tulpn

# Check a particular port
sudo ss -tuln | grep 3306

# Display network connections
sudo ss -tunap

# Alternative command
sudo lsof -i :8080
```

### 15.4 HTTP debugging

```bash
# Send HTTP request
curl http://example.com

# Inspect response headers
curl -I https://example.com

# Show detailed connection information
curl -v https://example.com

# Check response status
curl -s -o /dev/null -w "%{http_code}\n" https://example.com

# Test a particular server IP
curl --resolve example.com:443:203.0.113.10 \
  https://example.com
```

### 15.5 Packet analysis

```bash
# Capture packets on a network interface
sudo tcpdump -i eth0

# Capture traffic on port 443
sudo tcpdump -i eth0 port 443

# Capture DNS traffic
sudo tcpdump -i eth0 port 53

# Capture traffic for a particular host
sudo tcpdump -i eth0 host 10.0.1.10
```

For macOS, the primary network interface may be `en0` rather than `eth0`.

## 16. Production Troubleshooting Scenarios

### Scenario 1: Application is not accessible through the browser

Your application runs on an AWS EC2 instance, but the browser shows a connection timeout.

Possible causes:
1. EC2 instance is stopped.
2. Application is not running.
3. Application is listening on the wrong interface.
4. Security Group does not allow port 80.
5. Route table does not provide the required internet route.
6. Network ACL blocks the traffic.
7. Host firewall blocks the traffic.

Troubleshooting:

```bash
# Check whether Nginx is running
sudo systemctl status nginx

# Check whether port 80 is listening
sudo ss -tulpn | grep :80

# Test locally
curl -v http://localhost

# Check firewall
sudo ufw status

# Check server IP configuration
ip addr
```

Check AWS networking configuration as well.

### Scenario 2: PHP application cannot connect to MySQL

Example error:

```text
SQLSTATE[HY000] [2002] Connection timed out
```

Possible causes include an incorrect database hostname or port, unavailable database, blocked Security Group traffic, missing route, or database listening on a different interface.

```bash
# Test DNS resolution
nslookup database-hostname

# Test MySQL port connectivity
nc -vz database-hostname 3306

# Inspect local routes
ip route

# Check whether a local MySQL server is listening
sudo ss -tulpn | grep 3306
```

**Production recommendation:** Do not expose MySQL publicly just to solve connectivity issues. Allow database traffic from the authorized application security group or another narrowly defined source.

### Scenario 3: Domain is not resolving

```bash
# Check DNS resolution
dig myapplication.com

# Check authoritative nameservers
dig NS myapplication.com

# Check IPv4 record
dig A myapplication.com

# Check DNS resolution trace
dig +trace myapplication.com
```

Possible causes: incorrect DNS record, wrong nameservers, DNS propagation or caching, expired domain, or incorrect DNS configuration.

### Scenario 4: Application is running but the port is unreachable

A Node.js application might be bound only to loopback:

```javascript
app.listen(3000, "127.0.0.1");
```

For an application that needs to accept connections through its network interface, you might configure:

```javascript
app.listen(3000, "0.0.0.0");
```

You must also configure appropriate firewall and network access rules.

Binding to `0.0.0.0` makes the service listen on all IPv4 interfaces. It does not itself make the service publicly accessible.

### Scenario 5: High latency between application and database

Possible causes:
- Network latency.
- Database running in a distant Region.
- DNS resolution delays.
- Connection exhaustion.
- Network congestion.
- Slow SQL queries.

```bash
ping database-hostname
traceroute database-hostname
nc -vz database-hostname 3306

curl -w "\nConnect: %{time_connect}s\nTotal: %{time_total}s\n" \
  https://myapplication.com
```

ICMP may be blocked and traceroute results may be incomplete. A failed ping alone does not prove that the application service is unreachable.

## 17. Important Networking Terminology – Quick Revision

![Networking terminology and lesson summary](images/18_key_terminology.png)

| Term | Meaning |
|---|---|
| Network | Connected computing devices |
| IP Address | Logical network address |
| IPv4 | 32-bit IP addressing |
| IPv6 | 128-bit IP addressing |
| Public IP | Globally routable IP address |
| Private IP | Address used within private networks |
| CIDR | Method of representing IP address ranges |
| Subnet | Logical subdivision of an IP network |
| MAC Address | Link-layer address of a network interface |
| Port | Identifies a communication endpoint |
| Protocol | Rules governing communication |
| TCP | Reliable, connection-oriented transport |
| UDP | Connectionless transport |
| DNS | Domain Name System |
| HTTP | Web communication protocol |
| HTTPS | HTTP secured with TLS |
| Router | Forwards packets between networks |
| Switch | Forwards frames within a LAN |
| NAT | Network Address Translation |
| Firewall | Controls network traffic |
| Gateway | Network path or device used to reach another network |
| Route Table | Determines traffic forwarding paths |
| VPC | AWS Virtual Private Cloud |
| NAT Gateway | AWS service for outbound connectivity from private subnets |

## 18. Common Interview Questions

**Q1. What is an IP address?**  
An IP address is a logical address assigned to a network interface that allows devices to communicate over IP networks.

**Q2. What is the difference between public and private IP addresses?**  
Public IP addresses are globally routable, whereas private IP addresses are used within private networks and are not directly routable over the public internet.

**Q3. What is CIDR?**  
CIDR is a method of representing IP networks and address ranges using a prefix length, such as `10.0.0.0/16`.

**Q4. What is the difference between TCP and UDP?**  
TCP provides reliable, ordered byte-stream communication, while UDP provides connectionless datagram delivery without built-in delivery or ordering guarantees.

**Q5. What happens during a TCP three-way handshake?**  
The client sends SYN, the server responds with SYN-ACK, and the client responds with ACK to establish the TCP connection.

**Q6. What is DNS?**  
DNS translates domain names into IP addresses and provides other records used by network services.

**Q7. What is the difference between HTTP and HTTPS?**  
HTTPS secures HTTP communication using TLS, providing encryption, integrity, and server authentication.

**Q8. What is NAT?**  
NAT translates IP addressing information as packets pass through a network device. It is commonly used to allow private IPv4 devices to access the internet through a public IP address.

**Q9. What is a firewall?**  
A firewall controls incoming and outgoing network traffic based on configured security rules.

**Q10. What is the difference between a router and a switch?**  
A router forwards packets between IP networks, while a Layer 2 switch forwards Ethernet frames within a local network.

**Q11. What is a subnet?**  
A subnet is a logical subdivision of an IP network that helps organize resources and control network communication.

**Q12. What is a VPC in AWS?**  
A VPC is a logically isolated virtual network in AWS where you can launch and connect cloud resources.

## 19. Practical Exercises

### Beginner – Networking fundamentals

- [ ] Find your Mac's private IP address.
- [ ] Find your default gateway.
- [ ] Find your public IP address using a trusted IP-check service.
- [ ] Resolve google.com using nslookup and dig.
- [ ] Check the difference between IPv4 and IPv6.
- [ ] Identify the ports used by HTTP, HTTPS, SSH, MySQL, and Redis.

### Intermediate – Network troubleshooting

- [ ] Check listening ports using ss or lsof.
- [ ] Use curl -I to inspect HTTP response headers.
- [ ] Test TCP connectivity using nc.
- [ ] Trace a network route using traceroute.
- [ ] Use tcpdump to inspect DNS traffic.
- [ ] Troubleshoot a simulated database connection failure.

### Advanced – Cloud networking

- [ ] Design a CIDR range for a VPC.
- [ ] Divide a VPC into public and private subnets.
- [ ] Draw a network architecture for PHP, MySQL, and Redis.
- [ ] Explain how NAT Gateway provides outbound connectivity.
- [ ] Explain how Security Groups control access to EC2 and RDS.

## 20. Lesson 04 – Completion Summary

You have covered:

- Computer networking fundamentals.
- IPv4 and IPv6.
- Public and private IP addresses.
- CIDR and subnetting.
- MAC addresses.
- Network ports.
- TCP and UDP.
- TCP three-way handshake.
- DNS and DNS record types.
- HTTP and HTTPS.
- Routers and switches.
- NAT and firewalls.
- AWS networking introduction.
- VPC, public and private subnets.
- Linux networking commands.
- Production troubleshooting scenarios.

### Handbook progression

| Lesson | Topic | Status |
|---|---|---|
| 01 | Introduction to Cloud Computing | Completed |
| 02 | Virtualization | Completed |
| 03 | Virtual Machines, Containers & Docker | Completed |
| 04 | Cloud Computing Architecture & Networking Fundamentals | Completed |
| 05 | AWS VPC – Virtual Private Cloud | Upcoming |

**Next lesson: Lesson 05 – AWS VPC Deep Dive**

We will explore VPC creation, CIDR planning, public and private subnets, Availability Zone distribution, Internet Gateway, NAT Gateway, route tables, Security Groups, Network ACLs, and a complete production network architecture for a PHP + MySQL application.

**The goal is to understand how to design and configure a secure AWS network rather than just memorize AWS networking services.**
