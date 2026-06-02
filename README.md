Firewall Security Validation with pfSense
Objective
This project aimed to validate the effectiveness of pfSense firewall policies in protecting an internal Windows 10 host from external reconnaissance and network enumeration attacks.
Using Kali Linux as the attacker machine, multiple Nmap scanning techniques were performed before and after firewall hardening. The objective was to demonstrate how proper firewall configuration reduces attack surface, prevents unauthorized access, and improves overall network security.
________________________________________
Skills Learned
•	Firewall rule creation and policy enforcement.
•	Network reconnaissance detection techniques.
•	Nmap scanning and enumeration methodologies.
•	Security validation and control testing.
•	Firewall log analysis and event investigation.
•	Attack surface reduction strategies.
•	Stateful firewall inspection concepts.
•	Security documentation and reporting.
________________________________________
Tools Used
•	pfSense – Firewall configuration and traffic filtering.
•	Kali Linux – External attacker workstation.
•	Nmap – Network reconnaissance and port scanning.
•	Windows 10 – Internal target system.
•	VirtualBox – Virtualized lab environment.
________________________________________
Lab Architecture
The environment consisted of:
•	Kali Linux (Attacker)
•	pfSense Firewall
•	Windows 10 Target Host
Traffic from the attacker machine was routed through pfSense before reaching the protected Windows host.
________________________________________
Steps
Step 1 – Build the Lab Environment
A virtualized lab was created using VirtualBox. The environment included an external attacker network, a pfSense firewall, and an internal Windows workstation.
Ref 1: Lab Environment Overview
Insert Screenshot: lab.png
This diagram illustrates the complete network architecture used throughout the assessment.
________________________________________
Step 2 – Verify pfSense Network Configuration
The firewall interfaces were configured to separate the WAN and LAN segments.
Ref 2: pfSense Interface Configuration
 This screenshot shows the IP addressing and interface configuration used to enforce network segmentation.
________________________________________
Step 3 – Baseline Reconnaissance (Allow-All Rule)
An allow-all firewall rule was temporarily configured to simulate a poorly secured environment.
Ref 3: Allow-All Firewall Rule
This rule permitted traffic from the external network to the internal host, enabling reconnaissance activity.
________________________________________
Step 4 – External Network Scanning
Nmap scans were launched from Kali Linux against the Windows target.
Ref 4: Open Ports Discovered









The scan successfully identified active services and open ports on the target machine.
Key findings included:
•	Host discovery successful
•	Service enumeration successful
•	Internal asset visibility exposed
•	Increased attack surface
________________________________________
Step 5 – Implement Firewall Hardening
A blocking rule was created on the WAN interface to prevent traffic from the attacker machine.
Ref 5: Firewall Block Rule
 The rule was designed to silently drop unauthorized traffic originating from the attacker IP address.
________________________________________
Step 6 – Validate Security Controls
After implementing the block rule, the same Nmap scans were executed again.
Ref 6: Reconnaissance Blocked






The target host no longer exposed services to the attacker.
Results:
•	Host discovery prevented
•	Port enumeration blocked
•	Service visibility removed
•	Attack surface significantly reduced
________________________________________
Step 7 – Verify Filtered State
Additional scans confirmed that previously accessible services now appeared filtered.
Ref 7: Filtered Ports







The firewall successfully prevented service identification and reconnaissance activities.
________________________________________
Step 8 – Investigate Firewall Logs
Firewall logs were reviewed to verify policy enforcement.
Ref 8: pfSense Blocked Traffic Logs
 Log analysis confirmed that pfSense received and blocked packets before they reached the Windows host.
________________________________________
Results
Before Firewall Hardening
•	Host discovery successful.
•	Open ports identified.
•	Service enumeration possible.
•	Internal assets visible.
After Firewall Hardening
•	Host discovery blocked.
•	Port scans unsuccessful.
•	Services hidden from attackers.
•	Unauthorized traffic denied.
________________________________________
Key Takeaways
This project demonstrated how a properly configured pfSense firewall can effectively defend internal systems from reconnaissance and enumeration attacks.
By implementing restrictive firewall policies and validating them through external testing and internal log analysis, the exposed attack surface was significantly reduced. The project strengthened practical skills in firewall administration, network security, attack detection, and security control validation.
________________________________________
Technologies Demonstrated
•	pfSense Firewall
•	Nmap
•	Network Security
•	Firewall Administration
•	Security Validation
•	Traffic Analysis
•	Defensive Security
•	Blue Team Operations
