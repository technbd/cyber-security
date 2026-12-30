## Nginx-WAF (Nginx Web Application Firewall):

Nginx-WAF refers to using Nginx as a Web Application Firewall (WAF) to protect web applications and APIs from malicious HTTP/HTTPS traffic.

Nginx itself is primarily a web server and reverse proxy. To provide WAF functionality, it needs additional security modules or integrations, such as:
- **ModSecurity** – Open-source Web Application Firewall engine.
- **OWASP Core Rule Set (CRS)** – Predefined rules to detect common web attacks.
- **NAXSI** – Nginx Anti XSS & SQL Injection.
- **OpenResty + Lua** – Custom application-layer security controls.




### Basic Architecture: 

```

                   Internet
                      |
                      |
                 HTTP / HTTPS
                      |
                      v
              +---------------+
              |   Nginx-WAF   |
              |               |
              | ModSecurity   |
              | OWASP CRS     |
              | Rate Limiting |
              | IP Filtering  |
              +---------------+
                      |
               Allowed Traffic
                      |
                      v
              +---------------+
              | Reverse Proxy |
              +---------------+
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       App-01      App-02      App-03
       WildFly     Apache      Tomcat

```




### Main security features:

| Security feature |	Description |
| ---------------- |	----------- |
| SQL Injection	| Detects SQL injection attempts | 
| XSS Protection	| Detects cross-site scripting | 
| LFI/RFI	| Detects local/remote file inclusion | 
| RCE Protection	| Detects suspicious command execution |
| HTTP Protocol Validation	| Blocks malformed HTTP requests | 
| Rate Limiting	| Controls excessive requests |
| IP Filtering	| Blocks or allows specific IPs |
| Bot Protection	| Helps identify automated malicious traffic | 
| Request Body Inspection	| Inspects POST/PUT request content |
| Virtual Patching	| Blocks known vulnerabilities without modifying application code |




### Nginx-WAF vs other WAF:

| Feature |	Nginx + ModSecurity |	BunkerWeb	| Cloudflare WAF | 
| ------- |	------------------- |	---------	| -------------- | 
| Deployment | 	Self-hosted	| Self-hosted	| Cloud |
| ModSecurity |	Yes |	Yes |	No |
| OWASP CRS	| Yes	| Yes	| Managed rules |
| Reverse Proxy	| Yes |	Yes |	Yes |
| Rate Limiting |	Yes |	Yes |	Yes |
| Docker Support |	Yes |	Yes |	N/A | 
| Centralized Management	| Manual	| Web UI	| Web UI |
| Open Source |	Yes |	Yes |	No |




### Nginx-WAF vs BunkerWeb:

| Feature |	Nginx + ModSecurity |	BunkerWeb |
| ------- |	------------------- |	--------- |
| WAF engine |	ModSecurity	| Uses integrated WAF capabilities |
| OWASP CRS	| Yes	| Yes |
| Web management UI	| No built-in UI	| Yes, with BunkerWeb UI |
| Configuration	| Mostly manual | 	UI and configuration files |
| Multiple websites |	Yes	| Yes |
| Reverse proxy	| Yes	| Yes |
| SSL management	| Manual/configuration	| Integrated management | 





---
---



## Nginx-WAF installation: 



### Step-1: Install packages: 


```bash 
sudo apt update

sudo apt install -y nginx libnginx-mod-http-modsecurity modsecurity-crs
```


### Step-2: Enable ModSecurity:

Edit the file on `/etc/nginx/modsecurity.conf`:

```conf
## /etc/nginx/modsecurity.conf

SecRuleEngine DetectionOnly
SecRequestBodyAccess On
SecResponseBodyAccess On
```


_Check your configuration:_
```
grep -E 'SecAuditEngine|SecAuditLog|SecAuditLogParts' /etc/nginx/modsecurity.conf
```




### Step-3: Configure OWASP CRS:

Check and configure the CRS include file according to the installed package's configuration.

```bash
ls -l /usr/share/modsecurity-crs/
```



### Step-4: Enable ModSecurity in Nginx:

Ensure `/etc/nginx/modsecurity_includes.conf` exists and contains the ModSecurity engine configuration and OWASP CRS includes before enabling the virtual host.


Inside your Nginx server block:

```conf
## /etc/nginx/conf.d/vhost.conf 

server {
    listen 80;
    server_name app.example.com;

    # Enable ModSecurity WAF
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity_includes.conf;

    location / {
        proxy_pass http://10.1.1.40:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```



```bash
nginx -T | grep -i modsecurity

nginx -t
systemctl restart nginx
```


### Step-5: Enable blocking mode:

After testing and tuning legitimate application traffic, change:

```conf

SecRuleEngine On
```

> Start with DetectionOnly to avoid blocking legitimate requests.





### Step-6: Test 



_Monitor live ModSecurity attacks:_
```
tail -f /var/log/nginx/modsec_audit.log
```



_Search for important attack indicators:_
```
grep -Ei \
'SQL Injection|XSS|Remote Command|Local File Inclusion|Inbound Anomaly|denied' \
/var/log/nginx/modsec_audit.log 
```



_Check ModSecurity-related errors:_
```
grep -i modsecurity /var/log/nginx/error.log
```




_Search for blocked requests:_
```
grep -Ei '403|406|444' /var/log/nginx/access.log
```



**In simple words:**
- Nginx + ModSecurity = Build and configure your own WAF.
- BunkerWeb = Nginx-based WAF platform with additional security features and centralized web management.



---
---





### Ref:
- [ModSecurity](https://github.com/owasp-modsecurity/ModSecurity)
- [OWASP CRS](https://github.com/coreruleset/coreruleset)
- [NAXSI](https://github.com/wargio/naxsi)
- [ModSecurity-nginx](https://github.com/owasp-modsecurity/ModSecurity-nginx)

