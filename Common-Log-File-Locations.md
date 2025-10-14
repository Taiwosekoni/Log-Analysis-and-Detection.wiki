# 🧠 Log Analysis Fundamentals

Understanding where to locate logs and how to recognize common attack patterns is critical for effective **threat detection** and **incident response**.  
This guide outlines common log file locations, behavioral anomalies, and recognizable attack signatures often found in security monitoring.

---

## 📁 Common Log File Locations

Knowing where logs are stored helps analysts efficiently collect evidence during investigations.  
While these paths can vary based on configuration and software version, the following are common defaults:

| Category | Application | Log Type | Path |
|-----------|--------------|----------|------|
| **Web Servers** | **Nginx** | Access Logs | `/var/log/nginx/access.log` |
| | | Error Logs | `/var/log/nginx/error.log` |
| | **Apache** | Access Logs | `/var/log/apache2/access.log` |
| | | Error Logs | `/var/log/apache2/error.log` |
| **Databases** | **MySQL** | Error Logs | `/var/log/mysql/error.log` |
| | **PostgreSQL** | Error & Activity Logs | `/var/log/postgresql/postgresql-{version}-main.log` |
| **Web Applications** | **PHP** | Error Logs | `/var/log/php/error.log` |
| **Operating Systems** | **Linux** | General System Logs | `/var/log/syslog` |
| | | Authentication Logs | `/var/log/auth.log` |
| **Firewalls / IDS-IPS** | **iptables** | Firewall Logs | `/var/log/iptables.log` |
| | **Snort** | Snort Logs | `/var/log/snort/` |

> ⚠️ **Note:** Actual paths may differ due to system configuration or custom logging setups.  
> Always confirm paths using the application’s configuration files or documentation.

---

## 🔍 Common Patterns in Security Logs

Recognizing **common patterns** and **trends** in log data helps identify security threats early.  
These “patterns” are artifacts left behind by **threat actors** or **security incidents**.

---

### 👤 Abnormal User Behavior

Abnormal user behavior represents **activities that deviate from expected baselines**.  
Machine learning and behavior analytics tools like **Splunk UBA**, **IBM QRadar UBA**, or **Azure AD Identity Protection** can automate anomaly detection.

#### 📘 Indicators of Abnormal User Behavior

| Indicator | Description |
|------------|-------------|
| **Multiple failed login attempts** | A large number of failed logins in a short time may indicate a brute-force attack. |
| **Unusual login times** | Logins occurring outside of normal working hours can indicate compromised credentials. |
| **Geographic anomalies** | Logins from unfamiliar locations or impossible travel patterns suggest account misuse. |
| **Frequent password changes** | Multiple rapid password resets may indicate account takeover attempts. |
| **Unusual user-agent strings** | Requests from nonstandard or tool-based user agents (e.g., “Nmap Scripting Engine”, “Hydra”) indicate automated probing. |

> ⚠️ **Tip:** Context matters — always fine-tune anomaly detection tools to minimize false positives.

---

## 🧬 Common Attack Signatures

Attack signatures represent **identifiable traces left by known exploits** such as SQL Injection, Cross-Site Scripting, or Path Traversal.  
They are valuable for signature-based detection and incident correlation.

---

### 🧩 SQL Injection (SQLi)

**Definition:** Attackers inject malicious SQL queries into vulnerable applications.

#### 🔎 What to Look For
- Unusual or malformed SQL queries
- Single quotes (`'`), comments (`--`, `#`)
- `UNION SELECT` statements
- Time-based payloads: `SLEEP()`, `WAITFOR DELAY`

**Example:**
```log
10.10.61.21 - - [2023-08-02 15:27:42] "GET /products.php?q=books' UNION SELECT null, null, username, password, null FROM users-- HTTP/1.1" 200 3122
