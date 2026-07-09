# Deployment Paths Cheat Sheet — All Servers Side by Side

One table to pin to the wall. Everything else in this repo explains the *why* — this doc is just the *where*.

## Config Files

| Server | OS | Main Config File |
|---|---|---|
| Nginx | Debian/Ubuntu | `/etc/nginx/nginx.conf` |
| Nginx | RHEL/CentOS | `/etc/nginx/nginx.conf` |
| Apache | Debian/Ubuntu (`apache2`) | `/etc/apache2/apache2.conf` |
| Apache | RHEL/CentOS (`httpd`) | `/etc/httpd/conf/httpd.conf` |
| Tomcat | Any | `$CATALINA_HOME/conf/server.xml` |
| IIS | Windows | `C:\Windows\System32\inetsrv\config\applicationHost.config` |

## Site/App Config Location

| Server | OS | Where individual sites are configured |
|---|---|---|
| Nginx | Debian/Ubuntu | `/etc/nginx/sites-available/*` → symlinked into `sites-enabled/` |
| Nginx | RHEL/CentOS | `/etc/nginx/conf.d/*.conf` |
| Apache | Debian/Ubuntu | `/etc/apache2/sites-available/*` → symlinked into `sites-enabled/` |
| Apache | RHEL/CentOS | `/etc/httpd/conf.d/*.conf` |
| Tomcat | Any | Per-app `context.xml`, or defaults in `server.xml` |
| IIS | Windows | Per-app `web.config`, inside the site's physical path |

## Deployment / Document Root — Where You Actually Put Your Files

| Server | OS | Default deployment folder |
|---|---|---|
| Nginx | Debian/Ubuntu | `/var/www/html/` (or custom `root` in server block) |
| Nginx | RHEL/CentOS | `/usr/share/nginx/html/` |
| Apache | Debian/Ubuntu | `/var/www/html/` (or custom `DocumentRoot`) |
| Apache | RHEL/CentOS | `/var/www/html/` |
| Tomcat | Any | `$CATALINA_HOME/webapps/` — drop a `.war` here |
| IIS | Windows | `C:\inetpub\wwwroot\` (or custom Physical Path per site) |

## Log Files

| Server | OS | Access Log | Error Log |
|---|---|---|---|
| Nginx | Debian/Ubuntu | `/var/log/nginx/access.log` | `/var/log/nginx/error.log` |
| Nginx | RHEL/CentOS | `/var/log/nginx/access.log` | `/var/log/nginx/error.log` |
| Apache | Debian/Ubuntu | `/var/log/apache2/access.log` | `/var/log/apache2/error.log` |
| Apache | RHEL/CentOS | `/var/log/httpd/access_log` | `/var/log/httpd/error_log` |
| Tomcat | Any | `$CATALINA_HOME/logs/localhost_access_log.<date>.txt` | `$CATALINA_HOME/logs/catalina.out` |
| IIS | Windows | `C:\inetpub\logs\LogFiles\W3SVC1\` | Windows Event Viewer → Application |

## Default Ports

| Server | HTTP | HTTPS |
|---|---|---|
| Nginx | 80 | 443 |
| Apache | 80 | 443 |
| Tomcat | 8080 | 8443 |
| IIS | 80 | 443 |

## Service Management Commands

| Server | OS | Start | Stop | Restart | Reload (no downtime) |
|---|---|---|---|---|---|
| Nginx | Linux | `systemctl start nginx` | `systemctl stop nginx` | `systemctl restart nginx` | `systemctl reload nginx` |
| Apache | Debian/Ubuntu | `systemctl start apache2` | `systemctl stop apache2` | `systemctl restart apache2` | `systemctl reload apache2` |
| Apache | RHEL/CentOS | `systemctl start httpd` | `systemctl stop httpd` | `systemctl restart httpd` | `systemctl reload httpd` |
| Tomcat | Any | `bin/startup.sh` | `bin/shutdown.sh` | stop then start | *(not supported — restart)* |
| IIS | Windows | `iisreset /start` | `iisreset /stop` | `iisreset` | *(app pool recycle instead)* |

## Config Syntax Test (Always Run Before Reloading)

| Server | Command |
|---|---|
| Nginx | `nginx -t` |
| Apache (Debian/Ubuntu) | `apache2ctl configtest` |
| Apache (RHEL/CentOS) | `httpd -t` |
| Tomcat | *(no equivalent — check `logs/catalina.out` after restart)* |
| IIS | *(no equivalent — check Event Viewer / `web.config` schema errors)* |

## One-Line Mental Model

```mermaid
graph LR
    A["Nginx: /etc/nginx/"] -.mirrors.-> B["Apache: /etc/apache2/ or /etc/httpd/"]
    C["Tomcat: $CATALINA_HOME/webapps/"] -.deploy target.-> D["IIS: C:\inetpub\wwwroot\"]
```

- **Config lives in `/etc/<servername>/`** on Linux, always.
- **Your app's actual files live in `/var/www/`** (Nginx/Apache) or **`webapps/`** (Tomcat) or **`C:\inetpub\wwwroot\`** (IIS).
- **Logs live in `/var/log/<servername>/`** on Linux, or IIS's dedicated `LogFiles` folder / Event Viewer on Windows.

---
⬅ [Back: IIS](./10-iis-configuration.md) &nbsp;|&nbsp; [Index](./README.md)
