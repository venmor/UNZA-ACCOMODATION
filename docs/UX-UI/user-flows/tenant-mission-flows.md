# Tenant Mission Flows

Version: 1.0

Status: Frozen

Document Type: Tenant Behavioral Architecture

Parent Document:

```text
user-flow-catalog-overview.md
```

---

# Purpose

This document defines the complete tenant mission architecture for CampusStay.

It describes how tenants move through the housing lifecycle from initial accommodation need through discovery, evaluation, reservation, occupancy, renewal, relocation, and long-term platform engagement.

The objective is not to define screens.

The objective is to define tenant behavior.

This document serves as the authoritative specification for all tenant-related workflows, automation, notifications, orchestration systems, and future AI-assisted experiences.

---

# Core Tenant Philosophy

CampusStay is not helping students browse accommodation.

CampusStay is helping students successfully secure housing.

Browsing is not the mission.

Housing is the mission.

Every tenant flow should optimize for:

- Reduced uncertainty
- Faster decision making
- Increased trust
- Lower risk
- Higher confidence
- Successful occupancy

---

# Tenant Lifecycle Model

The tenant journey is modeled as a progression of missions.

```text
Housing Need
↓
Discovery
↓
Evaluation
↓
Decision
↓
Reservation
↓
Escrow
↓
Move-In
↓
Occupancy
↓
Support
↓
Renewal / Relocation
```

Each stage represents a complete mission.

---

# Tenant State Architecture

A tenant may exist in multiple states throughout their lifecycle.

## Prospect

Not yet actively searching.

Examples:

- Newly admitted student
- Future student
- Returning student planning ahead

---

## Active Searcher

Currently looking for accommodation.

Characteristics:

- Exploring properties
- Comparing options
- Building confidence

---

## Evaluating

Actively assessing shortlisted properties.

Characteristics:

- Comparing alternatives
- Reviewing trust indicators
- Assessing affordability

---

## Reserving

Attempting to secure accommodation.

Characteristics:

- Submitting requests
- Completing requirements
- Awaiting decisions

---

## Pending Occupancy

Accommodation secured.

Move-in not yet completed.

---

## Active Occupant

Currently residing in accommodation.

---

## Renewal Candidate

Occupancy approaching completion.

---

## Relocation Candidate

Preparing to move elsewhere.

---

# Accommodation Discovery Flow

## Mission

Discover viable accommodation options.

---

## Actors

- Tenant
- Platform

---

## Trigger

Housing Need Identified

Examples:

- New semester
- Admission received
- Existing lease ending
- Relocation required

---

## Flow

```text
Housing Need
↓
Discover Properties
↓
Explore Results
↓
Save Candidates
↓
Build Shortlist
```

---

## System Actions

Platform should:

- Generate recommendations
- Surface trusted properties
- Highlight verified listings
- Rank relevant results
- Personalize suggestions

---

## Notifications

Examples:

- New matching property
- Availability alert
- New verified listing

---

## Failure Paths

- No suitable properties
- Insufficient inventory
- Poor search results

---

## Recovery Paths

- Expanded search radius
- Alternative recommendations
- Waitlist opportunities

---

## Outcome

Candidate Properties Identified

---

# Property Exploration Flow

## Mission

Understand accommodation options.

---

## Actors

- Tenant
- Platform

---

## Trigger

Property Selected

---

## Flow

```text
Property Selected
↓
View Details
↓
Evaluate Trust
↓
Evaluate Location
↓
Evaluate Cost
↓
Save Or Dismiss
```

---

## System Actions

Platform should surface:

- Verification status
- Property confidence
- Area confidence
- Availability
- Pricing
- Trust signals

---

## Notifications

Examples:

- Availability changes
- Price changes
- New evidence added

---

## Failure Paths

- Insufficient information
- Missing verification
- Low confidence

---

## Recovery Paths

- Alternative recommendations
- Similar properties
- Human support

---

## Outcome

Property Understanding Achieved

---

# Accommodation Comparison Flow

## Mission

Select the best accommodation option.

---

## Actors

- Tenant
- Platform

---

## Trigger

Multiple Candidate Properties Available

---

## Flow

```text
Shortlist
↓
Compare
↓
Evaluate Tradeoffs
↓
Rank
↓
Select Candidate
```

---

## System Actions

Platform should compare:

- Price
- Distance
- Trust
- Amenities
- Occupancy suitability

---

## Notifications

Examples:

- Better alternative discovered
- Candidate becomes unavailable

---

## Failure Paths

- Analysis paralysis
- Too many options
- Unclear winner

---

## Recovery Paths

- Recommendation engine
- Confidence scoring
- Decision assistance

---

## Outcome

Preferred Accommodation Selected

---

# Property Evaluation Flow

## Mission

Determine whether a property should be trusted.

---

## Actors

- Tenant
- Platform
- Landlord

---

## Trigger

High Intent Interest

---

## Flow

```text
Property Review
↓
Trust Review
↓
Verification Review
↓
Risk Assessment
↓
Decision Confidence
```

---

## Evaluation Dimensions

### Identity Confidence

Can the landlord be trusted?

---

### Property Confidence

Can the accommodation be trusted?

---

### Area Confidence

Can the surrounding area be trusted?

---

### Availability Confidence

Is the property genuinely available?

---

### Transaction Confidence

Can the reservation process be trusted?

---

## Outcome

Reservation Readiness

---

# Reservation Request Flow

## Mission

Secure accommodation.

---

## Actors

- Tenant
- Platform
- Landlord

---

## Trigger

Property Selected

---

## Flow

```text
Property Selected
↓
Submit Reservation
↓
Availability Validation
↓
Request Created
↓
Await Decision
```

---

## System Actions

Platform should:

- Validate availability
- Create reservation record
- Notify landlord
- Start reservation workflow

---

## Notifications

Examples:

- Reservation submitted
- Reservation under review

---

## Failure Paths

- Availability conflict
- Reservation rejected
- Listing withdrawn

---

## Recovery Paths

- Alternative property recommendations
- Waitlist options
- Similar inventory suggestions

---

## Outcome

Reservation Pending


# Tenant Mission Flows

Version: 1.0

Status: Frozen

Document Type: Tenant Behavioral Architecture

Parent Document:

```text
user-flow-catalog-overview.md
```

---

# Reservation Approval Flow

## Mission

Determine reservation outcome.

---

## Actors

- Tenant
- Platform
- Landlord

---

## Trigger

Reservation Request Submitted

---

## Flow

```text
Reservation Submitted
↓
Landlord Review
↓
Decision
↓
Outcome Notification
```

---

## Decision Outcomes

### Approved

Reservation proceeds to escrow.

---

### Rejected

Reservation terminated.

---

### Expired

No response within required period.

---

## System Actions

Platform should:

- Track review status
- Remind landlords
- Escalate stale requests
- Notify tenants

---

## Notifications

Examples:

- Reservation approved
- Reservation rejected
- Reservation expired

---

## Failure Paths

- Delayed response
- Conflicting inventory
- Landlord inactivity

---

## Recovery Paths

- Alternative recommendations
- Waitlist options
- Re-submission pathways

---

## Outcome

Reservation Decision Issued

---

# Escrow Initiation Flow

## Mission

Protect both parties before occupancy.

---

## Actors

- Tenant
- Platform
- Payment Provider
- Landlord

---

## Trigger

Reservation Approved

---

## Flow

```text
Reservation Approved
↓
Escrow Session Created
↓
Deposit Requested
↓
Payment Submitted
↓
Funds Secured
```

---

## System Actions

Platform should:

- Create escrow record
- Validate transaction
- Confirm fund protection
- Update reservation state

---

## Notifications

Examples:

- Escrow ready
- Payment received
- Escrow active

---

## Failure Paths

- Payment failure
- Deposit timeout
- Payment verification issues

---

## Recovery Paths

- Retry payment
- Alternative payment methods
- Support escalation

---

## Outcome

Protected Reservation

---

# Move-In Preparation Flow

## Mission

Prepare tenant for occupancy.

---

## Actors

- Tenant
- Landlord
- Platform

---

## Trigger

Escrow Activated

---

## Flow

```text
Protected Reservation
↓
Move-In Preparation
↓
Requirements Review
↓
Move-In Readiness
```

---

## Preparation Tasks

### Tenant

- Confirm move-in date
- Review requirements
- Verify contact information

---

### Landlord

- Prepare accommodation
- Confirm availability
- Prepare handover

---

### Platform

- Track readiness
- Surface missing tasks
- Monitor completion

---

## Notifications

Examples:

- Move-in approaching
- Preparation incomplete
- Handover scheduled

---

## Outcome

Move-In Ready

---

# Move-In Verification Flow

## Mission

Confirm successful occupancy.

---

## Actors

- Tenant
- Landlord
- Platform
- Operations

---

## Trigger

Move-In Event

---

## Flow

```text
Move-In
↓
Occupancy Verification
↓
Confirmation
↓
Escrow Review
```

---

## Verification Signals

### Tenant Confirmation

Tenant acknowledges access.

---

### Landlord Confirmation

Landlord confirms occupancy.

---

### Platform Verification

Platform validates consistency.

---

## Failure Paths

- Occupancy dispute
- Access issues
- Fraud concerns

---

## Recovery Paths

- Escrow hold
- Investigation
- Support intervention

---

## Outcome

Occupancy Confirmed

---

# Occupancy Activation Flow

## Mission

Transition tenant into active occupancy.

---

## Actors

- Tenant
- Platform

---

## Trigger

Move-In Verified

---

## Flow

```text
Occupancy Confirmed
↓
Tenant Activated
↓
Occupancy Workspace Enabled
```

---

## New Capabilities

Tenant gains access to:

- Active reservation information
- Occupancy support
- Maintenance requests
- Communication tools
- Renewal planning

---

## Outcome

Active Occupant

---

# Occupancy Management Flow

## Mission

Support successful living experience.

---

## Actors

- Tenant
- Landlord
- Platform

---

## Trigger

Occupancy Activated

---

## Flow

```text
Active Occupancy
↓
Support
↓
Communication
↓
Issue Resolution
↓
Occupancy Continuation
```

---

## Major Activities

### Communication

Tenant ↔ Landlord

---

### Support

Tenant ↔ Platform

---

### Resolution

Tenant ↔ Operations

---

## Outcome

Successful Occupancy

---

# Support Flow

## Mission

Resolve tenant issues.

---

## Actors

- Tenant
- Support
- Operations

---

## Trigger

Problem Encountered

---

## Flow

```text
Issue Identified
↓
Support Request
↓
Assessment
↓
Resolution
↓
Confirmation
```

---

## Support Categories

### Reservation Issues

---

### Payment Issues

---

### Verification Issues

---

### Occupancy Issues

---

### Safety Issues

---

## Escalation Conditions

- Fraud concerns
- Safety concerns
- Disputes
- Escrow conflicts

---

## Outcome

Issue Resolved

---

# Renewal Flow

## Mission

Maintain housing continuity.

---

## Actors

- Tenant
- Landlord
- Platform

---

## Trigger

Occupancy Nearing Completion

---

## Flow

```text
Renewal Window Opens
↓
Review Accommodation
↓
Renewal Decision
↓
Confirmation
```

---

## Decision Outcomes

### Renew

Continue occupancy.

---

### Relocate

Begin new search mission.

---

## Notifications

Examples:

- Renewal window opened
- Renewal expiring
- Occupancy ending

---

## Outcome

Housing Continuity

---

# Relocation Flow

## Mission

Transition tenant to new accommodation.

---

## Actors

- Tenant
- Platform

---

## Trigger

Relocation Required

---

## Flow

```text
Relocation Need
↓
Discovery
↓
Evaluation
↓
Reservation
↓
Move
```

---

## Special Rule

Existing history should inform recommendations.

The platform should leverage:

- Previous preferences
- Previous locations
- Previous budget
- Previous occupancy patterns

---

## Outcome

New Accommodation Secured

---

# Mission State Persistence

CampusStay should preserve tenant progress.

---

## State Preservation Levels

### Level 1

Screen State

Examples:

- Scroll position
- Open tab
- Current view

---

### Level 2

Workspace State

Examples:

- Filters
- Search parameters
- Saved comparisons

---

### Level 3

Mission State

Examples:

- Active reservation
- Escrow process
- Verification process

---

### Level 4

Decision State

Examples:

- Compared properties
- Trust assessments
- Cost evaluations

---

# Continue Previous Mission Pattern

The platform should actively encourage continuation.

Examples:

```text
Continue Reservation
Continue Comparison
Continue Verification
Continue Move-In Preparation
```

This becomes a platform-wide behavioral pattern.

---

# Tenant Flow Metrics

## Discovery Metrics

- Search success rate
- Shortlist creation rate
- Property exploration depth

---

## Decision Metrics

- Comparison completion rate
- Decision confidence rate
- Reservation intent rate

---

## Reservation Metrics

- Reservation completion rate
- Approval rate
- Escrow activation rate

---

## Occupancy Metrics

- Move-in success rate
- Occupancy activation rate
- Support incidence rate

---

## Retention Metrics

- Renewal rate
- Relocation success rate
- Returning tenant rate

---

# Future Expansion Rules

The tenant architecture must support:

- Multiple Universities
- Multiple Campuses
- Multiple Cities
- Multiple Accommodation Categories
- Group Accommodation
- International Students
- AI Assisted Housing Discovery

without redesigning the mission model.

---

# Tenant Behavioral Principles

## Principle 1

Housing is the mission.

---

## Principle 2

Trust reduces uncertainty.

---

## Principle 3

Confidence drives decisions.

---

## Principle 4

Context should never be lost.

---

## Principle 5

Failures must be recoverable.

---

## Principle 6

The platform should actively assist decisions.

---

## Principle 7

The platform should protect transactions.

---

## Principle 8

The platform should support successful occupancy rather than merely successful reservations.

---

# Outcome

The Tenant Mission Architecture defines the complete housing lifecycle for CampusStay.

It establishes the behavioral foundation for discovery, evaluation, reservation, escrow, occupancy, support, renewal, relocation, and long-term tenant engagement.

All tenant-facing workflows, notifications, automation systems, AI assistants, orchestration engines, and future product capabilities should align with this mission architecture.