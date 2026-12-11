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

## Challenge 5 – TTL OS Fingerprinting**

The ping command was used to identify the target operating system based on its TTL value.

Command:
`ping -c 4 192.168.56.104`

The target returned a TTL value of 64. Based on the TTL reference, the target operating system is identified as Linux/Unix.

<img width="560" height="192" alt="image" src="https://github.com/user-attachments/assets/9d0957c8-92ce-48c5-9dc6-e594eb738aa3" />
