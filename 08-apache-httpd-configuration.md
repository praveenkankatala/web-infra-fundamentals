# Apache HTTP Server (httpd / apache2) — Configuration & Deployment

## 1. What It Is

Apache HTTP Server is the original workhorse web server — module-based (`mod_php`, `mod_ssl`, `mod_proxy`, `mod_rewrite`, etc.), highly configurable via `.htaccess` per-directory overrides, and still extremely common for PHP-based apps (WordPress, Laravel, etc.).

**Reminder:** "Apache" and "httpd" are the same product — the name and paths just differ by Linux distro family (see [Overview doc](./06-web-servers-overview.md)).

## 2. Installation

**Ubuntu/Debian (`apache2`):**
```bash
sudo apt update
sudo apt install apache2
sudo systemctl enable apache2
sudo systemctl start apache2
```

**RHEL/CentOS/Amazon Linux (`httpd`):**
```bash
sudo yum install httpd
# or: sudo dnf install httpd
sudo systemctl enable httpd
sudo systemctl start httpd
```

**Verify:** `curl http://localhost` should return the default Apache test page.

## 3. Folder Structure — Where Everything Lives

### Debian/Ubuntu (`apache2`)

| Path | Purpose |
|---|---|
| `/etc/apache2/apache2.conf` | Main config file |
| `/etc/apache2/ports.conf` | Which ports Apache listens on |
| `/etc/apache2/sites-available/` | Virtual host configs |
| `/etc/apache2/sites-enabled/` | Symlinks to active sites |
| `/etc/apache2/mods-available/` & `mods-enabled/` | Modules and their active symlinks |
| `/var/www/html/` | Default document root |
| `/var/log/apache2/access.log`, `error.log` | Logs |

### RHEL/CentOS/Fedora (`httpd`)

| Path | Purpose |
|---|---|
| `/etc/httpd/conf/httpd.conf` | Main config file |
| `/etc/httpd/conf.d/*.conf` | Additional/virtual host configs (auto-included) |
| `/var/www/html/` | Default document root |
| `/var/log/httpd/access_log`, `error_log` | Logs |

```mermaid
graph TD
    A["apache2.conf / httpd.conf<br/>(main config)"] --> B["Includes VirtualHost files"]
    B --> C["sites-enabled/*.conf (Debian)<br/>OR conf.d/*.conf (RHEL)"]
    C --> D["<VirtualHost *:80> block<br/>= one site"]
    D --> E["DocumentRoot /var/www/example.com/public_html"]
```

## 4. Deploying a Site — Step by Step

1. **Create the app folder:**
   ```bash
   sudo mkdir -p /var/www/example.com/public_html
   sudo cp -r ./dist/* /var/www/example.com/public_html/
   sudo chown -R www-data:www-data /var/www/example.com   # Debian/Ubuntu
   # RHEL/CentOS equivalent user is apache:
   # sudo chown -R apache:apache /var/www/example.com
   ```

2. **Create a VirtualHost config**

   Debian/Ubuntu — `sudo nano /etc/apache2/sites-available/example.com.conf`:
   ```apache
   <VirtualHost *:80>
       ServerName example.com
       ServerAlias www.example.com
       DocumentRoot /var/www/example.com/public_html

       ErrorLog ${APACHE_LOG_DIR}/example.com-error.log
       CustomLog ${APACHE_LOG_DIR}/example.com-access.log combined

       <Directory /var/www/example.com/public_html>
           AllowOverride All
           Require all granted
       </Directory>
   </VirtualHost>
   ```

   RHEL/CentOS — `sudo nano /etc/httpd/conf.d/example.com.conf` (same block, just no `${APACHE_LOG_DIR}` shortcut — use the full path `/var/log/httpd/...`).

3. **Enable the site (Debian/Ubuntu only):**
   ```bash
   sudo a2ensite example.com.conf
   sudo systemctl reload apache2
   ```
   RHEL/CentOS auto-loads anything dropped into `conf.d/` — just reload:
   ```bash
   sudo systemctl reload httpd
   ```

4. **Test config syntax before reloading:**
   ```bash
   sudo apache2ctl configtest     # Debian/Ubuntu
   sudo httpd -t                  # RHEL/CentOS
   ```

## 5. Enabling Modules (Debian/Ubuntu)

Modules are enabled/disabled with helper scripts:

```bash
sudo a2enmod rewrite       # enable mod_rewrite
sudo a2enmod ssl           # enable mod_ssl
sudo a2enmod proxy proxy_http   # enable reverse-proxy modules
sudo systemctl restart apache2
```

RHEL/CentOS modules are typically enabled by uncommenting `LoadModule` lines in `httpd.conf` or installing the relevant package (e.g. `mod_ssl`).

## 6. Reverse Proxy Configuration

To forward traffic to an app running on another port (e.g. Tomcat on `8080`):

```apache
<VirtualHost *:80>
    ServerName api.example.com

    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:8080/
    ProxyPassReverse / http://127.0.0.1:8080/
</VirtualHost>
```

Requires `mod_proxy` and `mod_proxy_http` enabled.

## 7. Adding SSL/TLS

With Certbot:
```bash
sudo apt install certbot python3-certbot-apache      # Debian/Ubuntu
sudo certbot --apache -d example.com -d www.example.com
```

Manual VirtualHost:
```apache
<VirtualHost *:443>
    ServerName example.com
    DocumentRoot /var/www/example.com/public_html

    SSLEngine on
    SSLCertificateFile      /etc/letsencrypt/live/example.com/fullchain.pem
    SSLCertificateKeyFile   /etc/letsencrypt/live/example.com/privkey.pem
</VirtualHost>
```

## 8. Essential Commands

| Task | Debian/Ubuntu | RHEL/CentOS |
|---|---|---|
| Start | `sudo systemctl start apache2` | `sudo systemctl start httpd` |
| Stop | `sudo systemctl stop apache2` | `sudo systemctl stop httpd` |
| Reload | `sudo systemctl reload apache2` | `sudo systemctl reload httpd` |
| Test config | `sudo apache2ctl configtest` | `sudo httpd -t` |
| Enable site | `sudo a2ensite <name>` | *(drop file in conf.d/)* |
| Disable site | `sudo a2dissite <name>` | *(remove/rename file)* |
| Enable module | `sudo a2enmod <name>` | *(edit httpd.conf)* |

## 9. Common Gotchas

- **Forgot `a2ensite`** (Debian) → config file exists but Apache never loads it.
- **`AllowOverride None`** (default in newer versions) → your app's `.htaccess` rules are silently ignored; must explicitly set `AllowOverride All` for that directory.
- **SELinux on RHEL/CentOS** can block Apache from reading files outside `/var/www` even with correct Linux permissions — check `sudo ausearch -m avc -ts recent` or run `sudo chcon -R -t httpd_sys_content_t /path/to/app`.
- **Port conflict with Nginx or Tomcat** if both are configured to listen on the same port — check with `sudo ss -tulpn | grep :80`.

---
⬅ [Back: Nginx](./07-nginx-configuration.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [Tomcat →](./09-tomcat-configuration.md)
