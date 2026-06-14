# CampusStay Zambia Notification Service Design

Version: 1.0

Status: Service Design Freeze

Document Type: Notification Service Design

---

# Purpose

This document defines the notification architecture, delivery channels, escalation mechanisms, user presence monitoring, notification preferences, templates, and operational alerting framework for CampusStay Zambia.

This document serves as the authoritative reference for:

* Reservation Notifications
* Payment Notifications
* Escrow Notifications
* Messaging Notifications
* Verification Notifications
* Administrative Alerts
* User Presence Monitoring
* Notification Escalation Rules

---

# Core Principles

## Principle 1: Every Important Event Generates A Notification

All business-critical events must create notifications.

Example:

```text
Reservation Offered
↓
Notification Created
↓
Delivery Attempt
↓
Tracking
```

---

## Principle 2: Notifications Must Be Persistent

Critical notifications must exist even if push delivery fails.

All notifications must be stored in-app.

---

## Principle 3: Escalation Is Configurable

Notification escalation timings must never be hardcoded.

All escalation timings must be controlled through system settings.

---

## Principle 4: User Awareness

The system should determine whether a user has likely seen a notification.

Presence monitoring and delivery tracking must be used.

---

## Principle 5: Operations Visibility

CampusStay operations staff must be able to identify:

* Unresponsive landlords
* Unresponsive students
* Stalled reservations
* Pending confirmations

before business processes fail.

---

# Notification Architecture

---

# Notification Channels

CampusStay supports multiple delivery channels.

---

## In-App Notifications

Primary persistent notification channel.

Characteristics:

```text
Stored Permanently
Searchable
Trackable
Reliable
```

Examples:

```text
Reservation Offered
Reservation Accepted
Payment Successful
Escrow Released
```

---

## Push Notifications

Real-time mobile and web notifications.

Technology:

```text
Firebase Cloud Messaging (FCM)
```

Used for:

```text
Reservation Alerts
Messages
Payments
Critical Updates
```

---

## SMS Notifications

Used selectively for high-value events.

Examples:

```text
Reservation Offered
Reservation Deposit Received
Move-In Confirmation Required
Dispute Resolution
```

SMS should never be used for routine messaging.

---

## Email Notifications

Secondary channel.

Used for:

```text
Receipts
Reports
Administrative Communication
Account Recovery
```

Not required for normal reservation workflows.

---

# Notification Categories

Every notification belongs to a category.

---

Supported Categories

```text
AUTHENTICATION

RESERVATION

PAYMENT

ESCROW

MESSAGE

PROPERTY

VERIFICATION

REPORT

SYSTEM

MARKETING
```

---

# Notification Priority Levels

---

## LOW

Examples:

```text
Listing Viewed

Property Updated

Marketing Campaign
```

---

## NORMAL

Examples:

```text
Message Received

Favorite Property Updated
```

---

## HIGH

Examples:

```text
Reservation Offered

Reservation Accepted

Payment Received
```

---

## CRITICAL

Examples:

```text
Reservation Expiring

Escrow Dispute

Fraud Alert

Move-In Confirmation Pending

Safety Report
```

---

# Notification Lifecycle

Every notification follows a lifecycle.

---

## Status Flow

```text
CREATED
↓
QUEUED
↓
SENT
↓
DELIVERED
↓
OPENED
↓
ACKNOWLEDGED
```

---

# Status Definitions

CREATED

Notification generated.

---

QUEUED

Awaiting delivery.

---

SENT

Provider accepted request.

---

DELIVERED

Successfully delivered.

---

OPENED

User opened notification.

---

ACKNOWLEDGED

User performed required action.

Examples:

```text
Opened Reservation Offer

Viewed Escrow Update

Confirmed Move-In
```

---

# Reservation Notification Workflow

---

## Reservation Request Submitted

Notify:

```text
Landlord
```

Category:

```text
RESERVATION
```

Priority:

```text
HIGH
```

---

## Reservation Offer Issued

Notify:

```text
Student
```

Channels:

```text
In-App
Push
```

Priority:

```text
HIGH
```

---

## Reservation Deposit Paid

Notify:

```text
Landlord
Operations Team
```

Priority:

```text
CRITICAL
```

---

## Unit Reserved

Notify:

```text
Student
Landlord
```

---

## Move-In Confirmation Required

Notify:

```text
Student
Landlord
```

Priority:

```text
CRITICAL
```

---

## Escrow Released

Notify:

```text
Student
Landlord
Finance Team
```

---

# Messaging Notifications

---

## New Message

Notify:

```text
Conversation Participant
```

Priority:

```text
NORMAL
```

Channels:

```text
In-App
Push
```

---

# Verification Notifications

---

## New Assignment

Notify:

```text
Verification Officer
```

Priority:

```text
HIGH
```

---

## Assignment Reminder

Notify:

```text
Verification Officer
```

---

## Verification Completed

Notify:

```text
Operations Team
```

---

# Finance Notifications

---

## Refund Requested

Notify:

```text
Finance Team
```

---

## Escrow Release

Notify:

```text
Finance Team
```

---

## Reconciliation Failure

Notify:

```text
Finance Team
```

Priority:

```text
CRITICAL
```

---

# Operations Notifications

---

## Unresponsive Landlord

Notify:

```text
Operations Team
```

---

## Reservation Escalation

Notify:

```text
Operations Team
```

---

## Property Suspension

Notify:

```text
Operations Team
Landlord
```

---

# User Presence Monitoring

---

# Purpose

Determine whether users are active or likely unaware of notifications.

---

# Presence Tracking

Every authenticated request updates:

```text
lastSeenAt
```

---

# Presence States

ONLINE

```text
Last Seen < 5 Minutes
```

---

RECENTLY_ACTIVE

```text
Last Seen < 24 Hours
```

---

OFFLINE

```text
Last Seen > 24 Hours
```

---

# User Presence Uses

Examples:

```text
Reservation Monitoring

Notification Delivery

Admin Intervention

SMS Fallback Decisions
```

---

# SMS Fallback Logic

---

Purpose:

Reduce SMS costs while protecting critical workflows.

---

Workflow

```text
Push Sent
↓
Check Presence
↓
User Offline?
↓
Send SMS Backup
```

---

Examples

```text
Reservation Offer

Reservation Expiry

Move-In Confirmation

Escrow Dispute
```

---

# Notification Escalation Engine

---

# Purpose

Automatically detect stalled workflows.

---

# Configurable Escalation Settings

Stored in System Settings.

Examples:

```text
reservationReminderHours

reservationEscalationHours

reservationCriticalAlertHours
```

---

Example Values

```text
12

24

48
```

---

These values must remain configurable.

Never hardcoded.

---

# Escalation Workflow

Example:

Reservation Offer Sent.

---

No Response:

```text
Reminder Threshold
```

↓

Send Reminder.

---

Still No Response:

```text
Escalation Threshold
```

↓

Notify Operations.

---

Still No Response:

```text
Critical Threshold
```

↓

Generate Critical Alert.

---

# Notification SLA Rules

Notification response expectations.

Examples:

---

Reservation Offer

```text
24 Hours
```

---

Move-In Confirmation

```text
48 Hours
```

---

Verification Assignment

```text
72 Hours
```

---

SLA values must be configurable.

---

# Notification Templates

Templates must be database-driven.

Never hardcoded.

---

Example Template

Code:

```text
RESERVATION_OFFERED
```

Template:

```text
You have received an accommodation offer for {propertyName}.
```

---

Example Variables

```text
propertyName

studentName

landlordName

reservationId
```

---

# User Notification Preferences

Users may customize non-critical notifications.

---

Configurable Preferences

```text
Marketing Notifications

Property Updates

Favorite Listing Updates

Promotions
```

---

Mandatory Notifications

Cannot be disabled.

```text
Reservations

Payments

Escrow

Security Alerts

Account Notifications
```

---

# Favorite Property Notifications

Notify users when:

```text
Property Available Again

Price Changed

Photos Updated

Availability Updated
```

---

# Notification Center

Every user has a notification center.

---

Supported Filters

```text
Unread

Reservation

Payment

Escrow

Messages

System
```

---

Supported Actions

```text
Mark As Read

Mark All As Read

Delete Non-Critical Notifications
```

---

# Notification Analytics

Track:

```text
Created

Sent

Delivered

Opened

Acknowledged

Failed
```

---

Metrics

```text
Delivery Rate

Open Rate

Acknowledgement Rate

Failure Rate
```

---

# Administrative Monitoring Dashboard

Operations dashboard should display:

```text
Pending Reservation Offers

Unresponsive Students

Unresponsive Landlords

Pending Move-In Confirmations

Pending Escrow Releases

Critical Alerts
```

---

# Database Components

Notification Service requires:

```text
notifications

notification_templates

notification_deliveries

notification_escalations

user_notification_preferences

user_presence
```

---

# Future Enhancements

Planned Features

```text
WhatsApp Notifications

AI Notification Prioritization

Smart Reminder Scheduling

Behavior-Based Escalation

Multi-Language Templates
```

---

# Outcome

This Notification Service Design establishes:

1. Multi-Channel Notification Delivery
2. Notification Lifecycle Tracking
3. Notification Categories
4. Priority Management
5. Reservation Notifications
6. Escrow Notifications
7. User Presence Monitoring
8. SMS Fallback Logic
9. Configurable Escalation Rules
10. Notification Templates
11. Notification Preferences
12. Notification Analytics
13. Operational Monitoring

and serves as the official notification architecture blueprint for CampusStay Zambia Version 1.