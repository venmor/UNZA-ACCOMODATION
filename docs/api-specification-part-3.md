# CampusStay Zambia API Specification

Version: 1.0

Status: API Contract Freeze

Document Type: API Specification - Part 3

---

# Purpose

This document defines APIs responsible for:

* Reviews
* Favorites
* Reports & Moderation
* Verification Operations
* Administrative Operations
* Analytics & Revenue Reporting
* Audit Logging
* Permission Matrix
* Error Code Standards

This section primarily serves:

* Students
* Landlords
* Verification Officers
* Administrators

---

# Review APIs

---

# Create Review

## Endpoint

```http
POST /reviews
```

---

## Authorization

```text
STUDENT
```

---

## Business Rules

Student must:

```text
Have completed move-in

AND

Have occupied accommodation
```

---

## Request

```json
{
  "reservationId": "uuid",
  "propertyId": "uuid",
  "propertyUnitId": "uuid",
  "rating": 4.5,
  "comment": "Very clean and secure accommodation.",
  "securityRating": 5,
  "cleanlinessRating": 4,
  "waterRating": 5,
  "internetRating": 3,
  "landlordRating": 5,
  "noiseRating": 4
}
```

---

## Response

```json
{
  "success": true,
  "message": "Review submitted successfully"
}
```

---

# Get Property Reviews

## Endpoint

```http
GET /properties/{propertyId}/reviews
```

---

## Query Parameters

```text
page
limit
sort
verifiedOnly
```

---

# Update Review

## Endpoint

```http
PATCH /reviews/{reviewId}
```

---

## Authorization

```text
STUDENT
```

---

## Business Rules

Only owner of review may update.

---

# Delete Review

## Endpoint

```http
DELETE /reviews/{reviewId}
```

---

# Favorites APIs

---

# Update Favorite Notification Settings

## Endpoint

```http
PATCH /favorites/{favoriteId}
```

---

## Request

```json
{
  "notificationEnabled": true
}
```

---

## Supported Alerts

```text
Price Changes

Availability Changes

New Photos

Listing Reopened
```

---

# Reporting & Moderation APIs

---

# Create Report

## Endpoint

```http
POST /reports
```

---

## Authorization

```text
Authenticated User
```

---

## Request

```json
{
  "targetType": "PROPERTY",
  "targetId": "uuid",
  "reportType": "SCAM",
  "description": "Property information appears misleading."
}
```

---

## Report Target Types

```text
PROPERTY

PROPERTY_UNIT

USER

REVIEW

MESSAGE
```

---

# Get My Reports

## Endpoint

```http
GET /reports/my
```

---

# Get Report Details

## Endpoint

```http
GET /reports/{reportId}
```

---

# Verification APIs

---

# Get Assigned Verifications

## Endpoint

```http
GET /verification/assignments
```

---

## Authorization

```text
VERIFICATION_OFFICER
```

---

# Submit Verification Report

## Endpoint

```http
POST /verification/reports
```

---

## Request

```json
{
  "propertyId": "uuid",
  "reportNotes": "Property verified.",
  "safetyScore": 92,
  "wallFenceVerified": true,
  "secureGateVerified": true,
  "securityGuardVerified": false,
  "outdoorLightingVerified": true,
  "recommendation": "APPROVE"
}
```

---

# Upload Verification Photos

## Endpoint

```http
POST /verification/photos
```

---

## Uses

Signed Upload URL workflow.

---

# Get Verification Report

## Endpoint

```http
GET /verification/reports/{reportId}
```

---

# Admin APIs

---

# Get Pending Property Approvals

## Endpoint

```http
GET /admin/properties/pending
```

---

## Authorization

```text
ADMIN
```

---

# Approve Property

## Endpoint

```http
POST /admin/properties/{propertyId}/approve
```

---

# Reject Property

## Endpoint

```http
POST /admin/properties/{propertyId}/reject
```

---

## Request

```json
{
  "reason": "Insufficient verification evidence"
}
```

---

# Assign Verification Officer

## Endpoint

```http
POST /admin/verification/assign
```

---

## Request

```json
{
  "propertyId": "uuid",
  "officerId": "uuid"
}
```

---

# Suspend Property

## Endpoint

```http
POST /admin/properties/{propertyId}/suspend
```

---

# Reinstate Property

## Endpoint

```http
POST /admin/properties/{propertyId}/reinstate
```

---

# Ban User

## Endpoint

```http
POST /admin/users/{userId}/ban
```

---

## Request

```json
{
  "reason": "Fraudulent activity"
}
```

---

# Reinstate User

## Endpoint

```http
POST /admin/users/{userId}/reinstate
```

---

# Resolve Report

## Endpoint

```http
POST /admin/reports/{reportId}/resolve
```

---

# Resolve Escrow Dispute

## Endpoint

```http
POST /admin/disputes/{disputeId}/resolve
```

---

## Request

```json
{
  "resolution": "Refund approved"
}
```

---

# Analytics APIs

---

# Admin Dashboard Summary

## Endpoint

```http
GET /analytics/dashboard
```

---

## Authorization

```text
ADMIN
```

---

## Response

```json
{
  "totalUsers": 2500,
  "totalProperties": 350,
  "totalReservations": 1200,
  "totalMoveIns": 890,
  "totalRevenue": 150000
}
```

---

# Revenue Analytics

## Endpoint

```http
GET /analytics/revenue
```

---

## Query Parameters

```text
startDate
endDate
institutionId
campusId
revenueType
```

---

## Revenue Types

```text
SECURING_FEE

SUBSCRIPTION

PROPERTY_VERIFICATION

PHOTOGRAPHY_SERVICE

FEATURED_LISTING

PRIORITY_LISTING
```

---

# Campus Performance Analytics

## Endpoint

```http
GET /analytics/campuses
```

---

## Returns

```text
Revenue

Reservations

Move-ins

Listings

Students
```

per campus.

---

# Institution Performance Analytics

## Endpoint

```http
GET /analytics/institutions
```

---

# Area Performance Analytics

## Endpoint

```http
GET /analytics/areas
```

---

## Returns

Performance metrics by:

```text
Roma

Kalingalinga

Libala

Chelstone

Chalala
```

and other supported areas.

---

# Landlord Analytics

## Endpoint

```http
GET /analytics/landlords/{landlordId}
```

---

## Metrics

```text
Listings

Reservations

Move-ins

Reviews

Response Rate

Acceptance Rate
```

---

# Revenue Event APIs

---

# Get Revenue Events

## Endpoint

```http
GET /revenue-events
```

---

## Authorization

```text
ADMIN
```

---

# Get Revenue Event Details

## Endpoint

```http
GET /revenue-events/{eventId}
```

---

# Audit Log APIs

---

# Get Audit Logs

## Endpoint

```http
GET /audit-logs
```

---

## Authorization

```text
ADMIN
```

---

## Query Parameters

```text
actionType

targetType

startDate

endDate
```

---

# Get Audit Log Details

## Endpoint

```http
GET /audit-logs/{auditLogId}
```

---

# Error Code Catalog

---

## Authentication Errors

```text
AUTH_001
Invalid Credentials

AUTH_002
Account Suspended

AUTH_003
Account Banned

AUTH_004
OTP Expired

AUTH_005
OTP Invalid
```

---

## Reservation Errors

```text
RES_001
Reservation Expired

RES_002
Reservation Already Exists

RES_003
Reservation Not Acknowledged

RES_004
Unit Not Available
```

---

## Payment Errors

```text
PAY_001
Payment Failed

PAY_002
Payment Cancelled

PAY_003
Provider Timeout

PAY_004
Refund Failed
```

---

## Escrow Errors

```text
ESC_001
Escrow Not Found

ESC_002
Dispute Already Open

ESC_003
Escrow Already Released
```

---

## Verification Errors

```text
VER_001
Property Already Verified

VER_002
Verification Not Assigned

VER_003
Report Not Submitted
```

---

## Authorization Errors

```text
PERM_001
Insufficient Permissions

PERM_002
Role Restricted Endpoint
```

---

# API Permission Matrix

---

## Student

Allowed:

```text
Authentication

Search Properties

View Properties

Favorites

Reservations

Payments

Messaging

Reviews

Reports

Notifications
```

---

Restricted:

```text
Admin APIs

Verification APIs

Revenue APIs
```

---

## Landlord

Allowed:

```text
Property Management

Reservation Responses

Messaging

Notifications

Landlord Analytics
```

---

Restricted:

```text
Admin APIs

Verification APIs

Revenue Analytics
```

---

## Verification Officer

Allowed:

```text
Verification Assignments

Verification Reports

Verification Photos
```

---

Restricted:

```text
Payments

Revenue Analytics

Admin Controls
```

---

## Administrator

Allowed:

```text
All APIs
```

---

# API Specification Completion

Part 1

```text
Authentication

Institutions

Property Search

Uploads

Favorites
```

---

Part 2

```text
Properties

Reservations

Acknowledgements

Escrow

Payments

Subscriptions

Messaging

Notifications

WebSockets
```

---

Part 3

```text
Reviews

Reports

Verification

Administration

Analytics

Revenue

Audit Logs

Error Codes

Permission Matrix
```

---

# API Specification Outcome

The API Specification now provides a complete contract for:

1. Mobile Applications
2. Web Applications
3. Backend Services
4. Third-Party Integrations
5. Mobile Money Integration
6. Real-Time Messaging
7. Reservation Workflows
8. Escrow Management
9. Verification Operations
10. Administrative Operations
11. Revenue Analytics
12. University Expansion

and serves as the official API contract for CampusStay Zambia Version 1.
