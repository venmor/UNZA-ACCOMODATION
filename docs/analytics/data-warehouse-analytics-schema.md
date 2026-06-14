# CampusStay Zambia Data Warehouse & Analytics Schema

Version: 1.0

Status: Analytics Architecture Freeze

Document Type: Data Warehouse & Analytics Schema

---

# Purpose

This document defines the analytics data architecture used by CampusStay Zambia.

The Data Warehouse serves as the centralized analytical storage layer responsible for transforming operational events into business intelligence.

This document serves as the authoritative reference for:

* Analytics Storage
* KPI Computation
* Dashboard Data Models
* Forecasting Data Models
* Recommendation Engine Data Models
* Executive Intelligence Data Models
* Historical Analytics
* Data Quality Monitoring

---

# Relationship To Other Documents

This document depends on:

```text
event-tracking-design.md

business-metrics-design.md

operational-metrics-design.md

executive-intelligence-design.md

forecasting-intelligence-design.md

reporting-dashboard-design.md

audit-compliance-design.md
```

---

# Analytics Architecture Philosophy

CampusStay follows:

```text
Event-Driven Analytics
```

---

All analytics originate from:

```text
Events
```

---

Examples:

```text
reservation.created

reservation.offered

reservation.deposit_paid

reservation.completed

payment.completed

verification.approved
```

---

KPIs should never be manually maintained.

KPIs are calculated from analytics data.

---

# Analytics Architecture Overview

```text
Operational Database
       │
       ▼
Event Tracking Layer
       │
       ▼
Raw Event Layer
       │
       ▼
Clean Event Layer
       │
       ▼
Fact Tables
       │
       ▼
Analytics Marts
       │
       ▼
Executive Intelligence
       │
       ▼
Dashboards
Reports
Forecasts
Recommendations
```

---

# Analytics Layers

CampusStay warehouse consists of:

```text
Layer 1
Raw Events

Layer 2
Clean Events

Layer 3
Fact Tables

Layer 4
Dimension Tables

Layer 5
Analytics Marts

Layer 6
Executive Intelligence
```

---

# Layer 1: Raw Events

## Purpose

Store original immutable events.

---

# Source

```text
event-tracking-design.md
```

---

# Examples

```text
reservation.created

property.viewed

search.performed

payment.completed

notification.sent
```

---

# Table

```text
raw_events
```

---

# Characteristics

```text
Append Only

Immutable

Versioned

Timestamped
```

---

# Layer 2: Clean Events

## Purpose

Validated and normalized events.

---

# Responsibilities

```text
Schema Validation

Duplicate Detection

Error Handling

Data Standardization
```

---

# Table

```text
clean_events
```

---

# Benefits

```text
Reliable Analytics

Consistent KPIs

Predictable Reporting
```

---

# Layer 3: Fact Tables

## Purpose

Store measurable business activities.

---

Fact tables answer:

```text
What Happened?
```

---

# fact_reservations

Stores:

```text
Reservations

Offers

Deposits

Move-Ins
```

---

Measures:

```text
Reservation Count

Offer Count

Move-In Count
```

---

# fact_payments

Stores:

```text
Payment Transactions
```

---

Measures:

```text
Transaction Count

Transaction Amount

Refund Amount
```

---

# fact_revenue

Stores:

```text
Recognized Revenue
```

---

Important:

```text
Escrow Funds
≠
Revenue
```

---

Revenue only exists after:

```text
Move-In Confirmation
```

---

# fact_revenue_recognition

Stores:

```text
Revenue Recognition Events
```

---

Measures:

```text
Revenue Source

Amount

Recognition Date
```

---

# fact_searches

Stores:

```text
Search Activity
```

---

Measures:

```text
Search Count

Filter Usage

No Result Searches
```

---

# fact_property_views

Stores:

```text
Property Views

Property Shares

Property Favorites
```

---

# fact_notifications

Stores:

```text
Notifications Sent

Delivered

Opened

Failed
```

---

# fact_support_tickets

Stores:

```text
Support Tickets

Escalations

Resolutions
```

---

# fact_verifications

Stores:

```text
Inspection Requests

Approvals

Rejections

Re-Inspections
```

---

# fact_audit_events

Stores:

```text
Administrative Activity

Permission Changes

Sensitive Actions
```

---

# fact_recommendations

Stores:

```text
Recommendations Generated

Recommendations Accepted

Recommendations Rejected
```

---

# fact_risks

Stores:

```text
Detected Risks

Risk Severity

Resolution Status
```

---

# fact_opportunities

Stores:

```text
Growth Opportunities

Expansion Opportunities
```

---

# Layer 4: Dimension Tables

## Purpose

Provide business context.

---

Dimensions answer:

```text
Who?

Where?

When?

What?
```

---

# dim_date

Stores:

```text
Day

Week

Month

Quarter

Year
```

---

# dim_student

Stores:

```text
Student Profile

Institution

Campus
```

---

# dim_landlord

Stores:

```text
Landlord Profile

Verification Status

Pricing Tier
```

---

# dim_property

Stores:

```text
Property Metadata
```

---

# dim_property_unit

Stores:

```text
Unit Metadata

Unit Type

Pricing

Occupancy Rules
```

---

# dim_institution

Stores:

```text
Institution Details
```

---

# dim_campus

Stores:

```text
Campus Details
```

---

# dim_staff

Stores:

```text
Department

Role

Manager
```

---

# Geographic Intelligence Dimensions

## Purpose

Support location intelligence.

---

# dim_location

Stores:

```text
Province

City

Area

Landmark

Bus Stop

Market

Hospital

Police Post
```

---

Supports:

```text
Demand By Area

Revenue By Area

Expansion Planning
```

---

# Layer 5: Analytics Marts

## Purpose

Provide optimized analytical datasets.

---

Analytics marts answer:

```text
What Does It Mean?
```

---

# mart_business_performance

Contains:

```text
Growth Metrics

Revenue Metrics

Institution Metrics
```

---

# mart_operational_performance

Contains:

```text
Reservations

Verifications

Support Metrics

Finance Metrics
```

---

# mart_search_intelligence

Contains:

```text
Search Trends

Filter Usage

Demand Patterns
```

---

# mart_expansion_intelligence

Contains:

```text
Institution Growth

Demand

Supply

Revenue

Expansion Scores
```

---

# mart_location_intelligence

Contains:

```text
Area Performance

Campus Performance

Location Demand
```

---

# mart_finance_intelligence

Contains:

```text
Revenue

Escrow

Refunds

Forecast Inputs
```

---

# mart_executive_intelligence

Contains:

```text
Health Scores

Risk Scores

Opportunity Scores

Recommendations

Forecast Summaries
```

---

# Layer 6: Executive Intelligence

## Purpose

Support management decisions.

---

Consumes:

```text
Analytics Marts
```

---

Produces:

```text
Insights

Recommendations

Forecasts

Risk Alerts

Opportunity Alerts
```

---

# Reservation Funnel Analytics

## Purpose

Track student conversion journey.

---

# fact_search_funnel

Stages:

```text
Search

View

Favorite

Reservation

Offer

Deposit

Move-In
```

---

Example Analysis

```text
Searches
10,000

Views
4,000

Reservations
700

Deposits
120

Move-Ins
80
```

---

Purpose:

```text
Drop-Off Analysis

Conversion Analysis
```

---

# Revenue Recognition Layer

## Purpose

Prevent incorrect financial reporting.

---

Important Rule

```text
Deposit Paid
≠ Revenue
```

---

Revenue recognized only after:

```text
Move-In Confirmed
```

---

Sources

```text
Reservation Revenue

Securing Fees

Verification Services

Subscriptions

Featured Listings

Photography Services
```

---

# Forecast Storage Layer

## Purpose

Store generated forecasts.

---

# forecast_demand

Stores:

```text
Demand Forecasts
```

---

# forecast_revenue

Stores:

```text
Revenue Forecasts
```

---

# forecast_capacity

Stores:

```text
Staffing Forecasts

Verification Capacity Forecasts
```

---

# forecast_expansion

Stores:

```text
Institution Expansion Forecasts
```

---

Forecast Fields

```text
Forecast Date

Prediction Window

Confidence

Model Version
```

---

# Analytics Snapshots

## Purpose

Support fast reporting.

---

# daily_metrics_snapshot

Stores:

```text
Daily KPIs
```

---

# weekly_metrics_snapshot

Stores:

```text
Weekly KPIs
```

---

# monthly_metrics_snapshot

Stores:

```text
Monthly KPIs
```

---

Benefits

```text
Fast Dashboards

Historical Comparison

Trend Analysis
```

---

# Platform Maturity Layer

## Purpose

Support maturity-aware intelligence.

---

Track:

```text
Launch

Early Growth

Growth

Scale

Mature
```

---

Executive Intelligence uses maturity level before generating:

```text
Recommendations

Forecasts

Risk Alerts
```

---

# Analytics Health Monitoring

## Purpose

Protect data quality.

---

# analytics_health

Tracks:

```text
Missing Events

Duplicate Events

Broken Pipelines

Failed Calculations

Forecast Failures
```

---

# Data Quality KPIs

Examples:

```text
Event Completeness

Pipeline Success Rate

Forecast Accuracy

Calculation Accuracy
```

---

# Audit Analytics

## Purpose

Support compliance reporting.

---

Uses:

```text
fact_audit_events
```

---

Reports:

```text
Admin Activity

Permission Changes

Security Activity

Compliance Violations
```

---

# Performance Strategy

## Purpose

Maintain reporting speed.

---

Guidelines:

```text
Use Snapshots

Use Aggregations

Use Analytics Marts

Avoid Raw Event Queries
```

---

# Data Retention

Minimum:

```text
7 Years
```

---

Applies To:

```text
Events

Analytics

Forecasts

Audit Records
```

---

# Security Requirements

Access controlled by:

```text
authentication-authorization-design.md
```

---

Restricted Access

Examples:

```text
Revenue Data

Staff Data

Audit Data

Forecast Data
```

---

# Future Analytics Readiness

Architecture must support:

```text
Machine Learning

Demand Prediction

Fraud Detection

Behavioral Analytics

Institution Benchmarking

AI Recommendations
```

without redesign.

---

# Relationship To Other Documents

Provides analytical data for:

```text
business-metrics-design.md

operational-metrics-design.md

executive-intelligence-design.md

reporting-dashboard-design.md

forecasting-intelligence-design.md
```

---

# Outcome

This Data Warehouse & Analytics Schema establishes:

1. Analytics Architecture
2. Event-Driven Analytics
3. Fact Tables
4. Dimension Tables
5. Analytics Marts
6. Executive Intelligence Layer
7. Forecast Storage
8. Revenue Recognition
9. Geographic Intelligence
10. Analytics Health Monitoring
11. Platform Maturity Awareness
12. Future AI Readiness

and serves as the official analytics storage and intelligence foundation for CampusStay Zambia.