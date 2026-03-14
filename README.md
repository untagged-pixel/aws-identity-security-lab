# AWS Identity Security Lab

This project demonstrates a basic AWS identity security investigation using IAM, STS role assumption, and CloudTrail logs.

## Objective

Simulate a role assumption event and analyze the resulting CloudTrail log to demonstrate how identity activity can be reconstructed during a security investigation.

## Components

### IAM Policy
Defines least-privilege S3 read access.

`iam/least-privilege-policy.json`

### Role Trust Policy
Allows an IAM user to assume a specific role.

`iam/role-assumption-policy.json`

### CloudTrail Event Log
Captured STS AssumeRole event.

`logs/cloudtrail-event-example.json`

### Investigation Report
Short analysis explaining the event.

`investigation/role-assumption-analysis.md`

## Key AWS Services Demonstrated

- AWS IAM
- AWS STS
- AWS CloudTrail

## Security Concepts

- Least privilege policy design
- Temporary credential issuance
- Role assumption
- Cloud identity event investigation
