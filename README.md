# Firewall Security Validation with pfSense

## Objective

This project aimed to validate the effectiveness of pfSense firewall policies in protecting an internal Windows 10 host from external reconnaissance and network enumeration attacks.

Using Kali Linux as the attacker machine, multiple Nmap scanning techniques were performed before and after firewall hardening. The objective was to demonstrate how proper firewall configuration reduces attack surface, prevents unauthorized access, and improves overall network security.

---

## Skills Learned

* Firewall rule creation and policy enforcement.
* Network reconnaissance detection techniques.
* Nmap scanning and enumeration methodologies.
* Security validation and control testing.
* Firewall log analysis and event investigation.
* Attack surface reduction strategies.
* Stateful firewall inspection concepts.
* Security documentation and reporting.

---

## Tools Used

* **pfSense** – Firewall configuration and traffic filtering.
* **Kali Linux** – External attacker workstation.
* **Nmap** – Network reconnaissance and port scanning.
* **Windows 10** – Internal target system.
* **VirtualBox** – Virtualized lab environment.

---

## Lab Architecture

The environment consisted of:

* Kali Linux (Attacker)
* pfSense Firewall
* Windows 10 Target Host

Traffic from the attacker machine was routed through pfSense before reaching the protected Windows host.

---

## Steps

### Step 1 – Build the Lab Environment

A virtualized lab was created using VirtualBox. The environment included an external attacker network, a pfSense firewall, and an internal Windows workstation.

**Ref 1: Lab Environment Overview**

<img width="427" height="457" alt="lab" src="https://github.com/user-attachments/assets/c160825e-f0ab-43c9-94c9-6006921590fb" />

This diagram illustrates the complete network architecture used throughout the assessment.

---

### Step 2 – Verify pfSense Network Configuration

The firewall interfaces were configured to separate the WAN and LAN segments.

**Ref 2: pfSense Interface Configuration**

<img width="311" height="46" alt="pfsense ip" src="https://github.com/user-attachments/assets/28c20d91-3132-42eb-964d-163f5fe324fa" />

This screenshot shows the IP addressing and interface configuration used to enforce network segmentation.

---

### Step 3 – Baseline Reconnaissance (Allow-All Rule)

An allow-all firewall rule was temporarily configured to simulate a poorly secured environment.

**Ref 3: Allow-All Firewall Rule**

<img width="482" height="158" alt="Allow all ip rule" src="https://github.com/user-attachments/assets/24d5b7e3-f95b-4203-bef2-876c8626854a" />

This rule permitted traffic from the external network to the internal host, enabling reconnaissance activity.

---

### Step 4 – External Network Scanning

Nmap scans were launched from Kali Linux against the Windows target.

**Ref 4: Open Ports Discovered**

<img width="302" height="343" alt="before" src="https://github.com/user-attachments/assets/c4350397-71c2-4f7b-a41b-b3fca4b82d3f" />

The scan successfully identified active services and open ports on the target machine.

Key findings included:

* Host discovery successful
* Service enumeration successful
* Internal asset visibility exposed
* Increased attack surface

---

### Step 5 – Implement Firewall Hardening

A blocking rule was created on the WAN interface to prevent traffic from the attacker machine.

**Ref 5: Firewall Block Rule**

<img width="494" height="196" alt="block ip kali" src="https://github.com/user-attachments/assets/ec9e2d72-881f-44eb-bfba-6458c0c84549" />
The rule was designed to silently drop unauthorized traffic originating from the attacker IP address.

---

### Step 6 – Validate Security Controls

After implementing the block rule, the same Nmap scans were executed again.

**Ref 6: Reconnaissance Blocked**

<img width="337" height="134" alt="after" src="https://github.com/user-attachments/assets/a28a76cb-7513-41bd-aa43-29ddacd69c7f" />

The target host no longer exposed services to the attacker.

Results:

* Host discovery prevented
* Port enumeration blocked
* Service visibility removed
* Attack surface significantly reduced

---

### Step 7 – Verify Filtered State

Additional scans confirmed that previously accessible services now appeared filtered.

**Ref 7: Filtered Ports**

<img width="333" height="172" alt="open now filtred even can not scan" src="https://github.com/user-attachments/assets/214d203c-4312-4f89-99b3-6dc4dd21d0b6" />


The firewall successfully prevented service identification and reconnaissance activities.

---

### Step 8 – Investigate Firewall Logs

Firewall logs were reviewed to verify policy enforcement.

**Ref 8: pfSense Blocked Traffic Logs**

<img width="461" height="242" alt="pfsense is blocking data" src="https://github.com/user-attachments/assets/bce1e44f-6fb0-4044-ac40-6c04d4b44fbb" />

Log analysis confirmed that pfSense received and blocked packets before they reached the Windows host.

---

## Results

### Before Firewall Hardening

* Host discovery successful.
* Open ports identified.
* Service enumeration possible.
* Internal assets visible.

### After Firewall Hardening

* Host discovery blocked.
* Port scans unsuccessful.
* Services hidden from attackers.
* Unauthorized traffic denied.

---

## Key Takeaways

This project demonstrated how a properly configured pfSense firewall can effectively defend internal systems from reconnaissance and enumeration attacks.

By implementing restrictive firewall policies and validating them through external testing and internal log analysis, the exposed attack surface was significantly reduced. The project strengthened practical skills in firewall administration, network security, attack detection, and security control validation.

---

## Technologies Demonstrated

* pfSense Firewall
* Nmap
* Network Security
* Firewall Administration
* Security Validation
* Traffic Analysis
* Defensive Security
* Blue Team Operations
