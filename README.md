# Task 1 — Local Network Port Scan (Kali Linux)

**Objective:** Discover open ports on devices in my local network to understand network exposure.

## Tools Used
- Kali Linux (rolling)
- Nmap v7.94 (preinstalled on Kali)
****##command used nmap -sS Ip_address**

Nmap scan report for 192.168.0.0
Nmap is giving results for the IP 192.168.0.0. Normally .0 is the network address, but in many home/VM setups an address like .0 can still be assigned to a device (or a VM host). So treat it as a found host — verify later.

Host is up (0.00080s latency).
The host responded quickly. The latency is the round-trip time for the probe.

Not shown: 998 filtered tcp ports (no-response)
You scanned the default top 1000 TCP ports. Nmap got no response from 998 of them — Nmap labels those filtered because a firewall or host dropped the probes (no reply).

PORT STATE SERVICE header — table columns.

3306/tcp open mysql
Port 3306 is open and Nmap guesses the service is mysql (MySQL/MariaDB server). open means the host accepted the TCP connection (SYN→SYN/ACK).

7070/tcp open realserver
Port 7070 is open and is commonly used by RealServer/RTSP or streaming servers. It may be a media streaming service or another app using that port.

MAC Address: 00:50:56:C0:00:08 (VMware)
Nmap read the target’s MAC address (only possible on the same LAN) and recognized the vendor as VMware — so this host is likely a virtual machine or VM-hosted NIC.
