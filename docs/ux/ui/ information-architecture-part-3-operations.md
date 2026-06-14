# Information Architecture Part 3: Operations & Management

Version: 1.0

Status: Frozen

Document Type: Information Architecture

---

# Purpose

This document defines the information architecture for operational staff, managers, administrators, and executive leadership within CampusStay Zambia.

This architecture governs:

* Verification Operations
* Support Operations
* Dispute Resolution
* Fraud Operations
* Administration
* Operational Management
* Executive Intelligence

The goal is to ensure that staff can efficiently perform work, managers can monitor performance, and executives can make informed decisions.

---

# Relationship To Other Documents

Depends On:

* product-experience-principles.md
* user-personas-and-user-journeys.md
* information-architecture-part-1-foundations.md
* administration-operations-design.md
* support-ticket-dispute-management-design.md
* fraud-risk-management-design.md
* reporting-dashboard-design.md

Informs:

* Staff Portal Design
* Admin Portal Design
* Operations Dashboard Design
* Executive Dashboard Design

---

# Operations Experience Philosophy

Tenant experiences optimize for:

```text
Confidence
```

---

Landlord experiences optimize for:

```text
Performance
```

---

Operations experiences optimize for:

```text
Action
```

---

Every operational screen should answer:

```text
What requires attention now?
```

before showing anything else.

---

# Core Operations Architecture Principles

Operations interfaces must prioritize:

1. Work Queues
2. Assigned Tasks
3. Escalations
4. Deadlines
5. Risks
6. Decisions

---

Operations interfaces must never prioritize:

```text
Decoration
```

over:

```text
Actionability
```

---

# Operations User Groups

CampusStay operations architecture supports:

* Verification Officers
* Support Officers
* Fraud Analysts
* Operations Managers
* Department Managers
* Administrators
* Executive Management

---

# Operations Navigation Architecture

Operations users shall use:

```text
Sidebar Navigation
```

---

Reasoning:

Operations users are:

```text
Task Oriented
```

rather than:

```text
Journey Oriented
```

---

# Global Sidebar Structure

```text
Dashboard

Work Queue

Cases

Messages

Reports

Knowledge Base

Administration

Profile
```

---

Displayed sections may vary by role.

---

# Dashboard Architecture

---

# Dashboard Purpose

Answer:

```text
What requires attention now?
```

---

Dashboards should never become reporting warehouses.

---

Dashboards should surface:

* Tasks
* Risks
* Escalations
* Performance Indicators
* Recommended Actions

---

# Dashboard Hierarchy

Priority Order:

```text
Urgent Work

Assigned Work

Escalations

Operational Health

Performance Metrics
```

---

# Verification Operations Architecture

---

# Verification Officer Primary Job

```text
Validate Trust
```

---

# Verification Navigation

```text
Dashboard

Verification Queue

Assigned Reviews

Escalations

Completed Reviews

Knowledge Base
```

---

# Verification Dashboard

Contains:

## Assigned Reviews

Pending reviews assigned to officer.

---

## Unassigned Reviews

Available work queue.

---

## Escalated Reviews

Requires supervisor involvement.

---

## SLA Monitoring

Verification deadlines.

---

## Verification Metrics

Examples:

```text
Reviews Completed

Average Review Time

Escalation Rate
```

---

# Verification Workspace Architecture

Every verification case shall contain:

## Case Summary

---

## Property Information

---

## Landlord Information

---

## Submitted Evidence

---

## Verification Checklist

---

## Internal Notes

---

## Decision History

---

## Escalation History

---

## Final Decision

Approve

Reject

Request More Information

---

# Support Operations Architecture

---

# Support Officer Primary Job

```text
Resolve User Problems
```

---

# Support Navigation

```text
Dashboard

Ticket Queue

Assigned Tickets

Escalations

Knowledge Base

Reports
```

---

# Support Dashboard

Contains:

## New Tickets

---

## Assigned Tickets

---

## Overdue Tickets

---

## Escalated Tickets

---

## SLA Status

---

## Customer Satisfaction Metrics

---

# Support Ticket Workspace

Every ticket shall contain:

## Ticket Summary

---

## User Information

---

## Related Reservation

---

## Related Property

---

## Conversation History

---

## Internal Notes

---

## Escalation Timeline

---

## Resolution Details

---

# Dispute Resolution Architecture

---

# Dispute Officer Primary Job

```text
Investigate Conflicts
```

---

# Dispute Navigation

```text
Dashboard

Active Disputes

Evidence Review

Escalations

Completed Cases
```

---

# Dispute Dashboard

Contains:

## New Disputes

---

## Active Investigations

---

## Evidence Pending

---

## Escalated Cases

---

## Resolution Performance

---

# Dispute Workspace

Every dispute case shall contain:

## Dispute Summary

---

## Reservation Information

---

## Tenant Information

---

## Landlord Information

---

## Evidence Repository

---

## Investigation Notes

---

## Timeline

---

## Decision Record

---

## Refund Decisions

---

# Fraud Operations Architecture

---

# Fraud Analyst Primary Job

```text
Protect Marketplace Integrity
```

---

# Fraud Navigation

```text
Dashboard

Risk Queue

Investigations

Watchlists

Escalations

Reports
```

---

# Fraud Dashboard

Contains:

## High Risk Accounts

---

## High Risk Listings

---

## Suspicious Transactions

---

## Fraud Alerts

---

## Investigation Metrics

---

# Fraud Investigation Workspace

Contains:

## Risk Summary

---

## User Information

---

## Property Information

---

## Reservation Activity

---

## Payment Activity

---

## Risk Signals

---

## Investigation Notes

---

## Action History

---

## Resolution Actions

Examples:

```text
Monitor

Suspend

Restrict

Escalate

Clear
```

---

# Operations Manager Architecture

---

# Operations Manager Primary Job

```text
Remove Bottlenecks
```

---

# Operations Navigation

```text
Dashboard

Departments

Escalations

Performance

Reports

Administration
```

---

# Operations Dashboard

Must answer:

```text
Where are operations slowing down?
```

---

Contains:

## Department Health

---

## SLA Compliance

---

## Escalation Trends

---

## Queue Backlogs

---

## Staff Performance

---

## Action Recommendations

---

# Department Management Workspace

Contains:

## Team Members

---

## Workload Distribution

---

## Queue Health

---

## Escalations

---

## Performance Trends

---

# Administration Architecture

---

# Administrator Primary Job

```text
Manage Platform Operations
```

---

# Administration Navigation

```text
Dashboard

Users

Roles

Permissions

Departments

Configurations

Audit Logs
```

---

# Administration Dashboard

Contains:

## Platform Health

---

## User Activity

---

## Permission Changes

---

## Security Events

---

## System Alerts

---

# Audit Architecture

Audit access must be centralized.

---

# Audit Workspace

Contains:

## User Actions

---

## Staff Decisions

---

## Configuration Changes

---

## Permission Changes

---

## Escalation History

---

## Compliance Logs

---

# Knowledge Base Architecture

All operational teams shall share a centralized knowledge system.

---

Contains:

## Procedures

---

## Policies

---

## Investigation Guides

---

## Support Playbooks

---

## Escalation Guidelines

---

## Training Materials

---

# Messaging Architecture

Operations messaging must remain contextual.

---

Messages may originate from:

* Verification Cases
* Support Tickets
* Disputes
* Fraud Investigations

---

Messages should never lose case context.

---

# Executive Architecture

---

# Executive Primary Job

```text
Make Better Decisions Faster
```

---

# Executive Navigation

```text
Executive Dashboard

Performance

Risks

Forecasts

Reports

Recommendations
```

---

# Executive Dashboard Philosophy

Executives do not need more charts.

Executives need:

```text
Answers
```

---

# Executive Dashboard Layout

Priority Order:

## Critical Alerts

---

## Key Insights

---

## Business Health Summary

---

## Operational Health Summary

---

## Growth Indicators

---

## Risks Requiring Action

---

## Recommended Actions

---

# Executive Insight Architecture

Every insight should contain:

## What Changed?

---

## Why Did It Change?

---

## Impact

---

## Recommended Action

---

Example:

```text
Occupancy dropped 7%.

Primary cause:
Reduced student demand.

Impact:
Revenue reduction expected next month.

Recommendation:
Launch semester return campaign.
```

---

# Alert Architecture

Alerts must be role-aware.

---

Examples:

Verification Officer:

```text
Verification SLA at risk.
```

---

Support Officer:

```text
Ticket overdue.
```

---

Operations Manager:

```text
Support queue backlog growing.
```

---

Executive:

```text
Occupancy trend declining.
```

---

# Escalation Architecture

Every operational workflow shall support escalation.

---

Escalation information must include:

* Reason
* Date
* Priority
* Current Owner
* Previous Owner
* Resolution Status

---

# Shared Operations Principles

All operational experiences must support:

* Queue Management
* Assignment Tracking
* Escalation Tracking
* Audit Logging
* Decision History
* Performance Monitoring
* Contextual Messaging

---

# Outcome

This document establishes:

1. Verification Operations Architecture
2. Support Operations Architecture
3. Dispute Management Architecture
4. Fraud Operations Architecture
5. Operations Manager Architecture
6. Administration Architecture
7. Knowledge Base Architecture
8. Messaging Architecture
9. Executive Architecture
10. Escalation Architecture
11. Audit Architecture

and serves as the official information architecture specification for all CampusStay operational, administrative, and executive experiences.
