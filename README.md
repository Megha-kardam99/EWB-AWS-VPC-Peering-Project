# EWB AWS VPC Peering Project

**Project:** Connect two private workloads across two Amazon VPCs using VPC Peering  
**Training source:** EWB Courses – AWS VPC Peering Student Project workbook  
**Region planned:** Asia Pacific (Sydney), `ap-southeast-2` (Region visible in the submitted AWS screenshot)  
**Status:** Design and documentation prepared; Partial console work is evidenced by one genuine route-table screenshot. Full deployment and live connectivity validation are **not completed** because AWS account access was restricted during verification.

## Important submission note
This repository documents the proposed architecture and the exact implementation plan from the EWB workbook. It does **not** claim that AWS resources were deployed. Replace pending fields with actual AWS resource IDs and attach genuine screenshots/terminal outputs only if access is later provided. Do not invent resource IDs, ping results, SSH results, or cleanup evidence.

## Project objective
Create two non-overlapping VPCs and connect them with VPC Peering. Keep both application instances private. Use one public bastion host in VPC A for administration. Demonstrate routing, security-group restrictions, private connectivity, and controlled failure/recovery.

## Architecture
![Proposed AWS VPC Peering architecture](architecture/ewb-vpc-peering-architecture.png)

## Address plan

| Resource | CIDR / Private IP | Purpose |
|---|---|---|
| `ewb-vpc-a` | `10.10.0.0/16` | First VPC |
| `ewb-a-public` | `10.10.1.0/24` | Bastion subnet |
| `ewb-a-private` | `10.10.2.0/24` | App-A subnet |
| `ewb-vpc-b` | `10.20.0.0/16` | Second VPC |
| `ewb-b-private` | `10.20.1.0/24` | App-B subnet |
| `ewb-bastion` | `10.10.1.10` + public IPv4 | SSH entry point |
| `ewb-app-a` | `10.10.2.10`, no public IP | Private workload A |
| `ewb-app-b` | `10.20.1.10`, no public IP | Private workload B |

The VPC CIDRs do not overlap. The application hosts must not receive public IPv4 addresses.

## Route-table plan

### `ewb-rt-a-public` — associated with `ewb-a-public`

| Destination | Target |
|---|---|
| `10.10.0.0/16` | `local` (AWS-created) |
| `0.0.0.0/0` | `ewb-igw-a` |
| `10.20.0.0/16` | `ewb-a-b-peer` (`pcx-...`, actual ID pending) |

### `ewb-rt-a-private` — associated with `ewb-a-private`

| Destination | Target |
|---|---|
| `10.10.0.0/16` | `local` (AWS-created) |
| `10.20.0.0/16` | `ewb-a-b-peer` (`pcx-...`, actual ID pending) |

### `ewb-rt-b-private` — associated with `ewb-b-private`

| Destination | Target |
|---|---|
| `10.20.0.0/16` | `local` (AWS-created) |
| `10.10.0.0/16` | `ewb-a-b-peer` (`pcx-...`, actual ID pending) |

The return route in VPC B is required because network communication needs a route in both directions. The public route table in VPC A also needs the VPC B route so that SSH ProxyJump from the bastion can reach App-B.

## Security-group inbound rules

| Security group | Protocol / port | Source |
|---|---|---|
| `ewb-sg-bastion` | SSH TCP 22 | Student's current public IPv4 `/32` |
| `ewb-sg-app-a` | SSH TCP 22 | `10.10.1.10/32` (bastion) |
| `ewb-sg-app-a` | ICMPv4 Echo Request | `10.20.1.10/32` (App-B) |
| `ewb-sg-app-b` | SSH TCP 22 | `10.10.1.10/32` (bastion) |
| `ewb-sg-app-b` | ICMPv4 Echo Request | `10.10.2.10/32` (App-A) |

For ICMP Echo Request, use type 8, code 0 if requested by the console. Keep the default outbound allow-all rules and default network ACLs for this lab. Do not expose SSH or ICMP to `0.0.0.0/0`.

## Implementation sequence
1. Create VPC A (`10.10.0.0/16`) and its public/private subnets.
2. Attach `ewb-igw-a`; create and associate public/private route tables.
3. Create VPC B (`10.20.0.0/16`), private subnet and private route table. Do not create an Internet Gateway in VPC B.
4. Create the three security groups with the restricted inbound rules above.
5. Create an RSA EC2 key pair named `ewb-lab`. Keep the `.pem` file only on the local machine; never commit it to GitHub.
6. Launch Amazon Linux 2023 instances: bastion in the public subnet with public IPv4; App-A and App-B in private subnets without public IPv4.
7. Create and accept the VPC peering request. Record the actual `pcx-...` ID and confirm `Active`.
8. Add the forward, return and bastion-to-VPC-B routes to all three route tables.
9. Configure local SSH `ProxyJump` access through the bastion.
10. Run the baseline, forward, reverse, SSH, controlled-failure and recovery tests. Capture genuine evidence.
11. Save evidence, then clean up all lab resources to avoid charges.

## Validation plan — expected results, not observed results
| Test | Command / action | Expected result |
|---|---|---|
| Baseline before peering/routes | On App-A: `ping -c 4 10.20.1.10` | No replies |
| Forward path after routes | On App-A: `ping -c 4 10.20.1.10` | 4 replies; 0% packet loss |
| Reverse path after routes | On App-B: `ping -c 4 10.10.2.10` | 4 replies; 0% packet loss |
| Private SSH | Laptop: `ssh ewb-app-b` | Shell on App-B through bastion |
| Isolation | Inspect EC2 details | App-A and App-B have no public IPv4 |
| Controlled failure | Temporarily remove only App-B inbound ICMP Echo Request from `10.10.2.10/32` | Forward ping stops |
| Recovery | Restore the exact ICMP rule and rerun ping | Replies resume |

These are the workbook's acceptance criteria. No test is marked passed until real output is captured.

## Resource inventory — fill after deployment
| Resource | Name | Actual AWS ID | Status |
|---|---|---|---|
| VPC A | `ewb-vpc-a` | Pending | Not deployed |
| VPC B | `ewb-vpc-b` | Pending | Not deployed |
| Internet Gateway | `ewb-igw-a` | Pending | Not deployed |
| Peering | `ewb-a-b-peer` | Pending (`pcx-...`) | Not deployed |
| Bastion EC2 | `ewb-bastion` | Pending (`i-...`) | Not deployed |
| App-A EC2 | `ewb-app-a` | Pending (`i-...`) | Not deployed |
| App-B EC2 | `ewb-app-b` | Pending (`i-...`) | Not deployed |

## Cleanup plan
After saving all evidence: terminate the three EC2 instances; confirm/delete lab EBS volumes and snapshots; release any Elastic IP; remove peering routes and the peering connection; delete lab security groups after network interfaces disappear; delete subnets and custom route tables; detach/delete the Internet Gateway; delete both VPCs; review Billing for remaining chargeable resources.

## Learning outcomes
- VPC CIDR blocks must not overlap for VPC Peering.
- Peering provides private routing between the paired VPCs; it is not transitive.
- Both sides need routes for bidirectional communication.
- Security groups must allow the intended traffic from narrowly scoped sources.
- A bastion host provides controlled SSH access to private instances.
- An Active peering status alone does not prove end-to-end connectivity.

## Evidence folder
Add real, clearly named screenshots and terminal captures to `evidence/` if access becomes available. Suggested names:
- `01-vpc-and-subnets.png`
- `02-route-tables.png`
- `03-security-groups.png`
- `04-peering-active.png`
- `05-baseline-ping.png`
- `06-forward-ping.png`
- `07-reverse-ping.png`
- `08-ssh-proxyjump.png`
- `09-controlled-failure-and-recovery.png`
- `10-cleanup.png`

**Never upload** `.pem` files, passwords, access keys, session tokens, or other credentials.


## Student and internship details
- Student: Megha Kardam
- Batch: AWS with DevOps Internship – B2
- AWS Region visible in supplied screenshot: Asia Pacific (Sydney), `ap-southeast-2`

## AWS access issue
The existing AWS account was restricted during account verification. Attempts to open AWS Console pages redirected to the AWS Support/contact-support flow. A support case was submitted, but access was not restored before the project submission deadline. The mentor advised submitting the work completed so far, the architecture and remaining planned work. This issue is explained in the project report; no separate issue file is included.

## Screenshot observation
The supplied screenshot is dated 27 November 2026 and shows Region `ap-southeast-2` (Sydney), VPC `vpc-07a20f858050fd97e`, and route table `rtb-0478db1b69bea009e` named `ewb-rt-a-public`. It shows one route only: `10.10.0.0/16 → local`. The explicit subnet association is labelled `ewb-a-private`. This association should be checked/corrected because the route table is named public. The screenshot is partial configuration evidence only.
