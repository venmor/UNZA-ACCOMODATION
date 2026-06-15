# Landlord Mission Flows

Version: 1.0

Status: Frozen

Document Type: Landlord Behavioral Architecture

Parent Document:

```text
user-flow-catalog-overview.md
```

---

# Purpose

This document defines the complete landlord mission architecture for CampusStay.

It describes how landlords move through the accommodation supply lifecycle from property onboarding through verification, publishing, reservation management, occupancy management, revenue generation, portfolio optimization, and portfolio growth.

The objective is not to define property management screens.

The objective is to define landlord success.

This document serves as the authoritative specification for landlord workflows, operational automation, performance measurement, portfolio intelligence, and future AI-assisted landlord experiences.

---

# Core Landlord Philosophy

CampusStay is not helping landlords list properties.

CampusStay is helping landlords achieve predictable occupancy.

Listings are not the mission.

Occupancy is the mission.

Revenue is the outcome.

Every landlord flow should optimize for:

- Occupancy confidence
- Revenue confidence
- Trust confidence
- Reservation quality
- Tenant quality
- Portfolio performance
- Long-term growth

---

# Landlord Lifecycle Model

The landlord journey is modeled as a progression of supply missions.

```text
Property Creation
↓
Verification
↓
Publishing
↓
Discovery
↓
Reservation Pipeline
↓
Occupancy
↓
Revenue Collection
↓
Portfolio Optimization
↓
Portfolio Growth
```

Each stage represents a complete business mission.

---

# Landlord State Architecture

A landlord may exist in multiple states throughout their lifecycle.

## Prospect Landlord

Not yet supplying accommodation.

Examples:

- New property owner
- New investor
- First-time landlord

---

## Onboarding Landlord

Currently creating inventory.

Characteristics:

- Adding properties
- Completing verification
- Building initial portfolio

---

## Active Publisher

Inventory is live.

Characteristics:

- Receiving discovery traffic
- Monitoring demand
- Managing availability

---

## Occupancy Manager

Actively managing reservations and occupancy.

Characteristics:

- Reviewing requests
- Coordinating move-ins
- Monitoring occupancy

---

## Revenue Operator

Focused on financial performance.

Characteristics:

- Monitoring earnings
- Tracking escrow releases
- Reviewing revenue performance

---

## Portfolio Optimizer

Focused on performance improvement.

Characteristics:

- Improving occupancy
- Improving conversion
- Improving retention

---

## Portfolio Growth Operator

Focused on expansion.

Characteristics:

- Adding inventory
- Entering new areas
- Scaling operations

---

# Property Creation Flow

## Mission

Create accommodation inventory.

---

## Actors

- Landlord
- Platform

---

## Trigger

Decision To Supply Accommodation

---

## Flow

```text
Create Property
↓
Add Details
↓
Add Evidence
↓
Complete Listing
↓
Submit For Verification
```

---

## System Actions

Platform should:

- Validate completeness
- Detect missing information
- Assess listing quality
- Guide onboarding

---

## Listing Requirements

### Property Information

- Property type
- Capacity
- Pricing
- Availability

---

### Property Evidence

- Photos
- Amenities
- Room information
- Occupancy details

---

### Location Information

- Area
- Accessibility
- Distance indicators

---

## Failure Paths

- Incomplete information
- Missing evidence
- Invalid data

---

## Recovery Paths

- Guided completion
- Missing field alerts
- Draft saving

---

## Outcome

Verification Ready Property

---

# Property Verification Flow

## Mission

Establish trust in accommodation inventory.

---

## Actors

- Landlord
- Platform
- Operations

---

## Trigger

Verification Submission

---

## Flow

```text
Verification Submitted
↓
Review
↓
Validation
↓
Decision
↓
Outcome
```

---

## Verification Dimensions

### Identity Verification

Can the landlord be trusted?

---

### Property Verification

Can the property be trusted?

---

### Ownership Verification

Can the accommodation be legitimately supplied?

---

### Safety Verification

Can students safely occupy the accommodation?

---

## Verification Outcomes

### Approved

Property becomes publishable.

---

### Revision Required

Additional evidence required.

---

### Escalated

Operations review required.

---

### Rejected

Verification failed.

---

## Notifications

Examples:

- Verification started
- Verification approved
- Additional evidence required

---

## Failure Paths

- Missing documentation
- Verification inconsistencies
- Trust concerns

---

## Recovery Paths

- Resubmission
- Evidence updates
- Support intervention

---

## Outcome

Trusted Property

---

# Publishing Flow

## Mission

Make accommodation discoverable.

---

## Actors

- Landlord
- Platform

---

## Trigger

Verification Approved

---

## Flow

```text
Approved Property
↓
Publish
↓
Index
↓
Discovery Enabled
```

---

## System Actions

Platform should:

- Index listing
- Enable recommendations
- Enable search visibility
- Enable trust indicators

---

## Notifications

Examples:

- Listing published
- Listing discoverable
- Discovery performance available

---

## Failure Paths

- Publishing errors
- Missing requirements
- Policy violations

---

## Recovery Paths

- Validation review
- Guided correction

---

## Outcome

Live Inventory

---

# Discovery Performance Flow

## Mission

Monitor accommodation demand.

---

## Actors

- Landlord
- Platform

---

## Trigger

Property Published

---

## Flow

```text
Inventory Live
↓
Discovery Activity
↓
Interest Signals
↓
Demand Analysis
```

---

## Performance Signals

### Property Views

Demand visibility.

---

### Saves

Interest strength.

---

### Shortlists

Decision consideration.

---

### Reservation Intent

Conversion readiness.

---

## System Actions

Platform should surface:

- Demand trends
- Discovery performance
- Inventory visibility
- Improvement opportunities

---

## Outcome

Demand Visibility

---

# Reservation Management Flow

## Mission

Manage reservation demand.

---

## Actors

- Landlord
- Tenant
- Platform

---

## Trigger

Reservation Request Submitted

---

## Flow

```text
Reservation Received
↓
Review
↓
Evaluation
↓
Decision
↓
Response
```

---

## Evaluation Criteria

### Availability

Can occupancy be accommodated?

---

### Reservation Validity

Is the request genuine?

---

### Tenant Confidence

Can the reservation proceed safely?

---

### Operational Fit

Does the reservation align with occupancy goals?

---

## Outcome

Reservation Decision

---

# Reservation Decision Flow

## Mission

Convert reservation demand into occupancy.

---

## Actors

- Landlord
- Platform
- Tenant

---

## Trigger

Reservation Evaluation Completed

---

## Flow

```text
Review Complete
↓
Approve
or
Reject
↓
Notify Tenant
```

---

## Approval Outcome

Reservation proceeds to escrow.

---

## Rejection Outcome

Reservation terminated.

---

## System Actions

Platform should:

- Update reservation state
- Notify tenant
- Update occupancy pipeline
- Track conversion metrics

---

## Notifications

Examples:

- Reservation approved
- Reservation declined
- Reservation expired

---

## Outcome

Occupancy Pipeline Updated


# Landlord Mission Flows

Version: 1.0

Status: Frozen

Document Type: Landlord Behavioral Architecture

Parent Document:

```text
user-flow-catalog-overview.md
```

---

# Occupancy Pipeline Flow

## Mission

Convert approved reservations into successful occupancy.

---

## Actors

- Landlord
- Tenant
- Platform

---

## Trigger

Reservation Approved

---

## Flow

```text
Reservation Approved
↓
Escrow Initiated
↓
Move-In Scheduled
↓
Occupancy Confirmed
↓
Occupancy Activated
```

---

## Pipeline Stages

### Stage 1

Approved Reservation

---

### Stage 2

Escrow Pending

---

### Stage 3

Escrow Protected

---

### Stage 4

Move-In Pending

---

### Stage 5

Occupancy Active

---

## System Actions

Platform should:

- Track pipeline progression
- Surface bottlenecks
- Highlight delays
- Predict occupancy outcomes

---

## Failure Paths

- Escrow failure
- Tenant withdrawal
- Scheduling conflicts
- Occupancy disputes

---

## Recovery Paths

- Alternative occupancy opportunities
- Reservation replacement
- Escalation workflows

---

## Outcome

Active Occupancy

---

# Move-In Coordination Flow

## Mission

Coordinate successful tenant arrival.

---

## Actors

- Landlord
- Tenant
- Platform

---

## Trigger

Escrow Activated

---

## Flow

```text
Move-In Scheduled
↓
Preparation
↓
Arrival
↓
Verification
↓
Occupancy Activation
```

---

## Landlord Responsibilities

### Accommodation Readiness

Property prepared.

---

### Access Readiness

Access instructions prepared.

---

### Communication Readiness

Tenant expectations aligned.

---

## System Actions

Platform should:

- Monitor readiness
- Surface missing requirements
- Coordinate reminders

---

## Notifications

Examples:

- Move-in approaching
- Preparation incomplete
- Occupancy verification required

---

## Outcome

Successful Move-In

---

# Revenue Collection Flow

## Mission

Convert occupancy into protected revenue.

---

## Actors

- Landlord
- Tenant
- Platform
- Escrow System

---

## Trigger

Occupancy Confirmed

---

## Flow

```text
Occupancy Confirmed
↓
Escrow Review
↓
Release Conditions Met
↓
Funds Released
↓
Revenue Recorded
```

---

## Revenue States

### Pending Revenue

Funds protected.

---

### Protected Revenue

Escrow active.

---

### Releasable Revenue

Release conditions satisfied.

---

### Settled Revenue

Revenue transferred.

---

## System Actions

Platform should:

- Track escrow status
- Track revenue pipeline
- Surface payment visibility
- Monitor anomalies

---

## Failure Paths

- Disputes
- Escrow holds
- Verification conflicts

---

## Recovery Paths

- Investigation
- Escalation
- Manual review

---

## Outcome

Revenue Secured

---

# Occupancy Management Flow

## Mission

Maintain healthy occupancy.

---

## Actors

- Landlord
- Tenant
- Platform

---

## Trigger

Occupancy Activated

---

## Flow

```text
Occupancy Active
↓
Communication
↓
Support
↓
Issue Resolution
↓
Occupancy Continuation
```

---

## Occupancy Objectives

### Stability

Maintain occupancy continuity.

---

### Satisfaction

Reduce tenant friction.

---

### Retention

Increase renewal probability.

---

### Trust

Maintain confidence.

---

## System Actions

Platform should:

- Surface occupancy health
- Surface risk indicators
- Surface support requests

---

## Outcome

Healthy Occupancy

---

# Tenant Relationship Flow

## Mission

Maintain long-term tenant trust.

---

## Actors

- Landlord
- Tenant

---

## Trigger

Occupancy Active

---

## Flow

```text
Occupancy
↓
Communication
↓
Issue Handling
↓
Trust Building
↓
Retention
```

---

## Relationship Objectives

### Responsiveness

Respond quickly.

---

### Reliability

Deliver consistent experiences.

---

### Transparency

Communicate clearly.

---

### Professionalism

Maintain operational quality.

---

## Outcome

Tenant Confidence

---

# Portfolio Performance Flow

## Mission

Understand accommodation performance.

---

## Actors

- Landlord
- Platform

---

## Trigger

Active Portfolio

---

## Flow

```text
Portfolio Activity
↓
Performance Measurement
↓
Insight Generation
↓
Optimization
```

---

## Performance Categories

### Occupancy Performance

Occupancy utilization.

---

### Discovery Performance

Inventory visibility.

---

### Conversion Performance

Reservation success.

---

### Revenue Performance

Financial outcomes.

---

### Trust Performance

Verification and reputation outcomes.

---

## System Actions

Platform should surface:

- Occupancy trends
- Revenue trends
- Property rankings
- Performance anomalies

---

## Outcome

Portfolio Intelligence

---

# Portfolio Growth Flow

## Mission

Expand accommodation supply.

---

## Actors

- Landlord
- Platform

---

## Trigger

Growth Opportunity Identified

---

## Flow

```text
Growth Opportunity
↓
Inventory Expansion
↓
Verification
↓
Publishing
↓
Portfolio Growth
```

---

## Growth Types

### Additional Rooms

Expand existing inventory.

---

### Additional Properties

Expand portfolio.

---

### Additional Areas

Expand geography.

---

### Additional Campuses

Expand market coverage.

---

## System Actions

Platform should:

- Surface growth opportunities
- Recommend expansion areas
- Identify unmet demand

---

## Outcome

Portfolio Expansion

---

# Landlord Mission State Persistence

CampusStay should preserve landlord progress.

---

## Level 1

Screen State

Examples:

- Current view
- Active filters
- Selected property

---

## Level 2

Workspace State

Examples:

- Occupancy workspace
- Revenue workspace
- Portfolio workspace

---

## Level 3

Mission State

Examples:

- Active verification
- Reservation reviews
- Occupancy coordination

---

## Level 4

Decision State

Examples:

- Approval decisions
- Pricing decisions
- Growth decisions

---

# Continue Previous Mission Pattern

The platform should actively restore unfinished work.

Examples:

```text
Continue Verification
Continue Reservation Review
Continue Occupancy Coordination
Continue Revenue Review
Continue Portfolio Optimization
```

---

# Landlord Metrics

## Inventory Metrics

- Total inventory
- Verified inventory
- Published inventory

---

## Discovery Metrics

- Property views
- Saves
- Shortlists

---

## Reservation Metrics

- Reservation volume
- Approval rate
- Conversion rate

---

## Occupancy Metrics

- Occupancy rate
- Move-in success rate
- Retention rate

---

## Revenue Metrics

- Revenue generated
- Revenue protected
- Revenue released

---

## Trust Metrics

- Verification success rate
- Dispute rate
- Trust score performance

---

## Growth Metrics

- Portfolio growth rate
- Inventory growth rate
- Geographic expansion rate

---

# Future Expansion Rules

The landlord architecture must support:

- Individual landlords
- Property managers
- Student housing providers
- Hostels
- Lodges
- Apartment operators
- Multi-campus portfolios
- Multi-city portfolios

without redesigning behavioral foundations.

---

# Landlord Behavioral Principles

## Principle 1

Occupancy is the mission.

---

## Principle 2

Revenue is the outcome.

---

## Principle 3

Trust drives conversion.

---

## Principle 4

Visibility drives demand.

---

## Principle 5

Context should never be lost.

---

## Principle 6

Failures should be recoverable.

---

## Principle 7

Portfolio intelligence should guide growth.

---

## Principle 8

The platform should optimize successful occupancy rather than lead generation.

---

# Outcome

The Landlord Mission Architecture defines the complete accommodation supply lifecycle for CampusStay.

It establishes the behavioral foundation for property onboarding, verification, publishing, reservation management, occupancy operations, revenue generation, portfolio optimization, and portfolio growth.

All landlord-facing workflows, automation systems, AI assistants, operational tooling, intelligence systems, and future platform capabilities should align with this mission architecture.