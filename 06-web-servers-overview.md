# Web & Application Servers — Overview

Before configuring anything, it helps to know what *category* of server you're actually dealing with. "Web server" gets used loosely, but these tools solve different problems.

```mermaid
graph TD
    A[Incoming Request] --> B{What kind of content?}
    B -->|Static files: HTML/CSS/JS/images| C["Web Server<br/>Nginx / Apache / IIS"]
    B -->|Dynamic Java: Servlets/JSP| D["Servlet Container<br/>Tomcat"]
    C -->|"proxy_pass / mod_proxy"| D
    C --> E[Static file served directly]
    D --> F[Java app generates response]
```

## Quick Comparison

| Server | Type | Primary Language/Stack | Runs On | Default Port | Handles Static Files | Handles Dynamic Code Natively |
|---|---|---|---|---|---|---|
| **Nginx** | Web server / reverse proxy / load balancer | Any (language-agnostic) | Linux, Windows | 80 / 443 | ✅ Excellent | ❌ (proxies to app servers) |
| **Apache (httpd)** | Web server | Any, via modules (PHP, CGI, etc.) | Linux, Windows | 80 / 443 | ✅ Excellent | ⚠️ Via modules (`mod_php`, `mod_wsgi`) |
| **Tomcat** | Servlet container / Java app server | Java (Servlets, JSP) | Any JVM host | 8080 / 8443 | ⚠️ Basic only | ✅ Native Java execution |
| **IIS** | Web server / app server | .NET, ASP.NET, ASP.NET Core | Windows only | 80 / 443 | ✅ Excellent | ✅ Native .NET execution |

## An Important Naming Clarification: Apache vs httpd

These are **the same software** — the Apache HTTP Server, from the Apache Software Foundation. The confusion comes from packaging:

| Distro family | Package/service name | Config folder |
|---|---|---|
| Debian / Ubuntu | `apache2` | `/etc/apache2/` |
| RHEL / CentOS / Fedora / Amazon Linux | `httpd` | `/etc/httpd/` |

So "Apache" and "httpd" in this guide are covered together in [08-apache-httpd-configuration.md](./08-apache-httpd-configuration.md) — just be aware the commands and paths differ slightly by OS family.

## How They Commonly Work Together

In real production stacks, these tools are rarely used alone — they're layered:

```mermaid
graph LR
    U[User] -->|HTTPS :443| N["Nginx or Apache<br/>(reverse proxy + SSL termination + static files)"]
    N -->|"proxy_pass :8080"| T["Tomcat<br/>(runs the Java app)"]
    N -->|serves directly| S["Static assets<br/>(CSS/JS/images)"]
```

```mermaid
graph LR
    U2[User] -->|HTTPS :443| I["IIS<br/>(reverse proxy + SSL termination + static files)"]
    I -->|"in-process / ARR proxy"| D[".NET Core App<br/>Kestrel"]
```

- **Nginx/Apache/IIS** sit at the edge: terminate SSL, serve static files directly (fast), and forward anything dynamic to an app server behind them.
- **Tomcat** almost never faces the public internet directly in production — it's typically proxied behind Nginx/Apache/IIS for SSL termination, caching, and load balancing.
- **IIS** is the exception: for .NET apps it can serve both roles itself, though modern ASP.NET Core setups often still put IIS in front of Kestrel (the actual .NET web server) as a reverse proxy.

## Deep-Dive Docs

| Doc | Covers |
|---|---|
| [07-nginx-configuration.md](./07-nginx-configuration.md) | Install, folder structure, server blocks, reverse proxy, deployment steps |
| [08-apache-httpd-configuration.md](./08-apache-httpd-configuration.md) | Install (both distro families), VirtualHosts, modules, deployment steps |
| [09-tomcat-configuration.md](./09-tomcat-configuration.md) | Install, CATALINA_HOME structure, `server.xml`, WAR deployment |
| [10-iis-configuration.md](./10-iis-configuration.md) | Install, Application Pools, `web.config`, site/app deployment |
| [11-deployment-paths-cheatsheet.md](./11-deployment-paths-cheatsheet.md) | One master table: every config file and deploy folder, side by side |

---
⬅ [Back: SSL/TLS Certificates](./04-ssl-tls-certificates.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [Nginx Configuration →](./07-nginx-configuration.md)
