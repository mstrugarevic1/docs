# AWS Connectivity Options

How to connect VPCs, AWS accounts, and on-premises networks, and what to check when a connection fails. Checked against the AWS documentation in December 2026.

## Table of Contents

- [Choose an option](#choose-an-option)
- [CIDR planning](#cidr-planning)
- [VPC Peering](#vpc-peering)
- [Transit Gateway](#transit-gateway)
- [Transit Gateway across accounts and Regions](#transit-gateway-across-accounts-and-regions)
- [Centralized egress](#centralized-egress)
- [Cloud WAN](#cloud-wan)
- [PrivateLink](#privatelink)
- [Gateway endpoints](#gateway-endpoints)
- [VPC Lattice](#vpc-lattice)
- [BGP basics](#bgp-basics)
- [Site-to-Site VPN](#site-to-site-vpn)
- [Direct Connect](#direct-connect)
- [Routing and security](#routing-and-security)
- [DNS](#dns)
- [Troubleshooting](#troubleshooting)
- [References](#references)

## Choose an option

<p align="center">
  <img src="../images/decision-flow.png" alt="Decision flow for choosing an AWS connectivity option" width="800">
</p>

| Option | Use it for | Main limit | You pay for |
| --- | --- | --- | --- |
| VPC Peering | A few VPCs | Not transitive | Data transfer between AZs or Regions |
| Transit Gateway | Many VPCs, separated environments | One Region per gateway | Each attachment, data processed |
| Cloud WAN | Many Regions under one policy | More to operate than one gateway | Core network edges, attachments, data processed |
| PrivateLink | Access to one service | Only the consumer can connect | Each endpoint per AZ, data processed |
| Gateway endpoint | S3 and DynamoDB from one VPC | Does not work from other networks | No additional charge |
| VPC Lattice | Many services across VPCs and accounts | Connects services, not networks | Each service per hour, data processed, requests |
| Site-to-Site VPN | Quick setup, moderate traffic, backup | Depends on the internet | Each connection, data transfer out |
| Direct Connect | Steady traffic, predictable latency | A physical link must be ordered | Port hours, data transfer out (or a flat rate) |

CIDR ranges must not overlap, except with PrivateLink and VPC Lattice.

## CIDR planning

Plan CIDR ranges before you create VPCs. Overlapping ranges cannot be routed to each other, and changing the range of a VPC in use usually means moving the workload to a new VPC. Amazon VPC IP Address Manager (IPAM) keeps the plan in one place and gives each new VPC a free range. For a few VPCs, a table in a repository is enough.

| Pool | Example | Purpose |
| --- | --- | --- |
| Top level | `10.0.0.0/8` | All private ranges in AWS |
| Region 1 | `10.0.0.0/12` | One route covers the whole Region |
| Region 2 | `10.16.0.0/12` | One route covers the whole Region |
| VPC | `10.1.0.0/16` | Allocated from the pool of its Region |

- Give each Region one continuous block. Other Regions and on-premises then need one route instead of one for each VPC.
- Reserve the on-premises ranges in the plan, so that no VPC uses them.
- Share the pools with other accounts through AWS RAM. Create the share in the home Region of the IPAM.
- If two networks already overlap, use PrivateLink or VPC Lattice for the services that they need, or a private NAT gateway. Move one network to a new range when they need full access.

## VPC Peering

A direct, private connection between two VPCs, also across accounts and Regions. Use it when a few VPCs need to talk to each other and the number will stay small. It has no hourly charge and no gateway to manage. Do not use it when VPCs must reach each other through a third VPC.

<p align="center">
  <img src="../images/vpc-peering.png" alt="Two VPC peering connections, and no path from VPC A to VPC C through VPC B" width="800">
</p>

- Both VPCs need a route to the other CIDR.
- Every pair of VPCs needs its own connection: 10 for 5 VPCs, 45 for 10. Move to Transit Gateway before that.

## Transit Gateway

A Regional router that connects VPCs, VPN connections, and Direct Connect gateways. Use it when you have many VPCs, need to separate environments, or want one shared connection to on-premises. For two or three VPCs, peering is usually cheaper and simpler.

<p align="center">
  <img src="../images/tgw.png" alt="Transit Gateway with production, development, and shared VPCs, and hybrid connections" width="800">
</p>

- **Association** selects the route table for traffic that comes from an attachment. Each attachment has one.
- **Propagation** adds the routes of an attachment to one or more route tables.
- Environments are separated by missing routes. Production has no route to VPC C, and VPC C has no route to production.
- Both directions need a route. Without a route to VPC C in the shared table, requests arrive but responses are dropped.
- For central inspection, attach AWS Network Firewall to the transit gateway. With a firewall in your own VPC that inspects traffic between attachments, turn on appliance mode for that attachment, so both directions use the same Availability Zone.

## Transit Gateway across accounts and Regions

A transit gateway belongs to one account and one Region. Share it through AWS RAM to connect VPCs from other accounts in the same Region. Peer it with another transit gateway to reach another Region. For many Regions, compare this with [Cloud WAN](#cloud-wan).

<p align="center">
  <img src="../images/tgw-peering.png" alt="Two Regions with shared transit gateways in a network account, connected by transit gateway peering" width="800">
</p>

- Keep the transit gateway in a network account. Other accounts attach their VPCs, but the network account controls the transit gateway route tables.
- The owner must accept attachments from other accounts, unless automatic acceptance is turned on.
- The other side must accept the peering request. Peering supports only static routes, so add a route on both sides.
- Use a different ASN for each transit gateway.
- Security group references do not work across peering. Use CIDR ranges in the rules.

## Centralized egress

One egress VPC gives internet access to many VPCs through a transit gateway. Use it when you want one place to filter outbound traffic and do not want NAT gateways in every VPC. For a few VPCs without inspection, a NAT gateway in each VPC is simpler. You also pay for transit gateway data processing, so compare the cost first.

<p align="center">
  <img src="../images/centralized-egress.png" alt="Two VPCs reaching the internet through a transit gateway, AWS Network Firewall, and a NAT gateway in an egress VPC" width="800">
</p>

- The transit gateway uses two route tables. The VPCs are associated with the spoke table and propagate their routes to the egress table. The egress VPC is associated with the egress table.
- The blackhole route in the spoke table stops VPC A from reaching VPC B through the egress VPC.
- The return route in the public subnet must point to the firewall endpoint, not to the transit gateway. Otherwise the firewall sees only one direction.
- Use a TGW subnet, a firewall endpoint, and a NAT gateway in each Availability Zone, and keep the routes inside the same zone.
- Appliance mode is not needed for internet egress only. It is needed when the same firewall also inspects traffic between attachments.
- Keep S3 and DynamoDB traffic out of this path with [gateway endpoints](#gateway-endpoints) in each VPC.

## Cloud WAN

A managed global network, defined by one central policy. Use it when you have many VPCs and sites in several Regions and do not want to manage peering and routes between transit gateways yourself. For one Region, Transit Gateway is usually enough.

## PrivateLink

Private access to one service in another VPC or account, without connecting the networks. Use it when consumers need one application or AWS service, not the whole network, or when CIDR ranges overlap. Do not use it when both sides must start connections.

<p align="center">
  <img src="../images/private-link.png" alt="Consumer VPC reaching a provider service through an interface endpoint and AWS PrivateLink" width="800">
</p>

- The interface endpoint is one network interface per selected subnet. Clients connect to its private IP address.
- The provider needs a Network Load Balancer and an endpoint service.
- For a single resource, such as a database, use a **resource endpoint**. It needs no load balancer.
- Services can be shared across Regions, but PrivateLink does not fail over between Regions.

## Gateway endpoints

Private access from a VPC to Amazon S3 and DynamoDB in the same Region. A gateway endpoint does not use PrivateLink. It is a route, not a network interface, and it has no additional charge. Use it by default for private subnets that need S3 or DynamoDB. Use an interface endpoint when access must also work from on-premises, a peered VPC, or through a transit gateway.

<p align="center">
  <img src="../images/vpc-endpoints.png" alt="Gateway endpoint to S3 or DynamoDB compared with an interface endpoint to AWS Secrets Manager" width="800">
</p>

- Associate the endpoint with the route table of every subnet that needs it. AWS adds the route to the service prefix list.
- The endpoint route is more specific than `0.0.0.0/0`, so this traffic no longer goes through the NAT gateway.
- Security groups must allow outbound HTTPS to the prefix list. Network ACLs cannot use prefix lists, so they need the CIDR ranges.
- The endpoint policy can limit which buckets or tables are reachable.

## VPC Lattice

Connects services across VPCs and accounts without connecting the networks. Services and VPCs join a service network, and clients find each service by its DNS name. Use it when many services call each other and each one needs its own access rules. For one service, PrivateLink is usually simpler. Do not use it when systems need full network access.

- It works with overlapping CIDR ranges and needs no peering or transit gateway between the VPCs.
- It supports HTTP, HTTPS, gRPC, and TLS passthrough. For TCP resources, such as a database, use a resource configuration.
- Auth policies control which IAM principals can call a service. They do not apply to resource configurations.
- Services can be shared with other accounts through AWS RAM.
- For access from on-premises, create a service network endpoint in a VPC.

## BGP basics

BGP is how two networks tell each other which CIDRs they can reach. Direct Connect requires it. Site-to-Site VPN can use it instead of static routes, so routes change automatically when a path fails.

<p align="center">
  <img src="../images/bgp-basics.png" alt="Customer router and transit gateway exchanging prefixes over two VPN connections, with AS_PATH and local preference" width="800">
</p>

- The most specific prefix wins first. AS_PATH and local preference matter only when the prefixes are the same.
- Each side chooses the path for the traffic that it sends. Local preference sets your choice, and AS_PATH prepending influences the choice of AWS. Set both directions, or requests and responses can use different paths.
- Use AS_PATH prepending and different local preference values between two VPN connections, not between the two tunnels of one connection. During tunnel maintenance, AWS uses MED to move traffic to the other tunnel, and both settings override MED.
- Direct Connect uses BGP communities for the same purpose. See [Path selection](#path-selection).

## Site-to-Site VPN

An encrypted IPsec connection between your network and AWS over the internet. It ends on a transit gateway, a virtual private gateway, or Cloud WAN. Use it when you need a connection quickly, traffic is moderate, or you need a backup for Direct Connect. Latency and throughput depend on the internet, so it is a poor fit for workloads that need them to be stable.

<p align="center">
  <img src="../images/aws-site-to-site-vpn.png" alt="Site-to-Site VPN with two IPsec tunnels in different Availability Zones" width="800">
</p>

- Configure and monitor both tunnels.
- A request and its response can use different tunnels. The on-premises firewall must allow this.
- A tunnel supports up to 1.25 Gbps. On Transit Gateway and Cloud WAN you can choose 5 Gbps tunnels.
- For more bandwidth, a transit gateway can spread traffic over several tunnels (ECMP). This needs BGP.
- Status `UP` means only that IPsec works. Routes and firewalls can still block traffic.

## Direct Connect

A dedicated link between your network and AWS, through a Direct Connect location, that does not use the internet. Use it for large, steady data transfers or when latency must be predictable. Setup can take weeks or longer, so plan ahead and consider a VPN until the link is ready.

<p align="center">
  <img src="../images/AWS-Direct-Connect.png" alt="Two Direct Connect locations and a backup VPN connected to a Transit Gateway" width="800">
</p>

### Virtual interfaces

| VIF | Connects to |
| --- | --- |
| Private | Virtual private gateway, directly or through a Direct Connect gateway |
| Transit | Transit gateway, through a Direct Connect gateway |
| Public | Public AWS endpoints, such as Amazon S3 |

With a transit gateway, on-premises receives only the prefixes from the **allowed prefixes** list. If on-premises cannot reach a new VPC, check this list first.

### Redundancy

| Model | Design | SLA |
| --- | --- | --- |
| Maximum resiliency | Two or more locations, separate connections on separate devices in each | 99.99% |
| High resiliency | Two locations, one connection in each | 99.9% |

The diagram shows high resiliency, plus a VPN as the last backup. The SLA has more requirements than the number of connections.

### Path selection

Each side chooses the path for the traffic that it sends:

- **AWS to on-premises:** tag your prefixes with a BGP community, `7224:7300` on the primary connection and `7224:7100` on the secondary.
- **On-premises to AWS:** set local preference on your routers, highest for the primary connection and lowest for the VPN.

For the same prefix, a transit gateway prefers Direct Connect over a VPN with BGP. Two mistakes send traffic to the VPN instead:

- a static route to the VPN attachment
- a more specific prefix advertised over the VPN

### Encryption

Traffic is not encrypted by default. Use MACsec, a VPN over Direct Connect, or TLS in the application.

## Routing and security

A connection works only if every step allows it, in both directions.

<p align="center">
  <img src="../images/traffic-path.png" alt="Request and response path between two VPCs through security groups, network ACLs, and route tables" width="800">
</p>

- The most specific route wins: `10.20.1.0/24` is used before `10.20.0.0/16`.
- Routes propagated from a VPN or Direct Connect never replace the `local` route of the VPC.
- Security groups are stateful. Network ACLs are not, so they need a rule for return traffic on ephemeral ports.
- A stateful firewall must see both directions of a connection.
- An inbound rule can reference a security group in another VPC over peering or a transit gateway in the same Region. On a transit gateway, turn this on for the gateway and the attachments.

## DNS

A working route does not mean that names resolve. Test from the source host, not from your laptop.

<p align="center">
  <img src="../images/hybrid-dns.png" alt="Hybrid DNS with Route 53 VPC Resolver inbound and outbound endpoints" width="800">
</p>

- A private hosted zone works only in the VPCs that are associated with it.
- A Resolver rule also works only in the VPCs that are associated with it.
- With private DNS turned on, the normal service name resolves to the PrivateLink endpoint.

## Troubleshooting

| Symptom | Check first |
| --- | --- |
| Timeout | Routes in both directions, security groups, network ACLs, firewall |
| Connection refused | The host answered. Check the service, its bind address, and the port |
| Peering is active, no traffic | Route tables in both VPCs |
| Transit gateway attachment is available, no traffic | Association, propagation, subnet route table |
| VPCs in two Regions cannot connect | Peering attachment state, static routes on both transit gateways, subnet route tables |
| S3 or DynamoDB times out from a private subnet | Endpoint route in the subnet route table, security group, network ACL |
| No internet through the egress VPC | Return routes in the public and firewall subnets, egress route table, firewall rules |
| VPN tunnel is `UP`, no traffic | BGP routes, on-premises firewall, overlapping CIDRs |
| Traffic uses the VPN instead of Direct Connect | Static route or a more specific prefix over the VPN |
| Direct Connect is up, one VPC is unreachable | Allowed prefixes, transit gateway route table |
| Name resolves to the wrong address | Hosted zone and Resolver rule associations, private DNS on the endpoint |
| Small requests work, large ones hang | MTU: 1500 bytes over VPN, 8500 through a transit gateway |

From the source host:

```bash
dig +short service.internal          # does the name resolve to the right IP?
nc -vz service.internal 443          # does TCP connect?
tracepath 10.20.1.10                 # where does the path MTU drop?
```

From the AWS side:

```bash
# Routes that a transit gateway route table really has
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-0123456789abcdef0 \
  --filters Name=state,Values=active,blackhole

# State of both VPN tunnels
aws ec2 describe-vpn-connections \
  --query 'VpnConnections[].VgwTelemetry[].[OutsideIpAddress,Status,StatusMessage]' --output table

# State of the virtual interfaces and their BGP sessions
aws directconnect describe-virtual-interfaces \
  --query 'virtualInterfaces[].[virtualInterfaceId,virtualInterfaceState,bgpPeers[0].bgpStatus]' --output table
```

If that does not show the problem:

1. Run Reachability Analyzer. It checks the AWS configuration without sending traffic.
2. Read VPC Flow Logs on both sides. `REJECT` means a security group or network ACL. `ACCEPT` at the source and no record at the destination means that traffic is lost on the way: check routes and firewalls.

## References

- [How IPAM works](https://docs.aws.amazon.com/vpc/latest/ipam/how-it-works-ipam.html)
- [Share an IPAM pool](https://docs.aws.amazon.com/vpc/latest/ipam/share-pool-ipam.html)
- [How AWS Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [Transit Gateway VPC attachments and appliance mode](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html)
- [Transit gateway sharing and peering](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-transit-gateways.html)
- [Centralized egress with NAT gateway and AWS Network Firewall](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/using-nat-gateway-with-firewall.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Access VPC resources through AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html)
- [What is Amazon VPC Lattice?](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html)
- [Site-to-Site VPN tunnel options](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html)
- [Site-to-Site VPN route priority](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html)
- [Routing during VPN tunnel endpoint updates](https://docs.aws.amazon.com/vpn/latest/s2svpn/routing-vpn-tunnel-updates.html)
- [Direct Connect gateways and transit gateway associations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html)
- [Direct Connect allowed prefixes](https://docs.aws.amazon.com/directconnect/latest/UserGuide/allowed-to-prefixes.html)
- [Direct Connect routing policies and BGP communities](https://docs.aws.amazon.com/directconnect/latest/UserGuide/routing-and-bgp.html)
- [Direct Connect Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)
- [Route 53 VPC Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)
