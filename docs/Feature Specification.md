# CampusStay Zambia

## Student Accommodation Platform for UNZA and Other Universities

Version: 2.0
Status: Planning Phase
Document Type: Product Feature Specification (PRD)

---

# 1. Project Overview

## Purpose

CampusStay Zambia is a verified student accommodation marketplace designed to help students find safe, affordable, and verified accommodation near their campus without relying on unverified agents.

The platform connects:

* Students
* Landlords
* Property Managers
* Property Verification Officers
* Platform Administrators

The platform aims to eliminate:

* Fake listings
* Scam agents
* Viewing fees
* Outdated advertisements
* Unnecessary travel to unavailable properties
* Inaccurate accommodation information

---

# 2. Core Objectives

## Student Objectives

Students should be able to:

* Find accommodation quickly
* View verified property information
* Access accurate property locations
* Avoid scams
* Compare multiple properties
* Contact landlords directly
* Receive real-time availability updates
* Secure accommodation before traveling
* Reserve accommodation safely through escrow

## Landlord Objectives

Landlords should be able to:

* Advertise accommodation easily
* Manage vacancies efficiently
* Reach students directly
* Update room availability instantly
* Reduce dependence on informal agents
* Receive serious reservation requests only
* Manage multiple accommodation units from one property

## Platform Objectives

The platform should:

* Verify all listed properties
* Maintain listing quality
* Provide accurate location data
* Protect students from fraud
* Facilitate trusted communication
* Enable secure reservation deposits
* Support multiple accommodation types

---

# 3. User Roles

## Student

### Permissions

* Create account
* Login
* Search accommodation
* View listings
* Save favorite properties
* Leave reviews
* Chat with landlords
* Reserve rooms
* Report suspicious listings

---

## Landlord

### Permissions

* Register account
* Submit property listings
* Manage properties
* Manage property units
* Update availability
* Upload photos
* Receive inquiries
* Respond to messages

---

## Property Verification Officer

### Permissions

* Inspect properties
* Verify landlord information
* Upload verification reports
* Capture GPS coordinates
* Upload professional photographs
* Approve or reject property submissions

---

## Administrator

### Permissions

* Manage users
* Manage properties
* Manage subscriptions
* Review reports
* Approve listings
* Monitor platform operations
* Generate reports and analytics

---

## PATCH: Tenant Registration & Persona Selection

### Purpose

CampusStay supports both student and non-student tenants.

The platform remains Student-First but must not require all users to be students.

---

### Registration Flow

Users registering as accommodation seekers shall select:

```text
Tenant Type
```

Available Options:

```text
Student

Working Professional

Graduate

General Renter
```

---

### Dynamic Registration Fields

#### Student

Display:

```text
Institution Name

Student Number (Optional)

Program Of Study
```

---

#### Working Professional

Display:

```text
Occupation

Employer Name (Optional)
```

---

#### Graduate

Display:

```text
Institution Name

Occupation
```

---

#### General Renter

No educational fields required.

---

### Design Principle

The platform must never force users to identify as students.

Student-specific information is only requested when applicable.

---

### Future Expansion

Additional tenant categories may be introduced without redesigning registration.


# 4. Authentication System

## Student Registration

### Required Information

* Full Name
* Phone Number
* Email Address
* Password
* Institution
* Campus

### Verification

* Email Verification
* Phone Verification (OTP)

---

## Landlord Registration

### Required Information

* Full Name
* NRC Number
* Phone Number
* Email Address
* Password

### Verification Requirements

* NRC Upload
* Selfie Verification
* Phone Verification
* Property Ownership Verification

---

# 5. Campus Selection System

## Description

Students select their institution and campus during registration.

The system prioritizes accommodation listings based on proximity to the selected campus.

---

## Initial Campus Support

### UNZA Main Campus

Recommended Areas:

* Kalingalinga
* Kalundu
* Chelstone
* Mtendere
* Avondale

### Ridgeway Campus

Recommended Areas:

* Libala
* Chilenje
* Kabwata
* Kamwala
* Woodlands

---

## Future Expansion

* Copperbelt University (CBU)
* Mulungushi University
* Levy Mwanawasa Medical University (LMMU)
* ZCAS
* Evelyn Hone College

---

# 6. Property Listing System

## Description

Landlords create accommodation listings.

All listings require verification before becoming visible to students.

A Property represents the physical location or building.

Examples:

* Boarding House
* Student Lodge
* Apartment Block
* Standalone House

---

## Property Information

### Basic Details

* Property Name
* Property Type
* Property Description

### Location Information

* Province
* District
* Area
* Street Address
* GPS Coordinates

### Property Types

* Boarding House
* Student Lodge
* Apartment Block
* Standalone House

---

# 7. Property Unit System

## Description

A Property Unit represents the actual rentable accommodation within a property.

Examples:

* Bedspace
* Private Room
* Shared Room
* Self-Contained Room
* Apartment Unit
* Full House

Each Property may contain one or many Property Units.

---

## Accommodation Types

* Bedspace
* Private Room
* Shared Room
* Self-Contained Room
* Apartment
* Full House

---

## Pricing Information

* Monthly Rent
* Security Deposit
* Water Charges
* Garbage Collection Charges
* Electricity Charges
* WiFi Charges
* Other Charges

---

## Occupancy Policies

* Single Occupant Only
* Shared Occupancy Allowed
* Couples Allowed
* Students Only
* Working Professionals Allowed

---

## Gender Restrictions

* Male Only
* Female Only
* Mixed

---

## Capacity Information

* Maximum Occupants
* Available Spaces
* Available Bedspaces

---

## Sharing Rules

### Shareable Room

Allows multiple tenants to split accommodation costs.

### Non-Shareable Room

Only one tenant allowed.

---

## Facilities

### Bathroom Type

* Private
* Shared

### Toilet Type

* Private
* Shared

### Kitchen Access

* Private
* Shared

### Self-Contained

Indicates that the unit has private facilities and does not require sharing.

---

## Full House Information

For Full House listings:

* Number of Bedrooms
* Number of Bathrooms
* Number of Kitchens
* Number of Living Rooms
* Number of Parking Spaces

---

# 8. Amenities System

## Description

Landlords may specify amenities available within a property unit.

---

## Supported Amenities

* WiFi
* Borehole
* Security Guard
* Parking
* Study Area
* Backup Power
* Air Conditioning

---

## Furniture Amenities

* Bed
* Mattress
* Wardrobe
* Study Desk
* Fridge
* Stove
* Microwave
* Sofa

---

# 9. Map Integration

## Purpose

Provide precise property locations.

---

## Features

### Interactive Map

Students can:

* View property locations
* View nearby services
* Explore surrounding areas

### Navigation

Students can:

* Get directions
* View walking distance to campus
* View driving distance to campus
* View public transport routes to campus

---

## Campus Distance Information

Display:

* Distance to Campus (KM)
* Estimated Walking Time
* Estimated Driving Time

---

## Preferred Technology

### Primary

Google Maps API

### Alternative

OpenStreetMap

---

# 10. Property Verification System

## Description

No listing becomes public without verification.

---

## Verification Workflow

### Step 1

Landlord submits listing.

Status:

Pending Verification

### Step 2

Verification Officer visits property.

Checks:

* Physical existence
* Ownership confirmation
* Safety assessment
* Utilities verification
* Property condition

### Step 3

GPS coordinates recorded.

### Step 4

Professional photographs uploaded.

### Step 5

Administrator reviews submission.

### Step 6

Property approved.

Status:

Verified Property

---

# 11. Property Gallery

## Supported Images

* Exterior View
* Bedrooms
* Bathrooms
* Kitchen
* Yard
* Security Features
* Property Unit Photos

---

## Limits

Minimum Photos:

5

Maximum Photos:

30

---

# 12. Real-Time Availability System

## Availability States

### Available

Unit is available.

### Reserved

Unit is reserved by a student.

### Full

No spaces available.

### Unavailable

Temporarily unavailable.

### Availability Unconfirmed

Landlord has not updated status recently.

---

## Automated Reminders

System sends reminders every 7 days requesting landlords to confirm availability.

---

# 13. Search and Filtering System

## Search Filters

### Price

* Minimum Rent
* Maximum Rent

### Distance

* Within 1 km
* Within 3 km
* Within 5 km
* Walking Time

### Accommodation Type

* Bedspace
* Private Room
* Shared Room
* Self-Contained Room
* Apartment
* Full House

### Gender Restriction

* Male
* Female
* Mixed

### Occupancy Policy

* Single Occupant
* Shared Occupancy
* Couples Allowed
* Students Only
* Working Professionals

### Amenities

* WiFi
* Borehole
* Security
* Parking
* Furnished
* Study Area
* Backup Power

### Financial Filters

* Advance Months Required
    * 1 Month
    * 2 Months
    * 3 Months

* Minimum Stay Duration

### Occupancy Filters

* Students Only

* Working Professionals Only

* Mixed Occupancy

* Landlord Lives On Property

### Lifestyle Filters

* Self Contained

* Shared Facilities

* Private Facilities

---

## PATCH: Tenant Audience Search Filters

### Purpose

Support both student-focused and general rental searches.

---

### Audience Filters

Users may filter properties by:

```text
Student Friendly

Professional Friendly

General Rental

Mixed Audience
```

---

### Occupancy Filters

Users may filter by:

```text
Students Only

Working Professionals Only

Mixed Occupancy
```

---

### Lifestyle Filters

Users may filter by:

```text
Landlord Lives On Property

Private Facilities

Shared Facilities

Self Contained
```

---

### Location Filters

Location filtering shall support:

```text
Near Campus

Near Business District

Near Landmark

Near Shopping Mall

Near Workplace
```

---

### Examples

Student Search:

```text
Near UNZA

Student Friendly

1 Month Advance
```

---

Professional Search:

```text
Near CBD

Professional Friendly

Self Contained
```


# 14. Subscription System

## Free Tier

Students can:

* Browse listings
* View photos
* View reviews
* View locations
* Save favorites

---

## Premium Tier

Students can:

* View landlord contacts
* Chat landlords
* Reserve accommodation
* Receive priority notifications

---

# 15. In-App Messaging

## Features

Students can:

* Ask questions
* Request viewings
* Request additional information

Landlords can:

* Respond to inquiries
* Share updates
* Confirm availability

---

## Security

* Message history stored
* Admin moderation available
* Spam protection enabled

---

# 16. Reservation & Escrow System

## Purpose

Provide secure accommodation reservations.

Students reserve accommodation without sending money directly to landlords.

---

## Reservation Process

Student selects accommodation.

↓

Student pays Reservation Deposit.

↓

Platform holds funds in Escrow.

↓

Accommodation Unit marked Reserved.

↓

Student moves in.

↓

Move-In Confirmation completed.

↓

Funds released to landlord.

---

## Reservation Deposit

Students may reserve accommodation using a reservation deposit.

---

## Securing Fee

If a student cancels a reservation:

* A securing fee is retained.
* Remaining funds are refunded.

Purpose:

* Prevent fake reservations
* Encourage serious applicants
* Protect listing opportunities

---

## Landlord Cancellation

If a landlord cancels:

* Student receives a full refund
* Platform may apply penalties to landlord accounts

---

# 17. Review and Rating System

## Review Categories

Students rate:

* Security
* Cleanliness
* Water Reliability
* Internet Reliability
* Landlord Professionalism
* Noise Levels

---

## Rating Scale

1 Star → 5 Stars

---

## Anti-Fraud Rule

Only verified tenants may leave reviews.

---

# 18. Favorites System

Students can:

* Save listings
* Build a shortlist
* Compare accommodations
* Receive listing updates

---

# 19. Notification System

## Student Notifications

* New nearby listings
* Availability updates
* Reservation reminders
* Price changes
* New messages

---

## Landlord Notifications

* New inquiries
* Listing approvals
* Verification updates
* Subscription notifications
* Reservation requests

---

# 20. Reporting System

## Report Categories

* Scam Listing
* Fake Photos
* Incorrect Pricing
* Harassment
* Misleading Information
* Property No Longer Available

---

## Administrator Actions

* Investigate Reports
* Suspend Listing
* Suspend User
* Remove Property
* Ban Account

---

# 21. Landlord Service Packages

## Verification Service

Property verification and onboarding.

---

## Featured Listing

Highlighted placement in search results.

---

## Priority Listing

Higher ranking than standard listings.

---

## Professional Photography

Property photography service provided by CampusStay.

---

## Landlord Pricing Tiers

### Starter

1–3 Active Units

### Growth

4–10 Active Units

### Enterprise

11+ Active Units

Landlords with more units may receive discounted service fees.

---

# 22. Administration Dashboard

## User Management

Manage:

* Students
* Landlords
* Verification Officers
* Administrators

---

## Property Management

Manage:

* Properties
* Property Units
* Reviews
* Reports
* Verification Requests

---

## Revenue Management

Track:

* Subscription Revenue
* Verification Revenue
* Featured Listing Revenue
* Photography Revenue
* Reservation Revenue

---

# 23. Analytics Dashboard

## Platform Metrics

Monitor:

* Active Students
* Active Landlords
* Active Properties
* Active Property Units
* Available Units
* Occupancy Rate
* Most Viewed Listings
* Most Searched Areas

---

# 24. Security Requirements

## Authentication

* JWT Authentication
* Password Hashing
* Role-Based Access Control
* Session Management

---

## Verification

* Email Verification
* Phone Verification
* Identity Verification

---

## Data Protection

* Encrypted Passwords
* Secure Payment Processing
* Secure File Uploads

---

# 25. Future Features (Version 2+)

## AI Room Recommendation Engine

Recommend accommodation based on:

* Budget
* Campus
* Gender
* Distance Preferences
* Past Searches

---

## Safety Score

Calculate safety ratings using:

* Student Reviews
* Verification Reports
* Area Assessments

---

## Transport Cost Calculator

Estimate:

* Daily Cost
* Weekly Cost
* Monthly Cost

---

## Utility Cost Calculator

Estimate:

* Water Expenses
* Electricity Expenses
* Internet Expenses

---

## Digital Lease Agreements

* Lease Generation
* Electronic Signatures
* Lease Storage

---

## Online Rent Payments

* Rent Collection
* Automated Receipts
* Payment History

---


## PATCH: Persona-Aware Recommendations

### Purpose

Improve recommendation quality for different tenant groups.

---

Recommendation engine shall consider:

```text
Tenant Persona

Budget

Location Preference

Search History

Reservation History
```

---

### Student Recommendations

Prioritize:

```text
Campus Proximity

Student Occupancy

Budget Accommodation
```

---

### Professional Recommendations

Prioritize:

```text
Business District Proximity

Privacy

Self Contained Units
```

---

### General Renters

Prioritize:

```text
Area Preferences

Budget

Property Features
```

---

### Design Principle

Recommendations must adapt to user needs while maintaining a student-first experience.


## Multi-University Expansion

Support institutions across Zambia.
