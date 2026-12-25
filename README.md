# Information Security and Privacy

Lab reports from IT 203 at James Madison University (Fall 2025). They cover hands-on security work, from Linux permissions and encryption to network scanning, exploitation, wireless attacks and intrusion detection.

The attacks were carried out in a controlled setting, against virtual machines and a router set up for the labs.

## Labs

| Report | What it covers | Main tools |
| --- | --- | --- |
| [Linux Core Commands](LinuxCoreCommands.pdf) ([screenshots](SS.pdf)) | Working with files and directories in the terminal | Ubuntu |
| [Password Cracking](PasswdCracking.pdf) | Recovering weak passwords on a Linux system | Kali Linux, John the Ripper |
| [Authentication and Access Control](AuthAccessControl.pdf) | Users, groups and file permissions | Ubuntu |
| [Deciphering Classical Ciphers](DecipheringClassicalCiphers.pdf) | Breaking a shift cipher and a substitution cipher | CrypTool 1 |
| [Using Public Key Algorithms](UsingPublicKeyAlgorithms.pdf) | Public key encryption and checking file integrity | Kleopatra, SHA-256, SHA-512 |
| [Reconnaissance and Scanning](ReconnaissanceAndScanning.pdf) * | Finding public information and scanning for open ports | Nmap, Netcraft, Kali Linux |
| [Exploitation](Exploitation.pdf) * | Exploiting known backdoors in a vulnerable machine | Metasploit, Armitage |
| [Wireless Exploitation](WirelessExploitation.pdf) * | Capturing a WPA2 handshake and cracking the password | Wireshark, Aircrack-ng, Wifite |
| [Firewalls and Intrusion Detection Systems](FirewallsAndIntrusionDetectionSystems.pdf) * | Detecting pings and network scans | Snort, Nmap, Legion |

\* Completed with a lab partner, who is credited in the report.

## Highlights

### Finding and exploiting weaknesses

- **Reconnaissance:** used advanced Google searches, the Wayback Machine, Netcraft and CVE listings to see what information is public, then scanned a Metasploitable virtual machine with Nmap.
- **Exploitation:** set up an isolated network between two virtual machines, then used the vsftpd 2.3.4 and UnrealIRCd backdoors to get a shell on Metasploitable 2.
- **Passwords:** used John the Ripper and a wordlist to crack the passwords of test accounts.
- **Wireless:** captured the four-way handshake from a lab router and recovered its password. A stronger password needed a much larger wordlist, which shows why password choice matters.

### Protecting systems and data

- **Intrusion detection:** configured Snort on Ubuntu and watched its alerts while pinging and scanning the machine from Kali Linux.
- **Access control:** created users and groups, then set permissions with both symbolic and octal `chmod` commands and tested who could open what.
- **Encryption:** exchanged encrypted messages with a classmate using public and private keys, and confirmed that a message could not be read without the right private key.
- **Integrity:** compared SHA-256 and SHA-512 hashes to check that a download had not been changed.

## About this work

These labs were course assignments with set instructions and grading rubrics. The tools and techniques here are for learning and for systems you own or have permission to test.
