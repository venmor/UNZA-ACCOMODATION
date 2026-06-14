# CampusStay Zambia Reporting Dashboard Design

Version: 1.0

Status: Dashboard Architecture Freeze

Document Type: Reporting Dashboard Design

---

# Purpose

This document defines the dashboard architecture, reporting views, widgets, charts, KPI cards, filters, permissions, layouts, and reporting experiences for CampusStay Zambia.

This document serves as the authoritative reference for:

* Executive Dashboards
* Operations Dashboards
* Finance Dashboards
* Verification Dashboards
* Customer Support Dashboards
* Institution Dashboards
* Analytics Dashboards
* Staff Dashboards
* Reporting Interfaces

This document must be read together with:

```text
analytics-foundation.md

business-metrics-design.md

operational-metrics-design.md

executive-intelligence-design.md

authentication-authorization-design.md
```

---

# Dashboard Philosophy

Dashboards exist to support decision making.

Dashboards should:

```text
Provide Relevant Information

Reduce Information Overload

Highlight Risks

Highlight Opportunities

Support Fast Decision Making
```

---

Dashboards should not:

```text
Show Irrelevant Metrics

Expose Unauthorized Information

Require Complex Navigation
```

---

# Dashboard Architecture

CampusStay dashboards are divided into:

```text
Executive Dashboard

Operations Dashboard

Finance Dashboard

Verification Dashboard

Customer Support Dashboard

Institution Dashboard

Analytics Dashboard

Personal Staff Dashboard
```

---

# Dashboard Access Model

Dashboard visibility follows role-based access control.

---

# Super Admin

Access:

```text
All Dashboards

All Metrics

All Reports

All Institutions

All Campuses

All Departments
```

---

# Department Manager

Access:

```text
Department Dashboards

Department Reports

Department KPIs
```

---

# Operations Staff

Access:

```text
Operations Dashboard

Assigned Tasks

Reservation Monitoring
```

---

# Verification Officer

Access:

```text
Verification Dashboard

Assigned Inspections

Verification Metrics
```

---

# Finance Staff

Access:

```text
Finance Dashboard

Escrow Reports

Revenue Reports

Refund Reports
```

---

# Customer Support Staff

Access:

```text
Support Dashboard

Tickets

Escalations

Customer Metrics
```

---

# Executive Dashboard

## Purpose

Provide leadership with a complete business overview.

---

# Dashboard Sections

```text
Business Health

Operational Health

Financial Health

Institution Health

Risks

Opportunities

Recommendations
```

---

# KPI Cards

Display:

```text
Total Students

Total Landlords

Published Properties

Available Property Units

Monthly Revenue

Reservation Success Rate

Move-In Count

Occupancy Rate
```

---

# Health Indicators

Display:

```text
Business Health Score

Operational Health Score

Financial Health Score
```

---

# Risk Widget

Display:

```text
Open Risks

Risk Severity

Risk Trends
```

---

# Opportunity Widget

Display:

```text
Growth Opportunities

Emerging Markets

High Demand Areas
```

---

# Recommendation Widget

Display:

```text
Open Recommendations

Recommendation Priority

Recommendation Confidence
```

---

# Executive Charts

## Growth Trend

```text
Students

Landlords

Properties

Reservations
```

---

## Revenue Trend

```text
Daily Revenue

Weekly Revenue

Monthly Revenue
```

---

## Institution Performance

```text
Revenue By Institution

Reservations By Institution

Move-Ins By Institution
```

---

## Campus Performance

```text
Revenue By Campus

Demand By Campus

Supply By Campus
```

---

# Operations Dashboard

## Purpose

Monitor day-to-day platform operations.

---

# KPI Cards

```text
Active Reservations

Pending Reservations

Escalated Reservations

Reservation Success Rate

Average Response Time

Unresponsive Landlords
```

---

# Reservation Monitoring Widget

Display:

```text
Pending Requests

Offers Awaiting Response

Expiring Reservations

Overdue Responses
```

---

# Escalation Widget

Display:

```text
Open Escalations

Critical Escalations

Escalation Backlog
```

---

# SLA Widget

Display:

```text
SLA Compliance

SLA Breaches

Average Resolution Times
```

---

# Operations Charts

## Reservation Funnel

```text
Searches

Views

Reservations

Offers

Deposits

Move-Ins
```

---

## Reservation Volume Trend

```text
Daily

Weekly

Monthly
```

---

# Finance Dashboard

## Purpose

Monitor financial performance.

---

# KPI Cards

```text
Recognized Revenue

Escrow Held

Escrow Released

Refunds Issued

Failed Payments

Revenue Growth
```

---

# Revenue Breakdown Widget

Display:

```text
Subscription Revenue

Verification Revenue

Photography Revenue

Featured Listing Revenue

Reservation Revenue

Securing Fee Revenue
```

---

# Escrow Monitoring Widget

Display:

```text
Funds Held

Pending Releases

Pending Refunds

Disputed Escrow
```

---

# Finance Charts

## Revenue Trend

```text
Daily

Weekly

Monthly

Yearly
```

---

## Revenue Source Distribution

```text
Pie Chart

Bar Chart
```

---

## Escrow Age Distribution

```text
0-7 Days

8-14 Days

15-30 Days

30+ Days
```

---

# Verification Dashboard

## Purpose

Manage property inspections and verification operations.

---

# KPI Cards

```text
Pending Verifications

Completed Verifications

Verification Backlog

Approval Rate

Rejection Rate

SLA Compliance
```

---

# Assignment Widget

Display:

```text
Assigned Properties

Inspection Schedule

Upcoming Visits
```

---

# Verification Charts

## Verification Trend

```text
Daily

Weekly

Monthly
```

---

## Approval vs Rejection Trend

```text
Approval Rates

Rejection Rates
```

---

## Officer Productivity

```text
Properties Verified

Average Inspection Time
```

---

# Customer Support Dashboard

## Purpose

Monitor customer service performance.

---

# KPI Cards

```text
Open Tickets

Resolved Tickets

First Response Time

Resolution Time

Customer Satisfaction

Escalations
```

---

# Ticket Queue Widget

Display:

```text
New Tickets

Pending Tickets

Overdue Tickets

Escalated Tickets
```

---

# Support Charts

## Ticket Volume Trend

```text
Daily

Weekly

Monthly
```

---

## Ticket Category Distribution

```text
Reservations

Payments

Verification

Technical Issues

General Support
```

---

# Institution Dashboard

## Purpose

Measure institution and campus performance.

---

# KPI Cards

```text
Students

Properties

Reservations

Move-Ins

Revenue

Demand-Supply Ratio
```

---

# Institution Charts

## Revenue By Institution

## Revenue By Campus

## Demand By Institution

## Demand By Campus

## Move-Ins By Institution

---

# Analytics Dashboard

## Purpose

Provide advanced analytical insights.

---

# KPI Cards

```text
Search Volume

Property Views

Favorites

Reservation Conversion

Demand-Supply Gap

Expansion Readiness Score
```

---

# Insight Widget

Display:

```text
Generated Insights

Confidence

Trend Direction
```

---

# Opportunity Widget

Display:

```text
High Demand Areas

Housing Shortages

Expansion Opportunities
```

---

# Recommendation Widget

Display:

```text
Recommendations

Priority

Status
```

---

# Staff Dashboard

## Purpose

Provide personalized staff workspace.

---

# Display

```text
Assigned Tasks

Pending Tasks

Overdue Tasks

Performance Metrics

Notifications
```

---

# Global Dashboard Filters

All dashboards should support:

```text
Date Range

Institution

Campus

Area

Property Type

Unit Type

Department
```

---

# Advanced Filters

Where applicable:

```text
Verification Status

Reservation Status

Payment Status

Escrow Status

Ticket Status

Risk Severity
```

---

# Export Features

Supported exports:

```text
CSV

Excel

PDF
```

---

# Scheduled Reports

Users with permission may schedule:

```text
Daily Reports

Weekly Reports

Monthly Reports

Quarterly Reports
```

---

# Dashboard Refresh Strategy

## Real-Time Widgets

Examples:

```text
Reservations

Notifications

Escalations

Tickets
```

---

## Near Real-Time Widgets

Examples:

```text
Revenue

Verification

Support Metrics
```

---

## Periodic Analytics

Examples:

```text
Recommendations

Forecasts

Expansion Scores
```

---

# Mobile Dashboard Requirements

Mobile dashboards should prioritize:

```text
Critical Alerts

Tasks

Reservations

Approvals

Escalations
```

---

Desktop dashboards may expose full analytical functionality.

---

# Dashboard Personalization

Users may customize:

```text
Default Filters

Favorite Reports

Widget Order

Dashboard Layout
```

subject to permissions.

---

# Security Requirements

Dashboard access must comply with:

```text
authentication-authorization-design.md
```

No dashboard may expose:

```text
Unauthorized Financial Data

Unauthorized Personnel Data

Restricted Operational Data
```

---

# Audit Requirements

Track:

```text
Dashboard Viewed

Report Generated

Report Exported

Filter Usage

Recommendation Actions
```

for audit and analytics purposes.

---

# Future Dashboard Readiness

Dashboard architecture must support:

```text
AI Insights

Predictive Analytics

Forecast Widgets

Institution Benchmarking

Custom Report Builders
```

without major redesign.

---

# Relationship To Other Documents

Consumes:

```text
business-metrics-design.md

operational-metrics-design.md

executive-intelligence-design.md

event-tracking-design.md
```

Provides reporting interfaces for:

```text
Administration

Operations

Finance

Verification

Support

Management
```

---

# Outcome

This Reporting Dashboard Design establishes:

1. Dashboard Architecture
2. Dashboard Permissions
3. Executive Dashboard
4. Operations Dashboard
5. Finance Dashboard
6. Verification Dashboard
7. Customer Support Dashboard
8. Institution Dashboard
9. Analytics Dashboard
10. Staff Dashboard
11. Filters & Exports
12. Mobile Dashboard Requirements
13. Security & Audit Controls

and serves as the official dashboard implementation blueprint for CampusStay Zambia.
