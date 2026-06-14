# CampusStay Zambia Domain Model

Version: 2.1

Status: Final Freeze For ERD Design

Document Type: Domain Model

---

# Purpose

The Domain Model defines the core business entities, relationships, and business concepts of CampusStay Zambia.

This document serves as the authoritative reference for:

* Database Design (ERD)
* Backend Architecture
* API Design
* Authorization Rules
* Business Logic
* Payment & Reservation Flows

---

# Core Domains

CampusStay consists of:

1. User Management
2. Institution Management
3. Property Management
4. Property Unit Management
5. Verification Management
6. Reservation & Escrow Management
7. Subscription Management
8. Messaging Management
9. Review Management
10. Notification Management
11. Reporting & Moderation
12. Payments & Revenue Management

---

# USER MANAGEMENT DOMAIN

---

# Entity: User

## Attributes

* id
* firstName
* lastName
* email
* phoneNumber
* passwordHash
* profilePhoto
* role
* accountStatus
* emailVerified
* phoneVerified
* createdAt
* updatedAt

## Relationships

User may be:

* Student
* Landlord
* VerificationOfficer
* Administrator

---

## PATCH: Tenant-First User Model

### Purpose

CampusStay is a Student-First Accommodation Platform, not a Student-Only Platform.

The platform must support:

* Students
* Working Professionals
* Graduates
* General Renters

without requiring future architectural redesign.

---

### Entity: User

#### User Classification

Every user seeking accommodation shall be modeled as a Tenant.

Tenant is the primary platform accommodation consumer.

---

### Tenant Persona

Attribute:

```text
tenantPersona
```

Possible Values:

```text
STUDENT

PROFESSIONAL

GRADUATE

GENERAL
```

---

### Tenant Profile Attributes

Additional attributes:

```text
tenantPersona

institutionName

studentNumber

programOfStudy

occupation

employerName
```

---

### Validation Rules

#### STUDENT

May provide:

```text
institutionName

studentNumber

programOfStudy
```

Institution information may be optional unless required by future verification policies.

---

#### PROFESSIONAL

May provide:

```text
occupation

employerName
```

---

#### GRADUATE

May provide:

```text
institutionName

occupation
```

---

#### GENERAL

No educational information required.

---

### Design Principle

Users must never be forced to register as students.

The platform shall support both:

```text
Student Accommodation

General Rental Accommodation
```

while maintaining a student-first business strategy.

---

### Analytics Classification

Tenant Persona shall be available to:

```text
Search

Recommendations

Forecasting

Reporting

Analytics

Marketing Segmentation
```

---

### Future Expansion

Additional tenant personas may be introduced without redesigning the core User entity.


# Entity: Student

## Attributes

* id
* userId
* institutionId
* campusId
* subscriptionStatus

## Relationships

Student:

* Belongs to User
* Belongs to Institution
* Belongs to Campus
* Creates Reservations
* Creates Reviews
* Creates Reports
* Creates Favorites
* Participates in Conversations

---

# Entity: Landlord

## Attributes

* id
* userId
* nrcNumber
* verificationStatus
* verifiedAt
* pricingTier

### Pricing Tier Values

* STARTER
* GROWTH
* ENTERPRISE

## Relationships

Landlord:

* Owns Properties
* Receives Messages
* Receives Reservation Requests
* Makes Service Payments

---

# Entity: VerificationOfficer

## Attributes

* id
* userId
* employeeCode
* status

## Relationships

Verification Officer:

* Creates Verification Reports

---

# Entity: Administrator

## Attributes

* id
* userId
* permissions

---

# INSTITUTION DOMAIN

---

# Entity: Institution

## Attributes

* id
* name
* shortName
* status

## Relationships

Institution:

* Has many Campuses
* Has many Students

---

# Entity: Campus

## Attributes

* id
* institutionId
* name
* latitude
* longitude

## Relationships

Campus:

* Belongs to Institution
* Has many Students

---

# Entity: CampusDistance

## Description

Stores calculated distances between properties and campuses.

Used for search filtering and campus proximity recommendations.

---

## Attributes

* id
* propertyId
* campusId
* distanceKm
* walkingMinutes
* drivingMinutes
* lastCalculatedAt

## Relationships

CampusDistance:

* Belongs to Property
* Belongs to Campus

---

# PROPERTY DOMAIN

---

# Entity: Property

## Description

Represents the physical location or building.

Examples:

* Boarding House
* Apartment Block
* Standalone House
* Student Lodge

---

## Attributes

### Identity

* id
* landlordId
* title
* description

### Location

* address
* area
* city
* province

### Coordinates

* latitude
* longitude

### Property Information

* propertyType

Possible Values:

* BOARDING_HOUSE
* HOUSE
* APARTMENT_BLOCK
* STUDENT_LODGE

### Verification

* verificationStatus

### Listing

* listingStatus

### Metadata

* createdAt
* updatedAt

---

## Relationships

Property:

* Belongs to Landlord
* Has many PropertyUnits
* Has many PropertyPhotos
* Has one VerificationReport
* Has many Reviews
* Has many Reports
* Has many CampusDistances

---

# PROPERTY UNIT DOMAIN

---

# Entity: PropertyUnit

## Description

Represents the actual rentable accommodation.

Examples:

* Bedspace
* Private Room
* Shared Room
* Self-Contained Room
* Apartment Unit
* Full House

---

## Attributes

### Identity

* id
* propertyId
* name

### Unit Type

* unitType

Possible Values:

* BEDSPACE
* PRIVATE_ROOM
* SHARED_ROOM
* SELF_CONTAINED_ROOM
* APARTMENT
* FULL_HOUSE

---

### Pricing

* monthlyRent
* securityDeposit
* waterCost
* electricityCost
* internetCost
* garbageCollectionCost
* otherCharges

---

### Occupancy

* shareable
* occupancyPolicy
* genderRestriction
* maxOccupants
* availableSpaces

### Occupancy Policy Values

* SINGLE_OCCUPANT_ONLY
* SHARED_OCCUPANCY_ALLOWED
* COUPLES_ALLOWED
* STUDENTS_ONLY
* WORKING_PROFESSIONALS_ALLOWED

### Gender Restriction Values

* MALE_ONLY
* FEMALE_ONLY
* MIXED

---

### Occupancy Preferences

* landlordLivesOnProperty
* occupancyCategory

Possible Values:

* STUDENTS_ONLY
* WORKING_PROFESSIONALS_ONLY
* MIXED_OCCUPANCY

### Tenancy Rules

* advanceMonthsRequired
* minimumStayMonths

### Audience Classification

Attribute:

```text
targetTenantAudience
```

Possible Values:

```text
STUDENT_ONLY

PROFESSIONAL_ONLY

GENERAL_ONLY

MIXED
```

---

Purpose:

Allows landlords to specify intended tenant audience while enabling CampusStay to remain Student-First rather than Student-Only.

---

### Relationship To Occupancy Category

occupancyCategory controls who is allowed.

targetTenantAudience controls who the property is marketed towards.

Example:

```text
Occupancy Category:
MIXED_OCCUPANCY

Target Audience:
STUDENT_ONLY
```

Meaning:

Property can legally accept multiple tenant types but is primarily marketed to students.


### Facilities

* isSelfContained

### Bathroom

* bathroomType

Values:

* PRIVATE
* SHARED

### Toilet

* toiletType

Values:

* PRIVATE
* SHARED

### Kitchen

* kitchenType

Values:

* PRIVATE
* SHARED
* NONE

---

### House Details

Used only for FULL_HOUSE

* bedrooms
* bathrooms
* kitchens
* livingRooms
* parkingSpaces

---

### Availability

* availabilityStatus

Values:

* AVAILABLE
* RESERVED
* FULL
* UNAVAILABLE

---

### Metadata

* createdAt
* updatedAt

---

## Relationships

PropertyUnit:

* Belongs to Property
* Has many Reservations
* Has many Amenities
* Has many Photos
* Has many Reviews
* Has many Favorites
* Has many Reports

---

# Entity: PropertyAmenity

## Description

Structured amenities attached to units.

---

## Examples

* WiFi
* Borehole
* Security Guard
* Parking
* Study Area
* Fridge
* Bed
* Stove
* Wardrobe
* Backup Power
* Air Conditioner

---

## Attributes

* id
* propertyUnitId
* amenityName

---

# Entity: PropertyPhoto

## Attributes

* id
* propertyId
* propertyUnitId
* imageUrl
* imageType
* uploadedAt

---

# VERIFICATION DOMAIN

---

# Entity: VerificationReport

## Attributes

* id
* propertyId
* officerId
* reportNotes
* safetyScore
* inspectionDate
* recommendation
* verificationStatus

## Relationships

Belongs to:

* Property
* VerificationOfficer

---

# RESERVATION & ESCROW DOMAIN

---

# Entity: Reservation

## Description

Represents a student's request to secure accommodation.

---

## Attributes

* id
* propertyUnitId
* studentId
* reservationStatus
* reservationDate
* expiryDate

### Status Values

* PENDING
* SHORTLISTED
* OFFERED
* RESERVED
* REJECTED
* EXPIRED
* COMPLETED

---

# Entity: ReservationDeposit

## Description

Deposit paid to secure accommodation.

---

## Attributes

* id
* reservationId
* amount
* securingFeeAmount
* refundableAmount
* paymentStatus
* paidAt

---

# Entity: EscrowTransaction

## Description

Funds held by the platform until move-in confirmation.

---

## Attributes

* id
* reservationDepositId
* amountHeld
* escrowStatus

### Status Values

* HELD
* RELEASED
* REFUNDED

---

# Entity: MoveInConfirmation

## Description

Confirms successful occupation.

---

## Attributes

* id
* reservationId
* studentConfirmed
* landlordConfirmed
* moveInDate
* confirmedAt

---

# SUBSCRIPTION DOMAIN

---

# Entity: Subscription

## Attributes

* id
* studentId
* planType
* amountPaid
* startDate
* endDate
* paymentStatus

---

# PAYMENTS DOMAIN

---

# Entity: Payment

## Attributes

* id
* payerId
* referenceNumber
* transactionReference
* providerReference
* currency
* amount
* paymentMethod
* paymentStatus
* paidAt

### Supported Payment Methods

* MTN_MONEY
* AIRTEL_MONEY
* ZAMTEL_KWACHA
* BANK_TRANSFER
* CARD

---

## Relationships

Payment may belong to:

* Subscription
* ListingPackage
* ReservationDeposit
* LandlordServicePayment

---

# Entity: LandlordServicePayment

## Description

Represents payments made by landlords for platform services.

---

## Attributes

* id
* landlordId
* serviceType
* amount
* paymentStatus
* paidAt

### Service Types

* PROPERTY_VERIFICATION
* FEATURED_LISTING
* PRIORITY_LISTING
* PHOTOGRAPHY_SERVICE

---

# Entity: ListingPackage

## Description

Premium visibility packages.

---

## Attributes

* id
* name
* duration
* price
* features

---

# MESSAGING DOMAIN

---

# Entity: SystemSettings

## Description

Stores configurable platform business settings.

---

## Attributes

* id

### Reservation Deposit Settings

* reservationDepositPercentage
* reservationDepositMinimum
* reservationDepositMaximum

### Securing Fee Settings

* securingFeePercentage
* securingFeeMaximum

### Reservation Settings

* reservationOfferExpiryHours
* moveInConfirmationTimeoutHours

### Metadata

* createdAt
* updatedAt


# Entity: Conversation

## Attributes

* id
* createdAt
* updatedAt

---

# Entity: Message

## Attributes

* id
* conversationId
* senderId
* content
* sentAt
* readAt

---

# REVIEW DOMAIN

---

# Entity: Review

## Attributes

* id
* propertyId
* propertyUnitId
* studentId
* rating
* comment

### Ratings

* securityRating
* cleanlinessRating
* waterRating
* internetRating
* landlordRating
* noiseRating

---

# FAVORITES DOMAIN

---

# Entity: Favorite

## Attributes

* id
* studentId
* propertyId
* propertyUnitId
* createdAt

---

# REPORTING DOMAIN

---

# Entity: Report

## Attributes

* id
* propertyId
* propertyUnitId
* reporterId
* reportType
* description
* status
* createdAt

---

# NOTIFICATION DOMAIN

---

# Entity: Notification

## Attributes

* id
* userId
* title
* message
* notificationType
* isRead
* sentAt

---

# Business Rules

## Property Rules

* Every Property belongs to a verified Landlord.
* Every Property must be verified before publication.
* Every Property must contain GPS coordinates.
* Every Property must contain at least 5 photographs.

---

## Property Unit Rules

* Every rentable accommodation must be represented as a PropertyUnit.
* Availability is tracked at PropertyUnit level.
* Pricing is managed at PropertyUnit level.
* Occupancy restrictions are managed at PropertyUnit level.
* Shared facilities must be explicitly defined.

---

## Reservation Rules

* Reservation deposits are held in escrow.
* Units become RESERVED immediately after successful deposit payment.
* Reserved units are hidden or marked unavailable.
* Move-in confirmation triggers release of escrow funds.

---

## Cancellation Rules

If student cancels:

* Securing Fee is retained.
* Remaining amount is refunded.

If landlord cancels:

* Full refund issued.
* Potential landlord penalties may apply.

---

## Student Rules

* Students must verify phone numbers.
* Students require an active subscription to access landlord contact information.
* Students may only review accommodation they occupied or reserved.

---

## Landlord Rules

* Landlords must complete identity verification.
* Only verified landlords may publish properties.
* Service fees may vary according to pricing tier.

---

# Domain Relationship Summary

```text
User
├── Student
├── Landlord
├── VerificationOfficer
└── Administrator

Institution
├── Campus
└── Student

Campus
└── CampusDistance

Landlord
├── Property
└── LandlordServicePayment

Property
├── PropertyUnit
├── PropertyPhoto
├── VerificationReport
├── Review
├── Report
└── CampusDistance

PropertyUnit
├── PropertyAmenity
├── Reservation
├── Review
├── Favorite
├── Report
└── PropertyPhoto

Reservation
├── ReservationDeposit
├── EscrowTransaction
└── MoveInConfirmation

Student
├── Subscription
├── Favorite
├── Review
├── Reservation
└── Message

Conversation
└── Message

User
└── Notification

Payment
├── Subscription
├── ListingPackage
├── ReservationDeposit
└── LandlordServicePayment
```

---

# Outcome

Domain Model Version 2.1 establishes the complete business structure of CampusStay Zambia and is approved as the foundation for:

1. Database Design (ERD)
2. PostgreSQL Schema Design
3. Backend Service Design
4. API Contracts
5. Authorization Rules
6. Payment Workflows
7. Reservation Workflows
8. Analytics Design
