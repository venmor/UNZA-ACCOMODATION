# CampusStay Zambia Authentication & Authorization Design

Version: 1.0

Status: Security Architecture Freeze

Document Type: Authentication & Authorization Design

---

# Purpose

This document defines the authentication, authorization, identity management, access control, session management, security policies, and administrative access framework for CampusStay Zambia.

This document serves as the authoritative reference for:

* User Authentication
* User Authorization
* Identity Verification
* Session Management
* Access Control
* Administrative Security
* Audit Logging
* Security Monitoring

---

# Security Principles

CampusStay follows the following principles:

## Principle 1: Least Privilege

Users should only have access to resources required for their responsibilities.

---

## Principle 2: Verify Identity First

Every critical action must originate from a verified user.

---

## Principle 3: Backend Enforcement

Authorization decisions must always be enforced by backend services.

Frontend restrictions are not considered security controls.

---

## Principle 4: Full Auditability

All sensitive actions must be traceable.

---

## Principle 5: Separation of Duties

No single operational role should control an entire business process.

Example:

```text
Verification Officer
→ Inspects Property

Administrator
→ Approves Property
```

---

# Authentication Architecture

---

# Identity Model

CampusStay is a phone-first platform.

Primary identity:

```text
Phone Number
```

Examples:

```text
097xxxxxxx
096xxxxxxx
095xxxxxxx
```

---

Optional identity:

```text
Email Address
```

Email is not mandatory.

---

# Authentication Methods

Supported:

```text
Phone Number + Password

Phone Number + OTP Verification
```

---

Not Supported (V1)

```text
Google Login

Facebook Login

Apple Login
```

---

# Registration Workflows

---

# Student Registration

Required Information

```text
First Name
Last Name
Phone Number
Password
Institution
Campus
OTP Verification
```

---

Workflow

```text
Register
↓
OTP Verification
↓
Account Creation
↓
Student Activated
```

---

# Landlord Registration

Required Information

```text
First Name
Last Name
Phone Number
Password
NRC Number
OTP Verification
```

---

Workflow

```text
Register
↓
OTP Verification
↓
Pending Verification
↓
Admin Review
↓
Landlord Activated
```

---

# Verification Officer Registration

Created only by administrators.

Public registration disabled.

---

# Administrator Registration

Created only by Super Admins.

Public registration disabled.

---

# Password Policy

Minimum Requirements

```text
Minimum Length: 8

At Least:
- 1 Uppercase Letter
- 1 Lowercase Letter
- 1 Number
```

---

Passwords Stored Using

```text
Argon2
```

---

Passwords Never Stored In Plain Text.

---

# OTP Design

---

# OTP Length

```text
6 Digits
```

---

# OTP Validity

```text
5 Minutes
```

---

# Verification Attempts

Maximum:

```text
3 Attempts
```

---

# OTP Request Limits

Maximum:

```text
5 Requests Per Hour
```

per phone number.

---

# Account Recovery

Workflow

```text
Forgot Password
↓
Request OTP
↓
Verify OTP
↓
Set New Password
```

---

Email recovery not required.

---

# Session Management

---

# Access Tokens

Technology:

```text
JWT
```

---

Validity:

```text
15 Minutes
```

---

Purpose:

```text
API Access
```

---

# Refresh Tokens

Validity:

```text
30 Days
```

---

Purpose:

```text
Session Renewal
```

---

# Refresh Token Storage

Stored in database.

Benefits:

```text
Logout Everywhere

Token Revocation

Compromised Session Removal
```

---

# Device Sessions

Users may be logged into multiple devices.

Supported Devices:

```text
Phone
Tablet
Laptop
Desktop
```

---

Tracked Information

```text
Device Name
Device Type
IP Address
Last Activity
Created At
```

---

User Actions

```text
View Active Sessions

Logout Device

Logout All Devices
```

---

# Account Status Model

---

Supported States

```text
PENDING

ACTIVE

SUSPENDED

BANNED

DEACTIVATED
```

---

# Status Definitions

PENDING

```text
Awaiting activation or review.
```

---

ACTIVE

```text
Normal platform access.
```

---

SUSPENDED

```text
Temporary access restriction.
```

---

BANNED

```text
Permanent access restriction.
```

---

DEACTIVATED

```text
User voluntarily disabled account.
```

---

# Authorization Architecture

---

# Access Control Model

CampusStay uses:

```text
RBAC
+
Permission-Based Authorization
```

---

Meaning:

```text
Role
↓
Permissions
↓
Actions
```

---

# Core User Roles

```text
STUDENT

LANDLORD

VERIFICATION_OFFICER

ADMIN

SUPER_ADMIN
```

---

# Student Permissions

Allowed:

```text
Search Listings

Create Reservations

Manage Favorites

Send Messages

Create Reviews

Submit Reports
```

---

Restricted:

```text
Admin Functions

Verification Functions

Revenue Functions
```

---

# Landlord Permissions

Allowed:

```text
Manage Properties

Manage Units

Respond To Reservations

Manage Availability

Send Messages
```

---

Restricted:

```text
Admin Functions

Verification Functions

Revenue Analytics
```

---

# Verification Officer Permissions

Allowed:

```text
View Assignments

Submit Reports

Upload Verification Photos
```

---

Restricted:

```text
Approve Properties

Access Revenue Data

Resolve Disputes
```

---

# Administrative Access Model

---

# Internal Staff Architecture

CampusStay separates:

```text
Platform Users
```

from

```text
Internal Staff
```

---

Platform Users

```text
Students
Landlords
```

---

Internal Staff

```text
Administrators

Operations

Finance

Customer Support

Verification Managers
```

---

# Department-Based Access Control (DBAC)

Administrative staff belong to departments.

Structure:

```text
Department
↓
Role
↓
Permissions
```

---

# Supported Departments

Examples:

```text
Customer Support

Finance

Operations

Verification

Marketing

Technology

Management
```

---

# Staff Roles

Examples:

```text
Support Agent

Support Manager

Finance Officer

Finance Manager

Operations Officer

Operations Manager

Verification Manager

System Administrator
```

---

# Permission Model

Examples:

```text
property.approve

property.reject

verification.assign

verification.review

user.ban

user.restore

escrow.resolve

refund.approve

analytics.view

revenue.view

department.manage

staff.manage
```

---

# Super Admin

Highest authority.

Capabilities:

```text
Create Departments

Edit Departments

Deactivate Departments

Create Roles

Assign Permissions

Invite Staff

Suspend Staff

View Audit Logs

Configure Platform Settings
```

---

# Ownership Authorization Rules

---

# Property Ownership

Landlords may only access:

```text
Properties They Own
```

---

Backend validates ownership.

---

# Reservation Ownership

Students may only access:

```text
Their Reservations
```

---

Landlords may only access:

```text
Reservations
For Their Properties
```

---

# Payment Ownership

Users may only access:

```text
Their Payment Records
```

---

# Escrow Authorization Rules

---

Escrow funds cannot be released by:

```text
Students

Landlords

Verification Officers
```

---

Escrow release occurs only through:

```text
Move-In Confirmation

or

Admin Resolution
```

---

# Admin Impersonation ("Login As")

Purpose:

```text
Support Investigations
Account Troubleshooting
Reservation Disputes
```

---

Available To

```text
SUPER_ADMIN

Authorized Support Staff
```

---

Allowed Actions

```text
View Dashboard

View Reservations

View Notifications

View Messages

View Listings
```

---

Restricted Actions

```text
Make Payments

Transfer Funds

Release Escrow

Change Password

Modify Security Settings

Delete Account
```

---

# Impersonation Banner

When impersonating:

```text
YOU ARE VIEWING THIS ACCOUNT AS ADMIN
```

must be displayed.

---

# Impersonation Audit Logging

Recorded Information

```text
Admin User

Target User

Reason

Start Time

End Time

IP Address
```

---

# Audit Logging

---

# Logged Events

Authentication

```text
Login

Logout

Password Reset

OTP Verification
```

---

Administrative Actions

```text
Property Approval

Property Rejection

User Suspension

User Ban

Refund Approval

Escrow Resolution
```

---

Security Actions

```text
Role Changes

Permission Changes

Department Changes

Impersonation Sessions
```

---

# Audit Log Structure

```text
Who

What

Target

Old Value

New Value

When

Where
```

---

# Suspicious Activity Detection

CampusStay maintains security monitoring.

---

Examples

```text
Repeated Failed Logins

Excessive OTP Requests

Mass Messaging

Reservation Abuse

Fraud Reports
```

---

Future Capability

```text
User Risk Score
```

---

# Rate Limiting

---

Login

```text
5 Attempts / 10 Minutes
```

---

OTP Requests

```text
5 Requests / Hour
```

---

Reservation Requests

```text
5 Requests / Hour
```

---

Messaging

```text
Message Flood Protection Enabled
```

---

# Future Security Enhancements

Not Required For V1

---

Potential Additions

```text
Two-Factor Authentication

Biometric Authentication

Device Trust Scoring

Advanced Fraud Detection

Behavior Analytics
```

---

# Outcome

This Authentication & Authorization Design establishes:

1. Identity Management
2. Authentication Workflows
3. OTP Security
4. Password Policies
5. Session Management
6. JWT Architecture
7. Role-Based Access Control
8. Department-Based Access Control
9. Permission Management
10. Ownership Enforcement
11. Escrow Security Rules
12. Administrative Access Controls
13. Admin Impersonation Controls
14. Audit Logging
15. Security Monitoring
16. Future Security Expansion

and serves as the official security blueprint for CampusStay Zambia Version 1.