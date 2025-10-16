## Issue 1

**Log Entries:** 
```plaintext
2023-02-17 09:34:09 127.0.0.1 127.0.0.1 TCP 3000 Allow 57289
```
**Description of log entries:** Localhost traffic on an unusual port (3000).

**Reason for concern:** Potential rogue process or misconfiguration.

**Potential impact:** Could indicate data exfiltration or unauthorized access.

**Possible explanations:** Misconfiguration, command and control attack, or legitimate service.
## Issue 2

**Log Enteries:**
```plaintext
2023-02-17 09:33:54 192.168.1.24 216.58.194.206 TCP 443 Allow 752489
```
**Description of log entries:** Byte size unusually large.

**Reason for concern:** Suggests a process is consuming more memory than expected.

**Potential impact:** Could cause performance degradation, and increased resource consumption.

**Possible explanations:** Potential memory leak.
## Issue 3, 4, 5, 6, & 7

**Log Enteries:**
```plaintext
2023-02-17 09:38:24 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:31 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:39 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:46 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:53 192.168.1.72 111.221.29.254 TCP 443 Deny 0
```
**Description of log enteries:** Repeated deny requests

**Reason for concern:** Potential misconfiguration or bad creditials.

**Potential impact:** Security breach.

**Possible explanations:** Missconfiguration of emmploee hardware or automated attack.
## Issue 8 & 9

**Log Enteries:**
```plaintext
2023-02-17 09:34:01 192.168.1.211 62.128.197.131 UDP 51820 Allow 1440
2023-02-17 09:34:03 192.168.1.27 45.137.80.15 TCP 41284 Deny 48
```
**Description of log enteries:** Not in standard Syslog format

**Reason for concern:** These can impact system monitoring, troubleshooting, and compliance efforts. 

**Potential impact:** Log management platforms rely on consistent, standardized formats to correctly process and index incoming data. 

**Possible explanations:** A misconfigured log processing tool, or proprietary logging may be to blame.
## Issue 10, 11, 12, & 13

**Log Enteries:**
```plaintext
2023-02-17 09:37:04 192.168.1.229 239.255.255.250 UDP 443 Allow 6273
2023-02-17 09:37:07 192.168.1.229 239.255.255.250 UDP 443 Allow 6273
2023-02-17 09:37:09 192.168.1.229 255.255.255.255 UDP 443 Allow 6273
2023-02-17 09:37:14 192.168.1.229 192.168.1.255 UDP 443 Allow 6273 
```
**Description of log enteries:** Identical bytes from same soucre to different destinations all only a few minutes apart.

**Reason for concern:**  Potential malicious activity like a data exfiltration attempt or unauthorized replication.

**Potential impact:** Loss of information and trust with customers.

**Possible explanations:** Malware or bad actor.