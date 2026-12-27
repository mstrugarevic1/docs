# AWS Connectivity Options

A reference for choosing and troubleshooting connections between VPCs, AWS accounts, and on-premises networks. AWS behavior and limits were checked against the AWS documentation in December 2026.

## Table of Contents

- [1. Choosing an option](#1-choosing-an-option)
- [2. VPC Peering](#2-vpc-peering)
- [3. Transit Gateway](#3-transit-gateway)
- [4. AWS PrivateLink](#4-aws-privatelink)
- [5. Site-to-Site VPN](#5-site-to-site-vpn)
- [6. AWS Direct Connect](#6-aws-direct-connect)
- [7. Routing](#7-routing)
- [8. Security groups, NACLs, and firewalls](#8-security-groups-nacls-and-firewalls)
- [9. DNS](#9-dns)
- [10. Troubleshooting](#10-troubleshooting)
- [References](#references)

## 1. Choosing an option

<p align="center">
  <img src="../images/decision-flow.png" alt="Decision flow for choosing an AWS connectivity option" width="800">
</p>

| Option | Connects | Transitive | Overlapping CIDRs | Use it when |
| --- | --- | --- | --- | --- |
| VPC Peering | Two VPCs | No | No | There are a few VPCs and simple routes |
| Transit Gateway | VPCs, VPN, Direct Connect in a Region | Yes | No | There are many VPCs, or routing must be segmented |
| AWS Cloud WAN | Networks in many Regions | Yes | No | One central policy must manage a global network |
| PrivateLink | Clients to one service or resource | Not applicable | Yes | The other side must not get network access |
| Site-to-Site VPN | On-premises to AWS over the internet | Through Transit Gateway | No | You need a quick start, moderate traffic, or a backup path |
| Direct Connect | On-premises to AWS over a dedicated link | Through Transit Gateway | No | You need predictable bandwidth and latency |

Cost, compliance, and who operates the network can change the choice.

## 2. VPC Peering

VPC Peering is a direct connection between two VPCs. It works across accounts and Regions.

<p align="center">
  <img src="../images/vpc-peering.png" alt="Two VPC peering connections, and no path from VPC A to VPC C through VPC B" width="800">
</p>

- Both VPCs need a route to the other CIDR through the peering connection (`pcx-...`).
- The CIDR ranges must not overlap.
- Peering is not transitive. If A is peered with B, and B with C, A still cannot reach C.

A full mesh of `n` VPCs needs `n × (n - 1) / 2` peering connections: 10 for 5 VPCs, 45 for 10. Use Transit Gateway before you get there.

## 3. Transit Gateway

Transit Gateway is a Regional router. VPCs, VPN connections, and Direct Connect gateways connect to it through attachments.

<p align="center">
  <img src="../images/tgw.png" alt="Transit Gateway with production, development, and shared VPCs, and hybrid connections" width="800">
</p>

Traffic is routed twice: first by the subnet route table in the VPC, then by the Transit Gateway route table.

- **Association** selects the route table for traffic that comes from an attachment. Each attachment is associated with one table.
- **Propagation** adds the routes of an attachment to a route table. An attachment can propagate to many tables.

This is how environments are separated. In the diagram, the production table has no route to VPC C, and the non-production table has no route to VPC A or B.

| TGW route table | Associated attachments | Propagated from |
| --- | --- | --- |
| Production | VPC A, VPC B | VPC A, VPC B, Shared Services VPC, Direct Connect gateway, VPN |
| Non-production | VPC C | VPC C, Shared Services VPC |
| Shared | Shared Services VPC | VPC A, VPC B, VPC C |
| Hybrid | Direct Connect gateway, VPN | VPC A, VPC B |

A route is needed in both directions. If the shared table has no route to VPC C, requests from VPC C arrive but the responses are dropped.

For central inspection, AWS Network Firewall can attach directly to a transit gateway. If a stateful firewall runs in your own inspection VPC, enable appliance mode on that VPC attachment so both directions use the same Availability Zone.

## 4. AWS PrivateLink

PrivateLink gives a client private access to one service. It does not connect the two networks.

<p align="center">
  <img src="../images/private-link.png" alt="Consumer VPC reaching a provider service through an interface endpoint and AWS PrivateLink" width="800">
</p>

- The interface endpoint is a set of network interfaces, one in each selected subnet. The client connects to their private IP addresses.
- The provider puts a Network Load Balancer in front of the service and creates an endpoint service from it.
- Only the consumer can start connections.
- No routes are added, so the VPC CIDRs can overlap.

Since December 2024 there is also the **resource endpoint**. It gives access to a single resource, such as a database, without a load balancer. The provider creates a resource gateway in its VPC and shares the resource through AWS RAM.

Endpoint services can also be shared across Regions. PrivateLink then handles failover between Availability Zones, but not between Regions.

## 5. Site-to-Site VPN

Site-to-Site VPN connects an on-premises network to AWS with IPsec over the internet. On the AWS side it ends on a transit gateway, a virtual private gateway, or Cloud WAN.

<p align="center">
  <img src="../images/aws-site-to-site-vpn.png" alt="Site-to-Site VPN with two IPsec tunnels in different Availability Zones" width="800">
</p>

- Each connection has two tunnels that end in different Availability Zones. Configure and monitor both.
- Traffic from AWS prefers one of the tunnels, so a request and its response can use different tunnels. The customer firewall must allow this.
- A standard tunnel supports up to 1.25 Gbps. A large bandwidth tunnel supports up to 5 Gbps, but only on Transit Gateway or Cloud WAN.
- With BGP, a transit gateway can spread traffic over several tunnels (ECMP). A virtual private gateway cannot.

A tunnel in state `UP` shows only that IPsec works. Routes, firewalls, and security groups can still block the application.

## 6. AWS Direct Connect

Direct Connect is a dedicated link from a data center to AWS through a Direct Connect location. Its bandwidth and latency are more predictable than on a VPN.

<p align="center">
  <img src="../images/AWS-Direct-Connect.png" alt="Two Direct Connect locations and a backup VPN connected to a Transit Gateway" width="760">
</p>

### Virtual interfaces

| VIF type | Connects to |
| --- | --- |
| Private | A virtual private gateway, directly or through a Direct Connect gateway |
| Transit | One or more transit gateways through a Direct Connect gateway |
| Public | Public AWS endpoints, such as Amazon S3 |

One Direct Connect gateway cannot serve both transit gateways and virtual private gateways.

With a transit gateway, AWS advertises to on-premises only the prefixes in the **allowed prefixes** list, exactly as they are written there. If a new VPC is not reachable from on-premises, check this list first.

### Redundancy

One connection is a single point of failure.

| Model | Design | SLA target |
| --- | --- | --- |
| Maximum resiliency | Separate connections on separate devices in more than one location | 99.99% |
| High resiliency | One connection in each of two locations | 99.9% |
| Development and test | Two connections on separate devices in one location | None listed |

The diagram shows high resiliency with a VPN as the last backup. The SLA also has other requirements, listed in the Direct Connect SLA.

### Path selection

Each side chooses the path for the traffic it sends, so configure both sides.

**From AWS to on-premises.** Tag the prefixes that you advertise with a local preference community:

| Community | Preference |
| --- | --- |
| `7224:7300` | High |
| `7224:7200` | Medium |
| `7224:7100` | Low |

AWS checks the longest prefix first, then local preference, then AS path length.

**From on-premises to AWS.** Set local preference on your own routers: highest for the primary connection, lowest for the VPN.

**Direct Connect and VPN on the same transit gateway.** For the same prefix, the transit gateway prefers Direct Connect routes over VPN routes that it learned with BGP. Two mistakes break this:

- A static route to the VPN attachment wins over the propagated Direct Connect route.
- A more specific prefix over the VPN wins, because the longest prefix is always checked first.

### Encryption

Direct Connect does not encrypt traffic by default. Use MACsec on connections that support it, a Site-to-Site VPN over Direct Connect, or TLS in the application.

## 7. Routing

The most specific route wins:

| Destination | Target |
| --- | --- |
| `10.0.0.0/16` | `local` |
| `10.20.0.0/16` | `tgw-123456` |
| `10.20.1.0/24` | `vpce-firewall` |
| `0.0.0.0/0` | `nat-123456` |

Traffic to `10.20.1.10` goes to the firewall endpoint, because `/24` is more specific than `/16`.

Propagated routes from VPN or Direct Connect never replace the local route of the VPC, even if they are more specific.

Check the whole path, in both directions:

<p align="center">
  <img src="../images/traffic-path.png" alt="Request and response path between two VPCs through security groups, network ACLs, and route tables" width="800">
</p>

## 8. Security groups, NACLs, and firewalls

| Control | Attached to | Stateful | Return traffic |
| --- | --- | --- | --- |
| Security group | Network interface | Yes | Allowed automatically |
| Network ACL | Subnet | No | Needs its own rule, usually for ephemeral ports |
| Stateful firewall | Traffic path | Yes | Must pass through the same firewall endpoint |

Inbound rules can reference a security group in another VPC over peering in the same Region, and since September 2024 also over a transit gateway in the same Region. On a transit gateway, turn on security group referencing for the gateway and for the attachments. Outbound rules cannot use it.

## 9. DNS

A working route does not mean that names resolve. Test DNS from the source host, not from your laptop.

<p align="center">
  <img src="../images/hybrid-dns.png" alt="Hybrid DNS with Route 53 VPC Resolver inbound and outbound endpoints" width="800">
</p>

| Direction | Path |
| --- | --- |
| On-premises to AWS | On-premises DNS forwards `aws.internal` → Route 53 VPC Resolver inbound endpoint → private hosted zone |
| AWS to on-premises | Resolver rule for `corp.internal` → Route 53 VPC Resolver outbound endpoint → on-premises DNS |
| VPC to PrivateLink | Private DNS on the endpoint returns the endpoint IP addresses |

A private hosted zone works only in the VPCs that are associated with it.

## 10. Troubleshooting

| Symptom | Check first |
| --- | --- |
| Connection timeout | Routes in both directions, security groups, NACLs, firewall |
| Connection refused | The network works. Check the listener, its bind address, and the port |
| Works in one direction only | Return route, NACL ephemeral ports, asymmetric routing |
| Peering is active, no traffic | Route tables in both VPCs, security groups |
| TGW attachment is available, no traffic | Association, propagation, and the subnet route table |
| VPN tunnel is `UP`, no traffic | BGP routes, on-premises firewall, overlapping CIDRs |
| Traffic uses the VPN instead of Direct Connect | Static TGW route or a more specific prefix over the VPN |
| Direct Connect is up, one VPC is unreachable | Allowed prefixes list, TGW route table |
| Name resolves to a public or wrong address | Private hosted zone association, Resolver rules, endpoint private DNS |
| Small requests work, large ones hang | MTU. VPN traffic is limited to 1500 bytes, minus the IPsec overhead |

Work in this order:

1. Get the source IP, destination IP, and port.
2. Resolve the name from the source host.
3. Test the TCP connection without the application.
4. Run Reachability Analyzer. It checks the configuration inside AWS without sending traffic.
5. Look for `REJECT` in VPC Flow Logs on both sides. If there is no record on the destination side, the problem is routing.
6. Check the return path.

```bash
dig +short service.internal
nc -vz service.internal 443
curl -v https://service.internal
ip route get 10.20.1.10
tracepath 10.20.1.10
ss -lntp
```

`traceroute` often shows gaps, because AWS-managed hops may not answer.

## References

- [How AWS Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [Transit Gateway VPC attachments and appliance mode](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html)
- [Access VPC resources through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html)
- [Site-to-Site VPN tunnel options](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html)
- [Site-to-Site VPN route priority](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html)
- [Direct Connect gateways and transit gateway associations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html)
- [Allowed prefixes for Direct Connect gateways](https://docs.aws.amazon.com/directconnect/latest/UserGuide/allowed-to-prefixes.html)
- [Direct Connect routing policies and BGP communities](https://docs.aws.amazon.com/directconnect/latest/UserGuide/routing-and-bgp.html)
- [Direct Connect Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)
