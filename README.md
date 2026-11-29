# kasiproxy (dasiiproxy but modified version by katirant) 

**dasiiproxy** is an advanced **reverse proxy and server management system** built with Node.js, designed to manage multiple web applications through a single server.

It combines domain-based routing, traffic control, rate limiting, WAF filtering, DDoS detection, SSL/TLS management, health checks, access logging, session tracking, Discord notifications, Cloudflare integration, and a web-based management dashboard into a single platform.

> ❤️ **Special thanks to [Katirant](https://github.com/aclxkatirant)  for their support and contributions throughout the project.**

> https://github.com/mcnkc/dasiproxyv3 new version
---

## ✨ Features

### 🌐 Reverse Proxy

dasiiproxy routes incoming requests to the appropriate local service based on the requested domain.

For example:

```text
example.com       → 127.0.0.1:3000
api.example.com   → 127.0.0.1:4000
panel.example.com → 127.0.0.1:8080
```

Domain-to-port mappings are managed through `jsons/vhosts.json`.

The proxy layer is built on top of `http-proxy` and supports HTTP/HTTPS traffic as well as WebSocket connections.

---

### 🔀 Virtual Host Routing

Each domain can be routed to a different local application.

```json
{
    "example.com": "3000",
    "api.example.com": "4000",
    "panel.example.com": "8080"
}
```

Vhosts can also be added and removed directly from the dashboard.

---

### 🛡️ Rate Limiting

Requests can be rate-limited based on the client's IP address.

Default configuration:

```text
120 requests / 60 seconds
```

When the limit is exceeded:

```text
HTTP 429 Too Many Requests
```

is returned.

Excessive request patterns can also result in automatic IP blacklisting.

---

### 🚨 DDoS Detection

The system monitors traffic intensity over short time intervals and detects potentially malicious traffic patterns.

Tracked information includes:

* Request count
* IP addresses
* Hostnames
* User-Agent values
* Request paths
* Country information
* Blocked requests
* Automatically banned IPs

DDoS events can be reported to Discord webhooks when an attack starts or ends.

---

### 🔥 Web Application Firewall

dasiiproxy includes a lightweight WAF layer capable of detecting suspicious request patterns.

Examples include:

```text
../
.env
union select
<script>
javascript:
base64_decode
/etc/passwd
```

Suspicious requests are rejected with:

```text
403 Forbidden
```

---

### 🤖 AI Bot Blocking

The system can optionally block selected AI crawlers and automated bots based on their User-Agent.

Examples include:

```text
GPTBot
ChatGPT
Claude
Anthropic
Perplexity
Googlebot
Bingbot
Bytespider
Applebot
Amazonbot
CCBot
```

The feature can be enabled or disabled through `config.json`.

```json
{
    "blockAIBots": true
}
```

---

### ❤️ Health Checks

dasiiproxy periodically checks whether the local services behind configured vhosts are reachable.

Example:

```text
example.com
└── 127.0.0.1:3000
    ├── ONLINE
    └── 24ms
```

The health check system can detect transitions such as:

```text
ONLINE → OFFLINE
OFFLINE → ONLINE
```

and generate dashboard notifications accordingly.

---

### 🔐 SSL / HTTPS / SNI

dasiiproxy can run its own HTTPS server and supports:

* TLS 1.2+
* HTTPS
* SNI
* Domain-based certificate selection
* Wildcard certificates
* HTTP → HTTPS redirection
* Certificate expiration tracking
* Certificate upload and deletion
* Expiration warnings

Certificates can be managed individually for each domain.

Example:

```text
example.com
*.example.com
api.example.com
```

---

### ☁️ Cloudflare Integration

Cloudflare API integration allows DNS records to be created automatically when a new vhost is configured.

Workflow:

```text
Dashboard
    ↓
Create Vhost
    ↓
dasiiproxy
    ↓
Cloudflare API
    ↓
Create A Record
    ↓
Proxy Enabled
```

Cloudflare API credentials and Zone ID can be configured through the configuration system.

---

### 📊 Traffic Statistics

The system collects real-time traffic statistics.

Tracked metrics include:

* Total requests
* Requests per minute
* Proxied requests
* Blocked requests
* AI bot blocks
* Average response time
* Most visited domains
* High traffic status

Traffic history is stored using time-based buckets.

---

### ⭐ Traffic Prioritization

Specific domains can be prioritized during periods of high traffic.

The system can evaluate historical traffic statistics and identify the most frequently accessed domains.

Example:

```text
Normal Traffic
    ↓
All domains operate normally

High Traffic
    ↓
Priority domains → Allowed
Other domains    → Rate limited
```

---

### 👤 Session Tracking

Client sessions can be identified using a combination of:

```text
IP Address
+
User-Agent
+
Accept-Language
        ↓
Fingerprint
        ↓
Session UUID
```

The dashboard provides functionality for:

* Listing sessions
* Searching sessions
* Viewing session logs
* Banning session IPs
* Unbanning session IPs

---

### 🚫 Whitelist / Blacklist

dasiiproxy supports IP-based access control.

#### Whitelist

Whitelisted IPs can:

* Bypass rate limiting
* Access the system during maintenance mode
* Bypass blacklist checks

#### Blacklist

Blacklisted IPs are rejected with:

```text
HTTP → 403
WebSocket → Connection closed
```

---

### 🔧 Maintenance Mode

Maintenance mode allows normal traffic to be temporarily blocked while still allowing whitelisted IPs to access the system.

```json
{
    "maintenanceMode": true
}
```

This makes it possible to perform maintenance or deployments without completely shutting down the proxy.

---

### 🔔 Discord Webhook Notifications

dasiiproxy can send automated notifications through Discord webhooks.

Notifications can include:

* Proxy errors
* Vhost offline events
* DDoS detection
* DDoS recovery
* SSL certificate warnings
* Cloudflare errors
* System events

Proxy error notifications can include information such as:

* Domain
* Target port
* Error code
* Request
* User-Agent
* Session
* Traffic information
* System information

---

### 📝 Access Logs

Requests can be stored in daily access log files.

Example:

```text
logs/
└── access-2026-08-02.log
```

Log entries can contain:

```text
IP
METHOD
HOST
URL
SESSION ID
TIME
```

Log statistics and cleanup can be managed through the dashboard.

---

### 🔔 Notification System

The dashboard includes its own notification system.

Supported notification levels include:

```text
critical
warning
info
success
```

Notifications can be stored, marked as read, and cleared directly through the dashboard.

---

## 🖥️ Management Dashboard

dasiiproxy includes a web-based management dashboard.

The dashboard provides:

* Dark UI
* Responsive design
* Inter font
* JetBrains Mono
* Real-time system statistics
* Notification system
* Traffic graphs
* Vhost management
* SSL management
* Session management
* Log management
* Whitelist / blacklist management
* System configuration

The frontend runs directly from `dashboard.html` without requiring an external frontend framework.

---

## 📁 Project Structure

```text
dasiiproxy-v3/
│
├── jsons/
│   ├── vhosts.json
│   ├── blacklist.json
│   ├── dpsessions.json
│   ├── visit_stats.json
│   ├── priority_sites.json
│   ├── priority_state.json
│   ├── notifications.json
│   └── ssl.json
│
├── staticPages/
│   ├── 400.html
│   ├── 401.html
│   ├── 403.html
│   ├── 404.html
│   ├── 429.html
│   ├── 500.html
│   ├── 502.html
│   ├── 503.html
│   ├── 504.html
│   └── 505.html
│
├── logs/
│   └── access-YYYY-MM-DD.log
│
├── certs/
│   └── SSL certificates
│
├── config.json
├── dashboard.html
├── package.json
├── package-lock.json
├── server.js
└── LICENSE
```

---

## ⚙️ Requirements

* Node.js
* npm
* Linux / Windows / macOS
* Permission to bind to port `80`
* Permission to bind to port `443` when HTTPS is enabled

The main dependency is:

```text
http-proxy
```

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/d4s1337/dasiiproxy-v3.git
cd dasiiproxy-v3
```

Install dependencies:

```bash
npm install
```

Start the server:

```bash
node server.js
```

The default services can run on:

```text
HTTP      → :80
Dashboard → :8081
HTTPS     → :443 (optional)
```

---

## 🔧 Configuration

The main configuration file is:

```text
config.json
```

Example:

```json
{
    "hotDomainDetect": true,
    "enableAccessLogs": true,

    "rateLimit": {
        "limit": 120,
        "window": 60000
    },

    "enablePriorityByTraffic": true,
    "priorityEvaluateIntervalDays": 30,
    "priorityTopCount": 10,

    "blockAIBots": false,

    "enableHealthChecks": true,
    "healthCheckIntervalSeconds": 15,
    "healthCheckTimeoutMs": 3000,

    "enableSSL": false,
    "httpsPort": 443,
    "forceHttps": false,

    "maintenanceMode": false,

    "ipWhitelist": [],

    "proxyWebhook": "",
    "ddosWebhook": "",

    "enableCloudflare": false
}
```

> **Security:** Never commit passwords, API tokens, webhook URLs, private keys, or other sensitive credentials to a public repository. Use environment variables or a dedicated secret management solution for production deployments.

---

## 🌍 Vhost Configuration

Vhost mappings are stored in:

```text
jsons/vhosts.json
```

Example:

```json
{
    "example.com": "3000",
    "api.example.com": "4000"
}
```

This results in:

```text
example.com
     ↓
127.0.0.1:3000

api.example.com
     ↓
127.0.0.1:4000
```

Routes can also be managed directly from the dashboard.

---

## 🔒 Cloudflare Architecture

Cloudflare is recommended for production deployments.

Recommended architecture:

```text
                    Internet
                        │
                        ▼
                 ┌─────────────┐
                 │  Cloudflare │
                 │ DNS / Proxy │
                 └──────┬──────┘
                        │
                        ▼
                ┌───────────────┐
                │  dasiiproxy   │
                │   :80 / :443  │
                └───────┬───────┘
                        │
            ┌───────────┼───────────┐
            ▼           ▼           ▼
         :3000       :4000       :5000
          Web         API        Panel
```

When Cloudflare integration is enabled, DNS records can be created through the Cloudflare API when adding vhosts.

---

## 📡 WebSocket Support

WebSocket upgrade requests are supported.

```text
Client
  │
  │ WebSocket
  ▼
dasiiproxy
  │
  ▼
127.0.0.1:<port>
```

The proxy routes WebSocket connections to the appropriate local service based on the requested domain.

---

## 🔌 Dashboard API

The dashboard API is available under `/api`.

Some of the available endpoints include:

```text
GET  /api/status
GET  /api/health
GET  /api/logs
GET  /api/logs/stats
POST /api/logs/clear

GET  /api/traffic

GET  /api/ssl
POST /api/ssl/upload
POST /api/ssl/delete

GET  /api/config
POST /api/config

GET  /api/whitelist
POST /api/whitelist/add
POST /api/whitelist/delete

GET  /api/blacklist

GET  /api/vhosts
POST /api/vhosts/add
POST /api/vhosts/delete

GET  /api/sessions
GET  /api/sessions/list
GET  /api/sessions/logs
POST /api/sessions/ban
POST /api/sessions/unban

GET  /api/notifications
POST /api/notifications/read
POST /api/notifications/clear
```

Dashboard API requests are protected by authentication and login attempts are rate-limited.

---

## 🧩 Architecture

A simplified request flow looks like this:

```text
                    Incoming Request
                           │
                           ▼
                    Client IP Detection
                           │
                           ▼
                     Blacklist Check
                      /          \
                    YES           NO
                    │              │
                    ▼              ▼
                   403        Cloudflare Check
                                   │
                                   ▼
                            WAF Pattern Check
                                   │
                                   ▼
                             Rate Limiting
                                   │
                                   ▼
                             AI Bot Filter
                                   │
                                   ▼
                            Security Headers
                                   │
                                   ▼
                            VHost Resolution
                              /         \
                       Maintenance     Target
                           │              │
                          503             ▼
                                    Reverse Proxy
                                         │
                                         ▼
                                  Local Application
```

---

## 🛡️ Security Layers

dasiiproxy uses multiple security layers instead of relying on a single protection mechanism:

```text
Cloudflare
    ↓
IP Blacklist
    ↓
Whitelist
    ↓
WAF
    ↓
Rate Limiting
    ↓
DDoS Detection
    ↓
AI Bot Filter
    ↓
Security Headers
    ↓
Reverse Proxy
```

Security-related HTTP response headers can also be applied, including:

```text
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
Permissions-Policy
```

---

## 📈 Dashboard Metrics

The dashboard can expose various runtime and traffic metrics, including:

* Uptime
* CPU count
* Memory usage
* Load average
* Active sessions
* Total requests
* Average response time
* AI bot blocks
* SSL status
* SSL certificate count
* Requests per minute
* High traffic status
* DDoS status
* Blocked DDoS requests
* Attacker IP count
* Webhook status

---

## ⚠️ Production Recommendations

Before deploying dasiiproxy in a production environment, review the following:

### 1. Change the dashboard credentials

Never use default or example dashboard credentials in production.

### 2. Keep secrets out of Git

Never commit:

```text
Dashboard passwords
Cloudflare API tokens
Discord webhook URLs
API keys
SSL private keys
Session secrets
```

Use environment variables or a secret manager instead.

### 3. Protect the dashboard port

The dashboard runs on:

```text
:8081
```

by default.

Avoid exposing this port directly to the public internet when possible.

Consider restricting access through:

* Firewall rules
* VPN
* SSH tunnels
* Cloudflare Access
* Reverse proxy authentication

### 4. Configure Cloudflare correctly

When operating behind Cloudflare, make sure client IP handling is configured correctly and that the origin server cannot be bypassed directly.

### 5. Use HTTPS

For production environments, enable HTTPS and consider forcing:

```text
HTTP → HTTPS
```

---

## 📜 License

This project is licensed under the **Apache License 2.0**.

See the:

```text
LICENSE
```

file for more information.

---

## ❤️ Special Thanks

A special thank you to:

### [Katirant](https://github.com/aclxkatirant)

Thank you for your support and contributions throughout the project. ❤️

---

## 👨‍💻 Developed by

[**dasii**](https://github.com/d4s1337)
[Katirant](https://github.com/aclxkatirant)

https://github.com/d4s1337/dasiiproxy-v3

---

> **dasiiproxy v3** — Lightweight, configurable, and security-focused reverse proxy for self-hosted applications.
