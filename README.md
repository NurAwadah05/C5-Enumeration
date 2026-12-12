# C5-Enumeration

## Challenge 1 – NetBIOS Enumeration

### Objective
To identify the NetBIOS information of the target machine using the Windows command prompt.

### Tool Used
- Windows Command Prompt
- NBTSTAT

### Command
```cmd
nbtstat -A 192.168.56.104
```

### Findings
The NetBIOS enumeration successfully identified the target machine with IP address `192.168.56.104`.

The scan revealed the NetBIOS name `METASPLOITABLE` and the workgroup name `WORKGROUP`. The entry `<20>` indicates that the target registered the file server service.


<img width="542" height="482" alt="image" src="https://github.com/user-attachments/assets/e238f3e6-1f8f-4048-aafa-256fa5427194" />

## Challenge 2 – Fast Nmap Scan

### Objective
To identify open TCP ports and running services on the target machine using a fast Nmap scan.

### Tool Used
- Nmap 7.993
- Zenmap

### Command
```bash
nmap -F 192.168.56.104
```

### Findings
The Nmap fast scan successfully detected the target machine at IP address `192.168.56.104`.

A total of 18 open TCP ports and 82 closed TCP ports were identified. The discovered services included FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, MySQL, PostgreSQL and VNC.


<img width="787" height="760" alt="image" src="https://github.com/user-attachments/assets/d674fbd1-f130-4531-9bf5-aed8ec2ced66" />

## Challenge 3 – DNS Records Enumeration

DNS enumeration was performed using `nslookup` and `dig` commands to retrieve DNS information for the domain `google.com`.

**Commands Used:**

1. `nslookup google.com`
2. `dig ANY google.com`
3. `dig MX google.com`

**Results:**

- **A Record:** Retrieved the IPv4 address of google.com.
- **AAAA Record:** Retrieved the IPv6 address information.
- **MX Record:** Identified `smtp.google.com` as the mail server.
- **NS Records:** Identified Google's DNS name servers, including `ns1.google.com`, `ns2.google.com`, `ns3.google.com`, and `ns4.google.com`.

<img width="302" height="435" alt="Screenshot 2026-12-10 221941" src="https://github.com/user-attachments/assets/4721fa21-ca32-46a5-9988-866ec1cfe130" />


<img width="938" height="666" alt="Screenshot 2026-12-10 222046" src="https://github.com/user-attachments/assets/e57655ae-5726-4b12-820c-1bb0d0fd91ca" />


<img width="575" height="366" alt="Screenshot 2026-12-10 222112" src="https://github.com/user-attachments/assets/030cda5d-0c3b-4f7e-a0c1-a5b788487c64" />

The DNS enumeration successfully retrieved domain information, including IP addresses, mail server details, and name server records. These results demonstrate how DNS tools can be used to gather information about a domain.

## Challenge 5 – TTL OS Fingerprinting**

The ping command was used to identify the target operating system based on its TTL value.

Command:
`ping -c 4 192.168.56.104`

The target returned a TTL value of 64. Based on the TTL reference, the target operating system is identified as Linux/Unix.

<img width="560" height="192" alt="image" src="https://github.com/user-attachments/assets/9d0957c8-92ce-48c5-9dc6-e594eb738aa3" />

## Challenge 7 – SMTP VRFY / EXPN

The SMTP service was tested using Netcat to check whether the server allows username verification and mailing list expansion.

**Commands Used:**

1. `nc 192.168.56.104 25`
2. `VRFY root`
3. `EXPN admin`

**Results:**

- SMTP banner: `220 metasploitable.localdomain ESMTP Postfix (Ubuntu)`
- VRFY root: `252 2.0.0 root`
- EXPN admin: `502 5.5.2 Error: command not recognized`

<img width="455" height="157" alt="image" src="https://github.com/user-attachments/assets/9d633422-ac30-4759-a170-f38a704ec664" />


The SMTP server responded to the VRFY command with status code 252, which does not directly confirm the validity of the username. The EXPN command was not recognized by the server. Therefore, username verification and mailing list expansion were restricted.

## Challenge 9 – FTP Banner

The Netcat tool was used to connect to the FTP service on the target system and retrieve its service banner.

**Command Used:**

`nc 192.168.56.104 21`

**Result:**

The server returned the following banner:

`220 (vsFTPd 2.3.4)`

<img width="215" height="77" alt="image" src="https://github.com/user-attachments/assets/7ef84382-570a-4681-bc5a-91dab5244861" />


The FTP service is running vsFTPd version 2.3.4 on port 21. The server version was successfully identified through banner grabbing.

## Challenge 10 – Anonymous FTP Login

**Tool Used:** FTP Client

**Command:**
```bash
ftp 192.168.56.104
```

**Procedure:**

The FTP server was accessed using the anonymous username without providing a password.

**Results:**

The server returned `230 Login successful`, confirming that anonymous FTP login was allowed.

The `pwd` command showed the remote directory as `/`. The `ls` command completed successfully but did not display any files or directories.

<img width="431" height="290" alt="image" src="https://github.com/user-attachments/assets/a0a25076-f89d-4a36-97a7-3b15b7a4f43c" />


Anonymous FTP access was successfully enabled on the target system. However, no files or directories were listed in the root directory during the enumeration.


## Challenge 11 – SMB NSE Enumeration

**Tools Used:** Zenmap (Nmap NSE Scripts)

**Target IP:** 192.168.56.104

**1. SMB OS Discovery**

**Command:**
```bash
nmap --script smb-os-discovery -p445 192.168.56.104
```

<img width="795" height="530" alt="image" src="https://github.com/user-attachments/assets/66f8bd1c-7e6e-4dd6-a9ce-5343c8c397d8" />

**Results:**

The scan identified the target operating system as Unix, running Samba version 3.0.20-Debian. The computer name was identified as `metasploitable`, while the domain name was `localdomain`. Port 445/tcp was found open.

**2. SMB User Enumeration**

**Command:**
```bash
nmap --script smb-enum-users -p445 192.168.56.104
```

<img width="881" height="932" alt="image" src="https://github.com/user-attachments/assets/db9bf760-56f8-4e1b-841e-f07cd05ce1e3" />


**Results:**

The SMB user enumeration script was executed, but it could not retrieve the complete user list. The output showed that the server appeared to be Unix and guest access was detected. The enumeration failed because the SAMR and LSA requests returned MSRPC errors.

**Conclusion:**

SMB OS discovery successfully identified the target operating system, Samba version, computer name and domain. However, SMB user enumeration was unsuccessful due to MSRPC errors. Guest access was detected during the scan.

## Challenge 12 – Enum4linux Enumeration

**Tool Used:** Enum4linux

**Target IP:** 192.168.56.104

**Command:**
```bash
enum4linux -a 192.168.56.104
```

**Results:**

The Enum4linux scan successfully retrieved information from the target system. The target was identified as METASPLOITABLE, with WORKGROUP as its workgroup name. The operating system was identified as Unix running Samba version 3.0.20-Debian.

The scan successfully enumerated 34 user accounts, including root, msfadmin, user, www-data, postgres and mysql. It also identified five SMB shares: print$, tmp, opt, IPC$ and ADMIN$. The tmp share allowed mapping and directory listing, while access to print$, opt and ADMIN$ was denied.

The scan also revealed that anonymous sessions were allowed and password complexity was disabled.


<img width="905" height="762" alt="Screenshot 2026-12-12 171912" src="https://github.com/user-attachments/assets/512431ca-4dad-454c-9dc2-40186f15be57" />


 Workgroup and NetBIOS information.

  <img width="942" height="806" alt="image" src="https://github.com/user-attachments/assets/8566376f-84fa-4366-b7f4-59076e9566bd" />

 Enumerated user accounts.

  <img width="902" height="492" alt="image" src="https://github.com/user-attachments/assets/f033eacf-2fe7-4949-b0da-e8037a55ae2d" />

SMB share enumeration.

  <img width="926" height="682" alt="image" src="https://github.com/user-attachments/assets/d880710d-8707-467b-8749-a8e199d07f96" />

 Password policy information.

## Challenge 13 – NFS Exports Enumeration

**Tool Used:** showmount

**Target IP:** 192.168.56.104

**Command:**
```bash
showmount -e 192.168.56.104
```

**Results:**

The command successfully identified one NFS export on the target system. The exported directory was `/`, and the access list was set to `*`, indicating that the export was available to all hosts.

<img width="297" height="87" alt="image" src="https://github.com/user-attachments/assets/36eb7859-5200-4930-847b-43c6539b9397" />

## Challenge 16 – Version Detection

**Tool Used:** Nmap

**Target IP:** 192.168.56.104

**Command:**
```bash
nmap -sV 192.168.56.104
```

**Results:**

The Nmap version detection scan successfully identified multiple services and their software versions on the target system.

The detected services included:

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3.0–8.3.7 |

<img width="886" height="826" alt="image" src="https://github.com/user-attachments/assets/2029ac79-7ea4-48e3-a34a-f8b9ca7c93e8" />

## Challenge 17 – OS Detection

**Tool Used:** Nmap (Kali Linux)

**Target IP:** 192.168.56.104

**Command:**
```bash
sudo nmap -O 192.168.56.104
```

**Results:**

The Nmap OS detection scan identified the target operating system as Linux 2.6.X. The estimated OS version range was Linux 2.6.9 to Linux 2.6.33. The target was also identified as a general-purpose device with a network distance of one hop.

Nmap did not display a specific accuracy percentage in the scan output.

**OS Guess:** Linux 2.6.X

**Accuracy:** Not displayed by Nmap.
<img width="760" height="652" alt="image" src="https://github.com/user-attachments/assets/c5ee3421-bfca-4fa5-8b53-4d9cffd835c6" />


## Challenge 19 – RPC Info Enumeration

**Tool Used:** rpcinfo

**Target IP:** 192.168.56.104

**Command:**
```bash
rpcinfo -p 192.168.56.104
```

**Results:**

The RPC enumeration successfully identified several RPC services running on the target system. The detected services included portmapper on port 111, NFS on port 2049, mountd on ports 41114 and 42665, and status on ports 51740 and 49530.

The scan also identified additional services such as nlockmgr.

<img width="437" height="417" alt="image" src="https://github.com/user-attachments/assets/2d70a4a6-0015-4fbb-a84b-da5dc75abee8" />


## Challenge 24 – Wireshark OS Detection

**Tool Used:** Wireshark

**Target IP:** 192.168.56.104

**Network Interface:** eth1

**Methodology:**

Wireshark was used to capture network traffic between Kali Linux and the Metasploitable 2 target. An HTTP request was generated using curl to establish a TCP connection with the target.

The following display filter was applied:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

A TCP SYN/ACK packet from the target was selected and inspected.

**Results:**

- TCP SYN/ACK: Detected
- Source IP: 192.168.56.104
- TTL: 64
- TCP Window Size: 5792

**OS Analysis:**

The TTL value of 64 indicates a possible Linux/Unix operating system. The TCP Window Size was 5792 bytes, which provides additional information for OS fingerprinting.

<img width="330" height="127" alt="image" src="https://github.com/user-attachments/assets/230787a1-6828-497a-a3cf-53c9ad49b536" />

<img width="801" height="407" alt="image" src="https://github.com/user-attachments/assets/04cf1bbe-3c90-4a44-813d-e5fe83fb9850" />

<img width="780" height="527" alt="image" src="https://github.com/user-attachments/assets/b3a5e894-ed07-4ad7-a669-e32f0f1ea740" />

## Challenge 26 – Full Enumeration Profile

**Target IP:** 192.168.56.104  
**Target System:** Metasploitable 2  
**Attacking Machine:** Kali Linux

## 1. Open Ports

**Tool Used:** Nmap

**Command:**
```bash
nmap -F 192.168.56.104
```

The Nmap scan identified 18 open TCP ports on the target system.

| Port | Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPCbind |
| 139 | NetBIOS |
| 445 | SMB |
| 513 | Login |
| 514 | Shell |
| 2049 | NFS |
| 2121 | FTP |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6000 | X11 |
| 8009 | AJP13 |

<img width="822" height="700" alt="image" src="https://github.com/user-attachments/assets/03150cc2-c4e1-4a2a-b97b-559eec5edc35" />

## 2. OS Fingerprint

**Tool Used:** Nmap

**Command:**
```bash
sudo nmap -O 192.168.56.104
```

**Results:**
- Operating System: Linux
- Kernel Family: Linux 2.6.X
- Estimated Kernel Version: Linux 2.6.9–2.6.33
- TTL Value: 64
- 
<img width="727" height="645" alt="image" src="https://github.com/user-attachments/assets/10397f8e-8e6c-4c4d-ae72-8e588c5600d1" />

## 3. Service Versions

**Tool Used:** Nmap

**Command:**
```bash
nmap -sV 192.168.56.104
```

The scan identified several service versions running on the target.

| Service | Version |
|---|---|
| FTP | vsftpd 2.3.4 |
| SSH | OpenSSH 4.7p1 |
| HTTP | Apache 2.2.8 |
| FTP (2121) | ProFTPD 1.3.1 |
| MySQL | 5.0.51a |
| PostgreSQL | 8.3.0–8.3.7 |

<img width="880" height="850" alt="image" src="https://github.com/user-attachments/assets/292b6540-5690-4b55-b456-a4e4a4d37fe9" />

## 4. SMB Users and Shares

**Tool Used:** Enum4linux

**Command:**
```bash
enum4linux -a 192.168.56.104
```

**Results:**

- Workgroup: WORKGROUP
- Computer Name: METASPLOITABLE
- Samba Version: 3.0.20-Debian
- Anonymous SMB Session: Allowed
- Total User Accounts Identified: 34

Some identified accounts include:
- root
- msfadmin
- user
- postgres
- www-data
- ftp
- mysql
- daemon

**SMB Shares:**

| Share | Type | Access Result |
|---|---|---|
| print$ | Disk | Denied |
| tmp | Disk | Mapping and listing successful |
| opt | Disk | Denied |
| IPC$ | IPC | N/A |
| ADMIN$ | IPC | Denied |

<img width="905" height="762" alt="Screenshot 2026-12-12 171912" src="https://github.com/user-attachments/assets/512431ca-4dad-454c-9dc2-40186f15be57" />


 Workgroup and NetBIOS information.

  <img width="942" height="806" alt="image" src="https://github.com/user-attachments/assets/8566376f-84fa-4366-b7f4-59076e9566bd" />

 Enumerated user accounts.

  <img width="902" height="492" alt="image" src="https://github.com/user-attachments/assets/f033eacf-2fe7-4949-b0da-e8037a55ae2d" />

SMB share enumeration.

  <img width="926" height="682" alt="image" src="https://github.com/user-attachments/assets/d880710d-8707-467b-8749-a8e199d07f96" />

## 5. DNS Architecture

**Tools Used:** nslookup, dig, dnsrecon

DNS enumeration was performed to identify DNS records and investigate zone transfer availability.

**Commands:**
```bash
nslookup google.com
dig ANY google.com
dig MX google.com
dig axfr metasploitable.localdomain @192.168.56.104
```

**Results:**
- DNS service was identified on port 53.
- Google DNS records were successfully queried.
- MX record identified: smtp.google.com.
- Zone transfer attempt failed.
- DNSSEC enumeration returned no NSEC records.
- DNS cache snooping queries returned NOERROR with zero answer records.

<img width="302" height="435" alt="Screenshot 2026-12-10 221941" src="https://github.com/user-attachments/assets/4721fa21-ca32-46a5-9988-866ec1cfe130" />

<img width="938" height="666" alt="Screenshot 2026-12-10 222046" src="https://github.com/user-attachments/assets/e57655ae-5726-4b12-820c-1bb0d0fd91ca" />

<img width="575" height="366" alt="Screenshot 2026-12-10 222112" src="https://github.com/user-attachments/assets/030cda5d-0c3b-4f7e-a0c1-a5b788487c64" />

DNS Records: nslookup, dig ANY, dig MX


## 7. NFS Exports

**Tool Used:** showmount

**Command:**
```bash
showmount -e 192.168.56.104
```

**Result:**
```text
Export list for 192.168.56.104:
/ *
```


<img width="297" height="87" alt="image" src="https://github.com/user-attachments/assets/36eb7859-5200-4930-847b-43c6539b9397" />


## 10. RPC Services

**Tool Used:** rpcinfo

**Command:**
```bash
rpcinfo -p 192.168.56.104
```

**Results:**

| RPC Service | Port |
|---|---|
| Portmapper | 111 |
| Status | 49530 UDP, 51740 TCP |
| NFS | 2049 UDP/TCP |
| Nlockmgr | 39965 UDP, 49857 TCP |
| Mountd | 42665 UDP, 41114 TCP |


<img width="437" height="417" alt="image" src="https://github.com/user-attachments/assets/2d70a4a6-0015-4fbb-a84b-da5dc75abee8" />


## Challenge 27 – IPv6 Discovery

**Tool Used:** Nmap

**Target IPv6 Address:** `fe80::a00:27ff:fefa:f543`

**Command:**
```bash
sudo nmap -6 -O 'fe80::a00:27ff:fefa:f543%eth1'
```

**Results:**
- Host Status: Up
- Operating System: Linux 2.6.X
- OS Details: Linux 2.6.18–2.6.34
- Device Type: General purpose
- Network Distance: 1 hop

**Open IPv6 Services:**

| Port | Service |
|---|---|
| 22/tcp | SSH |
| 53/tcp | DNS |
| 2121/tcp | FTP |
| 5432/tcp | PostgreSQL |

<img width="745" height="337" alt="image" src="https://github.com/user-attachments/assets/f95f4d54-c1c2-4d8c-a00a-38e2d8831ee8" />

