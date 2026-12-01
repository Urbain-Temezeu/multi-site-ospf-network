# Multi-Site OSPF Network

This project is the second part of my network portfolio.
It adds two branch offices to the [Small Business Network](https://github.com/Urbain-Temezeu/small-business-network).
The three sites are connected with OSPF.

## Topology

![Topology](screenshots/01-topology.png)

The network has 3 sites:
- **HQ**: the network from Project 1 (VLANs, DHCP, DNS server)
- **Branch 1**: R2, 1 switch and 2 PCs
- **Branch 2**: R3, 1 switch and 2 PCs

The 3 routers are connected in a triangle for redundancy.
R3 is also connected to a simulated ISP.

## Addressing Plan

| Site / Link | Network         | Gateway / IPs          |
|-------------|-----------------|------------------------|
| HQ VLANs    | 192.168.10.0/24 – 192.168.99.0/24 | See Project 1 |
| Branch 1    | 192.168.40.0/24 | 192.168.40.1 (R2)      |
| Branch 2    | 192.168.50.0/24 | 192.168.50.1 (R3)      |
| R1 – R2     | 10.0.0.0/30     | R1 .1 – R2 .2          |
| R2 – R3     | 10.0.0.4/30     | R2 .5 – R3 .6          |
| R1 – R3     | 10.0.0.8/30     | R1 .9 – R3 .10         |
| R3 – ISP    | 10.0.0.12/30    | R3 .13 – ISP .14       |

| Router | Router ID |
|--------|-----------|
| R1     | 1.1.1.1   |
| R2     | 2.2.2.2   |
| R3     | 3.3.3.3   |


## Configuration Steps

1. **Basic setup**: hostname, passwords, banner and password encryption on R2, R3, ISP, S3 and S4.
2. **WAN links**: /30 networks between R1, R2 and R3 (triangle), and a serial link between R3 and the ISP.
3. **Branch LANs**: one network per branch, the router is the gateway (.1).
4. **OSPF (area 0)**: on R1, R2 and R3, with a router ID for each router (1.1.1.1, 2.2.2.2, 3.3.3.3).
5. **Passive interfaces**: the LAN interfaces are passive. OSPF still advertises these networks, but it does not send Hello packets to the PCs. This improves security and saves bandwidth.
6. **DHCP relay**: R2 and R3 forward DHCP requests to R1 with `ip helper-address`. R1 has a DHCP pool for each branch.
7. **Default route**: R3 has a static default route to the ISP. With `default-information originate`, OSPF sends this route to R1 and R2.

All configurations are in the [configs](configs/) folder.

> Note: The ISP has no return route, so the PCs cannot ping "Internet".
> This is only to show how OSPF shares a default route. NAT will be added in a future project.
> Passwords are hidden (`<REDACTED>`) for security.


## Tests and Verification

**1. OSPF neighbors** – R1 has 2 neighbors (R2 and R3) in FULL state.

![OSPF neighbors](screenshots/02-ospf-neighbors-r1.png)

**2. Routing table** – R1 learns the branch networks with OSPF (O).
`O*E2 0.0.0.0/0` is the default route sent by R3.
The network 10.0.0.4/30 has 2 paths with the same cost: OSPF uses both (load balancing).

![OSPF routes](screenshots/03-ospf-routes-r1.png)

**3. DHCP relay** – The branch PCs get an IP from R1 (HQ).

![DHCP Branch 1](screenshots/04-dhcp-relay-branch1.png)
![DHCP Branch 2](screenshots/05-dhcp-relay-branch2.png)

**4. Connectivity** – Ping from Branch 1 to HQ and to Branch 2.
TTL = 126: the packet goes through 2 routers.

![Ping HQ](screenshots/06-ping-branch1-to-hq.png)
![Ping Branch 2](screenshots/07-ping-branch1-to-branch2.png)

**5. DNS** – The branches use the DNS server at HQ.

![DNS](screenshots/08-ping-dns-from-branch.png)

**6. Failover test**

Before: Branch 1 → R2 → R3 → Branch 2 (direct link).

![Before](screenshots/09-traceroute-before.png)

The link R2–R3 is shut down. R2 loses its neighbor R3.

![Link down](screenshots/10-link-down.png)

After: Branch 1 → R2 → R1 → R3 → Branch 2.
OSPF finds a new path automatically.

![After](screenshots/11-traceroute-after.png)


## Skills Demonstrated

- OSPF single-area configuration (area 0)
- Router ID and passive interfaces
- Default route distribution with `default-information originate`
- DHCP relay (`ip helper-address`)
- /30 subnetting for point-to-point links
- Serial WAN link
- Network redundancy and failover
- Load balancing with equal-cost paths (ECMP)
- Troubleshooting with `show ip ospf neighbor`, `show ip route` and `tracert`


## Future Improvements

- SSH instead of Telnet
- Local AAA authentication
- ACLs to control traffic between VLANs and sites
- NAT/PAT on R3 for Internet access
- Port security and DHCP snooping
- Unused ports shut down and moved to a "blackhole" VLAN
- Dedicated native VLAN


## Projects

1. [Small Business Network](https://github.com/Urbain-Temezeu/small-business-network)
2. [Multi-Site OSPF Network](https://github.com/Urbain-Temezeu/multi-site-ospf-network)

## Author

**[Urbain Temezeu]**
Cisco Certified Network Technician | Preparing CCNA
[LinkedIn](https://linkedin.com/in/urbain-tegoumtsop-6a8352375)

