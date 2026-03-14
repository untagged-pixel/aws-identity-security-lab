@'

\# AWS Security Event Investigation



\## Event Summary



A role assumption event was detected in AWS CloudTrail.



The IAM user `lab-user` successfully assumed the role `lab-investigation-role`.



\## Log Source



AWS CloudTrail management event.



Event source: `sts.amazonaws.com`  

Event name: `AssumeRole`



\## Key Indicators



\- `userIdentity.userName`: `lab-user`

\- `eventSource`: `sts.amazonaws.com`

\- `eventName`: `AssumeRole`

\- `requestParameters.roleArn`: `arn:aws:iam::783764589032:role/lab-investigation-role`



\## Evidence



The CloudTrail event shows that the IAM user `lab-user` called AWS STS to assume the role `lab-investigation-role`.



The event also shows that AWS issued temporary credentials in the `responseElements.credentials` section and created an assumed-role session identified as:



`arn:aws:sts::783764589032:assumed-role/lab-investigation-role/lab-user`



\## Investigation Timeline



| Time (UTC) | Event |

|---|---|

| 2026-03-14T09:57:14Z | IAM user session context created |

| 2026-03-14T09:57:50Z | `lab-user` performed `sts:AssumeRole` |

| 2026-03-14T09:57:50Z | Temporary role credentials were issued |



\## Security Interpretation



This event shows a successful identity transition from a long-lived IAM user to a temporary assumed-role session.



Role assumption is a normal AWS administrative pattern, but it is also a high-value event during investigations because it can indicate privilege escalation or lateral movement. CloudTrail provides the required evidence to reconstruct who initiated the action, what role was assumed, and when temporary credentials were issued.



\## Conclusion



CloudTrail successfully captured a role assumption event involving `lab-user` and `lab-investigation-role`.



This demonstrates basic AWS identity security investigation using IAM configuration, STS role assumption, and CloudTrail log analysis.

'@ | Set-Content .\\investigation\\role-assumption-analysis.md

