# CampusStay Zambia Business Metrics Design

Version: 1.0

Status: Business Analytics Freeze

Document Type: Business Metrics Design

---

# Purpose

This document defines all business performance metrics, Key Performance Indicators (KPIs), measurement standards, formulas, ownership responsibilities, reporting frequencies, and business health indicators used by CampusStay Zambia.

This document serves as the authoritative reference for:

* Business Growth Measurement
* Revenue Measurement
* Institution Performance Analysis
* Campus Performance Analysis
* Supply & Demand Analysis
* User Growth Analysis
* Landlord Performance Analysis
* Property Performance Analysis
* Executive Reporting

This document must be read alongside:

```text
analytics-foundation.md
```

All metrics defined here inherit the governance, confidence, maturity, and lifecycle rules defined in the Analytics Foundation.

---

# Business Analytics Objectives

CampusStay business analytics exists to answer five executive questions:

```text
1. Are we growing?

2. Are students successfully finding accommodation?

3. Are landlords succeeding on the platform?

4. Which institutions and locations perform best?

5. Where should CampusStay expand next?
```

---

# Business Metric Categories

CampusStay business metrics are grouped into:

```text
Growth Metrics

Revenue Metrics

Institution Metrics

Campus Metrics

Supply & Demand Metrics

Landlord Metrics

Property Metrics

Student Success Metrics

Market Expansion Metrics
```

---

PATCH: Market Segment Performance Metrics

## Purpose

Measure performance across multiple tenant markets while preserving the student-first strategy.

## Market Segments

CampusStay shall track metrics separately for:

```text
Student Market

Professional Market

Graduate Market

General Rental Market
```

## Strategic Principle

Students remain the primary business segment.

However, all supported tenant segments shall be measured independently.

## Segment Reporting

All major business KPIs should support market-segment breakdowns.

---

# Growth Metrics

Purpose:

Measure overall platform growth.

---

PATCH: Tenant Persona Growth Metrics

## Additional KPIs

Track:

```text
Students Registered

Professionals Registered

Graduates Registered

General Renters Registered
```

## Growth Metrics

Track:

```text
Student Growth Rate

Professional Growth Rate

Graduate Growth Rate

General Renter Growth Rate
```

## Market Composition

Track:

```text
Percentage Student Users

Percentage Professional Users

Percentage Graduate Users

Percentage General Renters
```

## Executive Question

Answer:

Which tenant segments are growing fastest?

---

# KPI: Total Registered Students

Definition:

Total number of student accounts registered on the platform.

---

Formula

```text
COUNT(Student Accounts)
```

---

Frequency

```text
Daily
Weekly
Monthly
Yearly
```

---

Business Use

```text
Platform Growth

Institution Adoption

Marketing Effectiveness
```

---

# KPI: Total Registered Landlords

Definition:

Total landlords registered on the platform.

---

Formula

```text
COUNT(Landlord Accounts)
```

---

Business Use

```text
Supply Growth

Landlord Acquisition Tracking
```

---

# KPI: Total Published Properties

Definition:

Total approved and published properties.

---

Formula

```text
COUNT(Properties WHERE status=PUBLISHED)
```

---

Business Use

```text
Inventory Growth

Supply Tracking
```

---

# KPI: Total Active Property Units

Definition:

Total rentable units currently available.

Examples:

```text
Bedspaces

Private Rooms

Shared Rooms

Self-Contained Rooms

Full Houses
```

---

Business Use

```text
Supply Measurement

Demand Matching
```

---

# KPI: Platform Growth Rate

Definition:

Measures growth over time.

---

Formula

```text
(Current Period Value - Previous Period Value)
÷ Previous Period Value × 100
```

---

Business Use

```text
Growth Monitoring

Executive Reporting
```

---

# Revenue Metrics

Purpose:

Measure financial performance.

---

Important:

Revenue must follow revenue recognition rules defined in:

```text
analytics-foundation.md
```

---

PATCH: Segment Revenue Metrics

## Revenue Attribution

Track revenue contribution by:

```text
Student Market

Professional Market

Graduate Market

General Rental Market
```

## Revenue KPIs

Track:

```text
Revenue Per Student

Revenue Per Professional

Revenue Per Graduate

Revenue Per General Renter
```

## Strategic Analysis

Answer:Which tenant segment generates the most sustainable revenue?

## Executive Visibility

Revenue dashboards should support market-segment filtering.

---

# KPI: Total Recognized Revenue

Definition:

Revenue officially earned by CampusStay.

---

Included Sources

```text
Subscription Revenue

Verification Revenue

Photography Revenue

Featured Listing Revenue

Recognized Reservation Revenue

Securing Fee Revenue
```

---

Excluded Sources

```text
Held Escrow

Refundable Deposits

Pending Transactions
```

---

Business Use

```text
Financial Reporting

Growth Measurement
```

---

# KPI: Revenue By Source

Breakdowns:

```text
Subscription Revenue

Verification Revenue

Photography Revenue

Featured Listing Revenue

Reservation Revenue

Securing Fee Revenue
```

---

Business Use

```text
Revenue Diversification Analysis
```

---

# KPI: Revenue Growth Rate

Formula

```text
(Current Revenue - Previous Revenue)
÷ Previous Revenue × 100
```

---

Business Use

```text
Financial Health Monitoring
```

---

# KPI: Average Revenue Per Institution

Formula

```text
Institution Revenue
÷
Institution Student Count
```

---

Business Use

```text
Institution Profitability
```

---

# Institution Metrics

Purpose:

Measure institution performance.

CampusStay must never be hardcoded to UNZA.

All metrics operate across:

```text
Institution

Campus

Region
```

---

# KPI: Institution Adoption Rate

Formula

```text
Registered Students
÷
Estimated Student Population
```

---

Business Use

```text
Market Penetration
```

---

# KPI: Institution Revenue

Definition:

Revenue generated by a specific institution.

---

Business Use

```text
Institution Comparison

Expansion Planning
```

---

# KPI: Institution Reservation Volume

Formula

```text
Total Reservations
```

---

Business Use

```text
Demand Analysis
```

---

# KPI: Institution Move-In Count

Definition:

Completed successful move-ins.

---

Business Use

```text
Student Success Tracking
```

---

# Campus Metrics

Purpose:

Measure performance at campus level.

---

# KPI: Campus Revenue

Tracks:

```text
Revenue By Campus
```

---

# KPI: Campus Demand

Tracks:

```text
Searches

Reservations

Favorites

Property Views
```

---

# KPI: Campus Supply

Tracks:

```text
Available Property Units
```

---

# KPI: Campus Supply-Demand Ratio

Formula

```text
Available Units
÷
Reservation Demand
```

---

Business Use

```text
Housing Shortage Detection
```

---

# Supply & Demand Metrics

Purpose:

Identify shortages and opportunities.

---

# KPI: Search Volume

Definition:

Total accommodation searches performed.

---

Breakdowns

```text
Institution

Campus

Area

Property Type

Price Range
```

---

# KPI: Reservation Demand

Definition:

Total reservation requests.

---

# KPI: Available Inventory

Definition:

Total available property units.

---

# KPI: Demand-Supply Gap

Formula

```text
Demand
-
Available Inventory
```

---

Business Use

```text
Growth Opportunity Detection
```

---

# KPI: Unfulfilled Search Rate

Definition:

Searches that did not result in successful accommodation.

---

Business Use

```text
Market Gap Identification
```

---

# Student Success Metrics

Purpose:

Measure whether students successfully obtain accommodation.

---

# KPI: Reservation Success Rate

Formula

```text
Completed Move-Ins
÷
Reservation Requests
```

---

Business Use

```text
Core Platform Success Metric
```

---

# KPI: Average Time To Accommodation

Definition:

Average time between first reservation request and move-in confirmation.

---

Business Use

```text
User Experience Monitoring
```

---

# KPI: Accommodation Completion Count

Definition:

Total completed move-ins.

---

Business Use

```text
Student Success Tracking
```

---

# KPI: Reservation Conversion Funnel

Stages

```text
Search

Property View

Reservation Request

Reservation Offer

Deposit Payment

Move-In Confirmation
```

---

Business Use

```text
Conversion Analysis
```

---

# Landlord Metrics

Purpose:

Measure landlord success.

---

# KPI: Active Landlords

Definition:

Landlords with active listings.

---

# KPI: Landlord Occupancy Rate

Formula

```text
Occupied Units
÷
Total Units
```

---

Business Use

```text
Landlord Success Measurement
```

---

# KPI: Landlord Response Time

Definition:

Average time to respond to reservations.

---

Business Use

```text
Service Quality
```

---

# KPI: Landlord Reservation Acceptance Rate

Formula

```text
Accepted Reservations
÷
Reservation Requests
```

---

# KPI: Landlord Retention Rate

Formula

```text
Retained Landlords
÷
Previous Active Landlords
```

---

Business Use

```text
Platform Health
```

---

PATCH: Audience Supply Metrics

## Listing Classification

Track property inventory by:

```text
Student Only

Professional Only

General Rental

Mixed Audience
```

## Inventory KPIs

Track:

```text
Student Inventory

Professional Inventory

General Rental Inventory

Mixed Inventory
```

## Occupancy KPIs

Track:

```text
Occupancy Rate By Audience

Reservation Rate By Audience

Demand By Audience
```

## Executive Question

Answer:

Do we have enough supply for each tenant segment?

---

# Property Metrics

Purpose:

Measure property performance.

---

# KPI: Property View Count

Definition:

Total property views.

---

# KPI: Property Favorite Count

Definition:

Total times saved by students.

---

# KPI: Property Reservation Count

Definition:

Total reservation requests.

---

# KPI: Property Conversion Rate

Formula

```text
Move-Ins
÷
Property Views
```

---

Business Use

```text
Property Quality Analysis
```

---

# KPI: Property Rating Score

Source

```text
Reviews
```

---

Business Use

```text
Quality Ranking
```

---

# Market Expansion Metrics

Purpose:

Support growth planning.

---

# KPI: High Demand Areas

Criteria

```text
High Search Volume

High Reservation Volume

Low Supply
```

---

# KPI: Housing Shortage Index

Purpose

Identify underserved locations.

---

Formula

```text
Demand

÷

Available Supply
```

---

# KPI: Expansion Readiness Score

Measures:

```text
Demand

Supply

Revenue

Operational Capacity

Verification Capacity
```

---

Business Use

```text
Institution Expansion Decisions
```

---

PATCH: Market Expansion Intelligence

## Purpose

Support future business expansion decisions.

## Expansion KPIs

Track:

```text
Student Market Growth

Professional Market Growth

General Rental Growth

Market Segment Profitability
```

## Intelligence Outputs

Provide:

```text
Emerging Market Opportunities

High Growth Segments

Under-Served Segments

Expansion Recommendations
```

## Example Insight

Professional reservations in Lusaka CBD have increased by 35% over the last 6 months.

Recommendation:
Increase professional-oriented inventory acquisition in CBD-adjacent areas.

---

# Business Health Dashboard

Executive dashboard should always include:

```text
Student Growth

Landlord Growth

Property Growth

Revenue Growth

Reservation Success Rate

Move-In Count

Supply-Demand Ratio

Institution Revenue

Campus Revenue
```

---

PATCH: Student-First Strategy Metrics

## Purpose

Ensure CampusStay remains student-focused while expanding market coverage.

## Strategic KPIs

Track:

```text
Student Share Of Reservations

Student Share Of Revenue

Student Share Of Inventory

Student Share Of Active Users
```

## Strategic Alerts

Generate alerts if:

```text
Student Participation Declines

Student Inventory Declines

Student Reservation Share Declines

below configurable thresholds.
```

## Executive Question

Answer:

Are we still successfully serving students as our primary audience?

## Design Principle

Market expansion must not unintentionally dilute CampusStay's student-first mission.

---

# KPI Ownership

Every KPI must have an owner.

Examples:

```text
Finance Department

Operations Department

Analytics Department

Verification Department
```

---

No KPI should exist without ownership.

---

# KPI Confidence Requirements

All KPIs inherit confidence rules from:

```text
analytics-foundation.md
```

---

Metrics generated with insufficient data must be clearly marked:

```text
Low Confidence

Insufficient Historical Data
```

---

# Future Analytics Readiness

These metrics must support future:

```text
Forecasting

Machine Learning

Recommendation Engines

Expansion Planning

Investor Reporting
```

without requiring redesign.

---

# Relationship To Other Documents

This document provides business metrics used by:

```text
executive-intelligence-design.md

reporting-dashboard-design.md

forecasting-intelligence-design.md
```

and relies on event definitions contained in:

```text
event-tracking-design.md
```

---

# Outcome

This Business Metrics Design establishes:

1. Growth Metrics
2. Revenue Metrics
3. Institution Metrics
4. Campus Metrics
5. Supply & Demand Metrics
6. Student Success Metrics
7. Landlord Metrics
8. Property Metrics
9. Expansion Metrics
10. KPI Governance

and serves as the official business measurement framework for CampusStay Zambia.
