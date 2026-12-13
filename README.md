# Networking and Linux Administration Projects
Collection of Cisco networking configurations and practical labs covering VLANs, dynamic routing protocols, EtherChannel, switching, and network infrastructure concepts.

## 1. Project Overview

This project focuses on configuring and securing an enterprise network using Cisco Packet Tracer.

The goal is to build a functional network infrastructure, connect multiple VLANs, configure routing protocols, and control network access using security rules.

## 2. Objectives

- Create and configure multiple VLANs.
- Configure inter-VLAN routing.
- Implement HSRP for gateway redundancy.
- Configure OSPF for dynamic routing.
- Set up DHCP for automatic IP address assignment.
- Configure NAT for internet access.
- Implement ACLs to control network traffic.
- Test network connectivity and security.

## 3. Technologies and Tools

- Cisco Packet Tracer
- Cisco IOS
- VLANs
- HSRP
- OSPF
- DHCP
- NAT
- Access Control Lists (ACLs)

## 4. Network Architecture

The network simulates an enterprise infrastructure with multiple departments connected through different VLANs.

Each VLAN has its own IP subnet and network access policies.

| VLAN | Department | IP Network |
|---|---|---|
| VLAN 10 | Department 1 | 192.168.10.0/24 |
| VLAN 20 | Department 2 | 192.168.20.0/24 |
| VLAN 30 | Department 3 | 192.168.30.0/24 |
| VLAN 40 | Department 4 | 192.168.40.0/24 |
| VLAN 50 | Management | 192.168.50.0/24 |

## 5. Implementation

### VLANs and Switching
- VLAN creation and assignment.
- Access and trunk port configuration.

### Routing
- Inter-VLAN routing.
- OSPF dynamic routing.
- HSRP gateway redundancy.

### Network Services
- DHCP configuration.
- NAT configuration.

### Network Security
- Standard and extended ACLs.
- Traffic filtering between VLANs.
- SSH access restrictions for network devices.

## 6. Testing and Validation

The following tests are used to verify the network configuration:

- Ping tests between devices.
- Inter-VLAN connectivity tests.
- OSPF neighbor verification.
- HSRP status verification.
- DHCP address assignment.
- NAT translation verification.
- ACL traffic filtering tests.
- SSH access verification.

## 7. Project Structure

```text
Network-Configuration-Lab/
├── README.md
├── ACL/
├── DHCP/
├── EIGRP/
├── Etherchannel/
├── HSRP/
├── Linux/
├── NAT_PAT/
├── OSPF/
├── Routing/
├── STP/
└── VLAN/
```

## 8. Key Learning Outcomes

Through this project, I developed practical skills in:

- Enterprise network configuration.
- Cisco device administration.
- Dynamic routing and redundancy.
- Network segmentation.
- Network security and access control.
- Troubleshooting and connectivity testing.

## 9. Conclusion

This project demonstrates the configuration of an enterprise network infrastructure using Cisco technologies, with a focus on network availability, connectivity, and security.

---
# Author

**Salimata WELE**

Telecommunications & IT Student
Networking & Cybersecurity

