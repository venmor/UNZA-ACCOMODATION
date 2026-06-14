# CampusStay Zambia Event Tracking Design

Version: 1.0

Status: Event Architecture Freeze

Document Type: Event Tracking Design

---

# Purpose

This document defines the event tracking architecture used by CampusStay Zambia.

An event represents a meaningful action performed by a user, staff member, system process, or external integration.

Event tracking serves as the foundation for:

* Analytics
* Reporting
* KPI Calculations
* Forecasting
* Recommendation Engines
* Audit Trails
* Operational Monitoring
* Fraud Detection
* Product Intelligence

All analytics systems must use event data defined in this document as the source of truth.

---

# Event Tracking Philosophy

CampusStay follows an event-driven analytics model.

All meaningful actions must be captured as events.

---

Example

Instead of storing only:

```text
Reservation Count = 200
```

the system records:

```text
Reservation Created

Reservation Offered

Reservation Accepted

Reservation Deposit Paid

Move-In Confirmed
```

Analytics are then calculated from those events.

---

# Event Tracking Objectives

The event system must support:

```text
Operational Analytics

Business Analytics

Executive Reporting

Forecasting

Auditing

Compliance

Fraud Detection

Growth Analysis
```

---

# Event Categories

CampusStay events are grouped into:

```text
User Events

Authentication Events

Property Events

Reservation Events

Payment Events

Escrow Events

Verification Events

Messaging Events

Support Events

Notification Events

Administration Events

System Events
```

---

# Event Structure

Every event must contain:

```text
eventId

eventName

eventCategory

eventVersion

occurredAt

userId

actorType

institutionId

campusId

entityId

entityType

metadata
```

---

# Standard Event Fields

## eventId

Unique event identifier.

---

## eventName

Human-readable event name.

Example:

```text
reservation.created
```

---

## eventCategory

Example:

```text
Reservation
```

---

## eventVersion

Allows future event schema evolution.

Example:

```text
v1
```

---

## occurredAt

UTC timestamp.

---

## userId

Actor responsible for event.

Nullable for system-generated events.

---

## actorType

Values:

```text
Student

Landlord

VerificationOfficer

SupportStaff

FinanceStaff

Administrator

System
```

---

## entityId

Object affected by event.

Examples:

```text
Reservation ID

Property ID

Payment ID
```

---

## entityType

Examples:

```text
Property

Reservation

Payment

Verification
```

---

## metadata

Flexible JSON object.

Stores event-specific details.

---

# Event Naming Convention

All events follow:

```text
domain.action
```

Examples:

```text
user.registered

property.created

reservation.offered

payment.completed

verification.approved
```

---

# User Events

Purpose:

Track user lifecycle activity.

---

## user.registered

Triggered when:

```text
User account created
```

---

## user.email_verified

Triggered when:

```text
Email verified
```

---

## user.phone_verified

Triggered when:

```text
Phone verified
```

---

## user.logged_in

Triggered when:

```text
User signs in
```

---

## user.logged_out

Triggered when:

```text
User signs out
```

---

## user.profile_updated

Triggered when:

```text
Profile edited
```

---

## user.account_suspended

Triggered when:

```text
Account suspended
```

---

# Authentication Events

## auth.failed_login

## auth.password_reset_requested

## auth.password_reset_completed

## auth.session_expired

## auth.two_factor_enabled

## auth.two_factor_disabled

---

# Property Events

Purpose:

Track property lifecycle.

---

## property.created

## property.updated

## property.submitted_for_review

## property.approved

## property.rejected

## property.published

## property.unpublished

## property.archived

---

# Property Unit Events

## property_unit.created

## property_unit.updated

## property_unit.deleted

## property_unit.availability_changed

## property_unit.reserved

## property_unit.released

## property_unit.marked_full

---

# Property Discovery Events

Purpose:

Measure demand.

---

## property.viewed

Triggered when:

```text
Student opens listing
```

---

## property.shared

Triggered when:

```text
Listing shared
```

---

## property.favorited

Triggered when:

```text
Listing saved
```

---

## property.unfavorited

Triggered when:

```text
Listing removed from favorites
```

---

## property.contact_revealed

Triggered when:

```text
Student accesses landlord contact information
```

---

# Search Events

Purpose:

Understand user demand.

---

## search.performed

Metadata:

```json
{
  "institution": "",
  "campus": "",
  "area": "",
  "filters": {}
}
```

---

## search.no_results

Triggered when:

```text
Search returns no matching listings
```

---

## search.filter_used

Triggered when:

```text
Specific filter applied
```

---

# Reservation Events

Purpose:

Track complete reservation funnel.

---

## reservation.created

---

## reservation.shortlisted

---

## reservation.offered

---

## reservation.accepted

---

## reservation.rejected

---

## reservation.expired

---

## reservation.cancelled

---

## reservation.completed

---

# Reservation Workflow Events

## reservation.deposit_requested

---

## reservation.deposit_paid

---

## reservation.deposit_failed

---

## reservation.deposit_refunded

---

## reservation.landlord_acknowledged

---

## reservation.admin_intervened

---

## reservation.move_in_confirmed

---

# Payment Events

Purpose:

Track financial activity.

---

## payment.initiated

---

## payment.completed

---

## payment.failed

---

## payment.cancelled

---

## payment.refunded

---

# Payment Types

Metadata includes:

```text
Subscription

Reservation Deposit

Verification Fee

Photography Fee

Featured Listing Fee
```

---

# Escrow Events

Purpose:

Track escrow lifecycle.

---

## escrow.created

---

## escrow.funds_held

---

## escrow.released

---

## escrow.refunded

---

## escrow.disputed

---

## escrow.resolved

---

# Revenue Events

Purpose:

Track recognized revenue.

---

## revenue.recognized

---

## revenue.adjusted

---

## revenue.reversed

---

Important:

Revenue events are separate from payment events.

---

# Verification Events

Purpose:

Track inspection operations.

---

## verification.requested

---

## verification.assigned

---

## verification.started

---

## verification.completed

---

## verification.approved

---

## verification.rejected

---

## verification.reinspection_requested

---

# Messaging Events

Purpose:

Track communication.

---

## conversation.created

---

## message.sent

---

## message.read

---

## message.deleted

---

# Notification Events

Purpose:

Track communication delivery.

---

## notification.created

---

## notification.sent

---

## notification.delivered

---

## notification.opened

---

## notification.failed

---

## notification.clicked

---

# Support Events

Purpose:

Track customer support.

---

## ticket.created

---

## ticket.assigned

---

## ticket.escalated

---

## ticket.resolved

---

## ticket.reopened

---

## ticket.closed

---

# Administration Events

Purpose:

Track administrative activity.

---

## admin.user_created

---

## admin.user_suspended

---

## admin.role_assigned

---

## admin.department_created

---

## admin.staff_reassigned

---

## admin.settings_changed

---

# Recommendation Events

Purpose:

Track executive intelligence.

---

## recommendation.generated

---

## recommendation.accepted

---

## recommendation.rejected

---

## recommendation.deferred

---

# Risk Detection Events

## risk.detected

---

## risk.escalated

---

## risk.resolved

---

# Audit Events

Purpose:

Track sensitive activities.

---

## audit.dashboard_viewed

---

## audit.report_exported

---

## audit.login_as_used

---

## audit.permission_changed

---

## audit.financial_record_viewed

---

# System Events

Purpose:

Track platform health.

---

## system.job_started

---

## system.job_completed

---

## system.job_failed

---

## system.integration_failed

---

## system.notification_queue_delayed

---

## system.performance_threshold_exceeded

---

# Event Ownership

Every event must have a responsible owner.

Examples:

```text
Operations Team

Finance Team

Verification Team

Engineering Team

Analytics Team
```

---

# Event Retention Policy

Minimum retention:

```text
7 Years
```

Configurable.

---

# Event Immutability

Events must never be modified after creation.

Corrections must be represented using new events.

---

# Event Versioning

All event schemas must support:

```text
Versioning

Backward Compatibility

Schema Evolution
```

---

# Analytics Dependencies

All KPI calculations must originate from event data.

Examples:

```text
Reservation Success Rate

Revenue Growth

Occupancy Rate

Institution Growth

Demand Analysis
```

---

# Forecasting Dependencies

Forecasting engines must consume:

```text
Search Events

Reservation Events

Move-In Events

Revenue Events
```

---

# Recommendation Dependencies

Recommendation engines must consume:

```text
Business Metrics

Operational Metrics

Event Streams
```

---

# Security Requirements

Event access must follow:

```text
authentication-authorization-design.md
```

---

Sensitive events must be restricted.

Examples:

```text
Financial Events

Staff Events

Administrative Events
```

---

# Future Readiness

Event architecture must support:

```text
Machine Learning

Behavioral Analytics

Fraud Detection

Demand Prediction

Recommendation Systems

Expansion Intelligence
```

without redesign.

---

# Relationship To Other Documents

Provides source data for:

```text
business-metrics-design.md

operational-metrics-design.md

executive-intelligence-design.md

reporting-dashboard-design.md

forecasting-intelligence-design.md
```

---

# Outcome

This Event Tracking Design establishes:

1. Event Architecture
2. Event Naming Standards
3. Event Categories
4. Reservation Event Tracking
5. Payment & Escrow Event Tracking
6. Verification Event Tracking
7. Support Event Tracking
8. Administrative Event Tracking
9. Audit Event Tracking
10. Analytics Event Sources
11. Forecasting Event Sources
12. Future AI Readiness

and serves as the official event-driven analytics foundation for CampusStay Zambia.
