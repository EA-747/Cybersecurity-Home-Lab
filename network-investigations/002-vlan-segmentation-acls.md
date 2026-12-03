# Ticket #002 — VLAN Segmentation & Access Control

## 1. Scenario

A simulated company requires separate networks for its IT, Human Resources (HR) and Finance departments.

The objective is to segment network traffic, enable controlled inter-VLAN communication and prevent unauthorised access between sensitive departments.

**Role:** Junior Network / Security Engineer  
**Environment:** Cisco Packet Tracer  
**Technologies:** VLANs, 802.1Q Trunking, Router-on-a-Stick, ACLs, TCP/IP

## 2. Network Design

Three VLANs were configured to separate the company's departments.

| VLAN | Department | Purpose |
|---|---|---|
| 10 | IT | Technical administration |
| 20 | HR | Human resources systems |
| 30 | Finance | Financial systems |

The lab used a router-on-a-stick architecture, allowing multiple VLANs to communicate through a router connected to a switch using an 802.1Q trunk.

### Security Requirements

- IT must be able to communicate with HR and Finance.
- HR and Finance must be restricted from directly communicating with each other.
- Traffic between VLANs must pass through the router.
- Access restrictions must be tested and verified.

## 3. Implementation

### Step 1 — VLAN Configuration

Created VLANs 10, 20 and 30 on the switch.

Assigned workstation ports to their respective departmental VLANs.

**Purpose:** Separate departments into individual Layer 2 broadcast domains.

### Step 2 — Trunk Configuration

Configured the switch-to-router connection as an 802.1Q trunk.

Allowed VLANs 10, 20 and 30 to traverse the trunk.

**Purpose:** Carry traffic from multiple VLANs over one physical connection.

### Step 3 — Inter-VLAN Routing

Configured router subinterfaces for the three departments:

- GigabitEthernet0/0.10 — VLAN 10
- GigabitEthernet0/0.20 — VLAN 20
- GigabitEthernet0/0.30 — VLAN 30

Each subinterface provided Layer 3 connectivity for its corresponding VLAN.

**Purpose:** Enable communication between separate IP subnets through the router.

### Step 4 — Access Control Lists

Implemented extended ACLs on router subinterfaces to restrict communication between HR and Finance.

The security policy allowed IT to communicate with both departments while restricting traffic between the sensitive departmental networks.

**Purpose:** Apply network segmentation using the principle of least privilege.

ACL placement and direction must match the source traffic being filtered.

## 4. Connectivity Verification

Connectivity tests were performed between workstations in different VLANs.

| Source | Destination | Expected Result |
|---|---|---|
| IT | HR | Allowed |
| IT | Finance | Allowed |
| HR | Finance | Blocked |
| Finance | HR | Blocked |

The lab's connectivity testing confirmed that the intended departmental access restrictions were functioning.

## 5. Troubleshooting Scenarios

### Incident A — Incorrect Default Gateway

**Symptom:** A Finance workstation could not communicate with devices outside its local subnet.

**Investigation:** Reviewed the workstation's IP configuration and identified an incorrect default gateway.

**Resolution:** Corrected the gateway to use the appropriate router subinterface address.

**Verification:** Repeated connectivity testing to confirm that the workstation could reach permitted networks.

**Lesson Learned:** Correct VLAN membership alone does not guarantee inter-VLAN connectivity. Workstations also require valid Layer 3 configuration.

### Incident B — Missing VLAN on Trunk

**Symptom:** The HR department experienced a network connectivity problem.

**Investigation:** Reviewed the switch trunk configuration and identified that the HR VLAN was missing from the allowed VLAN list.

**Resolution:** Updated the trunk configuration to permit VLANs 10, 20 and 30.

**Verification:** Repeated connectivity tests to confirm that the HR network could communicate according to the configured routing and security policies.

**Lesson Learned:** VLANs must be correctly configured on access ports and permitted across the required trunk links.

## 6. Security Findings

This lab demonstrated several important network security concepts:

1. VLANs separate Layer 2 networks but do not automatically prevent routed communication.
2. Inter-VLAN routing enables controlled communication between different subnets.
3. ACLs can restrict access between departments based on defined security requirements.
4. Correct ACL direction and placement are essential to achieving the intended policy.
5. Security configurations must be verified through practical testing.

## 7. Skills Demonstrated

- Cisco Packet Tracer
- VLAN configuration and network segmentation
- Routing and switching
- 802.1Q trunking
- Router-on-a-stick
- Extended access control lists
- TCP/IP networking
- Network troubleshooting
- Security policy implementation
- Connectivity verification

## 8. Outcome

Successfully implemented a simulated departmental network with inter-VLAN routing and access restrictions.

Resolved connectivity problems caused by an incorrect default gateway and a missing VLAN on a trunk link.

The project strengthened my understanding of network segmentation, secure infrastructure configuration and systematic troubleshooting.

## 9. Future Improvements

- Add the original Packet Tracer topology and configuration evidence.
- Document the exact ACL entries and their interface directions.
- Expand the environment with additional departments and security requirements.
- Test more granular policies that restrict specific services rather than entire departmental networks.
  

## Lab Files
https://github.com/EA-747/Cybersecurity-Home-Lab/blob/74c87fb104eff53779b533b0459ca9981bcead1f/evidence/CyberLab-Working-Baseline.pkt 
[Download the Cisco Packet Tracer lab (.pkt)](https://github.com/EA-747/Cybersecurity-Home-Lab/blob/74c87fb104eff53779b533b0459ca9981bcead1f/evidence/CyberLab-Working-Baseline.pkt)
