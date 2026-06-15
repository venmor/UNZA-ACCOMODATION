# Escrow Flows

Version: 1.0

Status: Frozen

Document Type: Financial Trust Architecture

Parent Documents:

```text
trust-flows.md
operations-mission-flows.md
tenant-mission-flows.md
landlord-mission-flows.md
```

---

# Purpose

This document defines the Escrow Architecture of CampusStay.

Escrow is not a payment feature.

Escrow is not a wallet.

Escrow is not a banking system.

Escrow is the financial trust infrastructure that protects accommodation transactions and enables confident commitments between tenants and landlords.

This document establishes how money protection, transaction confidence, release conditions, dispute holds, and financial trust are managed throughout the accommodation lifecycle.

---

# Escrow Philosophy

Accommodation decisions involve significant financial risk.

Students often pay before:

- Seeing the room physically
- Meeting the landlord
- Moving into accommodation
- Confirming the promised outcome

Without protection, uncertainty increases.

Escrow exists to transform:

```text
Payment Risk
↓
Financial Protection
↓
Decision Confidence
↓
Successful Occupancy
```

---

# Escrow Mission

The mission of CampusStay Escrow is:

```text
Protect money until confidence is validated.
```

Escrow should ensure:

```text
Money should not move simply because payment occurred.

Money should move because accommodation outcomes are validated.
```

---

# Relationship To Trust Architecture

Escrow inherits directly from:

```text
Trust Architecture
```

Trust progression becomes:

```text
Property Trust
↓
Reservation Trust
↓
Escrow Trust
↓
Occupancy Trust
↓
Platform Trust
```

Escrow therefore acts as the bridge between:

```text
Commitment
↓
Payment
↓
Move-In
↓
Outcome
```

---

# Escrow Lifecycle

All escrow transactions should follow the same lifecycle.

```text
Reservation Approved
↓
Escrow Created
↓
Funds Protected
↓
Move-In Validation
↓
Release Eligibility
↓
Escrow Release
↓
Outcome Confirmation
```

Alternative paths may include:

```text
Escrow Hold
```

or

```text
Escrow Refund
```

or

```text
Escrow Investigation
```

---

# Escrow State Architecture

Every escrow transaction should exist in a defined state.

---

## Created

Escrow record exists.

Funds not yet received.

---

## Funded

Funds received.

Protection begins.

---

## Protected

Funds secured.

Awaiting occupancy validation.

---

## Pending Validation

Move-in validation required.

Release not yet allowed.

---

## Eligible For Release

Release conditions satisfied.

---

## Released

Funds transferred.

Transaction complete.

---

## Hold

Potential issue detected.

Release paused.

---

## Investigation

Operations reviewing transaction.

---

## Refunded

Funds returned.

Escrow closed.

---

## Closed

Final state reached.

No further actions required.

---

# Escrow Creation Flow

## Mission

Initiate financial protection.

---

## Actors

- Tenant
- Platform
- Escrow System

---

## Trigger

Reservation Approved

---

## Flow

```text
Reservation Approved
↓
Escrow Created
↓
Transaction Initialized
↓
Protection Activated
```

---

## User Questions

The system should answer:

```text
Has protection started?
What happens next?
How is my money protected?
```

---

## System Responsibilities

Platform should:

- Create escrow record
- Generate transaction audit trail
- Activate protection rules
- Notify participants

---

## Outcome

Protected Transaction Created

---

# Escrow Funding Flow

## Mission

Secure funds within escrow protection.

---

## Actors

- Tenant
- Platform
- Escrow System

---

## Trigger

Payment Submitted

---

## Flow

```text
Payment Initiated
↓
Funds Received
↓
Escrow Funded
↓
Protection Confirmed
```

---

## Funding Questions

Users should understand:

```text
Was payment received?
Is money protected?
What happens before release?
```

---

## Funding Validation

Platform should verify:

### Transaction Integrity

Payment successfully received.

---

### Escrow Association

Funds linked to correct reservation.

---

### Audit Trail

Funding recorded permanently.

---

## Outcome

Funds Protected

---

# Escrow Monitoring Flow

## Mission

Continuously monitor transaction safety.

---

## Actors

- Escrow System
- Operations
- Platform

---

## Trigger

Active Escrow Exists

---

## Flow

```text
Escrow Active
↓
Continuous Monitoring
↓
Risk Detection
↓
Assessment
↓
Decision
```

---

## Monitoring Objectives

Detect:

### Transaction Anomalies

Unexpected behavior.

---

### Reservation Changes

Changes affecting transaction validity.

---

### Occupancy Risks

Potential move-in problems.

---

### Trust Risks

Potential fraud indicators.

---

### Operational Risks

Marketplace intervention requirements.

---

## Monitoring Outcomes

### Continue Protection

No concerns identified.

---

### Escrow Hold

Potential concern identified.

---

### Escrow Investigation

Manual review required.

---

## Outcome

Protected Transaction Oversight

---

# Escrow Hold Flow

## Mission

Prevent unsafe release.

---

## Actors

- Escrow System
- Operations
- Tenant
- Landlord

---

## Trigger

Risk Detected

or

Dispute Opened

or

Occupancy Issue Reported

---

## Flow

```text
Risk Detected
↓
Escrow Hold Applied
↓
Investigation
↓
Resolution
↓
Release Or Refund
```

---

## Hold Objectives

Protect:

- Tenant funds
- Landlord interests
- Marketplace trust
- Transaction integrity

---

## Hold Categories

### Verification Hold

Identity concerns.

---

### Occupancy Hold

Move-in concerns.

---

### Dispute Hold

Conflict exists.

---

### Fraud Hold

Trust risk detected.

---

### Administrative Hold

Operations intervention required.

---

## Outcome

Protected Funds Retained

---

# Escrow Release Philosophy

Escrow release should occur because:

```text
Accommodation outcome validated.
```

Not because:

```text
Time passed.
```

Not because:

```text
Payment completed.
```

Release should always follow confidence validation.

---

# Part 1 Outcome

Part 1 establishes the foundational escrow architecture of CampusStay.

It defines:

- Escrow philosophy
- Escrow mission
- Escrow lifecycle
- Escrow state architecture
- Escrow creation
- Escrow funding
- Escrow monitoring
- Escrow hold systems

These systems collectively ensure that accommodation payments remain protected until trust and occupancy outcomes have been sufficiently validated.