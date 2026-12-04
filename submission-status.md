# Submission Status

**Student:** Megha Kardam  
**Internship batch:** AWS with DevOps Internship – B2  
**AWS Region shown in evidence:** Asia Pacific (Sydney), `ap-southeast-2`

## Work documented
- Project objective and proposed architecture
- VPC CIDR and subnet allocation
- Three route-table design
- Security-group inbound rules
- Implementation sequence
- Expected connectivity tests
- Cleanup plan and learning outcomes

## Genuine evidence included
A screenshot captured on 27 November 2026 showing:
- Route table: `ewb-rt-a-public`
- Route table ID: `rtb-0478db1b69bea009e`
- VPC: `ewb-vpc-a` / `vpc-07a20f858050fd97e`
- Route shown: `10.10.0.0/16` → `local` (Active)
- Explicit subnet association shown: `ewb-a-private`

**Important observation:** the route table is named `ewb-rt-a-public`, but the explicit association shown is `ewb-a-private`. Check/correct this association. The screenshot shows only the local route; it does not prove an Internet Gateway route, VPC peering route, Active peering connection, or connectivity.

## AWS account issue
The existing AWS account was restricted during account verification. Console pages redirected to the AWS Support/contact-support flow. A support case was submitted, but access was not restored in time. The learner discussed this with the internship mentor and was advised to submit the work completed so far, architecture and planned remaining work. This explanation is included in the PDF report, not as a separate file.

## Not completed / not evidenced
- VPC peering accepted and Active
- EC2 instances launched
- SSH ProxyJump access
- Forward/reverse ping tests
- Controlled failure and recovery
- Cleanup execution

No unperformed work or test results are claimed as completed.
