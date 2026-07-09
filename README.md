# Networking & DevOps Fundamentals

A practical, diagram-driven reference covering the core networking concepts every backend/DevOps/cloud engineer runs into daily — how requests actually travel, why they fail, and how they're secured.

## 📚 Contents

| # | Topic | What it covers |
|---|-------|-----------------|
| 1 | [Ports](./01-ports.md) | TCP/UDP, port ranges, **most-used-ports cheat sheet**, Docker port mapping, Kubernetes Service ports, troubleshooting commands |
| 2 | [Forward & Reverse Proxies](./02-proxies-forward-reverse.md) | Squid vs Nginx, load balancing, SSL termination, config examples |
| 3 | [HTTP Status Codes (4xx/5xx)](./03-http-status-codes.md) | The full request path and where each error actually originates |
| 4 | [SSL/TLS Certificates](./04-ssl-tls-certificates.md) | PKI, chain of trust, certificate issuance, the TLS handshake |
| 5 | [Web Servers — Overview](./06-web-servers-overview.md) | Nginx vs Apache vs Tomcat vs IIS — what each one is for, and how they're layered together |
| 6 | [Nginx Configuration](./07-nginx-configuration.md) | Install, folder structure, server blocks, reverse proxy, SSL, deployment steps |
| 7 | [Apache/httpd Configuration](./08-apache-httpd-configuration.md) | Install (Debian & RHEL), VirtualHosts, modules, deployment steps |
| 8 | [Tomcat Configuration](./09-tomcat-configuration.md) | Install, CATALINA_HOME structure, `server.xml`, WAR deployment |
| 9 | [IIS Configuration](./10-iis-configuration.md) | Install, Application Pools, `web.config`, site/app deployment |
| 10 | [Deployment Paths Cheat Sheet](./11-deployment-paths-cheatsheet.md) | One master table: every config file, deploy folder, log path, and command — side by side |
| 11 | [Project: Secure Cloud Deployment](./05-project-cloud-devops.md) | A hands-on AWS/Docker/Kubernetes project that ties everything together |

## Why these five docs belong together

Every HTTP request you'll ever debug touches all four topics in sequence:

```mermaid
graph LR
    A[Client] -->|connects to IP : Port| B[Reverse Proxy / Load Balancer]
    B -->|TLS Handshake + Cert| C[SSL Termination]
    C -->|Forwards request| D[App Server]
    D -->|Returns 2xx / 4xx / 5xx| A
```

- **Ports** tell the request *where* to go on a machine.
- **Proxies** decide *who* handles it and *how* traffic is routed/balanced.
- **SSL/TLS** makes sure the connection is *trusted and encrypted*.
- **Status codes** tell you *what happened* — and whose fault it was.

Start anywhere, but reading in order (1 → 4) builds the full request lifecycle before the project ties it together.
