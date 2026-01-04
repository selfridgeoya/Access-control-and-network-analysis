
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/1a008c83-c9b6-4ef1-a0a6-116206b29396" />

ACCESS CONTROL & NETWORK TRAFFIC ANALYSIS

Overview

This project demonstrates practical implementation of logical access control hardening and network traffic analysis on a Windows environment. The objective was to evaluate password security, enforce secure authentication policies, and analyze network traffic using industry-standard tools.

The work focuses on preventive and detective security controls, combining password vulnerability assessment, Windows policy enforcement, and packet inspection to identify and filter relevant network activity.

Scope & Objectives

Assess password strength using offline attack techniques

Harden local authentication and account policies on Windows

Analyze network traffic to isolate hosts, protocols, and sensitive patterns

Demonstrate practical use of security tools commonly used in IT and SOC environments

Environment

Operating System: Windows 10 Pro

Network: Local LAN (192.168.0.0/24)

Tools Used:

L0phtCrack

Local Security Policy Editor (secpol.msc)

Group Policy Editor (gpedit.msc)

Wireshark


Part 1 – Password Security Assessment

User Account Configuration

Multiple local user accounts were created to simulate a small corporate workstation environment:

Administrator account

Guest account

Standard user accounts

Passwords of varying complexity were intentionally configured for testing purposes.

Password Attack Simulation

Password strength was evaluated using L0phtCrack through:

Dictionary attacks

Brute-force attacks

Results were reviewed to identify weak credentials and common password vulnerabilities.

This scenario simulates a small corporate environment where a security analyst is responsible for evaluating password strength and authentication controls. Local user accounts representing different access levels were created in order to assess password resilience using offline analysis techniques.

<img width="1614" height="374" alt="image" src="https://github.com/user-attachments/assets/587c571c-7afd-4a88-bbf3-15ded2296a78" />

As the network admin, you will run L0phtCrack 2 times, first for the dictionary attack and second for the brut force attack to break the passwords. Show the results and analyze it briefly

### User Account Setup
Local user accounts were created to simulate different access levels:
- Administrator
- Guest
- Standard users

These accounts were used exclusively for password strength testing and policy enforcement.

<img width="375" height="281" alt="image" src="https://github.com/user-attachments/assets/3750fda9-d565-4d98-873f-0c23dc2c76d0" />


Password strength was assessed using L0phtCrack by executing dictionary and brute-force attack simulations against test user accounts. Results were analyzed to identify weak credentials and inform access-control hardening decisions.


Dictionary attack results


<img width="468" height="350" alt="image" src="https://github.com/user-attachments/assets/db4715d9-b30b-4b49-97ff-1ec8d4639865" />


The results show that the passwords for Christ Selfridge and Guest1 were easily cracked within 11s. There is No surprised there, as these passwords lacked complexity and were among the most commonly used passwords at some point.


Brute-force attack outcomes




<img width="984" height="737" alt="image" src="https://github.com/user-attachments/assets/951797df-2fbe-4e0e-b903-ee901b13e4f5" />


After performing the brute-force attack, none of the remaining passwords were successfully cracked. This outcome was expected due to their increased complexity. The remaining passwords demonstrated characteristics of strong credentials, including sufficient length, a mix of uppercase and lowercase characters, numeric values, special characters, and the use of uncommon words. These factors significantly increased resistance to brute-force attacks.


The recommended access control measures were implemented using Windows Local Security Policy and Group Policy Editor, ensuring consistent enforcement of password and account lockout configurations across the system.


<img width="468" height="389" alt="image" src="https://github.com/user-attachments/assets/7338c771-e272-450d-9f04-65dd6d90e24d" />


<img width="468" height="333" alt="image" src="https://github.com/user-attachments/assets/8b67322f-f74c-4aaa-9064-a25591e8c557" />


<img width="468" height="332" alt="image" src="https://github.com/user-attachments/assets/658ea5dd-cf01-484b-b80c-43121157fe12" />


i.     Enforce password history
Change for 4 passwords remembered 



<img width="468" height="326" alt="image" src="https://github.com/user-attachments/assets/e1655c6a-063d-4ea4-a853-aa2f808c9e43" />


ii.	Maximum password age 
1.	Change for 30 days

   

<img width="468" height="64" alt="image" src="https://github.com/user-attachments/assets/d9e91a9e-25a2-45da-9d7c-b4bd9656f4d4" />




iv.	Minimum password length


<img width="468" height="331" alt="image" src="https://github.com/user-attachments/assets/61fae5b5-9d5b-4020-8e18-fdc1e540bba2" />



Part 2 – Network Traffic Analysis (Wireshark)

Wireshark was used to capture and analyze packets on the local network in order to identify specific traffic patterns.

Traffic Analysis Performed

Monitoring all traffic on the 192.168.0.0/24 subnet

Isolating traffic for a specific host

Filtering traffic by:

Source IP address

Destination IP address

HTTP traffic (port 80)

Ethernet MAC address patterns

TCP packets containing the keyword "password"


This scenario simulates a small corporate network where a security analyst is tasked with monitoring and analyzing packet-level network activity using Wireshark. The objective is to identify and isolate traffic associated with a specific host within the local subnet, based on its IP and MAC address, in order to assess communication patterns and potential security risks.


Network traffic associated with a specific host was isolated to analyze communication behavior and identify inbound and outbound connections.



<img width="1330" height="700" alt="image" src="https://github.com/user-attachments/assets/2ce339a0-ce81-41ad-9153-6a6e65755d9f" />



IP traffic originating from the selected host was filtered to examine outbound communications and protocol usage.



<img width="1330" height="700" alt="image" src="https://github.com/user-attachments/assets/5a3d2aeb-5588-42d6-a28f-73b308e7a5e7" />



IP traffic destined for the selected host was isolated to analyze inbound connections and potential exposure.



<img width="1328" height="773" alt="image" src="https://github.com/user-attachments/assets/054a02ba-99a7-4bcb-ad3c-5e93ba68dcd4" />



HTTP traffic on destination port 80 was filtered to identify unencrypted web communications and potential exposure of sensitive data.



<img width="1018" height="724" alt="image" src="https://github.com/user-attachments/assets/6cdc85cc-ef9b-4666-82dd-2fb61943c372" />



A Packets associated with a specific Ethernet MAC address were filtered to trace device-level network activity.


<img width="1247" height="653" alt="image" src="https://github.com/user-attachments/assets/4eb75fdf-4b13-4068-a7e3-c3aa43c00fd0" />



TCP packets containing the keyword "password" were identified to demonstrate the risks associated with transmitting sensitive information over unencrypted channels.


<img width="1363" height="825" alt="image" src="https://github.com/user-attachments/assets/7e459e2f-c53b-4be6-8f43-bc4ac457feb9" />




