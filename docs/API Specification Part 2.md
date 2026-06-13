# CampusStay Zambia API Specification

Version: 1.0

Status: API Contract Freeze

Document Type: API Specification - Part 2

---

# Purpose

This document defines the transactional APIs responsible for:

* Property Management
* Reservations
* Reservation Acknowledgements
* Escrow Management
* Payments
* Move-In Confirmation
* Disputes
* Messaging
* Notifications

These APIs represent the core operational workflows of CampusStay Zambia.

---

# Property Management APIs

---

# Create Property

## Endpoint

```http
POST /properties
```

---

## Authorization

```text
LANDLORD
```

---

## Request

```json
{
  "title": "Roma Boarding House",
  "description": "Student accommodation near UNZA",
  "propertyType": "BOARDING_HOUSE",
  "address": "Roma Township",
  "area": "Roma",
  "city": "Lusaka",
  "province": "Lusaka",
  "latitude": -15.387,
  "longitude": 28.322
}
```

---

## Response

```json
{
  "success": true,
  "data": {
    "propertyId": "uuid"
  }
}
```

---

# Update Property

## Endpoint

```http
PATCH /properties/{propertyId}
```

---

## Authorization

```text
LANDLORD
```

---

# Get My Properties

## Endpoint

```http
GET /properties/my
```

---

# Create Property Unit

## Endpoint

```http
POST /properties/{propertyId}/units
```

---

## Purpose

Creates rentable accommodation units.

Examples:

```text
Bedspace
Private Room
Shared Room
Self Contained Room
Inside Room
One Roomed Cottage
Apartment
Full House
```

---

## Request

```json
{
  "name": "Room A",
  "unitType": "PRIVATE_ROOM",
  "monthlyRent": 1200,
  "securityDeposit": 1200,
  "shareable": false,
  "maxOccupants": 1,
  "availableSpaces": 1,
  "isSelfContained": true
}
```

---

# Update Unit Availability

## Endpoint

```http
PATCH /property-units/{unitId}/availability
```

---

## Request

```json
{
  "availabilityStatus": "AVAILABLE"
}
```

---

# Reservation APIs

---

# Create Reservation Request

## Endpoint

```http
POST /reservations
```

---

## Authorization

```text
STUDENT
```

---

## Purpose

Creates a reservation request.

No payment occurs at this stage.

---

## Request

```json
{
  "propertyUnitId": "uuid"
}
```

---

## Workflow

```text
Student Creates Reservation
↓
Landlord Notified
↓
Admin Notified
↓
Reservation Status:
PENDING

SHORTLISTED

OFFERED

RESERVED

REJECTED

EXPIRED

COMPLETED
```

---

## Response

```json
{
  "success": true,
  "message": "Reservation request submitted"
}
```

---

# Get Reservation Details

## Endpoint

```http
GET /reservations/{reservationId}
```

---

# Get My Reservations

## Endpoint

```http
GET /reservations/my
```

---

# Cancel Reservation

## Endpoint

```http
POST /reservations/{reservationId}/cancel
```

---

## Business Rules

Before deposit payment:

```text
No securing fee deduction
```

After deposit payment:

```text
Securing fee may be retained
```

---

# Reservation Acknowledgement APIs

---

# Offer Reservation

## Endpoint

```http
POST /reservations/{reservationId}/offer
```

---

## Authorization

```text
LANDLORD
```

---

## Purpose

Issues an exclusive reservation offer to a selected student.

Only one active offer may exist per PropertyUnit at any time.

Offer expiry controlled by system settings.

Default:

24 Hours.

---

# Accept Reservation

## Endpoint

```http
POST /reservations/{reservationId}/accept
```

---

## Authorization

```text
LANDLORD
```

---

## Workflow

```text
Landlord Accepts
↓
Student Notified
↓
Student Can Pay Deposit
```

---

# Reject Reservation

## Endpoint

```http
POST /reservations/{reservationId}/reject
```

---

## Request

```json
{
  "reason": "Room already occupied"
}
```

---

## Business Rules

Student pays:

```text
K0
```

No securing fee charged.

---

# Reservation Timeline APIs

---

# Get Reservation Events

## Endpoint

```http
GET /reservations/{reservationId}/events
```

---

## Purpose

Displays complete reservation history.

---

## Example Events

```text
Reservation Created

Landlord Notified

Reservation Accepted

Deposit Paid

Unit Reserved

Move In Confirmed

Escrow Released
```

---

# Reservation Deposit APIs

---

# Initiate Reservation Deposit

## Endpoint

```http
POST /reservations/{reservationId}/deposit
```

---

## Authorization

```text
STUDENT
```

---

## Purpose

Initiates deposit payment after landlord acknowledgement.

---

## Request

```json
{
  "paymentMethod": "MTN_MONEY",
  "payerPhoneNumber": "0971234567"
}
```

---

## Response

```json
{
  "success": true,
  "data": {
    "paymentId": "uuid",
    "status": "PENDING"
  }
}
```

---

# Escrow APIs

---

# Get Escrow Details

## Endpoint

```http
GET /escrow/{reservationId}
```

---

## Response

```json
{
  "amountHeld": 300,
  "escrowStatus": "HELD"
}
```

---

# Escrow Dispute APIs

---

# Create Escrow Dispute

## Endpoint

```http
POST /escrow/disputes
```

---

## Request

```json
{
  "reservationId": "uuid",
  "reason": "Property unavailable",
  "description": "Room already occupied"
}
```

---

## Response

```json
{
  "success": true,
  "message": "Dispute submitted"
}
```

---

# Get Dispute Details

## Endpoint

```http
GET /escrow/disputes/{disputeId}
```

---

# Move-In APIs

---

# Confirm Move-In

## Endpoint

```http
POST /reservations/{reservationId}/move-in
```

---

## Authorization

```text
STUDENT
LANDLORD
```

---

## Request

```json
{
  "moveInDate": "2026-08-01"
}
```

---

## Workflow

```text
Student Confirms
↓
Landlord Confirms
↓
Escrow Released
↓
Revenue Event Created
```

---

# Payments APIs

---

# Initiate Payment

## Endpoint

```http
POST /payments/initiate
```

---

## Supported Payment Methods

```text
MTN_MONEY
AIRTEL_MONEY
ZAMTEL_KWACHA
```

---

## Request

```json
{
  "paymentType": "SUBSCRIPTION",
  "amount": 50,
  "paymentMethod": "MTN_MONEY",
  "payerPhoneNumber": "0971234567"
}
```

---

# Verify Payment

## Endpoint

```http
GET /payments/{paymentId}/status
```

---

## Response

```json
{
  "paymentStatus": "SUCCESSFUL"
}
```

---

# Get Payment History

## Endpoint

```http
GET /payments/my
```

---

# Subscription APIs

---

# Purchase Subscription

## Endpoint

```http
POST /subscriptions/purchase
```

---

## Request

```json
{
  "planType": "PREMIUM"
}
```

---

# Get Active Subscription

## Endpoint

```http
GET /subscriptions/current
```

---

# Messaging APIs

---

# Create Conversation

## Endpoint

```http
POST /conversations
```

---

## Request

```json
{
  "recipientId": "uuid"
}
```

---

# Get Conversations

## Endpoint

```http
GET /conversations
```

---

# Get Conversation Messages

## Endpoint

```http
GET /conversations/{conversationId}/messages
```

---

## Pagination

Supported.

---

# Send Message (Fallback REST)

## Endpoint

```http
POST /messages
```

---

## Request

```json
{
  "conversationId": "uuid",
  "messageType": "TEXT",
  "content": "Is the room still available?"
}
```

---

# Notification APIs

---

# Get Notifications

## Endpoint

```http
GET /notifications
```

---

# Mark Notification Read

## Endpoint

```http
PATCH /notifications/{notificationId}/read
```

---

# Mark All Notifications Read

## Endpoint

```http
PATCH /notifications/read-all
```

---

# Notification Categories

Examples:

```text
NEW_MESSAGE

RESERVATION_REQUEST

RESERVATION_ACCEPTED

RESERVATION_REJECTED

PAYMENT_CONFIRMED

MOVE_IN_CONFIRMATION

ESCROW_RELEASED
```

---

# Notification Priority Handling

LOW

```text
Marketing
```

---

NORMAL

```text
Messages
```

---

HIGH

```text
Move-In Confirmation
```

---

CRITICAL

```text
Reservation Request

Escrow Dispute
```

---

# WebSocket Event Contracts

---

# Connection

## Endpoint

```text
wss://api.campusstay.zm/ws
```

---

# Authentication

JWT Required

---

# Student Events

```text
reservation.accepted

reservation.rejected

payment.confirmed

movein.confirmed

escrow.released

notification.created
```

---

# Landlord Events

```text
reservation.requested

message.received

payment.received

notification.created
```

---

# Admin Events

```text
reservation.pending

reservation.unacknowledged

dispute.created

verification.pending
```

---

# Messaging Events

```text
message.sent

message.received

message.read
```

---

# Outcome

API Specification Part 2 establishes:

1. Property Management APIs
2. Reservation Workflow APIs
3. Reservation Acknowledgement APIs
4. Reservation Timeline APIs
5. Reservation Deposit APIs
6. Escrow APIs
7. Escrow Dispute APIs
8. Move-In Confirmation APIs
9. Mobile Money Payment APIs
10. Subscription APIs
11. Messaging APIs
12. Notification APIs
13. WebSocket Event Contracts

These APIs define the core transactional behavior of CampusStay Zambia and align with the approved Domain Model, ERD, and System Architecture.
