# Testing Plan

The results below are expected acceptance criteria from the EWB workbook, not test evidence.

1. Before peering/routes: from App-A run `ping -c 4 10.20.1.10`; expected no replies.
2. After peering and routes: from App-A run `ping -c 4 10.20.1.10`; expected four replies and 0% packet loss.
3. Reverse path: from App-B run `ping -c 4 10.10.2.10`; expected four replies and 0% packet loss.
4. From the laptop run `ssh ewb-app-b`; expected a shell on App-B through the bastion.
5. Confirm App-A and App-B have no public IPv4 address.
6. Remove only App-B inbound ICMP Echo Request from `10.10.2.10/32`; forward ping should fail.
7. Restore the exact rule; forward ping should recover.

Capture the command and complete output. Do not report a test as passed without running it.
