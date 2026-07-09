# Nginx — Configuration & Deployment

## 1. What It Is

Nginx ("engine-x") is a high-performance web server, reverse proxy, and load balancer. It's event-driven (not thread-per-connection), which is why it handles large numbers of concurrent connections with low memory overhead — the reason it's the default choice for reverse proxies (see [Proxies doc](./02-proxies-forward-reverse.md)).

## 2. Installation

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install nginx
sudo systemctl enable nginx    # start on boot
sudo systemctl start nginx
```

**RHEL/CentOS/Amazon Linux:**
```bash
sudo yum install nginx
# or: sudo dnf install nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

**Verify:** `curl http://localhost` should return the Nginx welcome page. `nginx -v` shows the version.

## 3. Folder Structure — Where Everything Lives

| Path | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | **Main config file** — global settings, worker processes, includes |
| `/etc/nginx/sites-available/` | Site config files live here *(Debian/Ubuntu only)* |
| `/etc/nginx/sites-enabled/` | Symlinks from `sites-available/` — only files here are actually active *(Debian/Ubuntu)* |
| `/etc/nginx/conf.d/` | Site config files live here directly *(RHEL/CentOS — no sites-available split)* |
| `/var/www/html/` | Default document root (Debian/Ubuntu) |
| `/usr/share/nginx/html/` | Default document root (RHEL/CentOS) |
| `/var/log/nginx/access.log` | Request log |
| `/var/log/nginx/error.log` | Error log |
| `/etc/nginx/mime.types` | Maps file extensions to Content-Type headers |
| `/run/nginx.pid` | Process ID of the running master process |

```mermaid
graph TD
    A["/etc/nginx/nginx.conf<br/>(main config)"] --> B["includes"]
    B --> C["/etc/nginx/conf.d/*.conf<br/>or sites-enabled/*"]
    C --> D["server { ... } block<br/>= one virtual host/site"]
    D --> E["root /var/www/example.com/html<br/>(where your app files live)"]
```

## 4. Anatomy of `nginx.conf`

```nginx
user www-data;
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    sendfile      on;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

## 5. Deploying a Static Site (Step-by-Step)

1. **Create a folder for your app:**
   ```bash
   sudo mkdir -p /var/www/example.com/html
   ```
2. **Copy your built files there** (e.g. from a CI pipeline or `scp`):
   ```bash
   sudo cp -r ./dist/* /var/www/example.com/html/
   ```
3. **Set ownership** so Nginx's worker process can read the files:
   ```bash
   sudo chown -R www-data:www-data /var/www/example.com/html
   ```
4. **Create a server block config:**
   ```bash
   sudo nano /etc/nginx/sites-available/example.com
   ```
   ```nginx
   server {
       listen 80;
       server_name example.com www.example.com;
       root /var/www/example.com/html;
       index index.html;

       location / {
           try_files $uri $uri/ =404;
       }
   }
   ```
5. **Enable the site** (Debian/Ubuntu only — RHEL just drops the file in `conf.d/`):
   ```bash
   sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
   ```
6. **Test the config, then reload:**
   ```bash
   sudo nginx -t          # always test before reloading
   sudo systemctl reload nginx
   ```

## 6. Deploying as a Reverse Proxy (App Running on Another Port)

If your actual app runs on, say, a Node.js process on port `3000`, or a Tomcat instance on `8080`:

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 7. Adding SSL/TLS

Using **Certbot** (Let's Encrypt) — automatically edits your server block and adds a redirect:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com
```

Or manually, referencing certs issued another way (see [SSL/TLS doc](./04-ssl-tls-certificates.md)):

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/example.com/html;
}

server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;   # force HTTPS
}
```

## 8. Essential Commands

| Task | Command |
|---|---|
| Test config for syntax errors | `sudo nginx -t` |
| Reload config (no downtime) | `sudo systemctl reload nginx` |
| Full restart | `sudo systemctl restart nginx` |
| Stop | `sudo systemctl stop nginx` |
| Check status | `sudo systemctl status nginx` |
| Tail live logs | `sudo tail -f /var/log/nginx/access.log` |
| Reload without systemd | `sudo nginx -s reload` |

## 9. Common Gotchas

- **Forgot to symlink** into `sites-enabled/` (Debian/Ubuntu) → the site config is completely ignored.
- **Wrong file ownership** → 403 Forbidden even though the config looks correct; check `chown` and directory execute permissions (`chmod o+x` on parent dirs).
- **Editing config, forgetting to reload** → changes don't take effect until `nginx -t && systemctl reload nginx`.
- **Firewall not opened:** `sudo ufw allow 'Nginx Full'` (Ubuntu/ufw) or `sudo firewall-cmd --add-service=https --permanent && sudo firewall-cmd --reload` (RHEL/firewalld).

---
⬅ [Back: Overview](./06-web-servers-overview.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [Apache/httpd →](./08-apache-httpd-configuration.md)
