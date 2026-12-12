# AWS Identity Security Lab

Purpose

Hands-on lab exploring AWS identity security, IAM policies, and CloudTrail logging used for security investigations.

This project demonstrates how authentication activity and role assumptions appear in AWS audit logs and how those logs can be used to investigate security events.

---

Architecture

Components used in the lab:

- IAM user
- IAM role
- S3 bucket
- AWS CloudTrail logging

Authentication activity is generated and then reviewed through CloudTrail events to understand how identity actions appear in audit logs.

---

Lab Goals

1. Create IAM policies using least-privilege principles
2. Configure role assumption permissions
3. Enable CloudTrail logging
4. Generate identity activity
5. Investigate CloudTrail events

---

Repository Structure

aws-identity-security-lab
├ README.md
├ iam
├ logs
└ investigation

---

Planned Exercises

IAM Policy Creation  
Create least-privilege IAM policies controlling S3 access.

Role Assumption  
Configure an IAM role that can be assumed by a specific user.

CloudTrail Logging  
Enable CloudTrail and capture identity activity events.

Security Investigation  
Analyze CloudTrail logs to understand role assumption activity.

---


Initial repository structure created.  

## Current state

Scaffold only. Folder structure and lab goals are set. `security-hardening` is the working
branch and the repository default.

Completed: repository structure, least-privilege S3 policy, MFA-gated role trust policy, CloudTrail investigation queries.
Outstanding: live CloudTrail capture, role assumption run-through, write-up from real events.
