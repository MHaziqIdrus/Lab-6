# Lab 6 Report: Lab A, Lab B and Lab C

**Subject:** Vulnerability Analysis
**Code:** IKB21004 & IKB21403
**Name:** Muhammad Haziq Bin Idrus
**Class:** L01-B01
**Submission due:** 4/12/2026

---

## Contents

1. [Lab A: nmap](#lab-a-nmap)
2. [Lab B: Metasploit port scanning](#lab-b-metasploit--port-scanning)
3. [Lab C (Lab 6): File analysis and scanning results](#lab-6-file-analysis-and-scanning-results)
4. [Summary](#summary)

---

## Lab A: nmap

**Environment:** Kali Linux (nmap 7.95). Lab A steps 1 to 9 ran against `localhost`. Step 12 used `scanme.nmap.org`, the public test host that nmap provides for scanning practice.

### Steps 1 to 7: local HTTP server

```bash
mkdir lab && cd lab
mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

![HTTP server running on port 8000](images/lab-a-step7-server.png)

The server is listening on `0.0.0.0:8000`. It serves `index.html`, which holds the "Welcome to the Nmap Lab" page.

### Step 8: basic check

```text
$ nmap -p 8000 localhost
PORT     STATE SERVICE
8000/tcp open  http-alt
```

![nmap -p 8000 localhost](images/lab-a-step8-localhost.png)

**Output explained:** Port 8000 is open on localhost. nmap labels it `http-alt`, which is its name for the alternate HTTP port.

### Step 9: different features

| Command | Result | Difference from step 8 |
|---|---|---|
| `nmap -sV -p 8000 localhost` | `8000/tcp open http SimpleHTTPServer 0.6 (Python 3.13.7)` | `-sV` probes the service and reports its name and version. |
| `nmap -v -p 8000 localhost` | Same result, plus progress lines (`Initiating SYN Stealth Scan`, `Discovered open port 8000/tcp`) | `-v` shows what nmap is doing. The result is unchanged. |
| `nmap -sT -p 8000 localhost` | `8000/tcp open http-alt` | `-sT` makes a full TCP connection instead of the default SYN scan. The result is the same. |

![nmap -sV](images/lab-a-step9-sV.png)
![nmap -v](images/lab-a-step9-v.png)
![nmap -sT](images/lab-a-step9-sT.png)

**Difference in output:** The open/closed result is the same for all three. `-sV` adds the service version, and `-v` adds progress detail. `-sT` changes how the connection is made, not what is found.

### Step 9 (help): other options

![nmap --help](images/lab-a-help.png)

The help output lists the target, discovery, scan-type, port, and version options. The `-F` option (fast scan of the top 100 ports) was checked on localhost, and it found port 8000 open.

### Step 12: scanning `scanme.nmap.org`

**Ports 1 to 100:**

| Command | Open ports | Notes |
|---|---|---|
| `nmap -p 1-100 scanme.nmap.org` | 22/tcp ssh, 80/tcp http | 98 ports filtered. |
| `nmap -sV -p 1-100 scanme.nmap.org` | 22/tcp OpenSSH 6.6.1p1 Ubuntu, 80/tcp Apache httpd 2.4.7 | Adds the versions. |
| `nmap -v -p 1-100 scanme.nmap.org` | 22/tcp ssh, 80/tcp http | Shows the SYN scan progress. |
| `nmap -sT -p 1-100 scanme.nmap.org` | None reported; all 100 ports in ignored states | This scan reported no open ports, unlike the SYN scans above. |

![nmap -p 1-100](images/lab-a-12-1-100-default.png)
![nmap -sV -p 1-100](images/lab-a-12-1-100-sV.png)
![nmap -v -p 1-100](images/lab-a-12-1-100-v.png)
![nmap -sT -p 1-100](images/lab-a-12-1-100-sT.png)

**Ports 1 to 1000:**

| Command | Open ports | Notes |
|---|---|---|
| `nmap -p 1-1000 scanme.nmap.org` | 22/tcp ssh, 80/tcp http | 770 filtered, 228 closed. |
| `nmap -sV -p 1-1000 scanme.nmap.org` | 22/tcp OpenSSH 6.6.1p1 Ubuntu, 80/tcp Apache httpd 2.4.7 | Took 9005.83 seconds (about 2.5 hours). |
| `nmap -v -p 1-1000 scanme.nmap.org` | 22/tcp ssh, 80/tcp http | Shows the SYN scan progress. |
| `nmap -sT -p 1-1000 scanme.nmap.org` | 22/tcp ssh, 80/tcp http | Both ports found with a full connect scan. |

![nmap -p 1-1000](images/lab-a-12-1-1000-default.png)
![nmap -sV -p 1-1000](images/lab-a-12-1-1000-sV.png)
![nmap -v -p 1-1000](images/lab-a-12-1-1000-v.png)
![nmap -sT -p 1-1000](images/lab-a-12-1-1000-sT.png)

**Differences:** `-sV` gives the most detail, with versions for both services. `-v` shows progress, and the result matches the default scan. `-sT` found the same two ports over 1 to 1000, but missed both over 1 to 100, so the results are not fully consistent across scan types for that range. The `-sV` scan over 1 to 1000 was much slower than the others.

---

## Lab B: Metasploit – port scanning

**Environment:** Kali Linux, Metasploit `msfconsole`.

### Steps

1. Opened Metasploit with `msfconsole`.
2. Searched for port scanners with `search portscan`.

![search portscan](images/lab-b-search.png)

3. Selected the SYN scanner with `use auxiliary/scanner/portscan/syn`.
4. Set the target and options. The settings are shown below.

![show options](images/lab-b-show-options.png)

| Option | Value |
|---|---|
| RHOSTS | `45.33.32.156` (scanme.nmap.org, the same target as Lab A step 12) |
| PORTS | `1-1000` |
| THREADS | `20` |

5. Ran the scan with `run`.

![run result](images/lab-b-run.png)

```text
[+] TCP OPEN 45.33.32.156:80
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

### Result and comparison with nmap

Metasploit reported **only port 80 open**. The nmap SYN scan of the same target over ports 1 to 1000 reported **both port 22 (ssh) and port 80 (http) open**. Metasploit did not report port 22.

I ran the Metasploit scan four times with the same settings, and each time it reported only port 80. The results are therefore consistent with each other but do not match nmap. I did not identify the cause. Possible explanations include the module's probe handling, how it treats filtered ports, or a difference in how it runs without root. The nmap result was checked separately with `-sV` and `-sT`, and both found port 22.

---

## Lab C (Lab 6): File analysis and scanning results

This section answers the "Lab6" file attached in VLE, which covers `packet1.pcap`, `packet2.pcap`, the Nmap output, the TTL images, and `Network_Scan.nessus`.

### Question 1: Analyse packet1.pcap and find the flag

**Flag:** `SUCTF2023{ai_is_cool}`

**Method:** The flag appears in the data of an ICMP echo reply. In Wireshark, the packet data shows the base64 string `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`. Decoding it gives the flag.

![ICMP packet with base64 data](images/lab-6-q1-icmp.png)

Decoding check:

```text
$ echo U1VDVEYyMDIze2FpX2lzX2Nvb2x9 | base64 -d
SUCTF2023{ai_is_cool}
```

---

### Question 2: Analyse packet2.pcap and find the flag

**Flag:** `eomachinaama`

**Method:**

1. **Capture properties:** The file has 794 packets over 333.491 seconds, with Ethernet encapsulation (see the screenshot).

![Capture file properties](images/lab-6-q2-capture-props.png)

2. **Stream search:** I searched the raw bytes for flag formats and found no match. Packet payloads and header fields had no hidden data, and ICMP was ordinary ping traffic.
3. **FTP session:** The client logged in as `anonymous`, then retrieved `global_thermonuclear_war.gamerules.txt` over a passive data connection (port 37697). The data was 29 bytes, matching the `SIZE` reply.

![FTP data frame](images/lab-6-q2-ftp-frame.png)

The data frame contains `https://tinyurl.com/yr5zprz4`.

4. **Google Doc:** The link resolves to a Google Doc titled "Club Tux", which holds a line of 12 Pigpen-style symbols.

![Club Tux Google Doc](images/lab-6-q2-google-doc.png)

5. **Decoding:** The lecture slides had no symbol key. I matched the Crypto Corner Pigpen tool output for the plaintext `eomachinaama` against the lab symbols. Ten of the twelve symbols match. Positions 3 and 8 differ, because the lab shows a boxed X and the tool shows a boxed dot. The flag `eomachinaama` was chosen on that basis, and **positions 3 and 8 have not been independently verified.**

---

### Question 3: Interpret an Nmap output

| Port | State | Service | Version | What an attacker can do | Likely vulnerabilities |
|---|---|---|---|---|---|
| 21/tcp | open | ftp | vsftpd 2.3.4 | Log in (anonymous if enabled), read or write files, try the backdoor | CVE-2011-2523: backdoor in vsftpd 2.3.4 that opens a root shell on port 6200 |
| 22/tcp | open | ssh | OpenSSH 5.3p1 | Brute-force or password-spray logins, try version-specific exploits | Several known CVEs for OpenSSH 5.x, e.g. CVE-2010-4478 |
| 80/tcp | open | http | Apache 2.2.8 | Probe the server and web apps, enumerate directories, exploit known flaws | Old release with many known CVEs, e.g. CVE-2011-3192 |
| 139/tcp | open | netbios-ssn | (none reported) | Enumerate NetBIOS names, shares, and users; test for null sessions | Information disclosure and weak SMB configuration |
| 445/tcp | open | microsoft-ds | Windows 7 Professional SP1 | Remote code execution if unpatched, share access, credential attacks | MS17-010 (EternalBlue, CVE-2017-0144) if the patch is missing |

**Q3.1 What can an attacker do with each port?** See the table above. Each service exposes a different attack surface.

**Q3.2 What vulnerabilities are likely present based on the version?** The vsftpd 2.3.4 backdoor, the outdated OpenSSH 5.3p1 and Apache 2.2.8, and possibly MS17-010 on Windows 7 SP1 if it is unpatched. These should be checked against the NVD or Nessus before submission.

**Q3.3 Which one is the highest risk, and why?** Port 445 (SMB on Windows 7 SP1). It is reachable over the network, EternalBlue can give remote code execution without credentials if the patch is missing, and it can give SYSTEM-level control. The vsftpd backdoor is a close second, because it gives a root shell with no credentials.

**Q3.4 What attack path can be built from this?**
1. Scan the host and identify vsftpd 2.3.4 and Windows 7 SP1.
2. Exploit the vsftpd backdoor or SMB (MS17-010) for an initial shell.
3. Escalate privileges to root or SYSTEM if needed.
4. Use the host to pivot to the SSH and HTTP services and other internal systems.
5. Access, modify, or destroy data, or deploy malware.

**Q3.5 What should the remediation be?**
1. Patch MS17-010 and all current updates, or replace Windows 7 with a supported OS.
2. Remove vsftpd 2.3.4 and replace it with a current version, or use SFTP. Disable anonymous FTP.
3. Upgrade OpenSSH and Apache. Use key-based SSH login and disable password login.
4. Restrict ports 21, 139, and 445 with firewall rules so only trusted hosts can reach them.
5. Monitor for scanning and exploit attempts, and review logs regularly.

---

### Question 4: Identify the OS (OS Fingerprinting – TTL)

Default TTL values: Linux and Unix about 64, Windows about 128, Cisco IOS and Solaris about 255.

| Image | Observed TTL | Likely OS | Reasoning |
|---|---|---|---|
| Image 1 (ping to localhost) | 64 | Linux | Local ping from a Linux host. |
| Image 2 (Wireshark, 10.1.4.100 to 10.1.4.4) | 255 | Cisco IOS or Solaris | A TTL of 255 points to a network device. |
| Image 3 (ping to 192.168.122.239) | 128 | Windows | A TTL of 128 points to Windows. |

**Limitation:** The observed TTL is the default minus the number of hops, so TTL is a hint rather than proof. Confirm with TCP window size, TCP options, service banners, or `nmap -O`.

*The three images are from the lab sheet.*

---

### Question 5: Analyse the Nessus file

**Source file:** `Network_Scan.nessus`
**Host:** 192.168.232.139
**Plugin:** #134862, *Apache Tomcat AJP Connector Request Injection (Ghostcat)*

![Nessus plugin 134862](images/lab-6-q5-nessus.png)

| # | Question | Answer |
|---|---|---|
| 1 | Affected port | 8009/tcp (AJP connector) |
| 2 | Affected protocol | AJP (Apache JServ Protocol, AJP13), used by Apache Tomcat |
| 3 | CVSS score | CVSS v3.0 base score 9.8 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`). CVSS v2 score is 7.5. Nessus labels the finding High. |
| 4 | Exploit available? | Yes. Nessus reports exploits are available, and Metasploit includes `auxiliary/admin/http/tomcat_ghostcat`. |
| 5 | CVE | CVE-2020-1938 (Ghostcat). Nessus also lists CVE-2020-1745. |

**What it is:** AJP is a binary protocol that Apache uses to talk to Tomcat. Ghostcat lets an unauthenticated attacker read files inside the web application, including configuration files. If the server accepts file uploads, the same flaw can lead to remote code execution.

**Remediation (from Nessus):** Require authorization on the AJP connector, or upgrade Tomcat to 7.0.100, 8.5.51, 9.0.31 or later. If AJP is not needed, disable the connector.

---

## Summary

- **Lab A:** nmap found port 8000 open on localhost. `-sV`, `-v`, and `-sT` changed the detail but not the result on localhost. On scanme.nmap.org, the SYN scans found ports 22 and 80 open over 1 to 1000. `-sT` missed both over 1 to 100.
- **Lab B:** Metasploit's SYN scanner reported only port 80 open on scanme.nmap.org over port 1 to 1000, across four runs. nmap found 22 and 80 open. The cause of the difference was not identified.
- **Lab 6 Q1:** Flag `SUCTF2023{ai_is_cool}`, found in ICMP data.
- **Lab 6 Q2:** Flag `eomachinaama`. Positions 3 and 8 of the Pigpen decoding are not independently verified.
- **Lab 6 Q3:** Highest risk is SMB on Windows 7 SP1 (port 445), followed by the vsftpd 2.3.4 backdoor.
- **Lab 6 Q4:** Images 1 to 3 are Linux, Cisco IOS or Solaris, and Windows, based on TTL.
- **Lab 6 Q5:** Ghostcat on port 8009/tcp (AJP), CVSS 9.8, CVE-2020-1938, with public exploits.
