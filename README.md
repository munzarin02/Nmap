# Nmap
Nmap Network Scanning Project
🛠️ Tools Used
 Nmap
 Kali Linux
 Target System
 
📍 IP Address: 192.168.179.130
 System: Metasploitable (Vulnerable VM)

1. Live Host Discovery
 ##Scan Command
nmap -sn 192.168.179.130
 Result
✅ Host is UP
 Response time: fast
 MAC: VMware detected

2. Open Ports & Services
   ##Scan Command
nmap -sV 192.168.179.130
📊 Results
🔢 Port	⚙️ Service	📦 Version
21	FTP	vsftpd 2.3.4
22	SSH	OpenSSH 4.7
23	Telnet	Enabled
25	SMTP	Postfix
53	DNS	ISC BIND
80	HTTP	Apache 2.2
3306	MySQL	5.0
5432	PostgreSQL	8.3
5900	VNC	Enabled

3. Operating System Detection
## Scan Command
nmap -O 192.168.179.130
# Result
 Linux Kernel 2.6.x
 Accuracy: Medium
 Ubuntu-based system detected

 4. Fastest Scan
##Command
nmap -T5 192.168.179.130
 Result
 Fastest scan executed
 Very high speed but less detailed

 5. Security Risk (Port 21 - FTP)
# Open Port
Port 21 → FTP

 ##Risks
❌ Password sent in plain text
❌ Easy to sniff network traffic
❌ Vulnerable to brute-force attack
❌ Unauthorized file access possible

 6. DNS Brute-force Enumeration
🔍 Command
nmap --script dns-brute megacorpone.com
📌 Result
 Scan started but limited output
 Possible rate limit / no subdomains found

 ##Final Summary
 Findings
 Active Host detected
 20+ Open Ports found
 Linux OS identified
 Multiple vulnerable services exposed
Security Conclusion

This system is highly vulnerable due to:

Old services (Telnet, FTP)
Open database ports (MySQL, PostgreSQL)
Remote access enabled (VNC, SSH)
Weak legacy services running
<img width="404" height="357" alt="nmap-scan" src="https://github.com/user-attachments/assets/3484f3e6-996b-424e-8862-ac8154d199e2" />
<img width="740" height="208" alt="nmap1" src="https://github.com/user-attachments/assets/14acbc97-9f23-4524-b0dc-c81951f912e7" />
<img width="464" height="344" alt="scanning" src="https://github.com/user-attachments/assets/15eed1be-1b01-4a74-a2e2-ed8e72663be0" />
<img width="263" height="103" alt="nmap" src="https://github.com/user-attachments/assets/842297b0-3963-4b93-938c-3be5f8ae4e00" />


##Author

Tasnim Munzarin
Network Security Lab Project
