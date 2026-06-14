# CampusStay Zambia Fraud Risk Management Design

Version: 1.0

Status: Trust & Safety Architecture Freeze

Document Type: Fraud Risk Management Design

---

# Purpose

This document defines the fraud prevention, trust management, risk assessment, fraud investigation, abuse prevention, account integrity, listing integrity, payment integrity, and trust & safety architecture used by CampusStay Zambia.

The purpose of this system is to protect:

* Students
* Landlords
* Platform Funds
* Reservations
* Escrow Transactions
* Property Listings
* Platform Reputation

This document serves as the authoritative reference for:

* Fraud Prevention
* Fraud Detection
* Fraud Investigation
* Risk Scoring
* Trust Scoring
* Identity Verification
* Listing Integrity
* Payment Integrity
* Escrow Abuse Prevention
* Trust & Safety Operations

---

# Relationship To Other Documents

This document must be read together with:

```text
authentication-authorization-design.md

payment-escrow-design.md

property-verification-design.md

support-ticket-dispute-management-design.md

audit-compliance-design.md

search-recommendation-engine-design.md

event-tracking-design.md
```

---

# Trust & Safety Philosophy

CampusStay follows:

```text
Trust By Design
```

Fraud prevention should occur:

```text
Before

During

After
```

platform transactions.

---

# Core Objectives

The Trust & Safety system exists to:

```text
Prevent Fraud

Detect Fraud

Investigate Fraud

Respond To Fraud

Reduce Risk

Protect Reputation

Protect Revenue

Protect Users
```

---

# Trust & Safety Department

## Purpose

Separate fraud investigations from customer support.

---

# Department Structure

```text
Trust & Safety Department
```

---

# Roles

## Trust & Safety Manager

Responsible for:

```text
Department Oversight

Fraud Policies

Escalations

High Risk Reviews

Final Decisions
```

---

## Fraud Investigator

Responsible for:

```text
Fraud Case Reviews

Evidence Analysis

Risk Assessment

Recommendations
```

---

## Risk Analyst

Responsible for:

```text
Risk Rules

Risk Models

Fraud Analytics

Fraud Monitoring

Trend Analysis
```

---

# Separation Of Duties

Customer Support:

```text
Solves Problems
```

---

Trust & Safety:

```text
Investigates Abuse
```

---

Support teams may escalate cases to Trust & Safety.

Trust & Safety may return cases to Support after investigation.

---

# Fraud Categories

CampusStay recognizes the following fraud categories:

```text
FAKE_LISTING

FAKE_LANDLORD

FAKE_STUDENT

PAYMENT_FRAUD

ESCROW_ABUSE

RESERVATION_ABUSE

IDENTITY_FRAUD

IMPERSONATION

HARASSMENT

SPAM

DOCUMENT_FRAUD

MULTI_ACCOUNT_ABUSE

PROPERTY_MISREPRESENTATION
```

---

# Fraud Risk Model

## Purpose

Assign measurable risk levels.

---

# Entity: FraudRiskProfile

Stores:

```text
Entity Type

Entity Id

Current Risk Score

Risk Level

Risk Factors

Review Status

Last Updated
```

---

# Risk Levels

```text
LOW

MODERATE

HIGH

CRITICAL
```

---

# Risk Score Range

```text
0 - 20
LOW

21 - 50
MODERATE

51 - 80
HIGH

81 - 100
CRITICAL
```

---

# Risk Targets

Risk scores may be assigned to:

```text
Students

Landlords

Properties

Reservations

Payments
```

---

# Trust Score System

## Purpose

Measure positive reputation.

---

Trust Score is separate from Fraud Score.

---

Fraud Score asks:

```text
How Risky Is This Entity?
```

---

Trust Score asks:

```text
How Trustworthy Is This Entity?
```

---

# Trust Factors

Examples:

```text
Verified Identity

Verified Property

Successful Reservations

Completed Move-Ins

Positive Reviews

Payment History

Account Age
```

---

# Trust Levels

```text
NEW

TRUSTED

HIGHLY_TRUSTED

PREMIUM_TRUSTED
```

---

# Identity Verification Framework

## Purpose

Reduce fake accounts.

---

# Verification Levels

## Level 1

```text
Phone Verified
```

---

## Level 2

```text
Email Verified
```

---

## Level 3

```text
NRC Verified
```

---

## Level 4

```text
Landlord Verified
```

---

## Level 5

```text
Property Verified
```

---

## Level 6

```text
Trusted Partner
```

---

# Fake Listing Prevention

## Purpose

Prevent non-existent properties.

---

# Verification Rules

Listings may exist before verification.

However:

```text
Verified Badge
```

must never be granted until:

```text
Physical Verification Completed
```

---

# Listing Integrity Checks

Monitor:

```text
Photo Consistency

Location Accuracy

Verification Status

Complaint History

Reservation Outcomes
```

---

# Fake Landlord Detection

## Risk Signals

Examples:

```text
Failed Verification

Identity Mismatch

Multiple Complaints

Repeated Listing Rejections

Suspicious Contact Patterns
```

---

# Automated Actions

Examples:

```text
Risk Score Increase

Manual Review

Listing Restrictions
```

---

# Fake Student Detection

## Risk Signals

Examples:

```text
Multiple Accounts

Reservation Abuse

Harassment Reports

Spam Activity

Repeated No-Shows
```

---

# Reservation Abuse Detection

## Purpose

Prevent reservation system misuse.

---

Examples:

```text
Mass Reservations

Repeated Cancellations

Repeated No-Shows

Offer Acceptance Abuse
```

---

# Reservation Risk Metrics

Track:

```text
Reservation Count

Cancellation Rate

Move-In Rate

Offer Acceptance Rate
```

---

# Escrow Abuse Detection

## Student Abuse Examples

```text
Repeated False Disputes

Repeated Refund Claims

Escrow Manipulation Attempts
```

---

## Landlord Abuse Examples

```text
Repeated Refund Blocking

Repeated Misrepresentation

Repeated Escrow Disputes
```

---

# Escrow Risk Metrics

Track:

```text
Dispute Rate

Refund Rate

Escrow Resolution Outcomes
```

---

# Payment Fraud Prevention

## Supported Providers

```text
MTN Money

Airtel Money

Zamtel Money
```

---

# Payment Risk Signals

Examples:

```text
Repeated Failed Payments

Suspicious Payment References

Abnormal Payment Behaviour

Identity Mismatch
```

---

# Payment Risk Actions

```text
Additional Verification

Manual Review

Temporary Restriction
```

---

# Multi-Account Detection

## Purpose

Prevent account farming.

---

# Detection Signals

Examples:

```text
Same NRC

Same Phone Number

Same Email

Same Device

Same Payment Identity
```

---

# Investigation Outcomes

```text
Merge Review

Restriction

Suspension

Ban
```

---

# Device Intelligence

## Purpose

Support investigations.

---

Track:

```text
Browser Signature

Device Fingerprint

Login History

IP History
```

---

# Image Abuse Detection

## Purpose

Detect stolen property photos.

---

# Image Hashing

Every uploaded image should generate:

```text
Image Hash
```

---

# Duplicate Detection

Monitor:

```text
Duplicate Images

Near-Duplicate Images

Cross-Property Reuse
```

---

# Possible Actions

```text
Review Required

Listing Flagged

Verification Request
```

---

# Fraud Event Tracking

## Purpose

Provide traceability.

---

# Fraud Events

```text
fraud.detected

fraud.investigation_opened

fraud.review_started

fraud.confirmed

fraud.cleared

fraud.account_restricted

fraud.account_suspended

fraud.appeal_submitted

fraud.appeal_resolved
```

---

# Fraud Investigation Workflow

## Stage 1

Detection

---

## Stage 2

Case Creation

---

## Stage 3

Evidence Collection

---

## Stage 4

Risk Assessment

---

## Stage 5

Decision

---

## Stage 6

Action

---

## Stage 7

Closure

---

# Fraud Evidence Vault

## Purpose

Store investigation evidence.

---

Supported Evidence:

```text
Photos

Screenshots

Documents

Payment Records

Messages

Verification Reports

System Logs
```

---

# Evidence Requirements

Evidence must be:

```text
Immutable

Timestamped

Auditable

Retained
```

---

# Automated Risk Actions

## Purpose

Reduce exposure while investigations occur.

---

# Examples

High Risk Listings:

```text
Visibility Reduced

Review Required

Reservation Restrictions
```

---

Critical Risk Listings:

```text
Temporarily Hidden

Manual Review Required
```

---

Important:

Permanent actions require human review.

---

# Fraud Appeals

## Purpose

Provide due process.

---

# Appeal Triggers

```text
Account Suspension

Listing Removal

Verification Rejection

Fraud Determination
```

---

# Appeal Workflow

```text
Appeal Submitted

Appeal Reviewed

Evidence Reassessed

Decision Issued
```

---

# Appeal Outcomes

```text
UPHELD

PARTIALLY_UPHELD

REVERSED
```

---

# Trust & Safety Intelligence Layer

## Purpose

Provide centralized fraud intelligence.

---

Consumes:

```text
Fraud Events

Complaints

Reviews

Verification Data

Reservation Data

Escrow Data

Payment Data
```

---

Produces:

```text
Risk Scores

Trust Scores

Investigation Recommendations

Risk Alerts

Safety Alerts
```

---

# Trust & Safety Dashboard

Displays:

```text
Open Investigations

High Risk Accounts

High Risk Listings

Suspicious Reservations

Verification Exceptions

Appeals Queue
```

---

# Fraud Analytics Dashboard

Displays:

```text
Fraud Cases

Fraud Trends

Fraud Categories

Risk Distribution

Fraud Resolution Times

Appeal Outcomes
```

---

# Area-Based Fraud Monitoring

## Purpose

Identify geographic patterns.

---

Track:

```text
Complaints By Area

Fraud Cases By Area

Verification Failures By Area

Risk Concentration
```

---

Important:

Internal Use Only.

Must never publicly label areas as fraudulent.

---

# Search Ranking Integration

## Purpose

Protect users.

---

High Trust Listings:

```text
May Receive Ranking Boost
```

---

High Risk Listings:

```text
May Receive Visibility Reduction
```

---

Important:

Fraud signals assist ranking.

They must not completely replace relevance.

---

# Risk Configuration System

## Purpose

Allow operational flexibility.

---

Administrators must configure:

```text
Risk Thresholds

Review Thresholds

Restriction Thresholds

Escalation Rules

Appeal Rules
```

---

No fraud rule should be hardcoded.

---

# Trust & Safety Metrics

Track:

```text
Fraud Rate

Verified Listing Percentage

Verified Landlord Percentage

Fraud Resolution Time

Appeal Success Rate

False Positive Rate

Risk Distribution

Trust Distribution
```

---

# Executive Trust & Safety Dashboard

Displays:

```text
Platform Trust Score

Platform Risk Score

Fraud Trends

Fraud Hotspots

Investigation Backlog

Appeal Backlog

Trust Growth
```

---

# Audit Requirements

All Trust & Safety actions must be auditable.

Examples:

```text
Risk Score Changes

Investigations

Restrictions

Suspensions

Appeals

Manual Reviews
```

---

# Compliance Requirements

Must integrate with:

```text
audit-compliance-design.md

authentication-authorization-design.md
```

---

# Future Readiness

Architecture must support:

```text
Machine Learning Risk Models

Behavioral Fraud Detection

Automated Risk Prediction

Advanced Device Intelligence

Image Similarity Analysis

AI-Assisted Investigations
```

without redesign.

---

# Relationship To Analytics

Fraud data feeds:

```text
operational-metrics-design.md

executive-intelligence-design.md

forecasting-intelligence-design.md

data-warehouse-analytics-schema.md
```

---

# Outcome

This Fraud Risk Management Design establishes:

1. Trust & Safety Department
2. Fraud Risk Scoring
3. Trust Scoring
4. Identity Verification Framework
5. Listing Integrity Controls
6. Payment Fraud Prevention
7. Reservation Abuse Prevention
8. Escrow Abuse Prevention
9. Multi-Account Detection
10. Fraud Investigation Workflow
11. Fraud Evidence Vault
12. Trust & Safety Intelligence Layer
13. Fraud Analytics
14. Fraud Appeals
15. Fraud-Aware Search Controls

and serves as the official trust, safety, fraud prevention, and risk management framework for CampusStay Zambia.
