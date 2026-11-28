# NorthStar Behavioral Health — Microsoft Entra ID Lab

## Project Overview

A simulated enterprise Identity and Access Management (IAM)
environment for a fictional healthcare organization using
Microsoft Entra ID.

This lab demonstrates practical identity administration,
group-based access management, least privilege, and
security audit investigation.

## Microsoft Entra ID — Enterprise IAM Administration

An enterprise identity administration lab simulating
healthcare employee onboarding and access management.

### Completed Capabilities

- Employee identity provisioning
- Cloud-based security group administration
- Group membership assignment and verification
- Least privilege implementation concepts
- Microsoft Entra audit log investigation
- Sanitized security evidence documentation

### Documentation and Evidence

[View Microsoft Entra ID Lab](./entra-id-lab/README.md)

### Current Development

- Identity lifecycle management (Joiner, Mover, Leaver)
- Microsoft SC-300 certification preparation
- Identity governance and access automation
  
## Environment

- Microsoft Entra ID
- Personal cloud training tenant
- Fictional healthcare organization
- Synthetic employee identities
- No real patient data or employer systems

## Phase 1 — Day 1: Enterprise Identity Administration

Completed: November 25, 2026

### Completed Tasks

- Provisioned a standard employee identity.
- Configured employee identity attributes.
- Created a cloud-based security group.
- Configured assigned group membership.
- Assigned and verified employee group membership.
- Reviewed administrative privileges.
- Investigated directory audit logs.
- Verified successful group creation and membership events.

## Business Scenario

NorthStar Behavioral Health hired a new registered nurse,
Sarah Johnson. The employee required membership in the
appropriate clinical security group without unnecessary
administrative privileges.

## Technical Results

| Control | Result |
|---|---|
| Employee account | Enabled |
| User type | Member |
| Security group | NS-Clinical-Staff |
| Membership type | Assigned |
| Group membership | Verified |
| Assigned administrative roles | 0 |
| Audit event status | Success |

## Screenshot Evidence

### 1. Employee Identity Provisioning

![User Provisioning](screenshots/01-user-provisioning.png)

### 2. Security Group Configuration

![Security Group](screenshots/02-security-group.png)

### 3. Group Membership Verification

![Group Membership](screenshots/03-group-membership.png)

### 4. Audit Event Investigation

![Audit Event](screenshots/04-audit-event-details.png)

### 5. Directory Audit Logs

![Audit Logs](screenshots/05-audit-log-overview.png)

## Security Framework Alignment

This lab demonstrates concepts related to:

- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-6: Least Privilege
- NIST SP 800-53 AU-2: Event Logging
- NIST SP 800-53 AU-6: Audit Record Review and Analysis

## Skills Demonstrated

- Microsoft Entra ID administration
- Identity provisioning
- Security group administration
- Group-based access management
- Principle of least privilege
- Audit log investigation
- Security evidence documentation

## Upcoming Labs

- [ ] Joiner, Mover, Leaver lifecycle management
- [ ] Account deprovisioning
- [ ] Access revocation
- [ ] Multifactor authentication
- [ ] Conditional Access, subject to licensing
- [ ] Identity governance and access reviews
- [ ] PowerShell and Microsoft Graph automation

## Privacy and Security

All employee information is fictional. Screenshots have
been sanitized to remove personal information, directory
identifiers, network addresses, and session identifiers.
