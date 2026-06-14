# CampusStay Zambia Report Builder Design

Version: 1.0

Status: Reporting Architecture Freeze

Document Type: Report Builder Design

---

# Purpose

This document defines the report generation, report governance, report distribution, report intelligence, and reporting lifecycle architecture used by CampusStay Zambia.

The purpose of this system is to transform platform data into structured, auditable, and actionable reports for:

* Management
* Operations Teams
* Finance Teams
* Trust & Safety Teams
* Verification Teams
* Compliance Teams
* Executive Leadership

This document serves as the authoritative reference for:

* Report Generation
* Report Templates
* Report Scheduling
* Report Governance
* Report Security
* Report Distribution
* Report Intelligence
* Executive Reporting

---

# Relationship To Other Documents

This document must be read together with:

* analytics-foundation.md
* business-metrics-design.md
* operational-metrics-design.md
* executive-intelligence-design.md
* reporting-dashboard-design.md
* forecasting-intelligence-design.md
* data-warehouse-analytics-schema.md
* audit-compliance-design.md

---

# Reporting Philosophy

Dashboards answer:

```text
What Is Happening Now?
```

---

Reports answer:

```text
What Happened?

Why Did It Happen?

What Should We Do Next?
```

---

Reports are decision-support assets.

Not simply collections of numbers.

---

# Reporting Objectives

The Report Builder exists to:

```text
Standardize Reporting

Reduce Manual Work

Improve Decision Making

Improve Accountability

Support Compliance

Support Audits

Support Strategic Planning
```

---

# Reporting Architecture

CampusStay Reporting Architecture consists of:

```text
Report Template Layer

Report Generation Layer

Report Distribution Layer

Report Governance Layer

Report Intelligence Layer

Report Archive Layer
```

---

# Report Template Library

## Purpose

Provide reusable report definitions.

---

# Entity: ReportTemplate

Represents a reusable report design.

---

# Attributes

```text
id

name

description

category

version

status

createdBy

createdAt

updatedAt
```

---

# Template Status

```text
DRAFT

ACTIVE

ARCHIVED
```

---

# Report Categories

## Executive Reports

Examples:

```text
Revenue Growth

Occupancy Trends

Expansion Opportunities

Forecast Reports
```

---

## Operational Reports

Examples:

```text
Reservations

Move-Ins

Verification Performance

Support Performance
```

---

## Finance Reports

Examples:

```text
Revenue Recognition

Escrow Activity

Payment Activity

Refund Activity
```

---

## Trust & Safety Reports

Examples:

```text
Fraud Cases

Risk Trends

Appeals

Trust Metrics
```

---

## Compliance Reports

Examples:

```text
Audit Logs

Access Reviews

Policy Compliance
```

---

## Analytics Reports

Examples:

```text
Demand Trends

Area Performance

Campus Performance

Search Analytics
```

---

# Report Generation

## Purpose

Create report instances from templates.

---

# Entity: GeneratedReport

Represents a generated report snapshot.

---

# Attributes

```text
id

templateId

templateVersion

generatedBy

generatedAt

reportStatus

parameters

outputLocation
```

---

# Report Status

```text
GENERATING

READY

FAILED

ARCHIVED
```

---

# Report Snapshots

## Purpose

Preserve historical accuracy.

---

Generated reports must be immutable snapshots.

---

Example:

```text
January Revenue Report
```

must remain unchanged even if:

```text
February Data Arrives
```

---

Reports represent a point-in-time view.

---

# Report Versioning

## Purpose

Maintain auditability.

---

Track:

```text
Template Version

Generation Timestamp

Parameter Set

Metric Definitions
```

---

Supports:

```text
Audits

Compliance Reviews

Historical Analysis
```

---

# Report Filters

## Purpose

Allow flexible report generation.

---

Common Filters:

```text
Date Range

Campus

Area

Property Type

Reservation Status

Verification Status

Payment Status
```

---

Filters must be configurable.

No hardcoded report filters.

---

# Scheduled Reporting

## Purpose

Automate recurring reporting.

---

Supported Frequencies:

```text
Daily

Weekly

Monthly

Quarterly

Yearly
```

---

Examples:

```text
Daily Operations Report

Monthly Finance Report

Quarterly Executive Report
```

---

# Report Subscriptions

## Purpose

Automatically deliver reports.

---

# Entity: ReportSubscription

Stores:

```text
User

Report Template

Frequency

Delivery Method
```

---

Examples:

```text
Finance Manager

Monthly Finance Report
```

---

Delivered automatically.

---

# Report Delivery Channels

Supported Channels:

```text
Dashboard

Email

Download

Scheduled Distribution
```

---

Future Support:

```text
Secure External Sharing
```

---

# Export Formats

Supported Formats:

```text
PDF

Excel

CSV
```

---

Future Support:

```text
PowerPoint
```

---

# PDF Reports

Optimized for:

```text
Management

Executives

Board Reporting
```

---

# Excel Reports

Optimized for:

```text
Finance

Analysis

Operations
```

---

# CSV Reports

Optimized for:

```text
Data Exchange

External Systems
```

---

# Report Security

## Purpose

Protect sensitive information.

---

Examples:

```text
Financial Reports

Fraud Reports

Staff Reports

Compliance Reports
```

---

Access controlled through:

```text
authentication-authorization-design.md
```

---

# Report Governance Framework

## Purpose

Establish ownership and accountability.

---

Define:

```text
Report Owner

Data Owner

Approver

Recipients
```

---

Every report must have an accountable owner.

---

# Report Approval Workflow

## Purpose

Review critical reports before distribution.

---

Applicable Reports:

```text
Executive Reports

Board Reports

Financial Reports

Compliance Reports
```

---

Workflow:

```text
Generated

Reviewed

Approved

Published
```

---

# Report Certification

## Purpose

Communicate confidence level.

---

Certification States:

```text
DRAFT

UNDER_REVIEW

CERTIFIED
```

---

Management should know whether report data is trusted.

---

# Report Audit Trail

## Purpose

Provide traceability.

---

Track:

```text
Generated By

Generated At

Viewed By

Downloaded By

Shared By
```

---

Supports:

```text
Compliance

Security

Audits
```

---

# Report Data Lineage

## Purpose

Trace every metric to its source.

---

Track:

```text
Source Tables

Source Events

Transformation Rules

Calculation Rules
```

---

Supports:

```text
Audits

Compliance

Data Validation
```

---

# Narrative Reporting

## Purpose

Provide context.

---

Example:

Instead of:

```text
Revenue Down 15%
```

---

Generate:

```text
Revenue declined by 15% compared
to the previous month primarily
due to reduced reservation activity
during semester break.
```

---

Reports should explain data.

Not merely display data.

---

# AI-Assisted Reporting

## Purpose

Improve decision support.

---

Generate:

```text
Insights

Observations

Anomaly Summaries

Recommendations
```

---

Human approval remains required for critical reports.

---

# Management Action Reports

## Purpose

Convert insights into actions.

---

Example:

Instead of:

```text
Occupancy = 54%
```

Generate:

```text
Occupancy in Kalingalinga has
declined for three consecutive
months.

Recommended Action:

Recruit landlords near UNZA
Gate 2 and increase student
marketing efforts.
```

---

Reports become decision-support tools.

---

# Maturity-Aware Reporting

## Purpose

Avoid misleading conclusions.

---

Reports should consider:

```text
Business Age

Growth Stage

Historical Trends

Seasonality
```

---

Example:

```text
100 Reservations
```

may be:

```text
Excellent
```

for a new platform.

---

But:

```text
Concerning
```

for a mature platform.

---

# Finance Reconciliation Reports

## Purpose

Support financial integrity.

---

Required Report Families:

```text
Escrow Ledger Reports

Revenue Recognition Reports

Refund Reports

Payment Reconciliation Reports
```

---

Must align with:

```text
payment-escrow-design.md
```

---

# Operations Performance Reports

## Purpose

Measure operational efficiency.

---

Examples:

```text
Verification Turnaround Time

Support Response Time

Move-In Processing

Reservation Processing
```

---

# Trust & Safety Reports

## Purpose

Support fraud prevention.

---

Examples:

```text
Fraud Trends

Risk Distribution

Appeal Outcomes

Investigation Backlogs
```

---

# Compliance Reports

## Purpose

Support governance.

---

Examples:

```text
Audit Events

Access Reviews

Policy Compliance

Retention Compliance
```

---

# Report Retention Policy

## Purpose

Define archival requirements.

---

Recommended Minimums:

```text
Executive Reports:
7 Years

Financial Reports:
7 Years

Compliance Reports:
7 Years

Operational Reports:
2 Years
```

---

Retention policies should be configurable.

---

# Report Archive

## Purpose

Store historical reports.

---

Archived reports must remain:

```text
Accessible

Auditable

Searchable
```

---

# Reporting Intelligence Layer

## Purpose

Provide centralized reporting intelligence.

---

Consumes:

```text
Reports

Analytics

Forecasts

Dashboards
```

---

Produces:

```text
Recommended Reports

Executive Summaries

Anomaly Highlights

Distribution Suggestions
```

---

# Executive Reporting

## Purpose

Support leadership decisions.

---

Executive reports should include:

```text
Performance Summary

Trend Analysis

Forecasts

Risks

Recommended Actions
```

---

# Report Builder Dashboard

Displays:

```text
Available Templates

Scheduled Reports

Generated Reports

Subscriptions

Pending Approvals

Report Health
```

---

# Audit Requirements

All reporting activities must be auditable.

Examples:

```text
Template Changes

Report Generation

Report Distribution

Approvals

Downloads
```

---

# Future Readiness

Architecture must support:

```text
AI Generated Reports

Natural Language Reporting

Automated Executive Briefings

Interactive Reports

External Stakeholder Reporting
```

without redesign.

---

# Relationship To Analytics

The Report Builder consumes data from:

```text
Analytics Foundation

Business Metrics

Operational Metrics

Forecasting

Data Warehouse

Executive Intelligence
```

---

# Outcome

This Report Builder Design establishes:

1. Report Template Library
2. Report Generation Framework
3. Report Scheduling
4. Report Subscriptions
5. Report Governance
6. Report Security
7. Report Certification
8. Narrative Reporting
9. AI-Assisted Reporting
10. Management Action Reports
11. Report Intelligence Layer
12. Finance Reconciliation Reporting
13. Compliance Reporting
14. Report Auditing
15. Historical Report Archiving

and serves as the official reporting, report governance, report generation, and decision-support framework for CampusStay Zambia.
