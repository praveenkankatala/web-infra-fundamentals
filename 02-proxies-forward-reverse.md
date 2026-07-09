# Forward Proxy vs Reverse Proxy

A proxy is a **middleman** sitting between a client and a server. Which side it sits in front of — and whose interests it protects — is what separates a *forward* proxy from a *reverse* proxy.

```mermaid
graph LR
    subgraph "Forward Proxy — protects the CLIENT"
        C1[Client] --> FP[Forward Proxy] --> I1((Internet))
    end
    subgraph "Reverse Proxy — protects the SERVER"
        C2[Client] --> I2((Internet)) --> RP[Reverse Proxy] --> S1[Backend Server]
    end
```

## 1. Forward Proxy

A forward proxy sits **in front of the client(s)**. The client sends its request to the proxy first; the proxy forwards it out to the internet, gets the response, and relays it back.

### Purpose
- **Anonymity/Privacy** — the destination site only sees the proxy's IP, not the user's.
- **Content Filtering** — schools/companies block specific sites (social media, malicious domains).
- **Bypassing Restrictions** — routing through a proxy in another region to access geo-restricted content.
- **Caching** — a shared cache serves repeat requests locally, saving bandwidth.

### Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant FP as Forward Proxy
    participant S as Internet Server

    C->>FP: Request www.example.com
    FP->>FP: Check access rules (ACL)
    FP->>S: Forward request (proxy's IP is visible, not client's)
    S->>FP: Response
    FP->>C: Deliver response
```

### Implementation Example — Squid (Ubuntu/Linux)

```bash
# Install
sudo apt install squid

# Edit config
sudo nano /etc/squid/squid.conf
```

Block a specific domain via Access Control Lists:

```
acl blocked_sites dstdomain .facebook.com
http_access deny blocked_sites
http_access allow localnet
```

```bash
sudo systemctl restart squid
```

Clients must then configure their OS/browser to route traffic through the Squid server's IP on port `3128`.

---

## 2. Reverse Proxy

A reverse proxy sits **in front of the server(s)**. The client's request hits the proxy first; the proxy decides which internal server handles it, then relays the response back — the client never knows the real backend exists.

### Purpose
- **Load Balancing** — spreads traffic evenly across multiple backend servers.
- **Security & Anonymity** — hides internal server IPs; can act as a Web Application Firewall (WAF).
- **SSL Termination (Offloading)** — handles CPU-intensive HTTPS decryption once, then talks to backends over plain fast HTTP.
- **Microservices Routing** — routes by URL path, e.g. `/blog` → Server A, `/api` → Server B.

### Flow

```mermaid
sequenceDiagram
    participant C as Client (Internet)
    participant RP as Reverse Proxy (Nginx)
    participant S1 as Backend Server 1
    participant S2 as Backend Server 2

    C->>RP: Request www.yourcompany.com
    RP->>RP: Consult routing / load-balancing rules
    RP->>S2: Forward to selected backend (Server 2)
    S2->>RP: Response
    RP->>C: Deliver response (client only ever sees the proxy)
```

### Implementation Example — Nginx (Ubuntu/Linux)

```bash
sudo apt install nginx
sudo nano /etc/nginx/sites-available/my_proxy
```

```nginx
server {
    listen 80;
    server_name yourcompany.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/my_proxy /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

---

## 3. Side-by-Side Comparison

| Feature | Forward Proxy | Reverse Proxy |
|---|---|---|
| Location | In front of the **client** | In front of the **server** |
| Protects | The user / internal network | The backend web servers |
| Who knows it exists | The client (configured in OS/browser) | The client has no idea — it looks like the real server |
| Typical use cases | Bypassing firewalls, filtering employee traffic, privacy | Load balancing, SSL termination, DDoS protection |
| Popular software | Squid, VPN services | Nginx, HAProxy, Traefik, Apache |

---
⬅ [Back: Ports](./01-ports.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [HTTP Status Codes →](./03-http-status-codes.md)
