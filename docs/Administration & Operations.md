# CampusStay Zambia Administration & Operations Design

Version: 1.0

Status: Operations Architecture Freeze

Document Type: Administration & Operations Design

---

# Purpose

This document defines the complete administrative structure, operational workflows, staff hierarchy, approval processes, department management, support operations, audit controls, reassignment procedures, and internal governance framework for CampusStay Zambia.

This document serves as the authoritative reference for:

* Staff Management
* Department Management
* Operational Workflows
* Ticketing Operations
* Escalation Processes
* Approval Workflows
* Audit Controls
* Employee Performance Monitoring
* Internal Governance
* Business Continuity Planning

---

# Core Principles

## Principle 1: Separation of Duties

No single staff member should control every aspect of a process.

Sensitive operations should require appropriate approvals.

---

## Principle 2: Accountability

Every administrative action must be traceable.

All actions must be auditable.

---

## Principle 3: Operational Continuity

No process may depend entirely on one employee.

Work must be transferable.

---

## Principle 4: Least Privilege

Staff should only access resources necessary for their role.

---

## Principle 5: Scalability

Administrative architecture must support expansion beyond UNZA to multiple institutions, campuses, cities, and regions.

---

# Organizational Structure

CampusStay administration is organized into departments.

---

# Organizational Hierarchy

```text
Super Administrator
│
├── Operations Department
│
├── Finance Department
│
├── Customer Support Department
│
├── Verification Department
│
├── Analytics Department
│
└── Marketing Department
```

---

# Super Administrator

## Description

Highest authority within the system.

Responsible for platform-wide governance.

---

## Responsibilities

```text
Create Departments

Create Staff Accounts

Assign Department Managers

Manage System Settings

Manage Permissions

Override Administrative Decisions

View Platform Analytics

View Financial Reports

Manage Security Policies
```

---

## Restrictions

All Super Administrator actions must be logged.

---

# Departments

Departments are configurable.

Departments must not be hardcoded.

---

# Department Attributes

```text
Department Name

Department Code

Department Manager

Department Status

Created Date
```

---

# Department Manager

Responsible for:

```text
Staff Supervision

Work Assignment

Performance Reviews

Approval Workflows

Escalation Handling
```

---

# Staff Management

---

# Staff Account

Staff accounts are separate from customer accounts.

Customers:

```text
Student

Landlord
```

---

Staff:

```text
Operations Staff

Finance Staff

Support Staff

Verification Officer

Department Manager

Super Administrator
```

---

# Staff Attributes

```text
Employee Number

Department

Job Title

Manager

Employment Status

Hire Date

Last Active Date
```

---

# Employment Status

```text
ACTIVE

SUSPENDED

ON_LEAVE

TERMINATED
```

---

# Permission Model

CampusStay uses:

```text
Role-Based Access Control (RBAC)

Department-Based Access Control (DBAC)
```

---

Permissions are granted through:

```text
Role

Department

Explicit Overrides
```

---

# Operations Department

## Responsibilities

```text
Reservation Monitoring

Reservation Escalations

Landlord Follow-Up

Student Follow-Up

Property Approval Coordination

Dispute Coordination
```

---

## Operations Dashboard

Displays:

```text
Pending Reservations

Offered Reservations

Expiring Offers

Unresponsive Landlords

Pending Move-In Confirmations

Open Disputes

Escrow Delays
```

---

# Finance Department

## Responsibilities

```text
Escrow Management

Refund Processing

Revenue Monitoring

Transaction Reconciliation

Payment Investigations
```

---

## Finance Dashboard

Displays:

```text
Revenue Today

Revenue This Week

Revenue This Month

Held Escrow

Released Escrow

Pending Refunds

Failed Payments
```

---

# Customer Support Department

## Responsibilities

```text
Student Support

Landlord Support

Account Assistance

Technical Support

Complaint Management
```

---

## Support Dashboard

Displays:

```text
Open Tickets

Assigned Tickets

Overdue Tickets

Resolved Tickets

Escalated Tickets
```

---

# Verification Department

## Responsibilities

```text
Property Inspections

Photography

Verification Reports

Re-Inspections

Safety Assessments
```

---

## Verification Dashboard

Displays:

```text
Pending Inspections

Assigned Properties

Overdue Assignments

Verification SLA Compliance

Rejected Properties
```

---

# Analytics Department

## Responsibilities

```text
Business Intelligence

Revenue Reporting

Conversion Analysis

Institution Performance Analysis

Operational Reporting
```

---

# Marketing Department

## Responsibilities

```text
Campaign Management

Featured Listings

Partnership Campaigns

University Outreach

Growth Tracking
```

---

# Ticket Management System

All operational issues must be tracked through tickets.

---

# Ticket Categories

```text
Reservation

Payment

Escrow

Property

Verification

Account

Technical

Fraud

Complaint
```

---

# Ticket Statuses

```text
OPEN

ASSIGNED

IN_PROGRESS

PENDING_RESPONSE

RESOLVED

CLOSED
```

---

# Ticket Workflow

```text
Ticket Created
↓
Assigned
↓
Investigation
↓
Resolution
↓
Closure
```

---

# Internal Notes

Staff may attach internal notes.

Internal notes are invisible to customers.

Examples:

```text
Landlord Contacted

Awaiting Documentation

Escalated To Finance
```

---

# Approval Workflows

Certain actions require approval.

---

# Refund Approval

```text
Finance Staff
↓
Manager Approval
↓
Refund Executed
```

---

# Property Suspension

```text
Operations Staff
↓
Manager Approval
↓
Property Suspended
```

---

# Staff Creation

```text
Department Manager Request
↓
Super Admin Approval
↓
Account Created
```

---

# Dispute Resolution Workflow

```text
Dispute Opened
↓
Ticket Created
↓
Assigned To Staff
↓
Investigation
↓
Decision
↓
Resolution
↓
Closure
```

---

# Login As Feature

## Purpose

Support troubleshooting.

---

## Example

Student reports issue.

Support staff may:

```text
View As Student
```

---

## Restrictions

```text
Read Only

Time Limited

Audited

No Password Access
```

---

# Audit Logging

All sensitive actions must be recorded.

---

# Logged Events

```text
Refund Approved

Escrow Released

Property Approved

Property Suspended

Reservation Overridden

Login As User

Permission Changes

Staff Creation
```

---

# Audit Log Attributes

```text
Actor

Target

Action

Entity Type

Entity ID

Old Value

New Value

Timestamp

IP Address
```

---

# Escalation Management

Operations must monitor unresolved work.

---

# Escalation Levels

```text
Reminder

Escalated

Critical
```

---

Escalation thresholds are configurable through System Settings.

---

# Staff Reassignment Framework

## Purpose

Ensure business continuity.

---

# Trigger Events

```text
Termination

Resignation

Suspension

Leave Of Absence

Department Transfer
```

---

# Reassignment Workflow

```text
Staff Status Changed
↓
System Detects Active Assignments
↓
Reassignment Queue Created
↓
Manager Notified
↓
New Staff Assigned
↓
Assignments Transferred
```

---

# Assignment Types

```text
Tickets

Disputes

Verification Inspections

Reservation Escalations

Refund Reviews

Property Reviews
```

---

# Orphan Protection Rule

No assignment may exist without an active owner.

---

System must continuously identify:

```text
Unassigned Tickets

Unassigned Inspections

Unassigned Disputes

Unassigned Reviews
```

---

# Employee Performance Metrics

---

# Verification Staff

```text
Properties Verified

Average Completion Time

Inspection Accuracy

Re-Inspection Rate
```

---

# Support Staff

```text
Tickets Closed

Average Resolution Time

Customer Satisfaction

Escalation Rate
```

---

# Operations Staff

```text
Reservation Response Time

Escalation Resolution Time

Dispute Resolution Time
```

---

# Finance Staff

```text
Refund Processing Time

Escrow Release Time

Reconciliation Accuracy
```

---

# Administrative Notifications

Examples:

```text
Fraud Alert

Large Refund Request

Verification SLA Breach

Escrow Delay

Critical Ticket Escalation
```

---

# System Settings Management

All operational rules should be configurable.

Examples:

```text
Reservation Escalation Hours

Refund Approval Thresholds

Verification SLA Targets

Notification Escalation Rules

Dispute Response Targets
```

---

# Multi-Institution Support

Operations must support:

```text
Multiple Universities

Multiple Campuses

Multiple Cities

Multiple Regions
```

---

Nothing within operations should be hardcoded specifically for:

```text
UNZA

Ridgeway Campus
```

---

# Partner Management (Future)

Future support for:

```text
Universities

Property Companies

Internet Providers

Security Companies

Accommodation Partners
```

---

# Business Continuity Controls

CampusStay must continue operating despite:

```text
Staff Departure

Department Restructuring

Temporary Leave

Organizational Growth
```

---

All operational ownership must remain transferable.

---

# Outcome

This Administration & Operations Design establishes:

1. Organizational Structure
2. Department Management
3. Staff Management
4. Ticket Operations
5. Approval Workflows
6. Escalation Frameworks
7. Audit Controls
8. Reassignment Procedures
9. Performance Monitoring
10. Administrative Governance
11. Business Continuity Planning
12. Multi-Institution Operational Readiness

and serves as the official operations blueprint for CampusStay Zambia Version 1.