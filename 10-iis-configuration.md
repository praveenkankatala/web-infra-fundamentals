# IIS (Internet Information Services) — Configuration & Deployment

## 1. What It Is

IIS is Microsoft's web server, built into Windows Server (and available on Windows 10/11 for local dev/testing). It natively hosts .NET Framework and ASP.NET Core apps, static sites, and can also serve PHP via FastCGI. Windows-only.

## 2. Installation

**Windows Server — via Server Manager:**
1. Server Manager → **Add Roles and Features**
2. Select **Web Server (IIS)** role
3. Under Role Services, include: Common HTTP Features, Application Development (ASP.NET, .NET Extensibility), Health & Diagnostics, Security

**Windows Server — via PowerShell (faster, scriptable):**
```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
# For ASP.NET Core hosting, also install the Hosting Bundle from Microsoft
```

**Windows 10/11 (dev machine) — via "Turn Windows features on or off":**
Check **Internet Information Services**, then under it, enable **World Wide Web Services** → **Application Development Features** as needed.

**Verify:** browse to `http://localhost` — you should see the IIS welcome page.

## 3. Folder Structure — Where Everything Lives

| Path | Purpose |
|---|---|
| `C:\inetpub\wwwroot\` | **Default site's document root** — where the default site's files live |
| `C:\inetpub\wwwroot\<appname>\` | Common convention for individual apps/sites |
| `C:\inetpub\logs\LogFiles\W3SVC1\` | Access logs (one `W3SVC<n>` folder per site) |
| `C:\Windows\System32\inetsrv\config\applicationHost.config` | **Central server config** — all sites, app pools, bindings |
| `C:\Windows\System32\inetsrv\` | IIS core binaries and management tools |
| `<site root>\web.config` | **Per-application config** — XML, sits inside each app/site folder |
| `%SystemDrive%\inetpub\temp\` | Temporary files, compiled ASP.NET output |

```mermaid
graph TD
    A["applicationHost.config<br/>(central server config)"] --> B["Sites"]
    B --> C["Site: 'Default Web Site'<br/>Physical Path: C:\inetpub\wwwroot"]
    B --> D["Site: 'MyApp'<br/>Physical Path: C:\inetpub\wwwroot\myapp"]
    D --> E["web.config<br/>(per-app overrides)"]
    C --> F["Application Pool<br/>(isolated worker process w3wp.exe)"]
    D --> F2["Application Pool<br/>(its own w3wp.exe)"]
```

## 4. Key Concept: Application Pools

Every site/app runs inside an **Application Pool** — an isolated worker process (`w3wp.exe`). This means one crashing app doesn't take down others on the same server.

Each pool has its own:
- **.NET CLR version** (or "No Managed Code" for static/PHP sites)
- **Pipeline mode** — Integrated (modern, default) vs Classic (legacy compatibility)
- **Identity** — which Windows account the worker process runs as
- **Recycling settings** — auto-restart on schedule or memory threshold

## 5. Deploying a Site — Step by Step (IIS Manager GUI)

1. **Copy your app files** to a folder, e.g.:
   ```
   C:\inetpub\wwwroot\myapp\
   ```

2. **Open IIS Manager** (`inetmgr` from Run dialog).

3. **Create an Application Pool** (right-click "Application Pools" → Add):
   - Name: `MyAppPool`
   - .NET CLR Version: match your app (e.g. "No Managed Code" for ASP.NET Core, since Kestrel handles that)

4. **Add a Website** (right-click "Sites" → Add Website):
   - Site name: `MyApp`
   - Application Pool: `MyAppPool`
   - Physical path: `C:\inetpub\wwwroot\myapp`
   - Binding: Type `http`, Port `80`, Host name `myapp.example.com` (or leave blank for IP-based)

5. **Set folder permissions** — grant the `IIS_IUSRS` group read access:
   ```powershell
   icacls "C:\inetpub\wwwroot\myapp" /grant "IIS_IUSRS:(OI)(CI)RX"
   ```

6. **Browse to test:** `http://myapp.example.com` (or `http://localhost` if bound to that host header on your dev box).

### Deploying an existing site as a sub-application (not a separate site)

Right-click an existing site → **Add Application** → set an alias (e.g. `/api`) and physical path — this nests it under the parent site instead of creating a new binding.

## 6. `web.config` — Per-App Configuration

Sits in the application's root folder; controls routing, custom errors, static content, and (for ASP.NET Core) the reverse-proxy handoff to Kestrel:

```xml
<configuration>
  <system.webServer>
    <defaultDocument>
      <files>
        <clear />
        <add value="index.html" />
      </files>
    </defaultDocument>

    <!-- ASP.NET Core: forward requests to Kestrel -->
    <aspNetCore processPath="dotnet"
                arguments=".\MyApp.dll"
                stdoutLogEnabled="false"
                hostingModel="InProcess" />
  </system.webServer>
</configuration>
```

## 7. Adding SSL/TLS (HTTPS Binding)

1. **Get a certificate onto the server:**
   - Import a purchased/existing `.pfx` via IIS Manager → Server Certificates → **Import**, or
   - Generate a CSR via IIS Manager → Server Certificates → **Create Certificate Request**, submit it to a CA, then complete the request with the returned cert.
2. **Bind it to the site:**
   - Site → **Bindings** → **Add** → Type: `https`, Port `443`, select the certificate from the dropdown.
3. **(Optional) Force HTTPS redirect** — add a URL Rewrite rule in `web.config`:
   ```xml
   <rewrite>
     <rules>
       <rule name="HTTP to HTTPS" stopProcessing="true">
         <match url="(.*)" />
         <conditions>
           <add input="{HTTPS}" pattern="off" />
         </conditions>
         <action type="Redirect" url="https://{HTTP_HOST}/{R:1}" redirectType="Permanent" />
       </rule>
     </rules>
   </rewrite>
   ```
   (Requires the **URL Rewrite** module, a free separate install from Microsoft.)

## 8. Essential Commands

| Task | Command |
|---|---|
| Restart all of IIS | `iisreset` |
| Stop IIS | `iisreset /stop` |
| Start IIS | `iisreset /start` |
| List sites (command line) | `%windir%\system32\inetsrv\appcmd.exe list sites` |
| List app pools | `%windir%\system32\inetsrv\appcmd.exe list apppools` |
| Recycle an app pool | `%windir%\system32\inetsrv\appcmd.exe recycle apppool /apppool.name:"MyAppPool"` |
| View site bindings | `%windir%\system32\inetsrv\appcmd.exe list site "MyApp"` |

## 9. Common Gotchas

- **403.14 "Forbidden" on a static site** → no default document configured and directory browsing is off; add `index.html` under Default Document, or enable Directory Browsing.
- **500.19 error referencing `web.config`** → usually a locked/unsupported section, or the **URL Rewrite module** isn't installed on this server even though `web.config` references it.
- **App pool "stopped" automatically** → check Event Viewer → Windows Logs → Application for the crash reason; a repeatedly crashing app auto-stops its pool (Rapid-Fail Protection).
- **502.5 Process Failure (ASP.NET Core)** → the **Hosting Bundle** isn't installed, or `processPath`/`arguments` in `web.config` point to the wrong DLL.
- **File lock / can't overwrite DLL during deploy** → stop the Application Pool before copying new files, then start it again:
  ```powershell
  Stop-WebAppPool -Name "MyAppPool"
  # copy files
  Start-WebAppPool -Name "MyAppPool"
  ```

---
⬅ [Back: Tomcat](./09-tomcat-configuration.md) &nbsp;|&nbsp; [Index](./README.md) &nbsp;|&nbsp; Next: [Deployment Paths Cheat Sheet →](./11-deployment-paths-cheatsheet.md)
