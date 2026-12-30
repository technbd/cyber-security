## CrowdSec:

CrowdSec is an open-source, **community-driven cybersecurity platform** that helps detect and block malicious activity across systems and applications. It blends **behavior-based threat detection** with **crowdsourced threat intelligence (CTI)** so users benefit from shared attack data in real time.


### Core Concepts:

#### 1. Behavior-Based Detection Engine:

At its core is a lightweight security engine that monitors logs (e.g., SSH, web server logs) and HTTP requests to identify suspicious behaviour patterns such as:
- Brute-force login attempts
- Port scans
- Web scraping
- Other abnormal access patterns


#### 2. Crowdsourced Threat Intelligence:

What makes CrowdSec unique is its community approach: when an attack is detected and validated, the offending IP signature can be anonymously shared with the CrowdSec network. All participating users then receive and can preemptively block those threats, creating a global shared defense network.

This collaborative intelligence effectively builds a global IP reputation database that strengthens as more systems join.


#### 3. Remediation & Bouncers

CrowdSec doesn’t just detect threats — it also remediates them using components called bouncers. These enforce decisions locally by integrating with:

- Firewalls (e.g., iptables, nftables)
- Web servers (NGINX, Traefik)
- Proxies or cloud services
- WAF-like behaviour for applications

This allows blocking of malicious IPs, throttling, captcha challenges, and more — depending on your bouncer setup.


### Architecture & Components:

#### 1. Security Engine:
- Runs locally on your system
- Collects and parses logs
- Detects threats based on scenarios
- Makes decisions about blocking or alerting



#### 2. CrowdSec Console (Optional):
- Centralized dashboard for managing multiple engines
- Provides visual insights and threat analytics



#### 3. Bouncers:
- Enforcement modules that implement decisions made by the engine
- Can operate at infrastructure or application levels




### Use Cases: 
- Protecting exposed servers (SSH, HTTP/S)
- Mitigating DDoS & brute-force attacks
- Adding threat intelligence to firewalls & proxies
- Enhancing SIEM/CTI frameworks with crowd-sourced data
- SecOps automation for network defense




---
---


## Install CrowdSec:


### Prerequisites:

- Rocky Linux 8 or 9
- `root` or `sudo` access
- Internet connectivity
- Logs to protect (SSH, NGINX, Apache, etc.)


### Environments:
- CrowdSec Server IP: 100.1.1.40
- Attacker IP: 100.1.1.190




### Step-1: Add CrowdSec Repository: 

```
dnf install -y wget curl dnf-utils 
```


_Add the CrowdSec Repository and to recommended way to install:_
```
curl -s https://install.crowdsec.net | sudo sh
```




### Step-2: Install CrowdSec Engine (CrowdSec Agent): 

```
dnf repolist | grep crowdsec

dnf list crowdsec
apt list crowdsec
```


```
dnf install -y crowdsec


apt-cache policy crowdsec
apt install -y crowdsec
```



_Start & enable service:_
```
systemctl enable crowdsec
systemctl start crowdsec
systemctl status crowdsec
```



_Verify Installation:_
```
crowdsec -version
```


```
cscli version
```


_Check metrics:_
```
cscli metrics
```



### Step-3: Install Remediation Component (Bouncer):

```
dnf install -y crowdsec-firewall-bouncer-iptables

apt install -y crowdsec-firewall-bouncer-iptables
```


```
systemctl enable crowdsec-firewall-bouncer
systemctl start crowdsec-firewall-bouncer
systemctl status crowdsec-firewall-bouncer
```




_Check bouncer is connected:_
```
cscli bouncers list


─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 Name                            IP Address  Valid  Last API pull         Type                       Version                                                               Auth Type
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 cs-firewall-bouncer-1767466881  127.0.0.1   ✔️     2026-01-03T20:49:47Z  crowdsec-firewall-bouncer  v0.0.34-rpm-pragmatic-amd64-4144555453620958398aee64253dfd90bbc1f698  api-key
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
```





### Step-4: Add Additional Parsers or Collections:

```
cscli collections list


### Output: 
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 COLLECTIONS
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 Name                                 📦 Status    Version  Local Path
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 crowdsecurity/auditd                 ✔️  enabled  0.6      /etc/crowdsec/collections/auditd.yaml
 crowdsecurity/base-http-scenarios    ✔️  enabled  1.2      /etc/crowdsec/collections/base-http-scenarios.yaml
 crowdsecurity/caddy                  ✔️  enabled  0.1      /etc/crowdsec/collections/caddy.yaml
 crowdsecurity/http-cve               ✔️  enabled  2.9      /etc/crowdsec/collections/http-cve.yaml
 crowdsecurity/linux                  ✔️  enabled  0.3      /etc/crowdsec/collections/linux.yaml
 crowdsecurity/sshd                   ✔️  enabled  0.7      /etc/crowdsec/collections/sshd.yaml
 crowdsecurity/whitelist-good-actors  ✔️  enabled  0.2      /etc/crowdsec/collections/whitelist-good-actors.yaml
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
```


_Install useful defaults:_
```
cscli collections install crowdsecurity/linux
cscli collections install crowdsecurity/sshd
```


```
systemctl restart crowdsec
```




### Step-5: Protect Web Servers (Optional) 

#### For NGINX:

```
cscli collections install crowdsecurity/nginx
systemctl reload crowdsec
```


#### For Httpd/Apache:

```
cscli collections install crowdsecurity/apache2
systemctl reload crowdsec
```



```
cscli collections list


### Output: 

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 COLLECTIONS
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 Name                                 📦 Status    Version  Local Path
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 crowdsecurity/apache2                ✔️  enabled  0.1      /etc/crowdsec/collections/apache2.yaml
 crowdsecurity/auditd                 ✔️  enabled  0.6      /etc/crowdsec/collections/auditd.yaml
 crowdsecurity/base-http-scenarios    ✔️  enabled  1.2      /etc/crowdsec/collections/base-http-scenarios.yaml
 crowdsecurity/caddy                  ✔️  enabled  0.1      /etc/crowdsec/collections/caddy.yaml
 crowdsecurity/http-cve               ✔️  enabled  2.9      /etc/crowdsec/collections/http-cve.yaml
 crowdsecurity/linux                  ✔️  enabled  0.3      /etc/crowdsec/collections/linux.yaml
 crowdsecurity/nginx                  ✔️  enabled  0.2      /etc/crowdsec/collections/nginx.yaml
 crowdsecurity/sshd                   ✔️  enabled  0.7      /etc/crowdsec/collections/sshd.yaml
 crowdsecurity/whitelist-good-actors  ✔️  enabled  0.2      /etc/crowdsec/collections/whitelist-good-actors.yaml
─────────────────────────────────────────────────────────────────────────────────────────────────────────────────
```



### Step-6: Check Active Decisions:

```
cscli decisions list
```


_For Manual ban:_
```
cscli decisions add --ip 100.1.1.190 --type ban --duration 5m
```



```
cscli decisions delete --id <id_num>
cscli decisions delete --ip <ip_address>
```


```
cscli alerts delete --id <id_num>
```



### Step-7: Check Log Acquisition:

```
cscli acquis list
```



### Step-8: Register with CrowdSec Console (Optional but Recommended)

```
cscli console enroll <YOUR-ENROLL-KEY>
```



---
---




### Whitelists IP:

- This is a global whitelist used by CrowdSec before detection and banning.
- CrowdSec completely ignores attacks from these ranges.
- Whitelist IPv6 localhost only


```
cat /etc/crowdsec/parsers/s02-enrich/whitelists.yaml


name: crowdsecurity/whitelists
description: "Whitelist events from private ipv4 addresses"
whitelist:
  reason: "private ipv4/ipv6 ip/ranges"
  ip:
    - "::1"
  cidr:
    - "127.0.0.0/8"
    - "192.168.0.0/16"
    - "10.0.0.0/8"
    - "172.16.0.0/12"
  # expression:
  #   - "'foo.com' in evt.Meta.source_ip.reverse"
```



---
---



## Test CrowdSec: 

### Simulate SSH brute force:


_From Attacker machine (100.1.1.190):_
```
for i in {1..15}; do ssh fakeuser@100.1.1.40; done
```


_Then check:_
```
cscli alerts list

╭────┬────────────────┬──────────────────────┬─────────┬───────────┬───────────┬──────────────────────╮
│ ID │      value     │        reason        │ country │     as    │ decisions │      created_at      │
├────┼────────────────┼──────────────────────┼─────────┼───────────┼───────────┼──────────────────────┤
│ 5  │ Ip:100.1.1.190 │ crowdsecurity/ssh-bf │ US      │ 701 UUNET │ ban:1     │ 2026-01-03T22:15:37Z │
╰────┴────────────────┴──────────────────────┴─────────┴───────────┴───────────┴──────────────────────╯
```


```
cscli decisions list 

╭───────┬──────────┬────────────────┬──────────────────────┬────────┬─────────┬───────────┬────────┬────────────┬──────────╮
│   ID  │  Source  │   Scope:Value  │        Reason        │ Action │ Country │     AS    │ Events │ expiration │ Alert ID │
├───────┼──────────┼────────────────┼──────────────────────┼────────┼─────────┼───────────┼────────┼────────────┼──────────┤
│ 30003 │ crowdsec │ Ip:100.1.1.190 │ crowdsecurity/ssh-bf │ ban    │ US      │ 701 UUNET │ 7      │ 3h59m31s   │ 5        │
╰───────┴──────────┴────────────────┴──────────────────────┴────────┴─────────┴───────────┴────────┴────────────┴──────────╯
```




### Test Web Attack:


```
wapiti -u http://100.1.1.40/
wapiti -u http://100.1.1.40/ --level 2 --scan-force
```



### Useful Commands:

```
cscli hub update

cscli metrics
cscli metrics | grep whitelist

cscli metrics show engine
cscli metrics show acquisition

cscli scenarios list
cscli scenarios list | grep ssh
```







### Ref:
- [Installation Linux](https://doc.crowdsec.net/u/getting_started/installation/linux/)
- [github.com | crowdsec](https://github.com/crowdsecurity/crowdsec)
- [CrowdSec Security Engine Setup Health-Check](https://docs.crowdsec.net/u/getting_started/health_check)






