# CampusStay Zambia Payment & Escrow Design

Version: 1.0

Status: Financial Operations Freeze

Document Type: Payment & Escrow Design

---

# Purpose

This document defines the complete payment, reservation deposit, escrow, refund, dispute resolution, revenue recognition, and financial control framework for CampusStay Zambia.

This document serves as the authoritative reference for:

* Reservation Deposits
* Escrow Management
* Mobile Money Integration
* Refund Management
* Dispute Resolution
* Revenue Recognition
* Financial Reporting
* Finance Operations

---

# Core Principles

## Principle 1: Trust First

CampusStay acts as a trusted intermediary between students and landlords.

---

## Principle 2: Funds Protection

Reservation deposits must be protected until accommodation is successfully secured.

---

## Principle 3: Fairness

Students should not be penalized for landlord failures.

Landlords should not lose opportunities because of unserious reservations.

---

## Principle 4: Revenue Recognition

CampusStay only recognizes revenue after a successful reservation lifecycle.

---

# Supported Payment Methods

Version 1 supports:

```text
MTN_MONEY

AIRTEL_MONEY

ZAMTEL_KWACHA
```

---

# Future Payment Methods

Planned support:

```text
Visa

Mastercard

Bank Transfer

Corporate Accounts
```

---

# Reservation Lifecycle

---

## Step 1

Student submits reservation request.

Status:

```text
PENDING
```

---

## Step 2

Landlord reviews requests.

Status:

```text
SHORTLISTED
```

---

## Step 3

Landlord selects ONE student.

Status:

```text
OFFERED
```

---

Only one active offer may exist per Property Unit.

---

## Step 4

Student pays reservation deposit.

Status:

```text
RESERVED
```

---

Property Unit immediately becomes:

```text
RESERVED
```

and is removed from active availability.

---

## Step 5

Move-In Process

Student occupies accommodation.

---

## Step 6

Move-In Confirmation

Student and landlord confirm occupancy.

---

## Step 7

Escrow Release

Funds released according to escrow rules.

---

## Step 8

Reservation Completed

Status:

```text
COMPLETED
```

---

# Reservation Offer Rules

Only one reservation offer may exist per unit at any time.

---

If offer expires:

```text
Offer Expired
↓
Next Student May Be Offered
```

---

# Reservation Expiry

Offer validity:

```text
24 Hours
```

Default.

Admin configurable.

---

If deposit not paid:

```text
Offer Expires
```

---

Property returns to:

```text
AVAILABLE
```

---

# Reservation Limits

To prevent abuse:

---

## Active Requests

Maximum:

```text
2
```

active reservation requests per student.

---

## Reserved Units

Maximum:

```text
1
```

reserved accommodation at a time.

---

If student successfully reserves:

```text
Room A
```

all other active requests are automatically cancelled.

---

# Reservation Deposit Design

---

# Deposit Calculation

Reservation deposits are calculated from:

```text
Total Move-In Cost
```

not monthly rent alone.

---

Formula

```text
Monthly Rent
×
Advance Months Required
```

---

Example

Rent:

```text
K1,000
```

Advance Required:

```text
2 Months
```

Move-In Cost:

```text
K2,000
```

---

Deposit:

```text
40%
```

---

Amount:

```text
K800
```

---

# Deposit Configuration

Configured through Admin Settings.

Example:

```text
reservation_deposit_percentage = 40

reservation_deposit_minimum = K100

reservation_deposit_maximum = K1500
```

---

# Escrow Management

---

# Escrow Ownership

While held:

Funds belong to neither:

```text
Student

Landlord
```

---

Funds remain under:

```text
CampusStay Escrow
```

until resolution.

---

# Escrow States

```text
HELD

RELEASED

REFUNDED

DISPUTED
```

---

# Escrow Release Conditions

Funds released when:

```text
Student Confirms Move-In

AND

Landlord Confirms Move-In
```

---

# Escrow Escalation

If one party fails to respond:

```text
48 Hours
```

after confirmation request:

```text
Admin Alert Generated
```

---

Admin reviews case.

---

# Student Cancellation Rules

---

## Before Deposit Payment

No charge.

Student may cancel freely.

---

## After Deposit Payment

Securing Fee applies.

Remaining amount refunded.

---

# Securing Fee

Purpose:

```text
Prevent Fake Reservations

Compensate Opportunity Loss
```

---

Configuration Example

```text
securing_fee_percentage = 10

securing_fee_maximum = K150
```

---

Examples

Deposit:

```text
K600
```

Deduction:

```text
K60
```

Refund:

```text
K540
```

---

Deposit:

```text
K1,500
```

Deduction:

```text
K150
```

Refund:

```text
K1,350
```

---

Deposit:

```text
K3,000
```

10% = K300

Maximum Cap:

```text
K150
```

Actual deduction:

```text
K150
```

---

# Landlord Cancellation Rules

If landlord cancels after deposit payment:

Student receives:

```text
100% Refund
```

---

No securing fee deducted.

---

Future:

Landlord trust score reduced.

---

# Admin Cancellation Rules

Reasons:

```text
Fraud

Verification Failure

Safety Issues

Policy Violations
```

---

Student receives:

```text
100% Refund
```

---

# Dispute Management

Students may raise disputes.

---

Examples

```text
Property Unavailable

Misleading Photos

Wrong Pricing

Unsafe Conditions

Landlord Unresponsive
```

---

Dispute Flow

```text
Open Dispute
↓
Escrow Frozen
↓
Admin Review
↓
Resolution
```

---

Possible Outcomes

```text
Full Refund

Partial Refund

Escrow Release

Manual Settlement
```

---

# Failed Move-In Protection

Student visits property.

---

If conditions differ significantly:

Student may:

```text
Reject Move-In
```

and create dispute.

---

Escrow remains frozen.

---

Admin investigates.

---

# Mobile Money Transaction Charges

CampusStay does not absorb provider charges.

---

Displayed to users as:

```text
Reservation Deposit

Provider Transaction Charge

Total Payable
```

---

Example

```text
Reservation Deposit = K400

Provider Charge = K5

Total = K405
```

---

# Revenue Sources

---

## Student Subscription

Access to landlord contact details.

---

## Property Verification

Inspection services.

---

## Professional Photography

Property media services.

---

## Featured Listings

Premium visibility.

---

## Priority Listings

Search ranking boost.

---

## Securing Fee

Only retained when student cancels after deposit payment.

---

# Revenue Recognition Rules

Revenue is NOT recognized when:

```text
Reservation Created

Deposit Paid

Escrow Held
```

---

Revenue is recognized when:

```text
Reservation Completed

Move-In Confirmed

Escrow Resolved
```

---

# Revenue Events

Tracked separately.

Examples:

```text
SUBSCRIPTION

VERIFICATION_SERVICE

PHOTOGRAPHY_SERVICE

FEATURED_LISTING

PRIORITY_LISTING

SECURING_FEE
```

---

# Escrow Ledger

All financial activity recorded.

---

Examples

```text
Deposit Received

Deposit Refunded

Escrow Released

Dispute Adjustment

Manual Refund
```

---

Ledger entries are immutable.

---

# Daily Reconciliation

Performed automatically.

---

Compare:

```text
Provider Transactions

vs

CampusStay Records
```

---

Mismatch:

```text
Finance Alert
```

generated.

---

# Financial Audit Trail

Recorded Information

```text
User

Reservation

Amount

Action

Timestamp

Administrator
```

---

# Admin Financial Controls

Configurable Settings

```text
reservation_deposit_percentage

reservation_deposit_minimum

reservation_deposit_maximum

securing_fee_percentage

securing_fee_maximum

reservation_offer_expiry_hours

move_in_confirmation_timeout_hours
```

---

# Outcome

This Payment & Escrow Design establishes:

1. Reservation Deposit Rules
2. Reservation Offer Rules
3. Escrow Management
4. Escrow Release Conditions
5. Student Cancellation Rules
6. Landlord Cancellation Rules
7. Dispute Resolution
8. Mobile Money Integration Rules
9. Revenue Recognition
10. Financial Audit Trails
11. Escrow Ledger Controls
12. Reconciliation Processes

and serves as the official financial operations blueprint for CampusStay Zambia Version 1.
