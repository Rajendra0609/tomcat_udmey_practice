# Apache Tomcat — Real‑Time Admin + Interview Notes (README)

> This README consolidates **all topics from `tomcat.txt`** and fills the missing pieces to make it **production-ready** and **interview-ready**.

---

## Table of Contents

1. [What is Tomcat?](#what-is-tomcat)
2. [Key Terms (CATALINA_HOME vs CATALINA_BASE)](#key-terms-catalina_home-vs-catalina_base)
3. [Install & Run (Linux / Ubuntu)](#install--run-linux--ubuntu)
4. [Important Ports (Quick Cheat Sheet)](#important-ports-quick-cheat-sheet)
5. [Deployments (WAR / exploded / context path)](#deployments-war--exploded--context-path)
6. [TLS/SSL (Self-signed + Production Notes)](#tlsssl-self-signed--production-notes)
7. [Virtual Hosting (Multiple domains on one Tomcat)](#virtual-hosting-multiple-domains-on-one-tomcat)
8. [Reverse Proxy / Load Balancing](#reverse-proxy--load-balancing)
   - [Apache + mod_jk (AJP)](#apache--mod_jk-ajp)
   - [Apache + mod_proxy (HTTP) — Modern approach](#apache--mod_proxy-http--modern-approach)
   - [Nginx as a Load Balancer](#nginx-as-a-load-balancer)
9. [Clustering & High Availability](#clustering--high-availability)
   - [Sticky Sessions](#sticky-sessions)
   - [Session Replication](#session-replication)
10. [JNDI (DB Connection Pooling)](#jndi-db-connection-pooling)
11. [Custom Error Pages](#custom-error-pages)
12. [Request Interception (Filters / Valves)](#request-interception-filters--valves)
13. [Realms (Basic Auth / LDAP / JDBC)](#realms-basic-auth--ldap--jdbc)
14. [Performance Tuning](#performance-tuning)
15. [Security Hardening Checklist](#security-hardening-checklist)
16. [Logs & Observability](#logs--observability)
17. [Common Issues & Fixes (Troubleshooting)](#common-issues--fixes-troubleshooting)
18. [Interview Q&A (Most Asked)](#interview-qa-most-asked)
19. [Hands-on Practice Tasks (Real-time)](#hands-on-practice-tasks-real-time)

---

## What is Tomcat?

Apache Tomcat is a Java application server that implements the **Servlet** and **JSP** specifications. In real environments, it commonly runs behind **Apache HTTPD** or **Nginx** for SSL termination, caching, and routing.

---

## Key Terms (CATALINA_HOME vs CATALINA_BASE)

- **CATALINA_HOME**: Tomcat *binary installation* (bin/, lib/)
- **CATALINA_BASE**: Instance-specific configuration and runtime files (conf/, logs/, webapps/, temp/, work/)

✅ **Real-time best practice**: Keep **one CATALINA_HOME** and create multiple **CATALINA_BASE** instances for multi-instance servers.

---

## Install & Run (Linux / Ubuntu)

### Option A — OS package (simple)
```bash
sudo apt update
sudo apt install tomcat9 -y   # or tomcat10 depending on repo
sudo systemctl status tomcat9
```

### Option B — Tarball (recommended for production control)
```bash
# 1) download and extract
sudo useradd -r -m -U -d /opt/tomcat -s /bin/false tomcat
sudo mkdir -p /opt/tomcat
sudo tar -xzf apache-tomcat-*.tar.gz -C /opt/tomcat --strip-components=1

# 2) permissions
sudo chown -R tomcat:tomcat /opt/tomcat

# 3) run
sudo -u tomcat /opt/tomcat/bin/startup.sh
```

---

## Important Ports (Quick Cheat Sheet)

| Purpose | Default | Where configured |
|---|---:|---|
| HTTP Connector | 8080 | `conf/server.xml` |
| Shutdown Port | 8005 | `conf/server.xml` |
| AJP Connector | 8009 | `conf/server.xml` |
| HTTPS Connector | 8443 (example) | `conf/server.xml` |
| Cluster receiver (example) | 4000+ | `conf/server.xml` |

---

## Deployments (WAR / exploded / context path)

### Deployment types
- **WAR**: drop `app.war` into `webapps/` (auto-explodes)
- **Exploded folder**: `webapps/app/` directory

### Context path
- `webapps/demoapp.war` → URL: `/demoapp`
- `webapps/ROOT.war` or `webapps/ROOT/` → URL: `/`

### Real-time tip
Disable `autoDeploy` in production (controlled deployments) and deploy through pipeline.

---

## TLS/SSL (Self-signed + Production Notes)

### 1) Create a self-signed keystore (JKS)
```bash
sudo keytool -genkeypair \
  -alias myKey \
  -keyalg RSA \
  -keysize 2048 \
  -validity 365 \
  -keystore /usr/binaries/mykeystore.jks
```

✅ Recommended file ownership/permissions:
```bash
sudo chown tomcat:tomcat /usr/binaries/mykeystore.jks
sudo chmod 600 /usr/binaries/mykeystore.jks

# verify
keytool -list -keystore /usr/binaries/mykeystore.jks
```

### 2) Configure HTTPS Connector in `conf/server.xml`
> Use **placeholders** and store secrets securely (Vault / env vars / systemd drop-ins). Do **NOT** hardcode passwords in git.

```xml
<Connector port="8443"
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="150"
           SSLEnabled="true"
           maxParameterCount="1000">
  <UpgradeProtocol className="org.apache.coyote.http2.Http2Protocol" />
  <SSLHostConfig>
    <Certificate
      certificateKeystoreFile="/usr/binaries/mykeystore.jks"
      certificateKeystorePassword="CHANGE_ME"
      certificateKeyAlias="myKey"
      certificateKeystoreType="JKS" />
  </SSLHostConfig>
</Connector>
```

### Production notes
- Prefer **TLS termination at Nginx/Apache** and keep Tomcat on internal network.
- Use valid CA certs (Let’s Encrypt / internal PKI).
- Restrict ciphers/protocols and enable HSTS at the proxy.

---

## Virtual Hosting (Multiple domains on one Tomcat)

### Concept
- **Dedicated hosting**: one physical server per customer
- **Virtual hosting**: multiple domains/apps share the same server resources

### Folder strategy (example)
```bash
cd /opt/tomcat
mkdir -p website1-webapps website2-webapps
mkdir -p website1-webapps/ROOT website2-webapps/ROOT
```

### Configure multiple `<Host>` entries in `conf/server.xml`
Inside `<Engine ...>` add:
```xml
<Host name="www.web1.com" appBase="website1-webapps" unpackWARs="true" autoDeploy="true" />
<Host name="www.web2.com" appBase="website2-webapps" unpackWARs="true" autoDeploy="true" />
```

### DNS requirement
Point each domain (`www.web1.com`, `www.web2.com`) to your server IP.

---

## Reverse Proxy / Load Balancing

### Why front Tomcat with Apache/Nginx?
- SSL termination
- Serve static content faster
- WAF / rate limiting / auth
- Centralized logging
- Load balancing & failover

---

## Apache + mod_jk (AJP)

### 1) Install (Ubuntu)
```bash
sudo apt update
sudo apt install apache2 libapache2-mod-jk -y
sudo a2enmod jk ssl
sudo systemctl restart apache2

apachectl -M | grep jk
```

### 2) Configure secure AJP Connector on Tomcat (`conf/server.xml`)
✅ Security: bind to localhost and use a secret.
```xml
<Connector
  protocol="org.apache.coyote.ajp.AjpNioProtocol"
  port="8009"
  address="127.0.0.1"
  secretRequired="true"
  secret="myajpsecret"
  maxThreads="200" />
```
Restart Tomcat:
```bash
sudo systemctl restart tomcat
```

### 3) `/etc/apache2/workers.properties`
```properties
worker.list=tomcat
worker.tomcat.type=ajp13
worker.tomcat.host=127.0.0.1
worker.tomcat.port=8009
worker.tomcat.secret=myajpsecret
```

### 4) `jk.conf`
File: `/etc/apache2/mods-available/jk.conf`
```apache
JkWorkersFile /etc/apache2/workers.properties
JkLogFile /var/log/apache2/mod_jk.log
JkLogLevel info
JkShmFile /var/log/apache2/jk.shm
```

### 5) VirtualHost mount
File: `/etc/apache2/sites-available/demoapp.conf`
```apache
<VirtualHost *:80>
  ServerName example.com
  JkMount /demoapp/* tomcat
  ErrorLog ${APACHE_LOG_DIR}/demoapp_error.log
  CustomLog ${APACHE_LOG_DIR}/demoapp_access.log combined
</VirtualHost>
```
Enable:
```bash
sudo a2ensite demoapp
sudo apachectl configtest
sudo systemctl reload apache2
```

### Load balancing with mod_jk (multiple nodes)
`workers.properties`:
```properties
worker.list=lb

worker.node1.type=ajp13
worker.node1.host=10.0.0.1
worker.node1.port=8009

worker.node2.type=ajp13
worker.node2.host=10.0.0.2
worker.node2.port=8009

worker.lb.type=lb
worker.lb.balance_workers=node1,node2
worker.lb.sticky_session=1
```
Apache mount:
```apache
JkMount /demoapp/* lb
```

---

## Apache + mod_proxy (HTTP) — Modern approach

For newer setups, `mod_proxy` (HTTP) is simpler and avoids AJP exposure.

```apache
ProxyPreserveHost On
ProxyPass        /demoapp  http://127.0.0.1:8080/demoapp
ProxyPassReverse /demoapp  http://127.0.0.1:8080/demoapp
```

---

## Nginx as a Load Balancer

Example upstream (HTTP):
```nginx
upstream tomcat_cluster {
  server 10.0.0.1:8080;
  server 10.0.0.2:8080;
}

server {
  listen 80;
  server_name example.com;

  location /demoapp/ {
    proxy_pass http://tomcat_cluster;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

For sticky sessions, use `ip_hash` or cookie-based stickiness (depends on modules/edition).

---

## Clustering & High Availability

### Goals
- **High availability**: failover/failback
- **Zero downtime**: rolling upgrades, patching, restarts

### Horizontal vs Vertical
- **Horizontal cluster**: multiple nodes (recommended)
- **Vertical scaling**: larger machine, more CPU/RAM

### Multi-instance on one host (lab setup)
- Copy Tomcat instance and change ports in each `server.xml` to avoid conflicts.
- Set unique `CATALINA_BASE` per instance.

---

## Sticky Sessions

Sticky sessions ensure a user continues to hit the same node after login.

### Tomcat side — set unique `jvmRoute`
In `conf/server.xml`:
```xml
<Engine name="Catalina" defaultHost="localhost" jvmRoute="node1">
```
Node2 → `node2`, Node3 → `node3`

### Proxy side
- mod_jk: `worker.lb.sticky_session=1`
- Nginx: `ip_hash` or cookie-based sticky

---

## Session Replication

### Enable Tomcat clustering (`<Cluster>`) inside `<Engine>`
```xml
<Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster">
  <Manager className="org.apache.catalina.ha.session.DeltaManager"
           expireSessionsOnShutdown="false"
           notifyListenersOnReplication="true" />

  <Channel className="org.apache.catalina.tribes.group.GroupChannel">
    <Membership className="org.apache.catalina.tribes.membership.McastService"
                address="228.0.0.4"
                port="45564"
                frequency="500"
                dropTime="3000" />

    <Receiver className="org.apache.catalina.tribes.transport.nio.NioReceiver"
              address="auto"
              port="4000"
              autoBind="100"
              selectorTimeout="5000"
              maxThreads="6" />
  </Channel>

  <Valve className="org.apache.catalina.ha.tcp.ReplicationValve" />

  <Deployer className="org.apache.catalina.ha.deploy.FarmWarDeployer"
            tempDir="/tmp/war-temp/"
            deployDir="/tmp/war-deploy/"
            watchDir="/tmp/war-listen/"
            watchEnabled="false" />
</Cluster>
```

### Verify replication (quick test)
1. Login and create session data.
2. Stop node1:
```bash
sudo systemctl stop tomcat
```
3. Refresh URL → session should continue on node2 (if replication is correct).

---

## JNDI (DB Connection Pooling)

### Why JNDI?
- Centralized DB config outside application code
- Connection pooling managed by container

### Configure a DataSource in `conf/context.xml`
> Example for MySQL. Update driver, URL, and credentials.

```xml
<Context>
  <Resource name="jdbc/MyDB"
            auth="Container"
            type="javax.sql.DataSource"
            maxTotal="50"
            maxIdle="10"
            maxWaitMillis="10000"
            username="dbuser"
            password="CHANGE_ME"
            driverClassName="com.mysql.cj.jdbc.Driver"
            url="jdbc:mysql://dbhost:3306/mydb?useSSL=false&amp;serverTimezone=UTC"/>
</Context>
```

### Web app reference (`WEB-INF/web.xml`)
```xml
<resource-ref>
  <description>DB Connection</description>
  <res-ref-name>jdbc/MyDB</res-ref-name>
  <res-type>javax.sql.DataSource</res-type>
  <res-auth>Container</res-auth>
</resource-ref>
```

---

## Custom Error Pages

Configure in `conf/web.xml` (global) or application `WEB-INF/web.xml` (per app):

```xml
<error-page>
  <error-code>400</error-code>
  <location>/400.html</location>
</error-page>

<error-page>
  <error-code>404</error-code>
  <location>/404.html</location>
</error-page>

<error-page>
  <error-code>500</error-code>
  <location>/500.html</location>
</error-page>

<error-page>
  <exception-type>java.lang.Throwable</exception-type>
  <location>/error.html</location>
</error-page>
```

---

## Request Interception (Filters / Valves)

### Filters (Application level)
- Implemented in the web app
- Good for auth, logging, CORS, request validation

### Valves (Container level)
- Configured in `server.xml` per Host/Engine
- Good for access logs, remote IP, security restrictions

Example (common in real-time):
- `RemoteIpValve` (if behind proxy) to preserve client IP
- `AccessLogValve` for structured access logging

---

## Realms (Basic Auth / LDAP / JDBC)

Realms provide authentication/authorization.

### Common Realms
- `MemoryRealm` — users in `tomcat-users.xml`
- `JDBCRealm` — users in DB
- `JNDIRealm` — LDAP / Active Directory

### Example: protect manager apps
- Allow only admin IPs at firewall
- Use strong passwords
- Disable manager apps if not required

---

## Performance Tuning

### 1) JVM tuning (setenv.sh)
Create: `$CATALINA_BASE/bin/setenv.sh`
```bash
export CATALINA_OPTS="-Xms2g -Xmx2g -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
export JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom"
```

### 2) Connector tuning (server.xml)
- `maxThreads`, `acceptCount`, `connectionTimeout`, `maxConnections`
- Prefer NIO/NIO2 connectors

Example:
```xml
<Connector port="8080"
           protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="300"
           acceptCount="100"
           connectionTimeout="20000"
           maxConnections="10000" />
```

### 3) App tuning
- Reduce session size
- Cache properly
- Optimize DB queries

---

## Security Hardening Checklist

✅ **Network**
- Bind Tomcat to private IP / localhost behind proxy
- Close public access to `8080`, `8009`

✅ **AJP**
- Use `secretRequired=true`
- Bind to `127.0.0.1`

✅ **Manager apps**
- Restrict access by IP + strong auth
- Remove manager/host-manager in production if not needed

✅ **Headers & TLS**
- Add security headers at proxy (HSTS, X-Frame-Options, etc.)
- Disable weak TLS protocols/ciphers

✅ **File permissions**
- Run as non-root user (`tomcat`)
- Protect keystores and config files (600 permissions)

✅ **Secrets**
- Do not commit passwords in git
- Use vault/env/systemd secrets

---

## Logs & Observability

### Key locations
- Tomcat: `$CATALINA_BASE/logs/`
  - `catalina.out` (console)
  - `localhost_access_log.*.txt` (if AccessLogValve enabled)
- Apache:
  - `/var/log/apache2/error.log`
  - `/var/log/apache2/access.log`
  - `/var/log/apache2/mod_jk.log` (if using mod_jk)

### Useful commands
```bash
# follow logs
tail -f $CATALINA_BASE/logs/catalina.out

# check listening ports
sudo ss -lntp | grep java

# verify config
$CATALINA_HOME/bin/catalina.sh configtest
```

---

## Common Issues & Fixes (Troubleshooting)

### 1) Apache: `ERROR: Site demoapp does not exist!`
**Cause**: You ran `a2ensite demoapp.conf` (wrong). `a2ensite` expects the site name without `.conf`.

✅ Fix:
```bash
sudo a2ensite demoapp
sudo apachectl configtest
sudo systemctl reload apache2
```

### 2) `503 Service Unavailable` (Apache → Tomcat)
**Common causes**
- Tomcat is down
- Wrong AJP/HTTP port
- AJP secret mismatch

✅ Check:
```bash
tail -f /var/log/apache2/mod_jk.log
sudo systemctl status tomcat
```

### 3) `404 Not Found`
- Wrong mount path (`JkMount` / `ProxyPass`)
- Wrong context name (WAR name)

### 4) `Connection refused`
- Tomcat not listening
- Firewall blocks

✅ Check:
```bash
sudo ss -lntp | egrep '8080|8009|8443'
```

---

## Interview Q&A (Most Asked)

### Tomcat basics
1. **Difference between CATALINA_HOME and CATALINA_BASE?**
   - Home = binaries, Base = instance-specific config/runtime.
2. **What is a context path?**
   - App URL prefix derived from WAR/folder name.
3. **How does autoDeploy work?**
   - Tomcat watches `webapps/` and deploys automatically (not recommended for strict prod).

### Connectors & threading
4. **What is a Connector?**
   - Component that accepts requests (HTTP/HTTPS/AJP) and passes to Engine.
5. **What is maxThreads?**
   - Max request processing threads for a connector.

### Reverse proxy
6. **Why put Nginx/Apache in front?**
   - SSL termination, caching, security headers, routing, WAF, load balancing.
7. **mod_jk vs mod_proxy?**
   - mod_jk uses AJP, more legacy/complex; mod_proxy uses HTTP, simpler/modern.

### SSL
8. **Where do you configure SSL in Tomcat?**
   - HTTPS Connector in `server.xml`, cert/keystore in `<SSLHostConfig>`.

### Clustering
9. **Sticky session vs session replication?**
   - Sticky = same node routing; Replication = session copied to other nodes for failover.
10. **How is stickiness achieved in Tomcat?**
   - `jvmRoute` + LB config (mod_jk/Nginx).

### JNDI
11. **Why use JNDI DataSource?**
   - Externalize DB config + pooling + better ops practices.

### Troubleshooting
12. **Where do you check errors first?**
   - `catalina.out`, application logs, proxy logs.

---

## Hands-on Practice Tasks (Real-time)

1. Install Tomcat from tarball and run as a service (systemd).
2. Deploy a WAR and configure a `/` ROOT application.
3. Enable HTTPS with self-signed cert and test on 8443.
4. Configure Apache reverse proxy using `mod_proxy`.
5. Configure Apache `mod_jk` with secure AJP secret (localhost-only).
6. Create 2 virtual hosts with separate `appBase` directories.
7. Set up 2-node Tomcat cluster + sticky sessions + replication.
8. Configure JNDI datasource and test with a simple servlet.
9. Add custom error pages and verify 404/500 handling.
10. Tune connector threads and JVM heap and compare latency.

---

### Maintainer Notes
- Replace placeholder secrets before production.
- Prefer proxy-based SSL termination.
- Keep AJP private and protected.

