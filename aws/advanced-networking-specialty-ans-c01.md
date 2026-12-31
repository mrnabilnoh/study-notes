# AWS Advanced Networking - Specialty (ANS-C01) Study Notes

This is a condensed reference for the AWS Certified Advanced Networking - Specialty (ANS-C01) exam and its networking concepts. The final date to take ANS-C01 was December 31, 2026; check AWS Certification for current networking certification options.

For a deeper write-up, visual diagrams, and scenario-based practice questions, see: https://www.nabilnoh.com/posts/aws-advanced-networking-specialty-ans-c01-study-notes/

## Exam overview

| Domain | Topic | Weight |
| :--- | :--- | :---: |
| Domain 1 | Network Design | 30% |
| Domain 2 | Network Implementation | 26% |
| Domain 3 | Network Management and Operation | 20% |
| Domain 4 | Network Security, Compliance, and Governance | 24% |

The exam had 65 questions, including 50 scored and 15 unscored pretest questions. The time limit was 170 minutes, and the minimum passing scaled score was 750 out of 1,000. This outline is retained for reference; confirm current AWS certification offerings and documentation before planning an exam.

## A network-first scenario method

For each scenario, trace the path in both directions:

1. Identify source, destination, protocol, traffic direction, account, and Region.
2. Check CIDR overlap, subnet capacity, and the path MTU.
3. Select the routing layer: VPC peering, Transit Gateway, Direct Connect, VPN, or PrivateLink.
4. Verify route propagation, BGP preferences, and return-path symmetry.
5. Match DNS and edge services to the name-resolution and traffic requirements.
6. Confirm inspection, encryption, telemetry, and cross-account sharing boundaries.

The correct design depends on the complete path. A route that forwards traffic one way may still fail because of asymmetric firewall state, DNS visibility, MTU mismatch, or missing return routes.

## Domain 1: Network Design

This domain covers edge services, global traffic management, Route 53, multi-VPC and multi-Region topologies, IP addressing, and hybrid connectivity.

### Edge services and load balancing

| Service | Core behavior | Best fit |
| :--- | :--- | :--- |
| CloudFront | Global HTTP/HTTPS content delivery with multiple origins and cache behaviors | Cached content, HTTP routing, edge logic, and geo-restriction |
| Global Accelerator | Static Anycast IPs for TCP/UDP and supported HTTP traffic over the AWS global network | Improve global path performance without moving a single-Region backend |
| ALB | Layer 7 HTTP/HTTPS load balancing | Host/path/header routing and application-aware features |
| NLB | Layer 4 TCP/UDP/TLS load balancing with static addresses | Low-latency transport traffic and PrivateLink endpoint services |
| GWLB | Scales third-party virtual appliances using GENEVE | Centralized inline inspection and appliance fleets |

- Use CloudFront for HTTP(S) caching and edge behaviors; use Global Accelerator when static Anycast entry points and TCP/UDP routing are needed.
- Route 53 Alias records can target supported AWS resources and work at the zone apex. They track changing AWS resource addresses.
- Latency routing chooses a low-latency healthy Region. Geolocation routing follows configured geographic rules and is useful for localization or compliance boundaries.
- Pair routing policies with health checks when failover behavior is required; DNS routing does not create backend capacity.

### IP addressing and overlapping CIDRs

- IPv4 VPC CIDRs range from `/16` to `/28`.
- AWS reserves five IPv4 addresses in each subnet: network address, VPC router, Amazon DNS, future use, and the final address.
- Size subnets for peak capacity, including the possibility of moving workloads during an Availability Zone failure.
- A subnet is public when its route table has a route to an Internet Gateway; public IP assignment is a separate setting.
- VPC peering requires non-overlapping CIDRs.
- For overlapping CIDRs, consider service-level connectivity with PrivateLink or use a non-overlapping secondary range with Private NAT Gateway translation where network connectivity is required.

### Hybrid connectivity and MTU

- Direct Connect provides a dedicated private network path but does not encrypt traffic by itself. Add a Site-to-Site VPN when encryption in transit is required.
- Use redundant Direct Connect connections in separate locations for physical resilience and VPN as an additional logical failover path.
- For encrypted aggregate throughput beyond the per-tunnel VGW VPN limit, consider Transit Gateway VPN attachments and ECMP with an appropriate Direct Connect Gateway and Transit VIF architecture.
- VGW-based VPN does not support ECMP.
- Confirm that the whole path supports the chosen MTU; the lowest MTU on the route sets the effective limit.

| Connection type | MTU guide | Watch-out |
| :--- | :---: | :--- |
| Intra-Region VPC peering / eligible Direct Connect private path | Up to 9,001 bytes | Validate every interface and hop. |
| Transit Gateway and Transit VIF | Up to 8,500 bytes | Encapsulation and service-specific path limits apply. |
| GWLB Traffic Mirroring | 8,446 bytes IPv4 / 8,426 bytes IPv6 | GENEVE encapsulation adds overhead. |
| Inter-Region VPC peering or Transit Gateway peering | 1,500 bytes | Do not assume jumbo frames cross Regions. |

Use tools such as `tracepath` to identify path MTU problems. Do not block the ICMP messages needed for Path MTU Discovery.

## Domain 2: Network Implementation

This domain covers Direct Connect Gateways, BGP, Transit Gateway segmentation, AWS RAM sharing, hybrid DNS, endpoints, IPv6, and infrastructure as code.

### Direct Connect, VIFs, and BGP

- **Private VIF:** Connects to a VGW or Direct Connect Gateway. A Direct Connect Gateway can connect on-premises networks to supported VPCs but does not route between those VPCs.
- **Transit VIF:** Connects to a Direct Connect Gateway, which associates with Transit Gateways. It does not attach directly to a Transit Gateway.
- Private and Transit VIFs cannot be mixed on the same Direct Connect Gateway.
- DXGW-to-TGW associations use an allowed-prefix list; keep advertised prefixes within service limits.
- Check current Direct Connect quotas before designing around numeric prefix or association caps.

For VGW route selection, prefer Direct Connect BGP routes over static VPN routes, and static VPN routes over BGP VPN routes. When comparing eligible BGP routes, AWS uses attributes such as `AS_PATH` and `MED` according to the documented selection rules.

- Use `AS_PATH` prepending and `MED` to influence path selection.
- Transit Gateway does not support BGP Local Preference.
- Use BFD on supported customer routers for faster fault detection than relying only on default BGP timers.
- Public VIF BGP communities can influence route propagation scope; confirm current community behavior in Direct Connect documentation.
- When stateful on-premises firewalls are in the path, design routing to preserve symmetric flows. Asymmetric return traffic can be dropped.

### Transit Gateway and AWS RAM

- VPC route tables, Transit Gateway route tables, and Site-to-Site VPN static routes are separate routing layers. Attaching a VPC to a Transit Gateway does not automatically add the needed VPC routes.
- Use separate Transit Gateway route tables and control association and propagation to segment production, development, and shared services.
- A default route to a centralized inspection VPC can force traffic through firewalls; plan both forward and return routes.
- Appliance Mode can help keep flows symmetric through stateful appliances in an inspection VPC.
- AWS RAM can share supported resources such as Transit Gateways, Transit Gateway route tables, subnets, endpoint services, Resolver rules, and hosted-zone associations.
- Do not assume NAT Gateways, Site-to-Site VPN connections, or individual Transit Gateway routes can be shared using RAM.

### Hybrid DNS, endpoints, and IPv6

| Requirement | Pattern |
| :--- | :--- |
| On-premises resolvers query AWS private hosted zones | Route 53 Resolver inbound endpoint |
| VPC clients resolve on-premises names | Outbound endpoint with conditional forwarding rules |
| Many accounts need common DNS forwarding | Centralize Resolver endpoints in Shared Services and share rules where supported |
| Private S3 or DynamoDB access through route tables | Gateway VPC endpoint |
| Private service access across VPC/account boundaries | PrivateLink interface endpoint |
| Outbound-only IPv6 internet access | Egress-only Internet Gateway |

- Resolver endpoints should be deployed across Availability Zones for resiliency.
- Associate private hosted zones with the VPCs that need them. Enable both `enableDnsSupport` and `enableDnsHostnames` when required by the design.
- Use subnet auto-assign public IPv4 for ephemeral instances and Elastic IPs when a stable public address is required.
- Use CloudFormation or CDK parameters and mappings to keep CIDR and subnet configuration consistent across accounts and Regions.

## Domain 3: Network Management and Operation

This domain covers troubleshooting, flow visibility, packet capture, MTU diagnosis, edge freshness, performance, and cost.

### Monitoring and troubleshooting

| Need | Best-fit tool | Important limit |
| :--- | :--- | :--- |
| Accepted/rejected connection metadata | VPC or Transit Gateway Flow Logs | Aggregated metadata, not packet payload; delivery is delayed. |
| Real-time agentless packet analysis | VPC Traffic Mirroring | Requires supported ENIs and a suitable analysis target. |
| TCP flags, packet size, and flow direction | Custom Flow Log format | Include required fields explicitly; defaults may omit them. |
| Path MTU or fragmentation diagnosis | `tracepath` and interface/route MTU review | Flow Logs do not provide a full path-MTU diagnosis. |
| Ultra-low-latency HPC networking | Elastic Fabric Adapter (EFA) | OS-bypass capability differs from standard ENA networking. |
| CloudFront real-time security analysis | CloudFront Real-Time Logs to Kinesis Data Streams or Firehose | Standard logs have delivery delay. |
| Third-party firewall event counts | Parse logs and publish a custom CloudWatch metric | Default VPC metrics do not expose application firewall decisions. |

- Use Transit Gateway Flow Logs for centralized visibility into traffic crossing the hub.
- Flow Logs are useful for connection metadata and delayed investigation; use Traffic Mirroring when packet-level real-time visibility is required.
- Separate CloudWatch log groups by source when log formats differ. Use synchronized clocks and normalized UTC timestamps for correlation.
- CloudFront cache behaviors should distinguish static content from dynamic APIs. Use targeted invalidations for urgent objects rather than disabling caching globally.

## Domain 4: Network Security, Compliance, and Governance

This domain covers defense in depth, edge and origin protection, DNSSEC, encryption, centralized inspection, and multi-account log correlation.

### Security controls and inspection

- Inbound traffic to an instance is evaluated by subnet Network ACLs and then security groups. NACLs are stateless and support explicit allow/deny; security groups are stateful and allow-only.
- Use AWS WAF for Layer 7 web filtering on supported resources such as CloudFront and ALB.
- Use AWS Shield Advanced for DDoS protection and AWS Network Firewall for network-layer inspection; these solve different problems.
- Network Firewall domain filtering can inspect supported HTTP Host and TLS SNI information. Route 53 Resolver DNS Firewall filters DNS queries, not arbitrary direct-IP connections.
- Use GWLB to scale third-party inspection appliances. Preserve return-path symmetry for stateful inspection.
- Use CloudFront Origin Access Control with a restrictive S3 bucket policy to prevent direct origin reads.
- Configure CloudFront access-log destination permissions separately from origin access. OAC does not authorize log delivery to a different bucket.

### Encryption, identity, and DNS security

- Direct Connect is private connectivity, not encryption. Use IPsec VPN or application-layer TLS when encryption is required.
- Use TLS for EC2-to-EC2 encryption in transit. AWS Private CA can issue internal certificates; verify certificate export and service integration requirements.
- Client VPN SAML authentication relies on the enterprise identity provider and SAML assertions; configure authorization rules for network access.
- DNSSEC signing applies to public hosted zones. Plan the KSK, signing configuration, and DS record in the parent domain.
- Correlate DNS, VPC, Transit Gateway, and firewall logs with synchronized time and consistent UTC conventions.

## High-value distinctions

| Almost-right answer | Missing detail |
| :--- | :--- |
| “VPC peering works with overlapping CIDRs.” | Peering requires non-overlapping CIDRs; use translation or service-level connectivity. |
| “Direct Connect encrypts traffic.” | Direct Connect is private connectivity; add VPN or TLS for encryption. |
| “Transit Gateway learns every route automatically.” | Route propagation and VPC route-table entries must be configured deliberately. |
| “Transit Gateway supports BGP Local Preference.” | Use supported BGP attributes such as `AS_PATH` and `MED`; TGW does not support Local Preference. |
| “Jumbo frames work across Regions.” | Inter-Region peering paths are limited to 1,500-byte MTU. |
| “Flow Logs provide real-time packet contents.” | Flow Logs provide delayed metadata; Traffic Mirroring provides packet copies. |
| “A security group can deny a source IP.” | Security groups allow only; use a NACL or applicable WAF/network control for deny behavior. |
| “Resolver inbound and outbound endpoints do the same thing.” | Inbound receives on-premises queries into AWS; outbound forwards AWS queries to on-premises DNS. |
| “OAC also grants CloudFront permission to write logs.” | Origin access and log-bucket delivery are separate permissions. |
| “Route 53 DNS failover fixes the application.” | DNS selection does not provision capacity, repair routes, or synchronize data. |

## Final review strategy

For complex hybrid or multi-account scenarios:

1. Trace the exact flow, including protocol and return traffic.
2. Check CIDR overlap, subnet capacity, reserved addresses, and MTU.
3. Choose the routing layer and verify routes at every layer.
4. Validate BGP preference and stateful-firewall symmetry.
5. Match DNS and edge services to the requested behavior.
6. Confirm security inspection, encryption, and telemetry requirements.

Ask: **What does the return path, DNS resolver, and smallest MTU on this route do?** Those details often distinguish a complete network design from one that only works in one direction.
