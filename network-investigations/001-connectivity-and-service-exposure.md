
# Ticket #001 — Network Connectivity and Service Exposure

## 1. Scenario

A Linux server has been deployed on an isolated company test network. Before allowing the server to provide network services, the IT team must verify connectivity, identify exposed services and review firewall restrictions.

**Role:** IT Support / Junior Security Analyst  
**Environment:** VirtualBox, Ubuntu Server, Kali Linux  
**Objective:** Confirm network connectivity and assess service accessibility.

## 2. Lab Environment

| System | Role | Original Static IP |
|---|---|---|
| Ubuntu Server | Target server | 10.10.10.10 |
| Kali Linux | Testing workstation | 10.10.10.20 |

Both machines were connected to an isolated VirtualBox internal network on the 10.10.10.0/24 subnet.

These addresses reflect the initial static configuration. The lab was later configured with a DHCP address pool of 10.10.10.100–10.10.10.150 using dnsmasq. The available screenshots confirm that dnsmasq was running and network connectivity was restored, but do not verify successful DHCP lease assignment.

## 3. Investigation

### Step 1 — Verify Network Configuration

Check the network interfaces and assigned IP addresses.

```bash
ip addr
ip route
```

**Purpose:** Confirm that the correct network interface is configured and the system has a valid address.

### Step 2 — Test Connectivity

From Kali Linux, test connectivity to the Ubuntu server.

```bash
ping -c 4 10.10.10.10
```

**Purpose:** Verify whether the testing workstation can reach the server using ICMP.

**Finding:** Connectivity between the two virtual machines was successfully established.

### Step 3 — Identify Exposed Services

Use Nmap to investigate services available on the Ubuntu server.

```bash
nmap 10.10.10.10
```

**Purpose:** Identify reachable TCP ports and evaluate the server's exposed attack surface.

**Finding:** Nmap was used to investigate the Ubuntu server's network service exposure.

### Step 4 — Verify SSH Access

Test remote administration access from Kali.

```bash
ssh <username>@10.10.10.10
```

Replace `<username>` with the Ubuntu account being tested.

**Finding:** SSH connectivity was successfully verified in the lab.

### Step 5 — Review Firewall Configuration

On Ubuntu, review the UFW firewall configuration.

```bash
sudo ufw status verbose
```

**Purpose:** Determine whether inbound connections are restricted and whether authorised network traffic is permitted.

The lab used a default-deny inbound approach, with specific allowances for required services from the trusted testing system.

## 4. Security Findings

- Network connectivity does not automatically mean a system is securely configured.
- Services exposed on a network should be reviewed for necessity.
- Remote administration should be restricted to authorised sources.
- Firewall configurations should be verified through testing, not assumed to work.

## 5. Outcome

The initial networking and service-access tests were completed successfully.

The exercise demonstrated how to combine connectivity testing, port scanning, remote access verification and firewall inspection to assess a Linux server.

## 6. Lessons Learned

This exercise reinforced the importance of separating basic network functionality from security.

A successful ping confirms reachability, but does not prove that a system is secure. Similarly, open ports may be required for legitimate services but should be restricted appropriately.

The investigation also demonstrated the value of using multiple diagnostic tools to understand system behaviour before making configuration changes.


## 7. Investigation Evidence

### Evidence 1 — Restored Network Connectivity

![Kali Linux showing internal IP and successful ping results](../evidence/kali-connectivity-restored.webp)

**Observation:** Kali Linux was configured with the internal IP address `10.10.10.20/24` and successfully communicated with Ubuntu at `10.10.10.10`.

**Verification:** Four ICMP echo requests were sent and four replies were received, resulting in 0% packet loss.

**Conclusion:** IP connectivity between the two virtual machines was restored and verified.

### Evidence 2 — DHCP/DNS Service Recovery

![Ubuntu showing active dnsmasq service](../evidence/ubuntu-dnsmasq-running.webp)

**Observation:** Ubuntu's `dnsmasq` service initially failed to start because it could not bind to `10.10.10.10`. After confirming that the internal interface had the correct address, restarting the service succeeded.

**Verification:** `systemctl status dnsmasq` reported `active (running)` and displayed the configured DHCP pool of `10.10.10.100–150`.

**Conclusion:** The service was restored. A startup timing issue is suspected but has not been conclusively established. Kali's `10.10.10.20` address is outside the DHCP pool, so this evidence does not demonstrate a successful DHCP lease assignment.

---
  
## 8. Next Steps

- Document firewall hardening and permitted traffic.
- Investigate DNS and DHCP service configurations.
- Add sanitised screenshots of network tests and firewall rules.
- Document additional troubleshooting scenarios and their resolutions.


## Lab Files

[Download the Cisco Packet Tracer lab (.pkt)](../packet-tracer/working-baseline.pkt)

