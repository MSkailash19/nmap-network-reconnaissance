# nmap-network-reconnaissance
Network reconnaissance, port scanning and service identification using Nmap

# Nmap Network Reconnaissance

## 1. Project Overview

This project demonstrates practical network reconnaissance using Nmap on a local network.

The objective was to discover a Windows host, identify open and filtered TCP ports, detect running services, and investigate an exposed HTTP service.

## 2. Lab Environment

- Scanner: Kali Linux laptop
- Target: Personal Windows PC
- Network: Private local network
- Tool: Nmap
- Additional tools: Windows PowerShell, HTTP.sys diagnostics

## 3. Host Discovery

### Command

```bash
nmap -sn WINDOWS_PC_IP
```

### Observation

- Successfully discovered the Windows PC.
- Nmap reported that the target host was up.

## 4. Port Scanning and Service Detection

### Command

```bash
nmap -sV WINDOWS_PC_IP
```

### Results

| Port | State | Service |
|---|---|---|
| 9009/tcp | Open | HTTP |
| Other 999 scanned ports | Filtered | No response |

### Service Detection

Nmap identified the service on port 9009 as:

- Microsoft HTTPAPI httpd 2.0
- Additional fingerprint: SSDP/UPnP

## 5. Windows Service Investigation

Further investigation was performed using Windows PowerShell.

### TCP Listener Investigation

Command:

```powershell
Get-NetTCPConnection -LocalPort 9009 -State Listen
```

Observation:

- Two listening address entries were identified.
- Both initially showed PID 4 (System).

### HTTP.sys Investigation

Command:

```powershell
netsh http show servicestate view=requestq verbose=yes
```

Findings:

- An active HTTP request queue was identified.
- The associated application process was PID 15004.
- The process name was GCloud.exe.
- Associated service: GService.
- Registered HTTP URLs used port 9009.

## 6. Process Identification

Command:

```powershell
Get-CimInstance Win32_Process -Filter "ProcessId = 15004" |
Select-Object ProcessId, Name, ExecutablePath
```

Identified application:

- Process: GCloud.exe
- Process ID: 15004
- Associated Windows service: GService
- Executable location:
  GIGABYTE/GService/GCloud.exe

## 7. Digital Signature Verification

Command:

```powershell
Get-AuthenticodeSignature "C:\Program Files (x86)\GIGABYTE\GService\GCloud.exe"
```

Observed results:

- Signature status: Valid
- Publisher: GIGA-BYTE TECHNOLOGY CO., LTD.
- Certificate issuer: Symantec Corporation

The executable's digital signature was successfully verified.

## 8. Operating System Detection

### Command

```bash
sudo nmap -O WINDOWS_IP
```

### Observations

- Device Type: General Purpose
- Exact OS Identification: Not found
- Possible fingerprint matches:
  - FreeBSD 6.x: 88%
  - Microsoft Windows 2008: 85%
- Nmap reported non-ideal test conditions.

### Analysis

Nmap attempted to identify the operating system
using TCP/IP stack fingerprinting.

The results were inconclusive and did not
confirm the target operating system.

### Learning Outcomes

- Understood OS fingerprinting.
- Learned how Nmap estimates operating systems.
- Understood the limitations of OS detection.
- Learned why filtered ports can affect detection accuracy.

## Scan Results Management

### Saving Scan Results

Command:

```bash
sudo nmap -sS -sV -p 9009 --reason -oA ~/nmap-lab/windows-9009 WINDOWS_IP
```

Nmap generated three output files:

- windows-9009.nmap
- windows-9009.xml
- windows-9009.gnmap

The files were verified using the `ls` command and inspected using `cat`.

### Scan Comparison

Two consecutive scans were performed against the same Windows PC.

Observations:

- Both scans identified TCP port 9009 as open.
- The service identification remained consistent.
- No change in the observed port state was found.
- Scan timestamps and durations differed.

### Learning Outcome

Learned how to preserve Nmap scan evidence,
read saved reports and compare results
between network investigations.


## 8. Key Learnings

- Practised network host discovery using Nmap.
- Identified open and filtered TCP ports.
- Performed service version detection.
- Investigated Windows HTTP.sys request queues.
- Correlated a listening network service with its associated application process.
- Verified an executable's digital signature using PowerShell.

## 9. Conclusion

This project provided practical experience in network reconnaissance and service investigation.

The investigation demonstrated how an open network port can be traced to a Windows service and its associated executable.

The presence of an open port alone does not establish a security vulnerability. Further analysis is required to understand the application's purpose and assess its network exposure.

---

# Project Evidence

## 1. Host Discovery and Port Scanning
![Nmap Host Discovery and Service Scan](host-discovery%26post%20service-scan.png%201.jpeg)

## 2. Windows Service Investigation

![Windows Service](windows-service-investigation.png)

## 3. Digital Signature Verification

![Digital Signature Verification](./signature-verification..png)

---

