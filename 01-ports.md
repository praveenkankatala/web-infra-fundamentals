# Ports — The Application's Doorbell

An **IP address** identifies a machine on a network. A **port** identifies *which application* on that machine should handle the traffic. Together, `IP:Port` (e.g. `93.184.216.34:443`) is a complete address for a running service.

```mermaid
graph LR
    C[Client Browser] -->|"Request to 93.184.216.34:443"| S[Server Machine]
    S --> P443["Port 443 → HTTPS service"]
    S --> P22["Port 22 → SSH service"]
    S --> P3306["Port 3306 → MySQL service"]
    style P443 fill:#d4f4dd
```

## 1. Where Ports Live: The OSI Model

Ports operate at **Layer 4 (Transport Layer)**, sitting on top of IP addressing (Layer 3). They're always tied to a protocol:

- **TCP** (Transmission Control Protocol) — reliable, connection-oriented (used by HTTP, SSH, databases)
- **UDP** (User Datagram Protocol) — fast, connectionless (used by DNS lookups, video streaming, gaming)

## 2. The Three Port Ranges

There are 65,535 total ports, split into three bands:

| Range | Name | Description | Examples |
|---|---|---|---|
| 0 – 1,023 | **Well-Known / System** | Reserved for standard protocols; binding usually requires root/admin privileges | `22` SSH · `53` DNS · `80` HTTP · `443` HTTPS |
| 1,024 – 49,151 | **Registered / User** | Assigned by IANA to specific applications | `3306` MySQL · `5432` PostgreSQL · `8080` Alt-HTTP (Jenkins, Tomcat) |
| 49,152 – 65,535 | **Dynamic / Ephemeral** | Assigned automatically by the OS to the *client side* of an outgoing connection | Randomly chosen per connection |

**Practical example:** when your laptop connects to `google.com:443`, your OS picks a random ephemeral port (say `51234`) as the *source* port, while the server listens on the well-known *destination* port `443`.

## 3. Most Used Ports (Quick Reference)

The ports you'll actually see over and over in real work, grouped by what they're for.

### 🌐 Web Traffic

| Port | Protocol | Service |
|---|---|---|
| `80` | TCP | HTTP |
| `443` | TCP | HTTPS |
| `8080` | TCP | HTTP alternate (Tomcat, Jenkins, proxies) |
| `8443` | TCP | HTTPS alternate |
| `3000` | TCP | Common dev-server default (Node/React/Grafana) |

### 🔐 Remote Access

| Port | Protocol | Service |
|---|---|---|
| `22` | TCP | SSH / SFTP / Git-over-SSH |
| `23` | TCP | Telnet *(insecure, legacy)* |
| `3389` | TCP | RDP (Windows Remote Desktop) |
| `5900` | TCP | VNC |

### 📧 Email

| Port | Protocol | Service |
|---|---|---|
| `25` | TCP | SMTP (server-to-server mail relay) |
| `587` | TCP | SMTP submission (client sending mail, with auth) |
| `465` | TCP | SMTPS (SMTP over implicit TLS) |
| `110` | TCP | POP3 |
| `995` | TCP | POP3S |
| `143` | TCP | IMAP |
| `993` | TCP | IMAPS |

### 📁 File Transfer

| Port | Protocol | Service |
|---|---|---|
| `20` / `21` | TCP | FTP (data / control) |
| `22` | TCP | SFTP (runs over SSH) |
| `69` | UDP | TFTP |
| `445` | TCP | SMB (Windows file sharing) |

### 🧭 Core Network Services

| Port | Protocol | Service |
|---|---|---|
| `53` | TCP/UDP | DNS |
| `67` / `68` | UDP | DHCP (server / client) |
| `123` | UDP | NTP (time sync) |
| `161` / `162` | UDP | SNMP (monitoring / traps) |
| `389` | TCP | LDAP |
| `636` | TCP | LDAPS |

### 🗄️ Databases

| Port | Protocol | Service |
|---|---|---|
| `3306` | TCP | MySQL / MariaDB |
| `5432` | TCP | PostgreSQL |
| `1433` | TCP | Microsoft SQL Server |
| `1521` | TCP | Oracle DB |
| `27017` | TCP | MongoDB |
| `6379` | TCP | Redis |
| `9200` | TCP | Elasticsearch |
| `5984` | TCP | CouchDB |
| `11211` | TCP | Memcached |

### 📨 Messaging & Streaming

| Port | Protocol | Service |
|---|---|---|
| `5672` | TCP | RabbitMQ (AMQP) |
| `9092` | TCP | Apache Kafka |
| `4222` | TCP | NATS |

### ☁️ DevOps / Cloud / Containers

| Port | Protocol | Service |
|---|---|---|
| `2375` / `2376` | TCP | Docker daemon (unencrypted / TLS) |
| `6443` | TCP | Kubernetes API server |
| `10250` | TCP | Kubelet API |
| `2379` / `2380` | TCP | etcd (client / peer) |
| `9090` | TCP | Prometheus |
| `3000` | TCP | Grafana |
| `9418` | TCP | Git protocol (unauthenticated) |
| `3128` | TCP | Squid proxy default |

> 💡 **Rule of thumb:** if the number ends up in an `nginx.conf`, a `docker-compose.yml`, or a Security Group rule more than once a week, it's worth memorizing. Everything else, look up as needed.

## 4. Ports in Modern Infrastructure

### Cloud Provider Level (AWS / Azure)
Managed via virtual firewalls — **AWS Security Groups** or **Azure NSGs**:

- **Inbound (Ingress):** explicitly opened ports (e.g. `443` for HTTPS) — either public (`0.0.0.0/0`) or restricted to internal VPC CIDR ranges.
- **Outbound (Egress):** usually open on all ports by default, so servers can fetch updates or call external APIs.

### Container Level (Docker)
Each container has its own isolated network namespace. To reach it from the host, you **map** a host port to a container port:

```bash
docker run -p 8080:80 nginx
```

```mermaid
graph LR
    H["Host Machine — Port 8080"] -->|"docker run -p 8080:80"| Ctr["Container — Nginx listening on Port 80"]
```

### Orchestration Level (Kubernetes)
Kubernetes `Service` objects introduce three related-but-different port concepts — this trips up almost everyone the first time:

| Field | What it means | Example |
|---|---|---|
| `targetPort` | The port the **container/pod** is actually listening on | `8080` |
| `port` | The port the **Service** exposes *inside the cluster* for other pods to call | `80` |
| `nodePort` | A static port (`30000–32767`) opened on **every worker node** to expose the service *outside* the cluster | `30080` |

```mermaid
graph TD
    Ext[External Client] -->|"NodePort 30080"| Node[Worker Node]
    Node --> Svc["Service — port: 80"]
    Svc --> Pod["Pod — targetPort: 8080"]
```

## 5. Troubleshooting Commands

The first move whenever a service "isn't reachable" is confirming the port state.

| Task | Command |
|---|---|
| List listening ports locally | `sudo netstat -tulpn` or `sudo ss -tulpn` |
| Find which process owns a port | `sudo lsof -i :8080` |
| Test if a remote port is open (client-side) | `nc -zv <IP-Address> <Port>` or `telnet <IP-Address> <Port>` |
| Scan a host for open ports | `nmap -sT <IP-Address>` |

**Quick diagnostic flow:**

```mermaid
graph TD
    A["Service unreachable?"] --> B{"Is the process running & listening?"}
    B -->|"sudo ss -tulpn"| C{"Port shown in output?"}
    C -->|No| D["App isn't bound to that port — check app config/logs"]
    C -->|Yes| E{"Can you reach it remotely?"}
    E -->|"nc -zv IP PORT"| F{"Connection succeeds?"}
    F -->|No| G["Check firewall / Security Group / NACL rules"]
    F -->|Yes| H["App-level issue — check application logs"]
```

---
⬅ [Back to index](./README.md) &nbsp;|&nbsp; Next: [Forward & Reverse Proxies →](./02-proxies-forward-reverse.md)
