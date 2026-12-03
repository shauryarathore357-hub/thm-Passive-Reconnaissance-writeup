# TryHackMe: Passive Reconnaissance — Writeup

![Room Banner](images/01-room-overview.png)

## Room Information

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Name** | Passive Reconnaissance |
| **Path** | Jr Penetration Tester → Network Reconnaissance |
| **Difficulty** | Easy |
| **Tools Covered** | `whois`, `nslookup`, `dig`, DNSDumpster, Shodan.io |

---

## Step-by-Step Walkthrough

### 1. Passive vs. Active Reconnaissance Concepts

Passive reconnaissance gathers publicly available information without directly engaging or alerting the target's systems (OSINT, public DNS, third-party caches). Active reconnaissance directly interacts with the target's infrastructure or personnel (network probes, port scans, social engineering).

![Passive vs Active Reconnaissance](images/02-passive-vs-active-recon.png)

| Scenario | Classification | Reasoning |
| :--- | :--- | :--- |
| Visiting the target company's public Facebook page for employee names | **P** (Passive) | Uses public third-party social media without touching target infrastructure. |
| Pinging the company webserver IP to check if ICMP traffic is blocked | **A** (Active) | Sends ICMP packets directly to the target host, generating network logs. |
| Meeting the IT admin at a party and using social engineering | **A** (Active) | Direct human interaction with target personnel outside passive observation. |

---

### 2. Domain Registration & Name Server Lookup (`whois`)

Query the WHOIS database for `tryhackme.com` to retrieve registrar details, registration timestamps, and authoritative name servers:

```bash
whois tryhackme.com
```

![WHOIS Lookup for tryhackme.com](images/03-whois-tryhackme.png)

Key fields extracted from the WHOIS output:
* **Creation Date:** `2018-07-05T19:46:15Z` → **`20180705`**
* **Registrar URL:** `http://www.namecheap.com` → **`namecheap.com`**
* **Name Servers:** `KIP.NS.CLOUDFLARE.COM` / `UMA.NS.CLOUDFLARE.COM` → **`cloudflare.com`**

---

### 3. DNS Enumeration & TXT Record Flag (`dig`)

Use `dig` against Cloudflare's public resolver (`1.1.1.1`) to query the `TXT` records of `thmlabs.com`:

```bash
dig @1.1.1.1 thmlabs.com TXT
```

*(Alternative using `nslookup`: `nslookup -type=TXT thmlabs.com 1.1.1.1`)*

![DNS TXT Record Lookup](images/04-dig-txt-flag-redacted.png)

The `ANSWER SECTION` returns a `TXT` record containing the room flag:

* **Flag:** `THM{████████████████████████████████}`

---

### 4. Subdomain & Service Banner Discovery (DNSDumpster)

Search `tryhackme.com` on [DNSDumpster](https://dnsdumpster.com) to passively map subdomains, DNS records, hosting providers, and exposed HTTP service banners without sending packets to the target.

![DNSDumpster Services and Banners](images/05-dnsdumpster-banners.png)

Under **Services / Banners**, the top three entries by host count are:
1. **`nginx/1.29.1`** (`54`)
2. **`cloudflare`** (`34`)
3. **`CloudFront`** (`7`)

---

### 5. Internet-Wide Infrastructure Intelligence (Shodan.io)

Use [Shodan.io](https://www.shodan.io) search filters to analyze exposed web servers globally without scanning any hosts directly.

#### Apache Web Servers (`product:Apache`)

Query `product:Apache` and inspect the left-hand summary facets (**TOP COUNTRIES** and **TOP PORTS**):

![Shodan Apache Top Countries](images/06-shodan-apache-countries.png)

* **1st Country by Apache Server Count:** **`United States`** (`3,151,751` hosts)

![Shodan Apache Top Ports](images/07-shodan-apache-ports.png)

* **Top Ports for Apache:** `80` (1st), `443` (2nd), **`8080`** (3rd)

#### Nginx Web Servers (`product:nginx`)

Query `product:nginx` and inspect the **TOP PORTS** facet:

![Shodan Nginx Top Ports](images/08-shodan-nginx-ports.png)

* **Most Common Port for nginx:** **`80`** (`11,850,128` hosts)

---

## Summary of Answers & Takeaways

| Task / Question | Answer |
| :--- | :--- |
| Facebook employee lookup | `P` |
| Pinging company webserver IP | `A` |
| Social engineering IT admin at a party | `A` |
| `tryhackme.com` registration date | `20180705` |
| `tryhackme.com` registrar domain | `namecheap.com` |
| `tryhackme.com` name server provider | `cloudflare.com` |
| `thmlabs.com` TXT record flag | `THM{████████████████████████████████}` |
| DNSDumpster top service banner for `tryhackme.com` | `nginx/1.29.1` |
| Shodan #1 country for Apache | `United States` |
| Shodan 3rd most common port for Apache | `8080` |
| Shodan most common port for nginx | `80` |
