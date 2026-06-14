# CampusStay Zambia API Specification

Version: 1.0

Status: API Contract Freeze

Document Type: API Specification

---

# Purpose

This document defines all API contracts used by CampusStay Zambia.

The API Specification serves as the authoritative reference for:

* Mobile Application Development
* Web Application Development
* Backend Development
* QA Testing
* Integration Testing
* Third-Party Integrations

---

# API Architecture

CampusStay uses:

```text
REST API
+
WebSockets
```

---

## REST API Responsibilities

Used for:

* Authentication
* Property Management
* Reservations
* Payments
* Reviews
* Notifications
* Analytics
* Administration

---

## WebSocket Responsibilities

Used for:

* Real-Time Messaging
* Reservation Updates
* Notification Delivery
* Admin Alerts

---

# Base URL

Development

```text
https://api-dev.campusstay.zm/api/v1
```

Production

```text
https://api.campusstay.zm/api/v1
```

---

# API Versioning

All endpoints must be versioned.

Example:

```text
/api/v1/properties
```

Future:

```text
/api/v2/properties
```

---

# Authentication Strategy

CampusStay uses:

```text
JWT Access Tokens
JWT Refresh Tokens
Phone OTP Verification
```

---

## Authorization Header

```http
Authorization: Bearer <access_token>
```

---

# Standard Success Response

All successful responses must follow:

```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully"
}
```

---

# Standard Error Response

```json
{
  "success": false,
  "message": "Reservation expired",
  "errors": []
}
```

---

# Pagination Standard

All collection endpoints must support:

```text
page
limit
sort
```

Example:

```http
GET /properties?page=1&limit=20
```

---

# Standard Paginated Response

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 500,
    "totalPages": 25
  }
}
```

---

# Rate Limiting Standards

## Login

```text
5 requests / 10 minutes
```

---

## OTP Requests

```text
5 requests / hour
```

---

## Reservation Requests

```text
5 requests / hour
```

---

## Search APIs

```text
100 requests / minute
```

---

# User Roles

```text
STUDENT
LANDLORD
VERIFICATION_OFFICER
ADMIN
```

---

# File Upload Strategy

CampusStay uses:

```text
Signed Upload URLs
```

---

Flow:

```text
Client
 ↓
Request Upload URL
 ↓
API
 ↓
Cloudflare R2 Signed URL
 ↓
Client Uploads Directly
 ↓
URL Stored In Database
```

---

Benefits:

* Reduced API load
* Faster uploads
* Better scalability

---

# Authentication APIs

---

# Request OTP

## Endpoint

```http
POST /auth/request-otp
```

---

## Purpose

Sends OTP to phone number.

---

## Request

```json
{
  "phoneNumber": "0971234567"
}
```

---

## Response

```json
{
  "success": true,
  "message": "OTP sent successfully"
}
```

---

# Verify OTP

## Endpoint

```http
POST /auth/verify-otp
```

---

## Request

```json
{
  "phoneNumber": "0971234567",
  "otp": "123456"
}
```

---

## Response

```json
{
  "success": true,
  "data": {
    "verified": true
  }
}
```

---

# Register Student

## Endpoint

```http
POST /auth/register/student
```

---

## Request

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "phoneNumber": "0971234567",
  "password": "******",
  "institutionId": "uuid",
  "campusId": "uuid"
}
```

---

## Response

```json
{
  "success": true,
  "message": "Account created successfully"
}
```

---

# Register Landlord

## Endpoint

```http
POST /auth/register/landlord
```

---

## Request

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "phoneNumber": "0971234567",
  "password": "******",
  "nrcNumber": "XXXXXXXXX"
}
```

---

# Login

## Endpoint

```http
POST /auth/login
```

---

## Request

```json
{
  "phoneNumber": "0971234567",
  "password": "******"
}
```

---

## Response

```json
{
  "success": true,
  "data": {
    "accessToken": "jwt",
    "refreshToken": "jwt",
    "user": {}
  }
}
```

---

# Refresh Token

## Endpoint

```http
POST /auth/refresh-token
```

---

# Logout

## Endpoint

```http
POST /auth/logout
```

---

# Institution APIs

---

# Get Institutions

## Endpoint

```http
GET /institutions
```

---

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "University of Zambia",
      "shortName": "UNZA"
    }
  ]
}
```

## PATCH: Tenant Persona Registration Support

### Registration Request Fields

Additional supported fields:

```json
{
  "tenantPersona": "STUDENT | PROFESSIONAL | GRADUATE | GENERAL",
  "institutionName": "string",
  "studentNumber": "string",
  "programOfStudy": "string",
  "occupation": "string",
  "employerName": "string"
}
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

No educational fields required.

---

### Design Rule

User registration must never require university information unless tenantPersona = STUDENT.


---

# Get Institution Campuses

## Endpoint

```http
GET /institutions/{institutionId}/campuses
```

---

# Property APIs

---

# Search Properties

## Endpoint

```http
GET /properties
```

---

## Supported Filters

```text
institutionId
campusId
area
minRent
maxRent
genderRestriction
availabilityStatus
accommodationStyle
waterAvailability
wifiAvailable
isSelfContained
landlordPresent
sortByDistance
```

---

## Example

```http
GET /properties?campusId=uuid&minRent=500&maxRent=1500
```

---

# Get Property Details

## Endpoint

```http
GET /properties/{propertyId}
```

---

# Get Property Units

## Endpoint

```http
GET /properties/{propertyId}/units
```

---

# Get Nearby Properties

## Endpoint

```http
GET /properties/nearby
```

---

## PATCH: Persona-Aware Recommendation APIs

### Recommendation Inputs

Recommendation services shall consider:

```text
tenantPersona

Budget

Location Preference

Search History

Reservation History
```

### Student Recommendations

Prioritize:

```text
Campus Proximity

Student Occupancy

Affordability
```

### Professional Recommendations

Prioritize:

```text
Business District Access

Privacy

Self Contained Units
```

### General Recommendations

Prioritize:

```text
Area Preference

Budget

Property Features
```

### Design Rule

Recommendation APIs must adapt to user persona while preserving CampusStay's student-first strategy.

---

## PATCH: Property Audience Classification

### Additional Property Fields

```json
{
  "targetTenantAudience": "STUDENT_ONLY | PROFESSIONAL_ONLY | GENERAL_ONLY | MIXED",
  "occupancyCategory": "STUDENTS_ONLY | WORKING_PROFESSIONALS_ONLY | MIXED_OCCUPANCY",
  "landlordLivesOnProperty": true,
  "advanceMonthsRequired": 1,
  "minimumStayMonths": 1
}
```

---

### Field Definitions

targetTenantAudience

Primary audience the property is marketed towards.

---

occupancyCategory

Defines actual occupancy restrictions.

---

Example:

```json
{
  "targetTenantAudience": "STUDENT_ONLY",
  "occupancyCategory": "MIXED_OCCUPANCY"
}
```

Meaning:

Property is marketed primarily to students but may legally accommodate other tenant types.


## PATCH: Tenant Audience Search Filters

### Additional Query Parameters

Supported filters:

```text
tenantAudience

occupancyCategory

nearCampus

nearLandmark

nearBusinessDistrict
```

---

### tenantAudience Values

```text
STUDENT

PROFESSIONAL

GENERAL

MIXED
```

---

### occupancyCategory Values

```text
STUDENTS_ONLY

WORKING_PROFESSIONALS_ONLY

MIXED_OCCUPANCY
```

---

### Example

GET /properties?

```text
tenantAudience=PROFESSIONAL

advanceMonthsRequired=1

nearBusinessDistrict=true
```

---

### Design Rule

Property search must support both student-focused and non-student rental discovery.


## Query Parameters

```text
latitude
longitude
radiusKm
```

---

# Favorites APIs

---

# Add Favorite

## Endpoint

```http
POST /favorites
```

---

## Request

```json
{
  "propertyUnitId": "uuid"
}
```

---

# Remove Favorite

## Endpoint

```http
DELETE /favorites/{favoriteId}
```

---

# Get Favorites

## Endpoint

```http
GET /favorites
```

---

# Property Photo Upload APIs

---

# Request Upload URL

## Endpoint

```http
POST /uploads/request-url
```

---

## Request

```json
{
  "fileName": "room.jpg",
  "contentType": "image/jpeg"
}
```

---

## Response

```json
{
  "success": true,
  "data": {
    "uploadUrl": "signed-url",
    "fileUrl": "public-url"
  }
}
```

---

# API Specification Outcome

This document establishes:

* API Versioning
* Authentication Standards
* Authorization Standards
* Response Standards
* Pagination Standards
* Rate Limiting Standards
* File Upload Standards
* Institution APIs
* Authentication APIs
* Property Discovery APIs
* Favorites APIs

The next section of the API Specification should cover:

1. Property Management APIs
2. Reservation APIs
3. Escrow APIs
4. Payment APIs
5. Messaging APIs
6. Notification APIs
7. Review APIs
8. Verification APIs
9. Analytics APIs
10. Administrative APIs
11. WebSocket Event Contracts
12. Error Code Catalog
