# CampusStay Zambia Operational Metrics Design

Version: 1.0

Status: Operations Analytics Freeze

Document Type: Operational Metrics Design

---

# Purpose

This document defines the operational metrics, service health indicators, workflow performance measurements, departmental KPIs, escalation monitoring metrics, and operational efficiency measurements used by CampusStay Zambia.

This document serves as the authoritative reference for:

* Operations Analytics
* Verification Analytics
* Customer Support Analytics
* Finance Operations Analytics
* Reservation Operations Analytics
* Escalation Monitoring
* SLA Monitoring
* Workforce Performance Monitoring
* Internal Process Optimization

This document must be read together with:

```text
analytics-foundation.md
business-metrics-design.md
administration-operations-design.md
notification-service-design.md
property-verification-design.md
```

---

# Operational Analytics Objectives

Operational analytics exists to answer the following questions:

```text
Are our teams operating efficiently?

Are students receiving timely service?

Are landlords receiving timely responses?

Are verification processes healthy?

Are support teams overloaded?

Are finance operations functioning correctly?

Where are operational bottlenecks occurring?
```

---

# Operational Analytics Domains

CampusStay operational analytics consists of:

```text
Reservation Operations

Verification Operations

Support Operations

Finance Operations

Notification Operations

Escalation Operations

Staff Performance

System Health Operations
```

---

# Service Level Agreement (SLA) Monitoring

## Definition

A Service Level Agreement (SLA) is a target time within which an operational task should be completed.

---

## Purpose

SLAs help CampusStay ensure:

```text
Fast Responses

Reliable Operations

Consistent Service Quality

Customer Satisfaction
```

---

# SLA Categories

CampusStay supports:

```text
Reservation SLAs

Verification SLAs

Support Ticket SLAs

Finance SLAs

Escalation SLAs
```

---

# Reservation Operations Metrics

Purpose:

Monitor accommodation reservation workflows.

---

PATCH: Segment Reservation Operations Metrics

## Reservation Processing KPIs

Track:

```text
Student Reservation Processing Time

Professional Reservation Processing Time

Graduate Reservation Processing Time

General Renter Reservation Processing Time
```

## Reservation Funnel Metrics

Track:

```text
Search To Reservation

Reservation To Deposit

Deposit To Acceptance

Acceptance To Move-In
```

for each tenant segment.

## Operational Question

Answer:

Are some tenant groups experiencing slower reservation processing?

---

# KPI: Reservation Request Volume

Definition:

Total reservation requests created.

---

Breakdowns

```text
Institution

Campus

Property Type

Area

Landlord
```

---

# KPI: Reservation Offer Rate

Formula

```text
Reservation Offers
÷
Reservation Requests
```

---

Purpose

```text
Measures landlord responsiveness.
```

---

# KPI: Reservation Acceptance Rate

Formula

```text
Accepted Reservations
÷
Reservation Offers
```

---

Purpose

```text
Measures reservation quality.
```

---

# KPI: Reservation Expiry Rate

Formula

```text
Expired Reservations
÷
Total Reservations
```

---

Purpose

```text
Detect reservation friction.
```

---

# KPI: Average Reservation Processing Time

Definition

Time between:

```text
Reservation Request
→
Reservation Outcome
```

---

Purpose

```text
Identify slow reservation workflows.
```

---

# KPI: Reservation Escalation Rate

Formula

```text
Escalated Reservations
÷
Total Reservations
```

---

Purpose

```text
Detect landlord response problems.
```

---

# KPI: Unresponsive Landlord Rate

Formula

```text
Unanswered Reservation Requests
÷
Reservation Requests
```

---

Purpose

```text
Measure landlord engagement.
```

---

# Verification Operations Metrics

Purpose:

Measure verification department performance.

---

# KPI: Verification Request Volume

Definition:

Properties submitted for verification.

---

# KPI: Verification Approval Rate

Formula

```text
Approved Properties
÷
Verification Requests
```

---

Purpose

```text
Assess property quality.
```

---

# KPI: Verification Rejection Rate

Formula

```text
Rejected Properties
÷
Verification Requests
```

---

Purpose

```text
Fraud Detection Monitoring
```

---

# KPI: Average Verification Time

Definition

Time between:

```text
Verification Request
→
Verification Decision
```

---

Purpose

```text
Operational Efficiency
```

---

# KPI: Verification SLA Compliance Rate

Formula

```text
Completed Within SLA
÷
Total Verifications
```

---

Purpose

```text
Department Performance
```

---

# KPI: Verification Backlog

Definition

Pending verification requests.

---

Purpose

```text
Resource Planning
```

---

# KPI: Re-Inspection Rate

Formula

```text
Re-Inspections

÷

Verified Properties
```

---

Purpose

```text
Inspection Quality Monitoring
```

---

PATCH: Audience Verification Metrics

## Listing Audience Distribution

Track:

```text
Student-Oriented Listings

Professional-Oriented Listings

General Rental Listings

Mixed Audience Listings
```

## Verification Performance

Track:

```text
Average Verification Time By Audience

Verification Approval Rate By Audience

Verification Rejection Rate By Audience
```

## Operational Question

Answer:

Which property audiences create the highest verification workload?

---

# Support Operations Metrics

Purpose:

Measure customer support effectiveness.

---

# KPI: Ticket Creation Volume

Definition

Total support tickets created.

---

Breakdowns

```text
Student

Landlord

Department

Ticket Category
```

---

# KPI: Ticket Resolution Rate

Formula

```text
Resolved Tickets
÷
Created Tickets
```

---

# KPI: Average Resolution Time

Definition

Time between:

```text
Ticket Opened
→
Ticket Resolved
```

---

Purpose

```text
Support Efficiency
```

---

# KPI: First Response Time

Definition

Time between:

```text
Ticket Creation
→
First Staff Response
```

---

Purpose

```text
Customer Satisfaction
```

---

# KPI: Ticket Escalation Rate

Formula

```text
Escalated Tickets
÷
Total Tickets
```

---

Purpose

```text
Workload Analysis
```

---

# KPI: Ticket Reopen Rate

Formula

```text
Reopened Tickets

÷

Resolved Tickets
```

---

Purpose

```text
Resolution Quality Monitoring
```

---

PATCH: Segment Support Performance Metrics

## Support KPIs

Track:

```text
Student Support Tickets

Professional Support Tickets

Graduate Support Tickets

General Renter Support Tickets
```

## Service Metrics

Track:

```text
First Response Time

Resolution Time

Escalation Rate

Customer Satisfaction
```

per tenant segment.

## Operational Question

Answer:

Are support teams serving all tenant groups effectively?

---

# Finance Operations Metrics

Purpose:

Monitor financial workflows.

---

# KPI: Escrow Funds Held

Definition

Total funds currently held in escrow.

---

Purpose

```text
Financial Risk Monitoring
```

---

# KPI: Average Escrow Age

Definition

Average duration funds remain in escrow.

---

Purpose

```text
Operational Risk Detection
```

---

# KPI: Escrow Release Time

Definition

Average time between:

```text
Move-In Confirmation
→
Escrow Release
```

---

Purpose

```text
Finance Efficiency
```

---

# KPI: Refund Processing Time

Definition

Average time between:

```text
Refund Approval
→
Refund Completion
```

---

Purpose

```text
Customer Trust Monitoring
```

---

# KPI: Failed Payment Rate

Formula

```text
Failed Payments
÷
Payment Attempts
```

---

Purpose

```text
Payment Health Monitoring
```

---

# KPI: Reconciliation Accuracy

Definition

Accuracy of financial reconciliation processes.

---

Purpose

```text
Financial Integrity
```

---

# Notification Operations Metrics

Purpose:

Ensure communication systems remain effective.

---

# KPI: Notification Delivery Rate

Formula

```text
Successfully Delivered
÷
Notifications Sent
```

---

# KPI: Notification Open Rate

Formula

```text
Opened Notifications
÷
Delivered Notifications
```

---

Purpose

```text
Communication Effectiveness
```

---

# KPI: Critical Alert Delivery Time

Definition

Time between:

```text
Critical Event
→
Notification Delivery
```

---

Purpose

```text
Operational Responsiveness
```

---

# KPI: Notification Failure Rate

Formula

```text
Failed Notifications
÷
Notifications Sent
```

---

Purpose

```text
System Health Monitoring
```

---

# Escalation Operations Metrics

Purpose:

Monitor unresolved operational issues.

---

# KPI: Escalation Volume

Definition

Total escalations created.

---

# KPI: Escalation Resolution Time

Definition

Time between:

```text
Escalation Created
→
Escalation Resolved
```

---

# KPI: Escalation Backlog

Definition

Outstanding escalations.

---

# KPI: Critical Escalation Count

Definition

Open critical issues.

---

Purpose

```text
Executive Monitoring
```

---

PATCH: Segment Dispute Metrics

## Dispute KPIs

Track:

```text
Student Disputes

Professional Disputes

Graduate Disputes

General Renter Disputes
```

## Resolution Metrics

Track:

```text
Dispute Resolution Time

Dispute Escalation Rate

Refund Rate

Move-In Disputes
```

per segment.

## Operational Question

Answer:

Which tenant segments generate the highest dispute volume?

---

# Workforce Performance Metrics

Purpose:

Measure staff productivity and capacity.

---

PATCH: Market Segment Workload Analysis

## Purpose

Measure operational effort required by each tenant segment.

## Workload KPIs

Track:

```text
Support Effort Per Segment

Verification Effort Per Segment

Dispute Effort Per Segment

Reservation Processing Effort Per Segment
```

## Efficiency Metrics

Track:

```text
Cost To Serve Students

Cost To Serve Professionals

Cost To Serve Graduates

Cost To Serve General Renters
```

## Executive Question

Answer:

Which market segments require the most operational effort?

---

# Verification Officer Metrics

Track:

```text
Properties Verified

Average Verification Time

Inspection Accuracy

Re-Inspection Rate

SLA Compliance
```

---

# Support Staff Metrics

Track:

```text
Tickets Closed

Resolution Time

Customer Satisfaction

Escalation Rate
```

---

# Operations Staff Metrics

Track:

```text
Reservation Follow-Ups

Escalations Resolved

Response Time

Dispute Resolution Time
```

---

# Finance Staff Metrics

Track:

```text
Refund Processing

Escrow Releases

Reconciliation Accuracy
```

---

# Staff Capacity Monitoring

Purpose:

Identify staffing shortages.

---

Metrics:

```text
Assignments Per Staff Member

Workload Distribution

Overdue Tasks

Available Capacity
```

---

Purpose

```text
Hiring Decisions

Resource Allocation
```

---

# Reassignment Monitoring

Purpose:

Support business continuity.

---

Track:

```text
Orphaned Assignments

Reassigned Tasks

Reassignment Delays

Department Transfers
```

---

Business Use

```text
Operational Stability
```

---

# Operational Risk Indicators

Purpose:

Detect operational failures early.

---

Examples:

```text
Growing Verification Backlogs

Increasing Escalations

High Ticket Reopen Rates

Delayed Escrow Releases

Rising Notification Failures

Staff Capacity Saturation
```

---

PATCH: Student-First Operational Safeguards

## Purpose

Ensure student users remain the primary service focus.

## Strategic KPIs

Track:

```text
Student Support Response Time

Student Verification Turnaround

Student Reservation Processing Time

Student Move-In Success Rate
```

## Monitoring Rules

Generate alerts if:

```text
Student Service Levels Decline

Student Wait Times Increase

Student Satisfaction Drops

below configured thresholds.
```

## Strategic Principle

Expansion into professional and general rental markets must never reduce service quality for students.

---

# Operational Health Score

Purpose:

Provide management with a single operational health indicator.

---

Inputs

```text
Verification Health

Support Health

Finance Health

Reservation Health

Escalation Health

Notification Health
```

---

Output

```text
GREEN

YELLOW

RED
```

---

# Operational Dashboard Requirements

Operations Dashboard must display:

```text
Reservation Backlog

Verification Backlog

Open Tickets

Escrow Delays

Open Escalations

SLA Breaches

Staff Workload
```

---

PATCH: Tenant Segment Operational Visibility

## Purpose

Ensure operations teams can monitor service quality across all supported tenant segments.

## Supported Segments

Operational metrics shall support segmentation by:

```text
Student

Professional

Graduate

General Renter
```

## Design Principle

Operations performance should be measurable both:

```text
Overall

Per Tenant Segment
```

to identify service bottlenecks and unequal service delivery.

---

# Department Dashboards

Each department should have:

## Operations Dashboard

```text
Reservations
Disputes
Escalations
```

---

## Verification Dashboard

```text
Assignments
Approvals
Backlogs
SLA Compliance
```

---

## Support Dashboard

```text
Tickets
Response Times
Customer Satisfaction
```

---

## Finance Dashboard

```text
Escrow
Refunds
Payments
Reconciliation
```

---

# Confidence Requirements

All operational metrics must follow:

```text
analytics-foundation.md
```

including:

```text
Observation Mode

Insight Mode

Recommendation Mode

Confidence Scoring

Minimum Sample Thresholds
```

---

# Future Analytics Readiness

Operational metrics must support future:

```text
Predictive Staffing

Workload Forecasting

SLA Prediction

Risk Detection

Operational Recommendations
```

without redesign.

---

PATCH: Segment Operations Intelligence

## Purpose

Generate operational recommendations using market-segment data.

## Intelligence Outputs

Generate:

```text
Segment Workload Alerts

Service Quality Alerts

Operational Bottleneck Alerts

Staffing Recommendations
```

## Example Insight

Professional tenant verification requests have increased by 42% over the last quarter.

Recommendation:

Allocate additional verification resources to professional-oriented listings.

## Strategic Objective

Support growth into broader rental markets without degrading service quality for students.

---

# Relationship To Other Documents

This document supports:

```text
executive-intelligence-design.md

reporting-dashboard-design.md

forecasting-intelligence-design.md
```

and relies on:

```text
event-tracking-design.md
```

for operational event collection.

---

# Outcome

This Operational Metrics Design establishes:

1. Reservation Operations Metrics
2. Verification Operations Metrics
3. Support Operations Metrics
4. Finance Operations Metrics
5. Notification Operations Metrics
6. Escalation Operations Metrics
7. Workforce Performance Metrics
8. Reassignment Monitoring
9. Operational Risk Monitoring
10. Operational Health Scoring

and serves as the official operational measurement framework for CampusStay Zambia.
