## BunkerWeb - Open-Source Web Application Firewall (WAF):

**BunkerWeb is a next-generation, open-source Web Application Firewall (WAF)** designed to protect web applications and APIs from common web-based attacks.

As a full-featured web server (based on NGINX under the hood), it protects your web services to make them "secure by default." BunkerWeb integrates seamlessly into your existing environments (Linux, Docker, Swarm, Kubernetes, …) as a reverse proxy and is fully configurable (don't panic, there is an awesome web UI if you don't like the CLI) to meet your specific use cases. In other words, cybersecurity is no longer a hassle.

It works as a reverse proxy in front of your web applications, inspecting incoming HTTP/HTTPS traffic and blocking malicious requests before they reach your application servers.





### Key Features:

- WAF :	Protects against common web attacks
- Reverse Proxy :	Routes traffic to backend applications
- OWASP CRS :	Integrates with OWASP Core Rule Set
- Rate Limiting :	Restricts excessive requests
- Bot Protection :	Helps block malicious bots
- IP Blocking :	Blocks unwanted IP addresses
- GeoIP :	Country-based traffic restrictions
- HTTPS :	SSL/TLS termination
- Anti-DDoS :	Provides application-layer protections
- Security Headers :	Adds HTTP security headers
- Logging :	Records requests and security events




### Architecture:

![alt text](../assets/01.png)




### Technical Comparison:
| WAF	        | Open Source |	Web UI |	Deployment	| Best use |
| ----------	| ----------- |	------ |	--------	| -------- |
| BunkerWeb	    | Yes |	Yes	   | Docker/Linux/K8s |	All-in-one WAF |
| SafeLine	    | Yes |	Yes	   | Docker	| Easy self-hosted WAF |
| Coraza	    | Yes |	No bundled UI   |	Proxy/library |	Modern WAF engine |
| ModSecurity	| Yes |	No bundled UI   |	Apache/NGINX  |	Traditional WAF |
| NAXSI	        | Yes |	No	   | NGINX	| Lightweight NGINX WAF |
| open-appsec	| Yes |	Management options |	NGINX/K8s |	ML-oriented WAF |
| F5 WAF for NGINX | Commercial |	-	    | -	| Enterprise application protection |
| Cloudflare	| Commercial |	Yes	    | Cloud	| Edge protection |
| AWS WAF	    | Commercial |	Yes	    | AWS	| AWS applications |


> **Note**: Coraza and ModSecurity are WAF engines, whereas BunkerWeb and SafeLine provide more complete gateway solutions.



---
---


## BunkerWeb Setup: 


### Network requirements:

**Important architecture decision:** The WAF must be the only publicly reachable HTTP/HTTPS entry point. HAProxy should accept web traffic only from the BunkerWeb server. Do not expose the HAProxy management interface or backend application ports publicly.


1. IPs: 

| Component |	IP address	| Port	| Role |
| --------- |	---------	| ----	| ---- |
| BunkerWeb	| 10.1.1.32 |	80/443 |	Public WAF |
| HAProxy	| 10.1.1.40 |	8080 |	Internal reverse proxy |
| WildFly/App	| 10.1.1.40 | 8888/9090 |	Application |
| PostgreSQL | 10.1.1.32 |	5432	| Database |

2. ports:
- TCP 80	(HTTP)
- TCP 443	(HTTPS)
- UDP 443	(Optional HTTP/3)
- TCP 7000	(Management)



### For Linux:

Supported Linux distributions for BunkerWeb (amd64/x86_64 and arm64/aarch64 architectures) include:

- Debian 12 "Bookworm"
- Debian 13 "Trixie"
- Ubuntu 22.04 "Jammy"
- Ubuntu 24.04 "Noble"
- Ubuntu 26.04 "Resolute Raccoon"
- Red Hat Enterprise Linux (RHEL), CentOS, Rocky Linux and AlmaLinux 8, 9 and 10


### Easy Installation Script:

_Easy Install script to set up BunkerWeb on supported Linux:_
```bash 
# Download the script and its checksum
curl -fsSL -O https://github.com/bunkerity/bunkerweb/releases/download/v1.6.19/install-bunkerweb.sh

curl -fsSL -O https://github.com/bunkerity/bunkerweb/releases/download/v1.6.19/install-bunkerweb.sh.sha256

# Verify the checksum
sha256sum -c install-bunkerweb.sh.sha256

# If the check is successful, run the script
chmod +x install-bunkerweb.sh
sudo ./install-bunkerweb.sh
```


> [!Security Notice]  
> Always verify the integrity of the installation script before running it.  
> Download the checksum file and use a tool like `sha256sum` to confirm the script has not been altered or tampered with.  
> If the checksum verification fails, **do not execute the script** - it may be unsafe.



_Choose the following during the interactive installation:_
- Deployment Platform: Linux
- Installation type:	Full Stack (default)
- BunkerWeb:	Yes
- Scheduler:	Yes
- Web UI:	Yes
- Setup wizard:	Enable initially
- CrowdSec:	Optional
- Redis:	Optional




_Outpurt:_
```
=========================================
       BunkerWeb Easy Install Script
=========================================

[INFO] Detected OS: Ubuntu 24.04
[INFO] Fetching gum 2.0.2 (Linux_x86_64) from GitHub releases...

[STEP] Deployment Platform


▸ 🚀 Deployment Platform
Choose how BunkerWeb will run on this host.
How do you want to deploy BunkerWeb?
❯ Linux — install BunkerWeb as host packages (systemd services)
  Docker — generate a docker-compose stack and run containers


[STEP] Configuration Options


▸ 📦 Installation Type
Choose the type of installation based on your needs.
Choose the type of installation based on your needs:
❯ Full Stack (default) — BunkerWeb + Scheduler + UI
  Manager — Scheduler and UI to manage remote workers
  Worker — only the BunkerWeb instance, managed remotely
  Scheduler only
  Web UI only
  API service only


▸ 🔍 DNS Resolvers Configuration
Default: 86.54.11.100 86.54.11.200 1.1.1.1 1.0.0.1 (DNS4EU and Cloudflare)
Select the DNS providers BunkerWeb resolves names with: (x toggles, enter confirms)
  ✓ DNS4EU (European public resolver)
  • Quad9 (does not serve users in France)
  ✓ Cloudflare
  • Google
❯ • Custom (enter your own resolver IPs)



▸ 🔒 Internal API HTTPS Communication
Scheduler/manager can talk to workers over HTTPS instead of HTTP. Default: HTTP.
 Enable HTTPS for internal API communication?

    ✓ Yes        No


▸ 🌐 Web UI Exposure
╭────────────────────────────────────────────────────────────────────────────╮
│ Behind BunkerWeb (recommended): the UI is reverse-proxied through the      │
│ WAF on ports 80/443, inherits its protections + TLS, and the setup wizard  │
│ runs at https://<your-domain>/setup.                                       │
│ Direct: the UI listens on its own port 7000, bypassing BunkerWeb — the     │
│ wizard is disabled, an admin user is created now, and you reach the UI on  │
│ its own IP:7000. Use only on a trusted/firewalled network, with HTTPS.     │
╰────────────────────────────────────────────────────────────────────────────╯

 🌐 Place the Web UI behind BunkerWeb (reverse-proxied)?

    ✓ Yes        No


 🧙 Enable the setup wizard?

    ✓ Yes        No



▸ 👤 Web UI Admin User
╭────────────────────────────────────────────────────────────────────────────╮
│ The setup wizard is enabled and will collect an admin user                 │
│ on first boot of the Web UI.                                               │
│                                                                            │
│ You can also pre-create the admin user here — doing so                     │
│ SKIPS the wizard's admin step and lands the credentials                    │
│ directly in /etc/bunkerweb/ui.env.                                         │
╰────────────────────────────────────────────────────────────────────────────╯

 👤 Pre-create the Web UI admin user now (skip the wizard's admin step)?

    ✓ Yes        No


Username (letters, digits, '.', '_', '-'; max 64 chars):
❯ admin


╭────────────────────────────────────────────────────────────────────────────╮
│ Password rules:                                                            │
│   • 8+ characters                                                          │
│   • at least one lowercase, one uppercase, one digit, one special          │
│ Leave empty to auto-generate a strong random password.                     │
╰────────────────────────────────────────────────────────────────────────────╯

   ▸ Web UI Admin Password: [******** (10 chars)]
   ▸ Web UI Admin Password (confirm): [******** (10 chars)]


▸ 🦙 CrowdSec Intrusion Prevention
╭────────────────────────────────────────────────────────────────────────────╮
│ CrowdSec is a community-powered, open-source intrusion prevention          │
│ engine that analyses logs in real time to detect, block, and share         │
│ intelligence on malicious IPs. It integrates with BunkerWeb for            │
│ automated threat remediation.                                              │
╰────────────────────────────────────────────────────────────────────────────╯

 🦙 Install and configure CrowdSec?

   ✓ Yes        No



 🧩 Enable the API service?

   ✓ Yes        No


▸ 🔌 API Listen Address
╭────────────────────────────────────────────────────────────────────────────╮
│ IPv4 the bunkerweb-api (FastAPI) service binds to.                         │
│   • 127.0.0.1            — local only (default; reach via SSH tunnel       │
│ or a BunkerWeb reverse_proxy)                                              │
│   • <primary IP> / 0.0.0.0 — expose directly (firewall the port if         │
│ you do)                                                                    │
╰────────────────────────────────────────────────────────────────────────────╯

IPv4 to bind the API to:
❯ 127.0.0.1

▸ 🔌 API Listen Port
   ▸ API Listen Port: [8877]


▸ 🛡️ CrowdSec Application Security (AppSec)
╭────────────────────────────────────────────────────────────────────────────╮
│ The CrowdSec Application Security Component (AppSec) adds advanced         │
│ application security, turning CrowdSec into a full WAF. Optional,          │
│ installs alongside CrowdSec, and integrates seamlessly with the engine.    │
╰────────────────────────────────────────────────────────────────────────────╯

 🛡️  Install and configure the AppSec Component?

   ✓ Yes        No



 ▸ Redis Integration: [Yes]

▸ 🗄️  Redis Instance
 Install Redis locally on this host?
 (Choose No to connect to an existing Redis server.)

   ✓ Yes        No


▸ 🔀 Server: Redis or Valkey
Both speak the same wire protocol — BunkerWeb works with either.
If the chosen package is missing from your distro repos, the installer will warn and fall back to the other one.
❯ redis  (widest distro coverage; default)
  valkey (open-source fork under the Linux Foundation)


🔑 Protect the local redis server with a password?

   ✓ Yes        No


 ▸ Redis Password: [******** (10 chars)]
   ▸ Redis Password (confirm): [******** (10 chars)]

▸ 🧠 Redis Memory Cap
Without a cap, Redis grows until the kernel OOM-kills it.
The installer will apply maxmemory-policy=volatile-lru — evicts the least-recently-used keys with TTL first, preserving permanent bans and active ses
  128 MB    — small/dev VMs (≤ 2 GB RAM)
❯ 256 MB    — recommended for most installs (4–8 GB)
  512 MB    — high-traffic / dedicated nodes (8 GB+)
  Custom    — enter your own value in MB
  Unlimited — keep distro defaults (NOT recommended)



▸ 🗄️  Database
BunkerWeb stores configuration, services and jobs in a database.
SQLite is safe for single-node trials but not recommended for HA or any setup with more than one BunkerWeb instance.
Pick "external" to plug BunkerWeb into a remote database you already operate.
  MariaDB (local, recommended)
❯ PostgreSQL (local)
  Connect to an existing external database
  Skip (keep SQLite or set DATABASE_URI manually later)


Database name (letters, digits, underscore; starts with letter or _):
❯ bw_db

Database user (letters, digits, underscore; starts with letter or _):
❯ bunkerweb


╭────────────────────────────────────────────────────────────────────────────╮
│ Database password rules:                                                   │
│   • 8+ characters                                                          │
│   • no quotes (' or ")                                                     │
│   • no backslash (\)                                                       │
│   • no backtick (`)                                                        │
│ Leave empty to auto-generate a strong random password (printed at          │
│ the end of install).                                                       │
╰────────────────────────────────────────────────────────────────────────────╯

🔑 Enter password (or leave empty to auto-generate):
❯ •••••••••



╭────────────────────────────────────────────────────────────────────────────╮
│ Configuration Summary                                                      │
│ ── Core ──────────────────────────────────────────────────────────────     │
│   BunkerWeb version ......... 1.6.19                                       │
│   Installation type ......... Full Stack                                   │
│   Operating system .......... ubuntu 24.04                                 │
│   Architecture .............. x86_64                                       │
│   NGINX version ............. 1.30.8-1~noble                               │
│                                                                            │
│ ── Networking ────────────────────────────────────────────────────────     │
│   DNS resolvers ............. 86.54.11.100 86.54.11.200 1.1.1.1 1.0.0.1    │
│   Internal Lua API HTTPS .... Enabled                                      │
│                                                                            │
│ ── Services ──────────────────────────────────────────────────────────     │
│   Setup wizard .............. Enabled                                      │
│   FastAPI service ........... Enabled (port 8888)                          │
│                                                                            │
│ ── Security ──────────────────────────────────────────────────────────     │
│   CrowdSec .................. Will install (with AppSec)                   │
│                                                                            │
│ ── Storage ───────────────────────────────────────────────────────────     │
│   Database .................. PostgreSQL (local, db=bw_db, user=bunkerweb) │
│   Redis ..................... Local, default config                        │
│   Redis password ............ Set (provided)                               │
│   Memory cap ................ 256 MB (volatile-lru)                        │
│                                                                            │
│ ── Web UI ────────────────────────────────────────────────────────────     │
│   Admin user ................ Will be created (admin)                      │
│   Exposure .................. Behind BunkerWeb (reverse-proxied)           │
│   API listen ................ 127.0.0.1:8877                               │
╰────────────────────────────────────────────────────────────────────────────╯


[INFO] Installing BunkerWeb 1.6.19

 Install BunkerWeb 1.6.19 (type: full) with the chosen configuration?

   ✓ Install        Cancel



...
...

Configuration:
  - Main config: /etc/bunkerweb/variables.env
  - UI config: /etc/bunkerweb/ui.env
  - Scheduler config: /etc/bunkerweb/scheduler.env
  - API config: /etc/bunkerweb/api.env
  - Logs: /var/log/bunkerweb/

Next steps:
  1. Access the setup wizard at: https://10.1.1.32/setup
  2. Follow the configuration wizard to complete setup

📝 Setup wizard information:
  • The wizard guides you through initial configuration
  • Configure your first protected service
  • Set up SSL/TLS certificates automatically
  • Access the management UI after completion

  ℹ️  These URLs use 10.1.1.32. If clients reach this server through another address (NAT, several interfaces),
     use that one, or rerun the installer with --server-ip <address>.

💾 Database (auto-installed):
  Engine:   PostgreSQL
  Host:     127.0.0.1:5432
  Database: bw_db
  User:     bunkerweb
  Password: (the value you provided)
  DSN:      written to /etc/bunkerweb/variables.env

👤 Web UI admin user:
  Username: admin
  Password: (the value you provided)

🔑 redis REQUIREPASS:
  Password: (the value you provided)
  Stored in the redis config and in /etc/bunkerweb/variables.env.
  ⚠️  Restrict port 6379 to your worker subnet.
       Example (ufw): sudo ufw allow from 10.0.0.0/24 to any port 6379

📚 Resources:
  • Documentation: https://docs.bunkerweb.io/1.6/
  • Community support: https://discord.bunkerity.com
  • Commercial support: https://panel.bunkerweb.io/store/support
=========================================

```



### Configure BunkerWeb:

_For single Service edit file on `/etc/bunkerweb/variables.env`:_
```conf
## /etc/bunkerweb/variables.env

HTTP_PORT=80
HTTPS_PORT=443

MULTISITE=yes
SERVER_NAME=app.example.com

USE_REVERSE_PROXY=yes
REVERSE_PROXY_URL=/
REVERSE_PROXY_HOST=http://10.1.1.40:8080
```



Or, 
```conf
## /etc/bunkerweb/variables.env

MULTISITE=yes
SERVER_NAME=app.example.com app1.example.com app2.example.com

# app.example.com
app.example.com_USE_REVERSE_PROXY=yes
app.example.com_REVERSE_PROXY_URL=/
app.example.com_REVERSE_PROXY_HOST=http://10.1.1.40:8080

# app1.example.com
app1.example.com_USE_REVERSE_PROXY=yes
app1.example.com_REVERSE_PROXY_URL=/
app1.example.com_REVERSE_PROXY_HOST=http://10.1.1.40:8080

# app2.example.com
app2.example.com_USE_REVERSE_PROXY=yes
app2.example.com_REVERSE_PROXY_URL=/
app2.example.com_REVERSE_PROXY_HOST=http://10.1.1.40:8080

```


_Multi-services with SNI:_
```conf
## /etc/bunkerweb/variables.env

# Service 1
SERVICE_NAME: app1.example.com 
SERVER_NAME: app1.example.com 
REVERSE_PROXY_HOST: http://10.1.1.40:8080
REVERSE_PROXY_PORT: 443
REVERSE_PROXY_SSL_SNI: yes
REVERSE_PROXY_SSL_SNI_NAME: app1.example.com 

# Service 2
SERVICE_NAME: app2.example.com
SERVER_NAME: app2.example.com
REVERSE_PROXY_HOST: http://10.1.1.40:8080
REVERSE_PROXY_PORT: 443
REVERSE_PROXY_SSL_SNI: yes
REVERSE_PROXY_SSL_SNI_NAME: app2.example.com
```





_Check systemd services:_
```bash
systemctl restart bunkerweb
systemctl restart bunkerweb-scheduler
systemctl restart bunkerweb-ui


systemctl status bunkerweb
systemctl status bunkerweb-scheduler
systemctl status bunkerweb-ui

systemctl status crowdsec
```



### Access the setup wizard:

- User: admin 
- Password: Admin@#123


```
https://10.1.1.32/setup
```



### Integrate with existing HAProxy:

Currently, your HAProxy handles public HTTPS traffic. We need to change the traffic flow:


#### Before:

```
Internet
   |
   v
HAProxy :443
   |
   v
WildFly / Tomcat
```


#### After:

```
Internet
   |
   v
BunkerWeb :443
   |
   v
HAProxy :8080
   |
   v
WildFly / Tomcat
```


_Configure HAProxy:_
```
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.backup
```


```conf
## haproxy.cfg

frontend fe_bunkerweb
    bind 10.1.1.40:8080
#    bind *:443 ssl crt /etc/haproxy/certs/certs.pem
    mode http
    option httplog

    # Accept traffic only from BunkerWeb
    acl from_bunkerweb src 10.1.1.32    # 192.168.1.0/24 10.0.0.0/16 172.16.0.0/12
    http-request deny unless from_bunkerweb

    # Preserve original client information
    http-request set-header X-Forwarded-Proto https
    http-request set-header X-Forwarded-Port 443

    # Routing
    acl is_example hdr(host) -i example.com
    acl is_api hdr(host) -i api.example.com

    use_backend app_servers if is_example
    use_backend api_servers if is_api

backend app_servers
    mode http
    balance roundrobin

    option httpchk GET /
    http-check expect status 200

    server app01 10.1.1.40:8888 check

backend api_servers
    mode http
    balance roundrobin

    server api01 api-service:3000 check

```



```
haproxy -c -f /etc/haproxy/haproxy.cfg
```



```
systemctl restart haproxy
```


```
netstat -tlpn | grep haproxy
```


_Test, from the BunkerWeb server (10.1.1.32):_
```
curl -i http://10.1.1.40:8080/
```



### DNS configuration:

_DNS points to	BunkerWeb public IP:_
```
10.1.1.32	app.example.com
10.1.1.32	app1.example.com
10.1.1.32	app2.example.com
```







### Access your application:

_Once DNS and BunkerWeb TLS are configured, users access:_
```
curl -ik https://app.example.com

curl -v -H "Host: app.example.com" http://10.1.1.40:8080/

curl -ik --resolve app.example.com:443:10.1.1.32 https://app.example.com/
curl -ik --resolve app1.example.com:443:10.1.1.32 https://app1.example.com/
curl -ik --resolve app2.example.com:443:10.1.1.32 https://app2.example.com/
```



---
---




### For Docker: 

```bash 

```




### For All-In-One (AIO) Image:

```bash 

```






---
---




### Ref: 
- [Quickstart guide](https://docs.bunkerweb.io/1.6.19/quickstart-guide/)
- [Linux installation](https://docs.bunkerweb.io/1.6.19/integrations/?utm_campaign=self&utm_source=github#easy-installation-script)
- [Docker installation](https://docs.bunkerweb.io/1.6.19/integrations/?utm_campaign=self&utm_source=github#docker)



---
---



