# Information Gathering: Web Reconnaissance

## Overview
Web Reconnaissance is the foundational phase of any comprehensive security assessment. It involves systematically collecting technical data about a target web application or infrastructure before attempting deeper analysis or exploitation. In the Penetration Testing Execution Standard (PTES), this step acts as the reconnaissance backbone, directly shaping the scope and strategy of subsequent attack vectors.

---

![image1](<Pasted image 20260808070911.png>)
## Core Objectives
* **Identify Assets:** Map out all publicly exposed components, including subdomains, IP ranges, technologies (Tech Stack), and web pages.
* **Discover Hidden Information:** Uncover accidentally exposed data such as backup files, configuration leaks, exposed API endpoints, or internal documentation.
* **Analyze Attack Surface:** Evaluate entry points, misconfigurations, and software versions to pinpoint potential vulnerabilities.
* **Gather Intelligence (OSINT):** Collect actionable technical and organizational data that could support further exploitation or social engineering scenarios.

---

## Reconnaissance Methodologies

Security assessments rely on two distinct approaches to balance speed, stealth, and depth of information:

### 1. Active Reconnaissance
Direct interaction with the target infrastructure to uncover active services and vulnerabilities. High detail, but carries a higher risk of triggering IDS/WAF alerts.

| Technique | Description | Example Tools | Detection Risk |
| :--- | :--- | :--- | :--- |
| **Port Scanning** | Discover open network ports and running services. | `Nmap`, `Masscan` | High |
| **Vulnerability Scanning** | Probe targets for known exploits and misconfigurations. | `Nessus`, `Nikto` | High |
| **Network Mapping** | Trace network hops and identify underlying infrastructure. | `Traceroute`, `Nmap` | Medium - High |
| **Banner Grabbing** | Retrieve service response headers to identify software types. | `Netcat`, `curl` | Low |
| **OS Fingerprinting** | Determine the host Operating System via network behavior. | `Nmap (-O)` | Low |
| **Service Enumeration** | Extract exact version numbers of running services. | `Nmap (-sV)` | Low |
| **Web Spidering** | Crawl web structures to map hidden routes and endpoints. | `Burp Suite`, `OWASP ZAP` | Low - Medium |

---

### 2. Passive Reconnaissance
Gathering intelligence using external, publicly available sources without sending direct traffic to the target servers. Maximum stealth with zero detection footprint on host logs.

| Technique | Description | Example Tools | Detection Risk |
| :--- | :--- | :--- | :--- |
| **Search Engine Queries** | Leverage advanced dorks to find indexed data and files. | `Google`, `Shodan` | Very Low |
| **WHOIS Lookups** | Extract domain registration, admin contacts, and name servers. | `whois` | Very Low |
| **DNS Enumeration** | Query public DNS records (A, MX, TXT, CNAME, NS). | `dig`, `nslookup`, `dnsrecon` | Very Low |
| **Web Archive Analysis** | Inspect historical site snapshots for old files or leaks. | `Wayback Machine` | Very Low |
| **Social Media / OSINT** | Identify employee structures, tech roles, and email formats. | `LinkedIn`, `OSINT Framework` | Very Low |
| **Code Repositories** | Search public repositories for hardcoded API keys or credentials. | `GitHub`, `GitLab` | Very Low |



---


# Passive Reconnaissance: WHOIS Protocol

## 1. Concept Overview
**WHOIS** is a TCP-based query/response protocol (RFC 812) used to query databases that store registered information about Internet resources.
* **Primary Scope:** Domain names, IP address blocks, Autonomous System Numbers (ASNs), and registrar/contact details.
* **Recon Role:** Functions as an internet directory for mapping an organization's digital footprint and key administrative contacts.

---

## 2. Key Data Fields in a WHOIS Record
A standard WHOIS lookup response yields critical intelligence across four primary categories:

| Category | Key Fields | Reconnaissance Value |
| :--- | :--- | :--- |
| **Domain Lifecycle** | `Creation Date`, `Updated Date`, `Registry Expiry Date` | Determines domain maturity, legitimacy, or recent suspicious registration (Phishing indicator). |
| **Registrar Details** | `Registrar Name`, `WHOIS Server`, `Abuse Contact Email/Phone` | Identifies the hosting/registration provider and official channels for takedowns. |
| **Domain Ownership** | `Registrant Name`, `Organization`, `Admin/Tech Contacts` | Uncovers parent organization details, key employees, or emails for Social Engineering target profiling. |
| **Infrastructure & Security**| `Name Servers (NS)`, `Domain Status (EPP Codes)` | Maps authoritative DNS servers and security locks (`clientTransferProhibited`, `clientDeleteProhibited`). |

---

## 3. Offensive & Defensive Use Cases (Security Scenarios)

* **Phishing & C2 Infrastructure Detection:**
  * Newly created domains + privacy protection + bulletproof hosting = High probability of malicious C2 or active Phishing campaigns.
* **Threat Intelligence & Attribution:**
  * Analyzing historical WHOIS data (e.g., via *WhoisFreaks*) uncovers registration clusters, shared name servers, and recurring threat actor TTPs.
* **Modern Privacy Constraints (GDPR & RDAP):**
  * Post-2018 GDPR compliance redacts most personal Registrant contacts.
  * Industry is shifting toward **RDAP** (Registration Data Access Protocol) for RESTful, structured, and access-controlled domain data lookup.

---

## 4. Practical CLI Usage & Analysis

### Installation
```bash
sudo apt update && sudo apt install whois -y
```

### Command Execution

```bash
whois facebook.com 
```

```bash
Domain Name: FACEBOOK.COM
Registrar: RegistrarSafe, LLC
Creation Date: 1997-03-29T05:00:00Z
Registry Expiry Date: 2033-03-30T04:00:00Z

Registrant Organization: Meta Platforms, Inc.
Registrant Name: Domain Admin

Domain Status: clientDeleteProhibited [https://icann.org/epp#clientDeleteProhibited](https://icann.org/epp#clientDeleteProhibited)
Domain Status: clientTransferProhibited [https://icann.org/epp#clientTransferProhibited](https://icann.org/epp#clientTransferProhibited)

Name Server: A.NS.FACEBOOK.COM
Name Server: B.NS.FACEBOOK.COM
```


### Practical Takeaways from Output

1. **Domain Maturity:** Long lifespan (1997 to 2033) indicates an established, legitimate enterprise asset.
    
2. **Infrastructure Control:** Self-hosted authoritative Name Servers (`A.NS.FACEBOOK.COM`) confirm full in-house DNS infrastructure management.
    
3. **EPP Status Locks:** Client/Server status flags prevent unauthorized domain deletion, updates, or registrar transfers.

# Passive Reconnaissance: Domain Name System (DNS)

## 1. Concept Overview
The **Domain Name System (DNS)** translates human-readable domain names (e.g., `www.example.com`) into computer-readable IP addresses (e.g., `192.0.2.1`).
* **The GPS Analogy:** Acts as the navigational framework of the internet. Without DNS, devices would require manually configured IP addresses for all destinations.

---

## 2. Local DNS Resolution: The Hosts File
Before querying public DNS servers, operating systems inspect the local `hosts` file for manual overrides.

* **File Paths:**
  * **Linux / macOS:** `/etc/hosts`
  * **Windows:** `C:\Windows\System32\drivers\etc\hosts`
* **Syntax:** `<IP Address>    <Hostname> [<Alias> ...]`
* **Recon & Testing Use Cases:**
  * Pointing external domain names to internal local dev environments (`127.0.0.1 myapp.local`).
  * Bypassing public DNS during Internal Application testing.
  * Local sinkholing (`0.0.0.0 unwanted-site.com`).

---

## 3. How DNS Resolution Works (Iterative Query Process)
When a device requests an unmapped IP address, the DNS lookup follows a recursive relay race across the DNS hierarchy:

1. **DNS Resolver (ISP/Public):** Receives the request from the client and checks its local cache.
2. **Root Name Server (`.`):** Directs the resolver to the appropriate Top-Level Domain (TLD) server based on the extension (`.com`, `.org`).
3. **TLD Name Server:** Directs the resolver to the specific domain's Authoritative Name Server.
4. **Authoritative Name Server:** Holds the actual DNS Zone File and returns the precise IP address back to the Resolver, which caches it and serves it to the client.

![image2](<Pasted image 20260808082347.png>)

---

## 4. Key DNS Concepts & Hierarchy

| Concept | Description | Reconnaissance Context |
| :--- | :--- | :--- |
| **Zone File** | A text file containing all resource records for a managed administrative domain. | High-value target for DNS Zone Transfer attacks (`AXFR`). |
| **DNS Resolver** | A server that resolves queries on behalf of a client. | Can be leveraged for caching queries or enumeration. |
| **Root Name Servers** | 13 authoritative clusters worldwide (`a.root-servers.net` to `m.root-servers.net`). | The top tier of the DNS global hierarchy. |
| **Authoritative Server** | The final server holding the definitive zone records for a specific domain. | Source of truth during enumeration. |

---

## 5. Standard DNS Record Types Reference
> **Note:** The `IN` class present in DNS record definitions stands for **Internet**, indicating the IP protocol suite.

| Record Type | Full Name          | Description                                                    | Example Syntax / Recon Value                                                    |
| :---------- | :----------------- | :------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| **A**       | Address Record     | Maps a hostname to an **IPv4** address.                        | `www.example.com. IN A 192.0.2.1`                                               |
| **AAAA**    | IPv6 Address       | Maps a hostname to an **IPv6** address.                        | `www.example.com. IN AAAA 2001:db8::1`                                          |
| **CNAME**   | Canonical Name     | Creates an alias pointing to another hostname.                 | Useful for identifying underlying cloud services or dangling aliases.           |
| **MX**      | Mail Exchange      | Identifies mail servers handling domain emails.                | `example.com. IN MX 10 mail.example.com` (Phishing target identification).      |
| **NS**      | Name Server        | Specifies authoritative name servers for the zone.             | Reveals hosting/DNS infrastructure providers.                                   |
| **TXT**     | Text Record        | Stores text strings (SPF, DKIM, DMARC, Domain verification).   | Often leaks third-party SaaS tools (`_1password=`, `google-site-verification`). |
| **SOA**     | Start of Authority | Administrative details (Primary NS, Admin email, Serial).      | Admin email format discovery (`admin.example.com`).                             |
| **SRV**     | Service Location   | Specifies hostname and port for specific services (SIP, LDAP). | Reveals internal active services and non-standard ports.                        |
| **PTR**     | Pointer Record     | Used for **Reverse DNS** lookups (Maps IP to Hostname).        | Used to map IP ranges back to valid hostnames.                                  |

---

## 6. Practical Reconnaissance Value of DNS
* **Asset Discovery:** Identifies subdomains, dev environments, and forgotten legacy systems via `CNAME` records.
* **Network & Cloud Mapping:** Maps load balancers, WAFs, mail providers, and external hosting architectures via `NS` and `A` records.
* **Infrastructure Change Monitoring:** Monitoring DNS modifications reveals newly spun-up assets (e.g., `vpn.example.com`) or SaaS tech-stack integrations exposed in `TXT` records.

## 7. DNS Reconnaissance Toolset

DNS reconnaissance involves using specialized tools to query DNS servers and map out an organization's domain structure.

| **Tool**           | **Key Features**                                                             | **Primary Use Cases**                                                             |
| ------------------ | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **`dig`**          | Flexible CLI tool with granular query options and detailed output.           | Manual DNS queries, Zone Transfers (`AXFR`), debugging, and deep record analysis. |
| **`nslookup`**     | Classic, interactive/non-interactive lookup tool.                            | Quick checks for `A`, `AAAA`, and `MX` records.                                   |
| **`host`**         | Lightweight lookup utility with concise text output.                         | Fast automated scripting checks and basic resolution.                             |
| **`dnsenum`**      | Automated enumeration script supporting dictionary brute-forcing.            | Subdomain discovery, zone transfer attempts, and IP range expansion.              |
| **`fierce`**       | DNS reconnaissance tool with recursive brute-forcing and wildcard detection. | Locating target IP space and subdomains across unlinked domain structures.        |
| **`dnsrecon`**     | Comprehensive Python-based framework with multiple export formats.           | Automated zone walking (`NSEC`), cache snooping, and reverse lookup sweeps.       |
| **`theHarvester`** | Multi-source OSINT gatherer.                                                 | Collecting emails, employee names, subdomains, and open ports from public caches. |
| **`Web Lookups`**  | Browser-based DNS interfaces (e.g., SecurityTrails, DNSChecker).             | Quick off-system queries when command-line utilities are restricted.              |

## 8. Command Reference: `dig` (Domain Information Groper)

`dig` is the primary command-line tool for querying DNS name servers due to its customization options and RFC-compliant output formatting.

### Core Query Commands

| **Command**            | **Purpose / Description**                                                      |
| ---------------------- | ------------------------------------------------------------------------------ |
| `dig domain.com`       | Standard query for IPv4 Address (`A` record).                                  |
| `dig domain.com AAAA`  | Query for IPv6 Address.                                                        |
| `dig domain.com MX`    | Query Mail Exchange servers.                                                   |
| `dig domain.com NS`    | Query Authoritative Name Servers.                                              |
| `dig domain.com TXT`   | Query Text records (SPF, DMARC, verification tokens).                          |
| `dig domain.com CNAME` | Query Canonical Name (domain alias).                                           |
| `dig domain.com SOA`   | Query Start of Authority record.                                               |
| `dig domain.com ANY`   | Request all available records (_Note: Many servers block `ANY` per RFC 8482_). |

### Advanced Syntax & Flags

|**Command**|**Operational Purpose**|
|---|---|
|`dig @1.1.1.1 domain.com`|Directs the query to a specific DNS resolver IP (`1.1.1.1`).|
|`dig +trace domain.com`|Traces the complete resolution path from Root servers to Authoritative servers.|
|`dig -x 192.168.1.1`|Performs a **Reverse DNS Lookup** (IP to Hostname via PTR).|
|`dig +short domain.com`|Filters output to show only the essential answer data.|
|`dig +noall +answer domain.com`|Strips header, footer, and comments; outputs only the Answer section.|

> **Operational Warning:** Excessive or rapid DNS queries can trigger rate-limiting, WAF blocking, or IDS alerts. Always apply rate-limiting during active reconnaissance.

## 9. Anatomy of a `dig` Response

Understanding the structural components of a standard `dig` command output is necessary for parsing DNS data:

### Sample Execution


```bash
dig google.com
```

### Raw Output Structure

```bash
; <<>> DiG 9.18.24-0ubuntu0.22.04.1-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 16449
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             0       IN      A       142.251.47.142

;; Query time: 0 msec
;; SERVER: 172.23.176.1#53(172.23.176.1) (UDP)
;; WHEN: Thu Jun 13 10:45:58 SAST 2024
;; MSG SIZE  rcvd: 54
```

### Structural Section Breakdown

#### 1. Header Section

- **`status: NOERROR`**: Indicates a successful query. Common errors include `NXDOMAIN` (Non-Existent Domain) or `SERVFAIL`.
    
- **Header Flags:**
    
    - **`qr` (Query Response):** Message is a response from the server.
        
    - **`rd` (Recursion Desired):** Client requested a recursive lookup.
        
    - **`ad` (Authentic Data):** Resolver verified the data via DNSSEC.
        
- **Counters:** `QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0` shows entry counts per section.
    

#### 2. Question Section

- Specifies the requested domain and record type: `;google.com. IN A` (Class: `IN` Internet, Type: `A`).
    

#### 3. Answer Section

- Contains the actual resolution payload: `google.com. 0 IN A 142.251.47.142`.
    
- **`0`**: Time-To-Live (TTL) value in seconds before cache expiration.
    

#### 4. Footer Section

- **Query Time:** Response latency (`0 msec`).
    
- **Server Details:** The IP and port of the responding DNS server (`172.23.176.1#53`) using transport protocol (`UDP`).
    
- **EDNS Note:** Extended DNS mechanism (`OPT pseudosection`) may appear when payload size extensions or DNSSEC support are requested.
    

## 10. Concise Output Techniques for Scripting

To extract clean data for bash pipelines or automated processing:

```bash
dig +short hespress.com
```

**Output:**

```bash
104.18.22.196
104.18.23.196
```

## 11. Subdomains & Security Impact

Subdomains (`subdomain.example.com`) are extensions of a primary domain created to organize, segment, or isolate distinct organizational functions (e.g., `shop.example.com`, `mail.example.com`).

### High-Value Reconnaissance Targets

- **Development & Staging Environments:** Often deployed with relaxed security controls, debugging flags enabled, or weak credentials.
    
- **Hidden Admin Portals:** Management dashboards and internal login portals that were not intended for public discovery.
    
- **Legacy Applications:** Forgotten or unmaintained web applications running obsolete, vulnerable software components.
    
- **Sensitive Data Exposure:** Unintentionally leaked internal documentation, configuration files, or database backups.
    

## 12. Subdomain Enumeration Methodologies

Subdomain enumeration is the systematic process of identifying subdomains mapped via `A`/`AAAA` address records or `CNAME` aliases. It relies on two primary methodologies:

|**Feature**|**Active Enumeration**|**Passive Enumeration**|
|---|---|---|
|**Interaction**|Direct traffic sent to target DNS infrastructure.|Queries executed against third-party data repositories.|
|**Detection Risk**|High (triggers DNS query logs, WAF, or rate limits).|Zero (no direct packets touch the target server).|
|**Coverage**|Uncovers non-indexed assets and internal names.|Limited to publicly indexed or historically cached data.|

### Method 1: Active Subdomain Enumeration

Direct interaction with authoritative name servers to force resolution of potential subdomains.

- **DNS Zone Transfers (`AXFR`):**
    
    - Attempts to download the complete DNS zone file from a misconfigured authoritative server.
        
    - _Status:_ Highly lucrative when successful, but rarely misconfigured on modern production networks.
        
- **DNS Brute-Forcing:**
    
    - Systematically queries the target's DNS servers using automated wordlists to test for valid hostnames.
        
- **Primary CLI Tools:**
    
    - `gobuster vhost` / `gobuster dns`
        
    - `ffuf -w wordlist.txt -u [http://FUZZ.target.com](http://FUZZ.target.com)`
        
    - `dnsenum`
        

### Method 2: Passive Subdomain Enumeration

Gathers subdomain intelligence from external sources without generating traffic on the target's network.

- **Certificate Transparency (CT) Logs:**
    
    - Public repositories of issued SSL/TLS certificates. Parsing the **Subject Alternative Name (SAN)** field reveals historical and active subdomains.
        
- **Search Engine Dorking:**
    
    - Using search engine filters to isolate indexed subdomains (e.g., `site:target.com -www`).
        
- **OSINT & Aggregation Databases:**
    
    - Querying public threat intelligence repositories (e.g., VirusTotal, Shodan, SecurityTrails) that continuously index global DNS data.
        

## 13. Practical Workflow Takeaway

A comprehensive reconnaissance strategy combines both methods:

1. **Phase 1 (Passive):** Establish a base target list stealthily using CT logs and search engines without alerting defenders.
    
2. **Phase 2 (Active):** Perform targeted wordlist brute-forcing against the validated DNS scope to discover unindexed or newly provisioned subdomains.

---

# Active Reconnaissance: Subdomain Brute-Forcing & DNSEnum

## 1. Subdomain Brute-Force Enumeration Overview

Subdomain Brute-Forcing is an active reconnaissance technique that systematically queries candidate hostnames against a target domain using pre-defined wordlists to identify valid, resolving subdomains (`A`/`AAAA` records).

### The 4-Step Brute-Force Process

1. **Wordlist Selection:** Selecting or generating a wordlist containing potential subdomain names based on target context.
    
2. **Iteration & Querying:** An automated script appends each candidate keyword to the root domain (e.g., `word` $\rightarrow$ `word.target.com`).
    
3. **DNS Lookup:** Executing DNS resolution queries (`A`/`AAAA` records) to test if the generated hostname exists.
    
4. **Filtering & Validation:** Valid hostnames returning IP responses are saved, filtered, and checked for active services (e.g., HTTP probing).
    

## 2. Wordlist Selection Strategy

|**Wordlist Type**|**Description**|**Primary Advantage**|
|---|---|---|
|**General-Purpose**|Contains widely used subdomain prefixes (`dev`, `staging`, `admin`, `mail`, `test`).|Excellent for initial broad testing when naming conventions are unknown.|
|**Targeted**|Focuses on specific industries, tech stacks, or regional naming schemes.|Increases speed and reduces false positives.|
|**Custom**|Built manually from target keywords, leaked docs, or OSINT intelligence.|Discovers unique, organization-specific naming patterns.|

## 3. Dedicated Subdomain Brute-Force Toolset

|**Tool**|**Key Capabilities**|
|---|---|
|**`dnsenum`**|Feature-rich Perl script combining record querying, brute-forcing, zone transfers, and web scraping.|
|**`fierce`**|Lightweight DNS discovery tool featuring recursive search and wildcard DNS detection.|
|**`dnsrecon`**|Modular Python tool for enumeration, cache snooping, and customizable export formats.|
|**`amass`**|OWASP framework integrating passive OSINT and active brute-forcing across massive data sets.|
|**`assetfinder`**|Fast, minimalist Golang tool for quick subdomain discovery from various sources.|
|**`puredns`**|High-performance DNS brute-forcer capable of accurately resolving millions of domains while filtering wildcard responses.|

## 4. Deep Dive: `dnsenum`

`dnsenum` is a versatile Perl-based command-line tool designed to map a target's complete DNS footprint in a single execution.

### Key Features

- **DNS Record Enumeration:** Extracts `A`, `AAAA`, `NS`, `MX`, `TXT`, and `SOA` records.
    
- **Automated Zone Transfer (`AXFR`):** Automatically tests all discovered name servers for zone transfer vulnerabilities.
    
- **Dictionary Brute-Forcing:** Performs high-speed subdomain brute-forcing using custom wordlists.
    
- **Google Scraping:** Scrapes search engine results to find extra unindexed subdomains.
    
- **Reverse Lookups & WHOIS:** Resolves IP ranges back to hostnames and queries registration ownership data.
    

### Practical CLI Execution Example

```bash
dnsenum --enum example.com -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -r
```

#### Parameter Breakdown

- `--enum inlanefreight.com`: Sets the target domain and applies default tuning options for general enumeration.
    
- `-f <path>`: Specifies the wordlist location (e.g., SecLists top 20k subdomain list).
    
- `-r`: Enables **recursive brute-forcing** (if `sub.target.com` is discovered, it automatically tests for `dev.sub.target.com`).
    

#### Sample Execution Output

```bash
dnsenum VERSION:1.2.6

-----   example.com   -----

Host's addresses:
__________________
example.com.                       300      IN    A        192.0.2.10

Brute forcing with /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt:
_______________________________________________________________________________________
[www.example.com](https://www.example.com).                   300      IN    A        192.0.2.10
support.example.com.               300      IN    A        192.0.2.11

done.
```

---

# Active Reconnaissance: DNS Zone Transfers (AXFR)

## 1. Concept & Mechanism Overview

A **DNS Zone Transfer** is an administrative mechanism designed to replicate an entire DNS zone file (all domain records and subdomains) from a primary authoritative name server to secondary name servers.

  

- **Purpose:** Ensures high availability, fault tolerance, and data consistency across global name servers.
    
      
    
- **Protocol Detail:** While standard DNS queries use **UDP port 53**, zone transfers rely on **TCP port 53** due to large payload sizes and reliable transfer requirements.
    
      
    

## 2. The 5-Step AXFR Workflow

![image2](<Pasted image 20260808135009.png>)

1. **AXFR Request:** The secondary name server issues a request with query type `AXFR` (Full Zone Transfer).
2. **SOA Record Transfer:** The primary server responds with its **Start of Authority (SOA)** record containing the serial number to verify if the secondary zone is out of date.
3. **Bulk Data Transmission:** The primary server streams every DNS record in the zone sequentially.
4. **Transfer Completion:** The primary server sends a signal indicating the end of the zone transmission.
5. **Acknowledgement (ACK):** The secondary server confirms successful receipt and updates its local zone file.

## 3. The Security Risk: Misconfigured AXFR

If a DNS server lacks Access Control Lists (ACLs) or authentication restrictions, **any arbitrary client can issue an `AXFR` request** and download the entire zone file.


### Leaked Intelligence Impact

- **Complete Subdomain Mapping:** Uncovers unlinked subdomains, development servers, staging environments, and administrative portals.
- **Internal Network Topology:** Leaks internal IP addressing schemes and host-naming conventions.
- **Service Fingerprinting:** Discovers specialized service locations via `SRV` records and internal verification tokens via `TXT` records.

## 4. Practical CLI Execution & Analysis

### Command Syntax

```bash
dig axfr @<Authoritative-Name-Server> <Target-Domain>
```

### Real-World Testing Example

> **Note:** `zonetransfer.me` is an authorized public testing environment managed by DigiNinja for demonstrating AXFR risks.

```bash
dig axfr @nsztm1.digi.ninja zonetransfer.me
```

### Execution Output Breakdown

```bash
; <<>> DiG 9.18.12 <<>> axfr @nsztm1.digi.ninja zonetransfer.me
; (1 server found)
;; global options: +cmd
zonetransfer.me.    7200    IN  SOA nsztm1.digi.ninja. robin.digi.ninja. 2019100801 172800 900 1209600 3600
zonetransfer.me.    300     IN  HINFO "Casio fx-700G" "Windows XP"
zonetransfer.me.    301     IN  TXT "google-site-verification=tyP28J7JAUHA9fw2sHXMgcCC0I6XBmmoVi04VlMewxA"
zonetransfer.me.    7200    IN  MX  0 ASPMX.L.GOOGLE.COM.
zonetransfer.me.    7200    IN  A   5.196.105.14
zonetransfer.me.    7200    IN  NS  nsztm1.digi.ninja.
_sip._tcp.zonetransfer.me. 14000 IN SRV 0 0 5060 www.zonetransfer.me.
canberra-office.zonetransfer.me. 7200 IN A 202.14.81.230
...
;; Query time: 10 msec
;; SERVER: 81.4.108.41#53(nsztm1.digi.ninja) (TCP)
;; WHEN: Mon May 27 18:31:35 BST 2024
;; XFR size: 50 records (messages 1, bytes 2085)
```

#### Key Elements Identified in Output

- **`SOA` Record:** Indicates the authoritative primary server (`nsztm1.digi.ninja`).
- **`SRV` Record:** Identifies internal VoIP/SIP infrastructure operating on port `5060`.
- **Branch Office Endpoint:** Reveals physical network asset (`canberra-office.zonetransfer.me` $\rightarrow$ `202.14.81.230`).
- **`XFR size`:** Replicated 50 complete DNS records in a single request.

## 5. Defense & Mitigation Strategies

- **Restrict Transfers via ACLs:** Configure DNS daemons (e.g., BIND) to allow zone transfers strictly to explicit secondary name server IP addresses.

```bash
// BIND configuration snippet (/etc/bind/named.conf.options) allow-transfer { 192.0.2.50; }; // Only secondary NS IP allowed
```

- **Implement TSIG Authentication:** Enforce **Transaction Signatures (TSIG)** requiring secondary servers to authenticate using a cryptographic shared key before executing `AXFR` requests

# Active Reconnaissance: Virtual Hosts (VHosts) & Enumeration

## 1. Virtual Hosting Concept Overview

Modern web servers (e.g., Apache, Nginx, IIS) are designed to host multiple websites or web applications on a single physical server and IP address. This is achieved through **Virtual Hosting**, which dynamically routes incoming requests to distinct web application document roots.

### VHosts vs. Subdomains: Key Differences

|**Feature**|**Subdomain**|**Virtual Host (VHost)**|
|---|---|---|
|**Primary Layer**|**DNS Layer**|**Web Server Configuration Layer**|
|**Resolution**|Requires a public or internal DNS record (`A`/`AAAA`/`CNAME`).|Handled internally by web server rules based on HTTP headers.|
|**Public Visibility**|Listed in public DNS zone files or CT logs if publicly indexed.|Can exist without any DNS record (internal/hidden VHosts).|
|**Local Access**|Resolves automatically via global DNS hierarchy.|Accessible locally by overriding the `/etc/hosts` file (`IP domain.com`).|

> **Security Significance:** Many internal, staging, or administrative VHosts lack public DNS entries. **VHost Fuzzing** enables security testers to uncover hidden internal application targets by probing web servers with varying HTTP headers against a known IP.

## 2. How VHost Routing Works (The HTTP `Host` Header)

Web servers inspect the **`Host:` HTTP Header** included in every HTTP/1.1+ request sent by a browser to determine which site content to serve from its `DocumentRoot`.

![image4](<Pasted image 20260808164116.png>)

### Example Apache Configuration


```bash
# Example of name-based virtual host configuration in Apache
<VirtualHost *:80>
    ServerName www.example.com
    DocumentRoot /var/www/main_site
</VirtualHost>

<VirtualHost *:80>
    ServerName dev.example.com
    DocumentRoot /var/www/dev_site
</VirtualHost>
```

## 3. Types of Virtual Hosting

|**Type**|**Mechanism**|**Pros**|**Cons**|
|---|---|---|---|
|**Name-Based VHosting**|Differentiates sites solely via the HTTP `Host` header on a single IP address.|Highly cost-effective, easy setup, scalable.|Requires HTTP/1.1+ support; historic SSL/TLS SNI limitations.|
|**IP-Based VHosting**|Assigns a dedicated, unique IP address to each hosted site on the server.|Protocol-independent, strong isolation per IP.|Expensive, consumes multiple IPv4 addresses, scales poorly.|
|**Port-Based VHosting**|Binds different websites to distinct network ports on the same IP (e.g., `:80`, `:8080`).|Conserves IP addresses when naming options are constrained.|Non-standard; requires users to specify explicit port numbers in URLs.|

## 4. VHost Discovery & Fuzzing Toolset

Specialized web fuzzing tools automate VHost discovery by sending high-volume HTTP requests with custom `Host` header variations to a target IP address and analyzing response status codes and sizes.

|**Tool**|**Language**|**Key Capabilities**|
|---|---|---|
|**`gobuster`**|Go|Multi-purpose fuzzer featuring a dedicated `vhost` enumeration mode. Fast and highly reliable.|
|**`feroxbuster`**|Rust|High-speed recursive fuzzer with automatic wildcard detection and response filtering.|
|**`ffuf`**|Go|Flexible web fuzzer; allows precise header manipulation via `Host: FUZZ.example.com`.|

## 5. Deep Dive: VHost Fuzzing with `gobuster`

`gobuster vhost` systematically cycles through a wordlist, prepending keywords to a base domain to test for valid HTTP responses from hidden VHosts.

### Command Syntax & Flags

```bash
gobuster vhost -u http://<TARGET_IP_OR_DOMAIN> -w <WORDLIST_PATH> --append-domain
```

#### Essential Flags

- `-u`: Specifies the target URL or destination IP address.
    
- `-w`: Defines the wordlist path (e.g., SecLists subdomain wordlists).
    
- `--append-domain`: **Required in Gobuster v3.6+**; automatically appends the base domain specified in `-u` to each wordlist item (e.g., `word` $\rightarrow$ `word.example.com`).
    
- `-t`: Sets the number of concurrent threads (default: 10).
    
- `-k`: Ignores invalid SSL/TLS certificate errors (useful for HTTPS targets).
    
- `-o`: Saves execution results to an output text file.
    

### Practical Execution Example

```bash
gobuster vhost -u http://example.com:8080 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt --append-domain -t 20
```

#### Sample Execution Output

```bash
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:             http://example.com:8080
[+] Method:          GET
[+] Threads:         20
[+] Wordlist:        /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
[+] User Agent:      gobuster/3.6
[+] Timeout:         10s
[+] Append Domain:   true
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
Found: forum.example.com:8080 Status: 200 [Size: 100]
Found: dev.example.com:8080 Status: 200 [Size: 4520]
[...]
Progress: 114441 / 114442 (100.00%)
===============================================================
Finished
===============================================================
```

> **Operational Note:** VHost fuzzing generates significant web server log entries and may trigger Web Application Firewalls (WAF) or Intrusion Detection Systems (IDS). Adjust thread rates (`-t`) and user agents when stealth is required.

# Passive Reconnaissance: Certificate Transparency (CT) Logs

## 1. Concept Overview & Purpose

**Certificate Transparency (CT)** is an open, append-only, public cryptographic logging framework designed to log every SSL/TLS certificate issued by Certificate Authorities (CAs).

- **The Problem Solved:** CAs can accidentally or maliciously issue misconfigured or "rogue" certificates, enabling Man-in-the-Middle (MitM) attacks or domain spoofing.
    
- **The Solution:** CT logs act as an immutable global registry, creating public visibility and accountability across the entire Web Public Key Infrastructure (Web PKI).
    

## 2. Technical Lifecycle & Signed Certificate Timestamps (SCT)

```
[Domain Owner] ---> Request Cert ---> [Certificate Authority (CA)]
                                                  |
                                        1. Issue Pre-Certificate
                                                  v
                                          [CT Logs (Public)]
                                                  |
                                        2. Return Signed Cert Timestamp (SCT)
                                                  v
[Client Browser] <--- Present Cert + SCT <--- [Web Server]
       |
3. Validate SCT against public CT Log
```

1. **Pre-Certificate Issuance:** The CA validates domain ownership and generates an initial "pre-certificate".
    
2. **Log Submission:** The CA submits the pre-certificate to multiple independent, append-only CT logs.
    
3. **Signed Certificate Timestamp (SCT):** Each CT log returns an SCT, acting as cryptographic proof that the certificate will be published within a specified timeframe.
    
4. **SCT Embedding:** The CA embeds the SCT into the final SSL/TLS certificate delivered to the web server.
    
5. **Browser & Auditor Verification:** Client browsers verify the SCT during the TLS handshake. Independent auditors continuously monitor logs for unauthorized domain certificates.
    

## 3. Integrity Assurance: Merkle Tree Structure

CT logs enforce data immutability and tamper resistance using cryptographic **Merkle Trees** (binary hash trees).

```
                      [ Root Hash ]  <--- Represents Entire Log State
                       /         \
              [ Hash 1 ]         [ Hash 2 ]
               /      \           /      \
          [Cert 1]  [Cert 2]  [Cert 3]  [Cert 4]  <--- Leaf Nodes (Certificates)
```

- **Leaf Nodes:** Individual SSL/TLS certificates or pre-certificates.
    
- **Internal Nodes:** Hashes of concatenated child node values.
    
- **Root Hash:** A single master cryptographic hash representing the entire state of the log.
    
- **Auditability (Merkle Proofs):** Anyone can verify that a certificate exists in the log via a cryptographic path without downloading the entire database. Changing even a single bit in any certificate alters the Root Hash instantly.
    

## 4. Reconnaissance Value of CT Logs

Unlike dictionary brute-forcing—which relies on guessing active subdomains—CT logs offer a **definitive historical archive** of all certificates issued for a target root domain and its subdomains.

- **Complete Asset Mapping:** Discovers unlinked, non-indexed, or internal subdomains listed in the certificate's **Subject Alternative Name (SAN)** field.
    
- **Zero Footprint:** Purely passive; queries are sent to public CT aggregation databases, never reaching target servers.
    
- **Legacy Asset Identification:** Exposes subdomains tied to expired or historical certificates, which often host forgotten, unpatched software.
    

## 5. CT Log Enumeration Tools Comparison

|**Tool / Platform**|**Access Model**|**Primary Capabilities**|**Recon Use Case**|
|---|---|---|---|
|**`crt.sh`**|Web Interface / JSON API|Free, no registration required; simple domain search and raw output parsing.|Fast passive subdomain enumeration and bash scripting pipelines.|
|**Censys**|Search Engine / API|Advanced filtering by IP, domain, and certificate attributes (Free tier available).|Deep infrastructure mapping and cross-referencing certs with open ports.|

## 6. Practical CLI Automation (`crt.sh` + `curl` + `jq`)

You can query the `crt.sh` JSON API directly from the terminal to automate passive subdomain extraction and filter specific naming patterns (e.g., discovering `dev` subdomains).

### Command Syntax

```bash
curl -s "https://crt.sh/?q=example.com&output=json" | jq -r '.[] | select(.name_value | contains("dev")) | .name_value' | sort -u
```

### Pipeline Parameter Breakdown

- `curl -s "[https://crt.sh/?q=example.com&output=json](https://crt.sh/?q=example.com&output=json)"`: Silently fetches the complete certificate record history for `example.com` in JSON format.
    
- `jq -r '.[] | select(.name_value | contains("dev")) | .name_value'`: Parses the JSON array, filters entries where the `name_value` field contains the keyword `"dev"`, and outputs raw strings (`-r`).
    
- `sort -u`: Sorts the resulting hostnames alphabetically and removes duplicate entries.
    

### Sample Execution Output

```bash
*.dev.example.com
*.newdev.example.com
dev.example.com
devvm101.internal.example.com
secure-dev.example.com
```

# Passive & Active Reconnaissance: Technology Fingerprinting

## 1. Concept Overview & Strategic Value

**Technology Fingerprinting** is the process of extracting technical signatures from a target web application, web server, and underlying operating system. Similar to physical fingerprints, software components display unique behaviors, response headers, and structural patterns that expose the target's underlying **Tech Stack**.

### Strategic Importance in Penetration Testing

- **Targeted Exploitation:** Identifies specific software versions to query CVE databases for known public exploits, eliminating blind trial-and-error.
- **Misconfiguration Identification:** Uncovers outdated software, default installation templates, unhardened HTTP headers, and exposed admin panels.
- **Attack Surface Prioritization:** Helps rank multiple targets based on vulnerability likelihood and technology complexity.
- **Attack Surface Mapping:** Combines tech-stack insights with broader network discovery to build a complete target profile.

## 2. Fingerprinting Methodologies

|**Technique**|**Mechanism**|**Primary Indicators**|
|---|---|---|
|**Banner Grabbing**|Fetching HTTP service banners without requesting full web page bodies.|`Server: Apache/2.4.41 (Ubuntu)`, software version strings.|
|**HTTP Header Analysis**|Inspecting custom and non-standard HTTP response headers.|`X-Powered-By: PHP/8.1`, `X-Redirect-By: WordPress`.|
|**Response Probing**|Sending custom HTTP requests to elicit unique error messages or behaviors.|Framework-specific 404 pages, custom stack traces.|
|**Content & DOM Inspection**|Analyzing HTML structure, script paths, and meta tags.|Comments, copyright headers, specific paths (`/wp-json/`, `/static/js/`).|

## 3. Fingerprinting & Profiling Toolset

| **Tool**         | **Type**            | **Key Capabilities**                                                                              |
| ---------------- | ------------------- | ------------------------------------------------------------------------------------------------- |
| **`Wappalyzer`** | Browser Ext / API   | Instantly detects CMSs, web frameworks, analytics tools, and JavaScript libraries.                |
| **`BuiltWith`**  | OSINT Web Platform  | Generates deep technology profiles, host histories, and third-party tracking tags.                |
| **WhatWeb**      | CLI Utility         | Uses a database of over 10,000 plugins to identify web technologies and server versions.          |
| **`Nmap` (NSE)** | CLI Network Scanner | Uses service detection (`-sV`) and NSE scripts (`http-enum`, `http-headers`) for deep inspection. |
| **`Netcraft`**   | Web Platform        | Provides hosting history, SSL details, and infrastructure risk reports.                           |
| **`wafw00f`**    | CLI Utility         | Fingerprints Web Application Firewalls (WAFs) to determine active protective layers.              |
| **`nikto`**      | CLI Web Scanner     | Identifies outdated server software, default files, misconfigurations, and CMS installations.     |

## 4. Hands-On Fingerprinting Workflow

### Step 1: Banner Grabbing via `curl`

Request only HTTP headers (`-I` or `--head`) and follow HTTP redirect chains (`301`/`302`) to extract server signatures.


```bash
# Check primary HTTP response headers
curl -I http://example.com

# Follow redirect destination
curl -I https://www.example.com
```

#### Sample Execution Output

```bash
HTTP/1.1 200 OK
Date: Fri, 08 Aug 2026 12:00:00 GMT
Server: Apache/2.4.41 (Ubuntu)
X-Redirect-By: WordPress
Link: <https://www.example.com/wp-json/>; rel="https://api.w.org/"
Content-Type: text/html; charset=UTF-8
```

> **Key Intelligence Extracted:**
> - **Web Server:** `Apache 2.4.41` running on `Ubuntu Linux`.
> - **Content Management System (CMS):** `WordPress` (exposed via `X-Redirect-By` and `wp-json` REST API endpoint).

### Step 2: Web Application Firewall (WAF) Detection (`wafw00f`)

Before executing aggressive fuzzing or vulnerability scans, verify whether a WAF is filtering incoming traffic to adapt request rates and evasion techniques.

#### Installation

```bash
pip3 install git+https://github.com/EnableSecurity/wafw00f
```

#### Execution

```bash
wafw00f https://example.com
```

#### Sample Execution Output

```bash
[+] Checking https://example.com
[+] The site https://example.com is behind Wordfence (Defiant) WAF.
[~] Number of requests: 2
```

### Step 3: Software Identification Scanning (`nikto`)

Execute `nikto` with software identification tuning (`-Tuning b`) to isolate version detection and configuration checks without running full vulnerability checks.

#### Execution Syntax

```bash
nikto -h example.com -Tuning b
```

- **`-h`**: Target hostname or IP address.
- **`-Tuning b`**: Restricts scan modules strictly to **Software Identification**.

#### Sample Execution Output Breakdown


```bash
- Nikto v2.5.0
---------------------------------------------------------------------------
+ Target IP:          192.0.2.10
+ Target Hostname:    www.example.com
+ Target Port:        443
---------------------------------------------------------------------------
+ Server: Apache/2.4.41 (Ubuntu)
+ The site uses TLS and the Strict-Transport-Security HTTP header is not defined.
+ The X-Content-Type-Options header is not set.
+ Uncommon header 'x-redirect-by' found, with contents: WordPress.
+ Apache/2.4.41 appears to be outdated (current is at least 2.4.59).
+ /license.txt: License file found may identify site software.
+ /: A Wordpress installation was found.
+ /wp-login.php: Wordpress login found.
---------------------------------------------------------------------------
```

#### Key Findings Analysis

1. **Dual Stack Resolution:** Resolves IPv4 (`192.0.2.10`) and IPv6 (`2001:db8::10`) targets.
2. **Outdated Component:** Apache version (`2.4.41`) is end-of-life / outdated compared to main-line releases.
3. **Missing Security Headers:** Lacks `Strict-Transport-Security` (HSTS) and `X-Content-Type-Options` headers.
4. **Targeted CMS Vectors:** Confirmed WordPress instance with public endpoints (`/wp-login.php`, `/license.txt`).

# Active Reconnaissance: Web Crawling (Spidering)

## 1. Concept Overview & Traversal Logic

**Web Crawling** (or **Spidering**) is the automated, algorithmic process of systematically navigating web applications by following hyperlinked references from page to page.

- **Mechanism:** Crawling begins with a **Seed URL** (e.g., the web root). The crawler fetches the page, parses its content, extracts all embedded hyperlinks, appends them to a processing queue, and recursively requests each newly discovered URL.
    
- **Crawling vs. Fuzzing Distinction:**
    
    - **Fuzzing (Brute-Forcing):** Relies on predictive wordlists to guess unlinked or hidden paths (e.g., `/admin`, `/dev`).
        
    - **Crawling (Spidering):** Programmatically follows existing, linked references embedded within the application's HTML, JavaScript, and metadata.
        

## 2. Crawling Traversal Strategies

Crawling behavior is governed by two fundamental traversal algorithms based on the target scope:

|**Strategy**|**Traversal Behavior**|**Strategic Recon Use Case**|
|---|---|---|
|**Breadth-First Search (BFS)**|Visits all adjacent links at the current depth level before descending deeper into the directory tree.|Ideal for mapping high-level web architecture and gaining a broad initial footprint.|
|**Depth-First Search (DFS)**|Follows a single link path as deep as possible into nested subdirectories before backtracking to alternate links.|Useful for deeply nested application structures, specific file trees, or targeted endpoint discovery.|

## 3. High-Value Reconnaissance Artifacts

Crawling scripts extract various embedded data points beyond raw HTML pages:

### Key Extracted Artifacts

- **Links (Internal & External):**
    
    - _Internal Links:_ Map application routing, site topology, and unlinked endpoints.
        
    - _External Links:_ Identify third-party dependencies, hosted asset buckets, and external SaaS integrations.
    
- **HTML/JS Developer Comments:** Often leak sensitive information, including internal IP addresses, developer names, old software version notes, or hardcoded credentials.
    
- **Page Metadata:** Metadata tags (`<meta>`) provide author names, frameworks, page creation dates, and technology descriptions.
    
- **Sensitive File Exposure:** Searches for exposed configuration or backup files accidentally linked or referenced within source code:
    
    - **Backup Files:** `.bak`, `.old`, `.swp`, `~`
        
    - **Configuration Files:** `web.config`, `settings.php`, `config.json`
        
    - **Log Files:** `error_log`, `access.log`, `debug.log`


## 4. Contextual Correlation & Intelligence Synthesis

Raw data points extracted during web crawling yield maximum security value when correlated holistically:

```
[ Crawled Link: /files/ ]  +  [ HTML Comment: "Backup file server" ]
                                     |
                                     v
                 [ Action: Manual Directory Inspection ]
                                     |
                                     v
      [ Vulnerability Uncovered: Directory Listing Enabled ]
                     Exposing: internal_db.bak & API Keys
```

- **Connecting the Dots:** An isolated HTML comment referencing an internal file server may appear harmless on its own. However, if crawling reveals an exposed endpoint like `/files/`, combining these two data points leads directly to identifying enabled directory browsing or exposed sensitive backups.
- **Strategic Approach:** Modern web reconnaissance requires treating all extracted links, comments, and metadata as interrelated clues rather than isolated findings.


## 5. robots.txt Analysis

The **`robots.txt`** file is a plain text document located in the web root directory (e.g., `[https://example.com/robots.txt](https://example.com/robots.txt)`) that adheres to the **Robots Exclusion Standard**. It serves as an etiquette guide for web crawlers and automated bots, declaring which parts of a website can or cannot be accessed and crawled.

- **Mechanism:** Legitimate crawlers (like search engine bots) fetch `robots.txt` before parsing a website's content to check access permissions.
    
- **Enforcement:** `robots.txt` is **not an access control security mechanism**. It does not enforce technical permissions or block HTTP access; malicious bots can freely ignore its directives.
    

## 6. File Structure & Core Directives

A `robots.txt` file consists of directive blocks separated by blank lines. Each block targets specific **User-agents** (crawlers).

|**Directive**|**Description**|**Example Syntax**|
|---|---|---|
|**`User-agent`**|Specifies the target crawler name (`*` applies to all bots).|`User-agent: Googlebot`|
|**`Disallow`**|Specifies relative paths or directory trees off-limits to crawlers.|`Disallow: /admin/`|
|**`Allow`**|Explicitly permits access to a subpath within a disallowed directory.|`Allow: /admin/public/`|
|**`Crawl-delay`**|Requests a delay (in seconds) between consecutive HTTP requests to limit server load.|`Crawl-delay: 10`|
|**`Sitemap`**|Provides the absolute URL to the XML sitemap for efficient indexing.|`Sitemap: [https://example.com/sitemap.xml](https://example.com/sitemap.xml)`|

## 7. Security Reconnaissance Value

While designed to prevent search engine indexing, `robots.txt` frequently acts as an information leak for penetration testers and security analysts:

- **Uncovering Hidden Endpoints:** Paths listed under `Disallow:` often reveal sensitive, unlinked directories that administrators want hidden from public search engines (e.g., `/admin/`, `/backup/`, `/dev/`, `/private/`).
    
- **Site Architecture Mapping:** Analyzes allowed and disallowed trees to map internal directory structures and unlinked sub-applications.
    
- **XML Sitemap Discovery:** The `Sitemap:` directive points directly to XML files that contain comprehensive lists of active application URLs.
    
- **Honeypot Identification:** Security-conscious targets may include fake `Disallow` paths acting as honeypots to catch aggressive scanners that blindly visit every listed route.
    

## 8. Practical Parsing Example

### Sample `robots.txt` File

Plaintext

```
User-agent: *
Disallow: /admin/
Disallow: /private/
Allow: /public/

User-agent: Googlebot
Crawl-delay: 10

Sitemap: https://www.example.com/sitemap.xml
```

### Intelligence Breakdown

1. **Targeted Endpoints:** Identifies potential administrative portals (`/admin/`) and sensitive content storage (`/private/`).
    
2. **Access Exclusions:** All crawlers (`*`) are requested to stay out of restricted folders, but `/public/` inside allowed spaces remains accessible.
    
3. **Throttling Rules:** Identifies that `Googlebot` is explicitly rate-limited to 1 request every 10 seconds.
    
4. **Sitemap Asset:** Exposes `[https://www.example.com/sitemap.xml](https://www.example.com/sitemap.xml)`, providing a pre-built directory map for further crawling.

## 9. Well-Known URIs (.well-known)

Defined in **RFC 8615**, the **`.well-known`** URI mechanism acts as a standardized directory located at the root of a web server (`/.well-known/`). It provides a predictable location for automated tools, browsers, and security researchers to discover site metadata, protocol configurations, and security policies.

- **Purpose:** Simplifies service discovery by eliminating the need to guess non-standard file paths or configuration routes.
    
- **Registry:** Maintained globally by the Internet Assigned Numbers Authority (**IANA**).
    

## 10. Notable IANA-Registered Well-Known URIs

|**URI Suffix**|**Standard / Reference**|**Purpose & Reconnaissance Value**|
|---|---|---|
|**`security.txt`**|**RFC 9116**|Discloses vulnerability disclosure policies, PGP keys, security contact emails, and bounty program scope.|
|**`change-password`**|W3C Specification|Provides a standardized URL redirecting users to the application's password-reset page.|
|**`openid-configuration`**|OpenID Connect Discovery|Exposes complete OpenID Connect (OIDC) identity provider metadata, endpoints, and supported features.|
|**`assetlinks.json`**|Google Digital Asset Links|Verifies ownership relationships between web domains and mobile applications (Android APKs).|
|**`mta-sts.txt`**|**RFC 8461**|Outlines Mail Transfer Agent Strict Transport Security (MTA-STS) policies for secure SMTP email delivery.|

## 11. Reconnaissance & Penetration Testing Value

Checking `/.well-known/` endpoints during reconnaissance reveals pre-mapped administrative, security, and authentication configurations without requiring active brute-forcing:

- **Instant Endpoint Mapping:** Exposes sensitive authentication and API routes (e.g., OAuth token/authorization endpoints).
    
- **Cryptographic Asset Discovery:** Uncovers paths to JSON Web Key Sets (`jwks_uri`), which reveal the public keys used to verify tokens.
    
- **Security Scope Assessment:** Identifies supported encryption/signing algorithms (e.g., `RS256`), OAuth response types, and permission scopes.
    

## 12. Deep Dive: OpenID Connect Discovery (`openid-configuration`)

Applications utilizing OpenID Connect (an identity layer built on OAuth 2.0) expose their provider configuration at `[https://example.com/.well-known/openid-configuration](https://example.com/.well-known/openid-configuration)`.

### Sample OIDC Discovery Response

```JSON
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth2/authorize",
  "token_endpoint": "https://example.com/oauth2/token",
  "userinfo_endpoint": "https://example.com/oauth2/userinfo",
  "jwks_uri": "https://example.com/oauth2/jwks",
  "response_types_supported": ["code", "token", "id_token"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "scopes_supported": ["openid", "profile", "email"]
}
```

### Intelligence Extraction Breakdown

```
             [ /.well-known/openid-configuration ]
                               |
       +-----------------------+-----------------------+
       |                       |                       |
       v                       v                       v
[ Endpoint Discovery ]   [ Crypto Keys ]    [ Policy & Capabilities ]
- Auth Endpoint          - jwks_uri          - Response Types (code, token)
- Token Endpoint                             - Supported Scopes (email, profile)
- Userinfo Endpoint                          - Signing Algorithms (RS256)
```

1. **Targeted Endpoints (`authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`):** Provides exact API routes for testing OAuth vulnerabilities (e.g., open redirects, token leakage, account takeover via misconfigured scopes).
    
2. **JSON Web Key Set (`jwks_uri`):** Directs testers to the public cryptographic keys used to sign `id_token` JWTs, enabling verification testing or token tampering analysis.
    
3. **Algorithm & Scope Profiles (`scopes_supported`, `id_token_signing_alg_values_supported`):** Details supported permissions and cryptosystems, highlighting potential legacy algorithms (e.g., `none` algorithm vulnerability testing).

## 13. Web Crawlers & Frameworks Overview

Automated web crawlers systematically browse web applications to map application structures and harvest data.

|**Tool**|**Type / Platform**|**Key Capabilities & Reconnaissance Value**|
|---|---|---|
|**Burp Suite Spider**|Integrated Proxy Tool|Active crawler designed to map web applications, identify hidden endpoints, and uncover potential vulnerabilities.|
|**OWASP ZAP**|Free & Open-Source Proxy|Features automated and manual spidering modes to traverse web applications and identify security flaws.|
|**Scrapy**|Python Framework|Flexible and scalable framework for building custom web spiders to extract structured data and automate data processing.|
|**Apache Nutch**|Java Enterprise Crawler|Highly scalable, open-source crawler built for large-scale, web-wide, or enterprise domain crawling.|

## 14. Ethical Crawling Practices

- **Authorization:** Always secure explicit authorization prior to crawling target web applications.
    
- **Resource Preservation:** Exercise caution regarding target server bandwidth and CPU usage by throttling request rates to avoid overwhelming infrastructure.

## 15. Practical Execution: Scrapy & `ReconSpider`

`ReconSpider` is a custom Scrapy script built to automate data harvesting against target domains.

### Step 1: Environment Setup & Installation

Install the Scrapy framework using Python's package manager:

```bash
pip3 install scrapy
```

### Step 2: Download & Extract `ReconSpider`

Fetch and extract the custom spider archive:

```bash
wget -O ReconSpider.zip https://academy.hackthebox.com/storage/modules/144/ReconSpider.v1.2.zip
unzip ReconSpider.zip
```

### Step 3: Execution

Run the script against the target domain:

```bash
python3 ReconSpider.py http://example.com
```

## 16. Output Parsing: `results.json` Architecture

Upon execution completion, `ReconSpider` aggregates harvested data into `results.json`.

```JSON
{
    "emails": [
        "user@example.com"
    ],
    "links": [
        "https://www.example.com/about/"
    ],
    "external_files": [
        "https://www.example.com/assets/doc.pdf"
    ],
    "js_files": [
        "https://www.example.com/js/app.js"
    ],
    "form_fields": [],
    "images": [
        "https://www.example.com/img/logo.png"
    ],
    "videos": [],
    "audio": [],
    "comments": [
        "<!-- Internal staging server note -->"
    ]
}
```

### Schema Key Breakdown

|**Key Name**|**Target Data Type Extracted**|**Reconnaissance Utility**|
|---|---|---|
|**`emails`**|Email addresses harvested from domain content.|Target creation for phishing and OSINT employee profiling.|
|**`links`**|Internal and external hyperlinks found within the scope.|Maps application topology and external service dependencies.|
|**`external_files`**|External document links (e.g., PDF, DOCX).|Metadata analysis (author names, software versions).|
|**`js_files`**|Paths to JavaScript source files.|Endpoint discovery, hidden API routes, and hardcoded keys.|
|**`form_fields`**|HTML input form parameters.|Mapping potential injection points (SQLi, XSS, CSRF).|
|**`images`**|Image asset URLs.|Uncovering hidden directories or EXIF metadata.|
|**`videos` / `audio`**|Embedded media asset paths.|Discovering auxiliary asset storage buckets.|
|**`comments`**|HTML source code comments.|Uncovering sensitive developer notes and internal infrastructure details.|
# Passive Reconnaissance: Search Engine Discovery & Google Dorking

## 1. Concept Overview & Strategic Value

**Search Engine Reconnaissance** leverages the extensive web indexing capability of public search engines (Google, Bing, DuckDuckGo) as a passive **Open Source Intelligence (OSINT)** gathering vector.

- **Mechanism:** Queries public search engine indexes to discover hidden assets, sensitive documents, and exposed application routes without sending a single request directly to the target's web server.
    
- **Strategic Value:**
    
    - **Zero Footprint:** Completely passive; web server security logs record traffic coming from search engine crawlers, not the investigator.
        
    - **Broad Coverage:** Uncovers historically indexed endpoints, forgotten dev environments, and cached pages.
        
    - **Primary Applications:** Security posture assessment, threat intelligence mapping, sensitive data exposure auditing, and asset discovery.
        
- **Limitations:** Bound by what search engine spiders have indexed; protected or dynamically restricted content may remain hidden.

## 2. Advanced Search Operators Reference

Search operators refine search query logic to isolate specific file types, directory paths, and header titles across indexed web spaces.

|**Operator**|**Syntax Example**|**Technical Purpose / Operational Value**|
|---|---|---|
|**`site:`**|`site:example.com`|Restricts search results strictly to the specified domain or TLD.|
|**`inurl:`**|`inurl:login`|Filters results for URLs containing specific keywords.|
|**`allinurl:`**|`allinurl:admin panel`|Requires all specified keywords to exist within the URL string.|
|**`filetype:` / `ext:`**|`filetype:pdf`|Restricts results to specific file extensions (`pdf`, `doc`, `xls`, `log`).|
|**`intitle:`**|`intitle:"index of"`|Searches for specific terms within the HTML `<title>` tag.|
|**`allintitle:`**|`allintitle:confidential report`|Requires all listed terms to appear inside the HTML title.|
|**`intext:` / `inbody:`**|`intext:"password reset"`|Searches for specific keywords within the page body text.|
|**`allintext:`**|`allintext:admin password reset`|Forces all keywords to appear inside the body text.|
|**`cache:`**|`cache:example.com`|Displays the search engine's cached snapshot of a page.|
|**`link:`**|`link:example.com`|Identifies external web pages linking to the target URL.|
|**`related:`**|`related:example.com`|Finds domains with similar technological or structural footprints.|
|**`numrange:` / `..`**|`price 100..500`|Searches for numbers within a specified numeric range.|
|**`" "` (Quotes)**|`"api key"`|Forces an exact string match.|
|**`-` (Minus)**|`site:example.com -inurl:login`|Excludes specific terms or paths from search results.|
|**`*` (Wildcard)**|`site:example.com filetype:pdf user*`|Acts as a wildcard placeholder for any word or string.|
|**`OR` / `AND`**|`tech1 OR tech2`|Applies logical conjunctions to expand or restrict search scope.|

## 3. Google Dorking (Google Hacking)

**Google Dorking** is the practice of combining advanced search operators into specialized query strings to reveal exposed credentials, database dumps, administrative panels, and vulnerable software installations.

### Common Reconnaissance Dork Patterns

#### 1. Administrative Portals & Login Interfaces

```
site:example.com inurl:login
site:example.com (inurl:admin OR inurl:login OR inurl:portal)
site:example.com intitle:"Dashboard [Admin]"
```

#### 2. Sensitive Document Exposure

```
site:example.com filetype:pdf "confidential"
site:example.com (filetype:xls OR filetype:xlsx OR filetype:csv) "password"
site:example.com filetype:doc "internal use only"
```

#### 3. Configuration & Environment Leaks

```
site:example.com inurl:config.php
site:example.com ext:env "DB_PASSWORD"
site:example.com (ext:conf OR ext:cnf OR ext:ini)
```

#### 4. Database Dumps & Backup Archives

```
site:example.com filetype:sql
site:example.com (inurl:backup OR inurl:dump) ext:zip
site:example.com "index of /" "db.sqlite"
```

> **Primary OSINT Resource:** The **Google Hacking Database (GHDB)**, maintained by Exploit-DB, serves as the global repository for community-curated Google Dork signatures categorized by vulnerability type.


# Passive Reconnaissance: Web Archives (Wayback Machine)

## 1. Concept Overview

The **Wayback Machine** is a digital archive built and maintained by the non-profit organization **Internet Archive** (active since 1996). It systematically captures, indexes, and stores time-stamped snapshots of global web applications, including raw HTML, CSS, JavaScript, and static media assets.

- **Primary Function:** Allows security researchers and OSINT analysts to query a target domain's historical digital footprint across specific timeline intervals.
    

## 2. The 3-Step Archival Lifecycle

```
[ Automated Crawlers ] ---> 1. Crawl (Follow links & download page resources)
                                  |
                                  v
[ Internet Archive Storage ] -> 2. Archive (Store time-stamped snapshots & assets)
                                  |
                                  v
[ Security Analyst ] ---------> 3. Access (Query historical URLs & offline analysis)
```

1. **Crawling:** Automated bots systematically traverse the web, downloading complete web page instances and associated asset files.
    
2. **Archiving:** Downloaded assets are preserved alongside precise temporal metadata (timestamps). Archival frequency ranges from daily to monthly based on domain traffic, updates, and indexing priority.
    
3. **Accessing:** Analysts query historical snapshots via the web interface or API, browse historical application states, or download complete static site mirrors for offline inspection.
    

## 3. Reconnaissance Value & OSINT Utility

|**Recon Category**|**Intelligence Extracted**|**Technical Value**|
|---|---|---|
|**Hidden Asset Discovery**|Deleted web pages, legacy subdomains, forgotten backup files (`.bak`, `.zip`), and deprecated endpoints.|Identifies legacy assets that may still exist on the server but are no longer linked on the live site.|
|**Change & Trend Tracking**|Structural changes, CMS migrations, past directory layouts, and software updates over time.|Helps pinpoint when specific technologies or security configurations were introduced or altered.|
|**OSINT Data Mining**|Historical employee directories, email formats, internal phone lists, and legacy API documentation.|Provides target profiling data for social engineering, password spraying, or API endpoint mapping.|
|**Stealth Reconnaissance**|Complete passive analysis executed against `web.archive.org` storage layers.|Generates **zero traffic** or log entries on the target's primary web servers and security systems.|

## 4. Operational Limitations

- **Incomplete Coverage:** Does not capture every page on the internet; prioritizes high-traffic, public, or culturally significant domains.
    
- **Exclusion Constraints:** Domain owners can request removal or block crawlers via historical `robots.txt` configurations or formal opt-out requests.
    
- **Dynamic Content Failures:** Complex, dynamic JavaScript applications, API endpoints requiring authentication, and backend database interactions are rarely captured completely.

# Automated Reconnaissance Frameworks & FinalRecon

## 1. Concept Overview: Why Automate Reconnaissance?

Manual reconnaissance, while thorough, can be time-consuming and prone to human oversight. Automated reconnaissance leverages programmatic scripts and frameworks to streamline target discovery, ensuring speed, repeatability, and comprehensive attack surface coverage.

### Core Benefits of Recon Automation

- **Efficiency & Speed:** Executes repetitive tasks (DNS lookups, header checks, crawling) in seconds rather than hours.
- **Scalability:** Scales enumeration workflows seamlessly across vast target scopes, broad IP ranges, and hundreds of subdomains.
- **Consistency & Accuracy:** Enforces standardized testing procedures, eliminating human error and ensuring reproducible findings.
- **Multi-Vector Coverage:** Combines distinct recon channels—such as DNS enumeration, web crawling, port scanning, and WHOIS lookups—into a unified workflow.
- **Pipeline Integration:** Feeds clean, structured JSON or text data directly into downstream vulnerability assessment and exploitation tools.

## 2. Overview of Leading OSINT & Recon Frameworks

|**Framework**|**Type / Language**|**Core Capabilities & Primary Use Case**|
|---|---|---|
|**`FinalRecon`**|Python CLI|Fast, modular web reconnaissance tool combining headers, SSL, WHOIS, crawling, DNS, subdomains, directory enumeration, and Wayback URLs.|
|**`Recon-ng`**|Python CLI|Metasploit-like modular OSINT framework. Utilizes independent modules and database tables for deep target profiling and API-driven data gathering.|
|**`theHarvester`**|Python CLI|Essential OSINT harvester for gathering emails, subdomains, employee names, open ports, and banners from public search engines, PGP servers, and Shodan.|
|**`SpiderFoot`**|Python (CLI / Web UI)|Automated OSINT platform integrating 200+ data sources to map domain relationships, IP space, corporate emails, and threat intelligence feeds.|
|**OSINT Framework**|Web Directory|Structured tree/directory classifying hundreds of open-source intelligence tools and OSINT investigation resources.|

## 3. Deep Dive: FinalRecon Modular Features

`FinalRecon` is an all-in-one web reconnaissance script designed to aggregate multiple passive and active scanning modules into a single execution command.

### Key Recon Modules

- **Header Analysis:** Inspects web server signatures, technologies, and missing security headers.
- **WHOIS Lookups:** Queries registrar databases for domain registration details, administrative contacts, and name servers.
- **SSL/TLS Certificate Inspection:** Analyzes certificate validity, issuer details, subject alternative names (SANs), and cryptographic strength.
- **Integrated Web Crawler:** Extracts internal/external links, JavaScript files, media assets, `robots.txt`, `sitemap.xml`, and embedded API keys.
- **DNS Enumeration:** Queries over 40 distinct DNS record types, including DMARC and SPF policies for email security auditing.
- **Multi-Source Subdomain Enumeration:** Queries passive aggregation sources and APIs (`crt.sh`, ThreatMiner, VirusTotal, Shodan, CertSpotter) to uncover subdomains.
- **Directory Search & Wayback Fetching:** Performs multi-threaded directory brute-forcing and fetches historical target URLs indexed over the past 5 years from the Wayback Machine.

## 4. FinalRecon CLI Setup & Reference

### Installation & Environment Configuration

```bash
# Clone the repository
git clone https://github.com/thewhiteh4t/FinalRecon.git

# Change directory
cd FinalRecon

# Install required Python dependencies
pip3 install -r requirements.txt

# Make the script executable
chmod +x ./finalrecon.py
```

### Command-Line Flag Reference

|**Flag**|**Category**|**Purpose / Description**|
|---|---|---|
|**`--url URL`**|Target|Specifies the target web application URL.|
|**`--headers`**|Module|Fetches HTTP response headers.|
|**`--sslinfo`**|Module|Inspects SSL/TLS certificate details.|
|**`--whois`**|Module|Performs a WHOIS domain lookup.|
|**`--crawl`**|Module|Initiates the web crawler against the target.|
|**`--dns`**|Module|Executes full DNS record enumeration.|
|**`--sub`**|Module|Performs passive subdomain enumeration.|
|**`--dir`**|Module|Runs directory brute-forcing using a wordlist.|
|**`--wayback`**|Module|Retrieves historical indexed URLs from the Wayback Machine.|
|**`--ps`**|Module|Executes a fast TCP port scan.|
|**`--full`**|Module|Runs **all** available reconnaissance modules sequentially.|
|**`-w PATH`**|Option|Specifies a custom wordlist path for directory enumeration.|
|**`-dt THREADS`**|Option|Sets concurrent threads for directory searching (Default: 30).|
|**`-o FORMAT`**|Option|Sets the export file format (`txt`, `json`).|

### Execution Example & Sample Output

```bash
./finalrecon.py --headers --whois --url http://example.com
```

#### Sample Execution Output

```bash
 ______  __   __   __   ______   __    
/\  ___\/\ \ /\ "-.\ \ /\  __ \ /\ \   
\ \  __\\ \ \\ \ \-.  \\ \  __ \\ \ \____
 \ \_\   \ \_\\ \_\\"\_\\ \_\ \_\\ \_____\
  \/_/    \/_/ \/_/ \/_/ \/_/\/_/ \/_____/
 ______   ______   ______   ______   __   __    
/\  == \ /\  ___\ /\  ___\ /\  __ \ /\ "-.\ \   
\ \  __< \ \  __\ \ \ \____\ \ \/\ \\ \ \-.  \  
 \ \_\ \_\\ \_____\\ \_____\\ \_____\\ \_\\"\_\ 
  \/_/ /_/ \/_____/ \/_____/ \/_____/ \/_/ \/_/ 

[>] Created By   : thewhiteh4t
[>] Version      : 1.1.6

[+] Target : http://example.com
[+] IP Address : 192.0.2.10

[!] Headers :

Date : Sat, 08 Aug 2026 12:00:00 GMT
Server : Apache/2.4.41 (Ubuntu)
Content-Type : text/html; charset=UTF-8
Connection : Keep-Alive

[!] Whois Lookup : 

   Domain Name: EXAMPLE.COM
   Registrar WHOIS Server: whois.registrar.amazon.com
   Creation Date: 2019-08-05T22:43:09Z
   Registry Expiry Date: 2028-08-05T22:43:09Z
   Registrar: Amazon Registrar, Inc.
   Name Server: NS-1.EXAMPLE-DNS.COM
   Name Server: NS-2.EXAMPLE-DNS.COM

[+] Completed in 0:00:00.257780
[+] Exported : ~/.local/share/finalrecon/dumps/fr_example.com_08-08-2026.txt
```

