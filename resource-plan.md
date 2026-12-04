# Resource Plan

| Name | Type | Planned configuration |
|---|---|---|
| ewb-vpc-a | VPC | 10.10.0.0/16 |
| ewb-a-public | Subnet | 10.10.1.0/24 in VPC A |
| ewb-a-private | Subnet | 10.10.2.0/24 in VPC A |
| ewb-vpc-b | VPC | 10.20.0.0/16 |
| ewb-b-private | Subnet | 10.20.1.0/24 in VPC B |
| ewb-igw-a | Internet Gateway | Attached to VPC A only |
| ewb-rt-a-public | Route table | Associated with public subnet A |
| ewb-rt-a-private | Route table | Associated with private subnet A |
| ewb-rt-b-private | Route table | Associated with private subnet B |
| ewb-a-b-peer | VPC Peering | Same account and Region; Active state required |
| ewb-bastion | EC2 | 10.10.1.10, public IPv4 |
| ewb-app-a | EC2 | 10.10.2.10, no public IPv4 |
| ewb-app-b | EC2 | 10.20.1.10, no public IPv4 |

All IDs and runtime status are pending because no AWS deployment was performed.
