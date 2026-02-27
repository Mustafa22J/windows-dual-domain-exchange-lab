# CST8342 Project – Dual Domain Exchange Implementation (Windows Enterprise)

## Overview
This project demonstrates the deployment of two independent Microsoft enterprise environments using **Windows Server 2022**, **Active Directory**, **DNS**, and **Microsoft Exchange Server 2019**.  
Each server was configured as a separate **forest** and **company**, with full mail functionality validated through SMTP, POP/IMAP, Thunderbird, and OWA.

This work aligns with the course project requirements and marking criteria (AD/DNS/Exchange setup, DNS records, mail flow testing, and user lockdown policy). 

---

## Environment
Two Windows Server 2022 virtual machines:

### Server 1 (Lower Number)
- **Server Name:** SERVER89063  
- **Domain:** dm89063.cst8342.com  
- **IP Address:** 172.16.89.63  
- **DNS:** 172.16.89.63  
- **Gateway:** None (red network)

### Server 2 (Higher Number)
- **Server Name:** SERVER89064  
- **Domain:** dm89064.cst8342.com  
- **IP Address:** 172.16.89.64  
- **DNS:** 172.16.89.64  
- **Gateway:** None (red network)

---

## Active Directory (AD DS)
### On SERVER89063
- Created OUs:
  - ProjJAWI0004
  - ContJAWI0004
- Created users:
  - Jack DoeJAWI0004 (DoeJAWI0004) – DoeJAWI0004@dm89063.cst8342.com
  - Sue LiJAWI0004 (LiJAWI0004) – LiJAWI0004@dm89063.cst8342.com

### On SERVER89064
- Created user:
  - Joe ArcJAWI0004 (ArcJAWI0004) – ArcJAWI0004@dm89064.cst8342.com

### On BOTH servers
- Created user: **Doug Dacey**
  - Login: **daceyd**
  - Email: **Doug.Dacey@<domain>**
- Created separate mailbox database: **Dacey**

---

## DNS Configuration
On BOTH servers:
- Created **Forward Lookup Zone** and **Reverse Lookup Zone**
- Created records:
  - **A:** mail → server red network IP
  - **A:** autodiscover → server red network IP
  - **MX:** points to **mail** (single MX record per server)

Validation:
- `nslookup` by hostname and by IP
- Cross-domain resolution verified from both servers

---

## Exchange Server 2019
On BOTH servers:
- Installed and verified Exchange 2019
- Confirmed services and configuration:
  - SMTP on **port 25**
  - **POP** service set to Automatic + Started
  - **IMAP** service set to Automatic + Started
  - Transport services running

---

## Mail Flow Testing
### Telnet SMTP test
- `telnet mail.dm89063.cst8342.com 25`
- `telnet mail.dm89064.cst8342.com 25`

Expected result:
- `220 Microsoft ESMTP`

### Thunderbird Testing
Configured users as required:
- Jack Doe → IMAP (Server 1)
- Sue Li → POP (Server 1)
- Joe Arc → IMAP (Server 2)
- Doug Dacey → IMAP (both domains)

Validated:
- Send/receive within same domain
- Send/receive cross-domain

### OWA Testing
Accessed:
- `https://mail.<domain>/owa`

Validated:
- Login successful
- Mail flow working to/from both servers

---

## Group Policy Security (Kiosk Lockdown)
On SERVER89063:
- Created GPO **Sue Lockdown**
- Linked to **ContJAWI0004** OU
- Applied Security Filtering to Sue only

Restrictions enforced:
- Run only: `thunderbird.exe`, `explorer.exe`
- Task Manager disabled
- Run menu removed
- Registry tools blocked
- Control Panel disabled
- Desktop cleaned (Thunderbird-only)

Result:
- Sue account restricted to Thunderbird in a kiosk-style environment.

---

## Skills Demonstrated
- Windows Server 2022 administration
- Active Directory (OUs, users, logon verification)
- DNS (zones, A/MX/autodiscover records, nslookup validation)
- Exchange 2019 deployment and service validation
- SMTP/POP/IMAP configuration
- OWA configuration and mail flow testing
- Group Policy lockdown & security filtering
- Enterprise troubleshooting/validation workflow

---
**Status:** Completed successfully (Full marks).
