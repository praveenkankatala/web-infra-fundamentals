# Apache Tomcat — Configuration & Deployment

## 1. What It Is

Tomcat is a **servlet container** — it runs Java web applications (Servlets, JSP, and by extension Spring MVC apps packaged as WAR files). It's not a general-purpose web server like Nginx/Apache; it's a Java runtime environment for web apps, and it's typically placed *behind* one of those as a reverse-proxied backend.

## 2. Installation

**Option A — Package manager (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install tomcat9
sudo systemctl enable tomcat9
sudo systemctl start tomcat9
```
This installs into `/var/lib/tomcat9` (config symlinked from `/etc/tomcat9`).

**Option B — Manual install (any distro, gives you full control — common in production):**
```bash
# Requires Java first
sudo apt install openjdk-17-jdk    # or yum install java-17-openjdk

# Download and extract Tomcat
cd /opt
sudo wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.x/bin/apache-tomcat-10.1.x.tar.gz
sudo tar -xzf apache-tomcat-10.1.x.tar.gz
sudo mv apache-tomcat-10.1.x tomcat
sudo chmod +x /opt/tomcat/bin/*.sh
```

Set `CATALINA_HOME` (the install root everything below refers to):
```bash
export CATALINA_HOME=/opt/tomcat
```

**Start/stop manually:**
```bash
sudo $CATALINA_HOME/bin/startup.sh
sudo $CATALINA_HOME/bin/shutdown.sh
```

## 3. Folder Structure — Where Everything Lives (`$CATALINA_HOME`)

| Folder | Purpose |
|---|---|
| `bin/` | Startup/shutdown scripts — `startup.sh`, `shutdown.sh`, `catalina.sh` |
| `conf/` | **All configuration** — `server.xml`, `web.xml`, `context.xml`, `tomcat-users.xml` |
| `webapps/` | **Deployment folder** — drop `.war` files or app folders here to deploy |
| `lib/` | Shared JAR libraries available to all deployed apps |
| `logs/` | `catalina.out` (main log), `localhost_access_log.<date>.txt` |
| `temp/` | Temporary files used by the JVM at runtime |
| `work/` | Compiled JSP-to-servlet output, session data |

```mermaid
graph TD
    CH["$CATALINA_HOME"] --> BIN["bin/ — startup.sh, shutdown.sh"]
    CH --> CONF["conf/ — server.xml, web.xml, context.xml"]
    CH --> WEBAPPS["webapps/ — DEPLOY HERE"]
    CH --> LOGS["logs/ — catalina.out"]
    WEBAPPS --> ROOT["ROOT/ (default app, served at '/')"]
    WEBAPPS --> APP["myapp.war → auto-expanded to myapp/ folder<br/>served at /myapp"]
```

## 4. Anatomy of `server.xml`

This is the master config — defines ports, and how requests route to your apps:

```xml
<Server port="8005" shutdown="SHUTDOWN">
  <Service name="Catalina">

    <!-- The actual HTTP port Tomcat listens on -->
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000" />

    <Engine name="Catalina" defaultHost="localhost">
      <Host name="localhost" appBase="webapps"
            unpackWARs="true" autoDeploy="true">
        <!-- appBase="webapps" = where deployed apps live -->
      </Host>
    </Engine>
  </Service>
</Server>
```

Key attributes:
- **`Connector port="8080"`** — the port Tomcat serves HTTP on (change here to run on a different port).
- **`appBase="webapps"`** — the folder Tomcat scans for apps to deploy.
- **`autoDeploy="true"`** — new WARs dropped into `webapps/` are picked up automatically, no restart needed.

## 5. Deploying a Java App (WAR File) — Step by Step

1. **Build your WAR file** (via Maven/Gradle):
   ```bash
   mvn clean package
   # produces target/myapp.war
   ```

2. **Copy it into the deployment folder:**
   ```bash
   sudo cp target/myapp.war $CATALINA_HOME/webapps/
   ```

3. **Tomcat auto-detects and expands it** (if `autoDeploy="true"`) into:
   ```
   $CATALINA_HOME/webapps/myapp/
   ```

4. **Access it at:**
   ```
   http://your-server:8080/myapp
   ```

5. **To deploy at the root context** (`/` instead of `/myapp`): rename the WAR to `ROOT.war` and replace the default `webapps/ROOT/`.

### Alternative: Deploy via Tomcat Manager (Web UI)

1. Enable a manager user in `conf/tomcat-users.xml`:
   ```xml
   <role rolename="manager-gui"/>
   <role rolename="manager-script"/>
   <user username="deployer" password="change-me" roles="manager-gui,manager-script"/>
   ```
2. Restart Tomcat, browse to `http://your-server:8080/manager/html`.
3. Upload the WAR directly through the browser, or script it:
   ```bash
   curl -u deployer:change-me \
     -T target/myapp.war \
     "http://your-server:8080/manager/text/deploy?path=/myapp"
   ```

## 6. Putting Tomcat Behind Nginx (Recommended for Production)

Tomcat rarely faces the internet directly — Nginx/Apache in front handles SSL and static assets:

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080/myapp/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 7. Essential Commands

| Task | Command |
|---|---|
| Start | `$CATALINA_HOME/bin/startup.sh` or `sudo systemctl start tomcat9` |
| Stop | `$CATALINA_HOME/bin/shutdown.sh` or `sudo systemctl stop tomcat9` |
| Tail logs | `tail -f $CATALINA_HOME/logs/catalina.out` |
| Check it's listening | `sudo ss -tulpn \| grep 8080` |
| Force-remove a deployed app | delete both `webapps/myapp.war` **and** `webapps/myapp/` folder |

## 8. Common Gotchas

- **Deleting only the WAR, not the expanded folder** → the old version keeps running; you must remove both `myapp.war` and the `myapp/` directory to force a clean redeploy.
- **Port 8080 already in use** → often another Tomcat instance or a dev server; check with `ss -tulpn | grep 8080`.
- **`tomcat-users.xml` roles not applied** → you must restart Tomcat after editing this file; it's not hot-reloaded.
- **Memory errors on startup (`OutOfMemoryError`)** → set JVM heap size via `CATALINA_OPTS` in `bin/setenv.sh`:
  ```bash
  export CATALINA_OPTS="-Xms512m -Xmx1024m"
  ```

---
⬅ [Back: Apache/httpd](./08-apache-httpd-configuration.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [IIS →](./10-iis-configuration.md)
