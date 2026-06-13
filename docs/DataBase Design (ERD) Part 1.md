# CampusStay Zambia Database Design (ERD)

Version: 1.1

Status: Approved

Document Type: Database Design (ERD) - Part 1

---

# 1. Database Overview

## Database Engine

PostgreSQL

Recommended Version:

```text
PostgreSQL 16+
```

---

## ID Strategy

All tables use UUID primary keys.

Example:

```sql
id UUID PRIMARY KEY
```

Reason:

* Better security
* Better API design
* Better distributed systems support
* Easier mobile synchronization
* Prevents predictable IDs

---

## Timestamp Strategy

All tables should include:

```sql
created_at TIMESTAMP WITH TIME ZONE
updated_at TIMESTAMP WITH TIME ZONE
```

---

## Soft Delete Strategy

Tables containing user-generated content should include:

```sql
deleted_at TIMESTAMP WITH TIME ZONE NULL
```

Examples:

* users
* properties
* property_units
* reviews
* messages

---

## Naming Convention

All database objects use:

```text
snake_case
```

Examples:

```text
property_units
reservation_deposits
campus_distances
```

---

# 2. PostgreSQL Extensions

Required:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

UUID Generation:

```sql
gen_random_uuid()
```

---

# 3. Database Enums

---

## user_role

```text
STUDENT
LANDLORD
VERIFICATION_OFFICER
ADMIN
```

---

## account_status

```text
PENDING
ACTIVE
SUSPENDED
BANNED
```

---

## landlord_pricing_tier

```text
STARTER
GROWTH
ENTERPRISE
```

---

## property_type

Represents the building or property.

```text
BOARDING_HOUSE
HOUSE
APARTMENT_BUILDING
```

---

## verification_status

```text
PENDING
APPROVED
REJECTED
```

---

## listing_status

```text
DRAFT
PENDING_REVIEW
PUBLISHED
SUSPENDED
ARCHIVED
```

---

## unit_type

Represents what is being rented.

```text
BEDSPACE
PRIVATE_ROOM
SHARED_ROOM
SELF_CONTAINED_ROOM
APARTMENT
FULL_HOUSE
```

---

## accommodation_style

Represents local accommodation styles.

```text
INSIDE_ROOM
COTTAGE
BEDSPACE
SHARED_ROOM
SELF_CONTAINED
FULL_HOUSE
```

---

## occupancy_eligibility

```text
STUDENTS_ONLY
WORKERS_ONLY
STUDENTS_AND_WORKERS
COUPLES_ALLOWED
FAMILY_ALLOWED
```

---

## occupancy_category

```text
STUDENTS_ONLY
WORKING_PROFESSIONALS_ONLY
MIXED_OCCUPANCY
```

## gender_restriction

```text
MALE_ONLY
FEMALE_ONLY
MIXED
```

---

## facility_access_type

```text
PRIVATE
SHARED
NONE
```

---

## availability_status

```text
AVAILABLE
RESERVED
FULL
UNAVAILABLE
```

---

## water_source

```text
BOREHOLE
LUSAKA_WATER
BOTH
```

---

## water_availability

```text
TWENTY_FOUR_HOURS
LIMITED_HOURS
IRREGULAR
```

---

## power_source

```text
ZESCO
ZESCO_SOLAR
ZESCO_GENERATOR
SOLAR_ONLY
```

---

## visitor_policy

```text
VISITORS_ALLOWED
DAYTIME_ONLY
NO_VISITORS
```

---

## noise_level

```text
LOW
MODERATE
HIGH
```

---

# 4. Logical ERD

```text
Institution
    |
    | 1:N
    |
Campus
    |
    | 1:N
    |
Student
```

---

```text
Landlord
    |
    | 1:N
    |
Property
    |
    | 1:N
    |
PropertyUnit
    |
    | 1:N
    |
Reservation
```

---

```text
Property
├── PropertyPhoto
├── VerificationReport
├── CampusDistance
├── NearbyLandmark
├── Review
└── Report
```

---

```text
PropertyUnit
├── PropertyAmenity
├── PropertyPhoto
├── Reservation
├── Review
├── Favorite
└── Report
```

---

# 5. User Management Tables

---

# users

## Purpose

Stores all platform users.

---

## Columns

| Column         | Type                |
| -------------- | ------------------- |
| id             | UUID PK             |
| first_name     | VARCHAR(100)        |
| last_name      | VARCHAR(100)        |
| email          | VARCHAR(255) UNIQUE |
| phone_number   | VARCHAR(20) UNIQUE  |
| password_hash  | TEXT                |
| profile_photo  | TEXT                |
| role           | user_role           |
| account_status | account_status      |
| email_verified | BOOLEAN             |
| phone_verified | BOOLEAN             |
| created_at     | TIMESTAMP           |
| updated_at     | TIMESTAMP           |
| deleted_at     | TIMESTAMP NULL      |

---

## Indexes

```sql
INDEX(email)
INDEX(phone_number)
INDEX(role)
```

---

# students

## Columns

| Column              | Type      |
| ------------------- | --------- |
| id                  | UUID PK   |
| user_id             | UUID FK   |
| institution_id      | UUID FK   |
| campus_id           | UUID FK   |
| subscription_status | BOOLEAN   |
| created_at          | TIMESTAMP |
| updated_at          | TIMESTAMP |

---

## Relationships

```text
Student
 → User
 → Institution
 → Campus
```

---

# landlords

## Columns

| Column              | Type                  |
| ------------------- | --------------------- |
| id                  | UUID PK               |
| user_id             | UUID FK               |
| nrc_number          | VARCHAR(50)           |
| verification_status | verification_status   |
| verified_at         | TIMESTAMP NULL        |
| pricing_tier        | landlord_pricing_tier |
| created_at          | TIMESTAMP             |
| updated_at          | TIMESTAMP             |

---

## Indexes

```sql
INDEX(verification_status)
INDEX(pricing_tier)
```

---

# verification_officers

## Columns

| Column        | Type               |
| ------------- | ------------------ |
| id            | UUID PK            |
| user_id       | UUID FK            |
| employee_code | VARCHAR(50) UNIQUE |
| status        | VARCHAR(50)        |
| created_at    | TIMESTAMP          |
| updated_at    | TIMESTAMP          |

---

# administrators

## Columns

| Column      | Type      |
| ----------- | --------- |
| id          | UUID PK   |
| user_id     | UUID FK   |
| permissions | JSONB     |
| created_at  | TIMESTAMP |
| updated_at  | TIMESTAMP |

---

# 6. Institution Tables

---

# institutions

## Columns

| Column     | Type         |
| ---------- | ------------ |
| id         | UUID PK      |
| name       | VARCHAR(255) |
| short_name | VARCHAR(50)  |
| status     | BOOLEAN      |
| created_at | TIMESTAMP    |
| updated_at | TIMESTAMP    |

---

# campuses

## Columns

| Column         | Type          |
| -------------- | ------------- |
| id             | UUID PK       |
| institution_id | UUID FK       |
| name           | VARCHAR(255)  |
| latitude       | DECIMAL(10,8) |
| longitude      | DECIMAL(11,8) |
| created_at     | TIMESTAMP     |
| updated_at     | TIMESTAMP     |

---

## Indexes

```sql
INDEX(institution_id)
```

---

# campus_distances

## Purpose

Stores calculated distance metrics between properties and campuses.

---

## Columns

| Column             | Type         |
| ------------------ | ------------ |
| id                 | UUID PK      |
| property_id        | UUID FK      |
| campus_id          | UUID FK      |
| distance_km        | DECIMAL(8,2) |
| walking_minutes    | INTEGER      |
| driving_minutes    | INTEGER      |
| last_calculated_at | TIMESTAMP    |

---

## Constraints

```sql
UNIQUE(property_id, campus_id)
```

---

# 7. Property Tables

---

# properties

## Purpose

Represents the physical building or accommodation location.

Examples:

* Boarding House
* Residential House
* Apartment Building

---

## Columns

| Column                     | Type                |
| -------------------------- | ------------------- |
| id                         | UUID PK             |
| landlord_id                | UUID FK             |
| title                      | VARCHAR(255)        |
| description                | TEXT                |
| address                    | TEXT                |
| area                       | VARCHAR(255)        |
| city                       | VARCHAR(255)        |
| province                   | VARCHAR(255)        |
| latitude                   | DECIMAL(10,8)       |
| longitude                  | DECIMAL(11,8)       |
| property_type              | property_type       |
| landlord_lives_on_property | BOOLEAN             |
| total_units_on_property    | INTEGER             |
| water_source               | water_source        |
| water_availability         | water_availability  |
| power_source               | power_source        |
| has_wall_fence             | BOOLEAN             |
| has_secure_gate            | BOOLEAN             |
| has_security_guard         | BOOLEAN             |
| has_outdoor_lighting       | BOOLEAN             |
| verification_status        | verification_status |
| listing_status             | listing_status      |
| created_at                 | TIMESTAMP           |
| updated_at                 | TIMESTAMP           |
| deleted_at                 | TIMESTAMP NULL      |

---

## Indexes

```sql
INDEX(landlord_id)
INDEX(property_type)
INDEX(listing_status)
INDEX(verification_status)
INDEX(water_source)
INDEX(power_source)
INDEX(landlord_lives_on_property)
```

---

# nearby_landmarks

## Purpose

Stores local landmarks used for search, navigation and property discovery.

Examples:

* UNZA Gate 2
* Arcades Bus Stop
* Kalingalinga Market
* Kamwala Market
* Libala Stage
* Ridgeway Campus
* Local Clinic
* Police Post

---

## Columns

| Column          | Type         |
| --------------- | ------------ |
| id              | UUID PK      |
| property_id     | UUID FK      |
| name            | VARCHAR(255) |
| landmark_type   | VARCHAR(100) |
| description     | TEXT         |
| distance_meters | INTEGER      |
| created_at      | TIMESTAMP    |

---

## Indexes

```sql
INDEX(property_id)
INDEX(name)
INDEX(landmark_type)
```

---

# 8. Property Unit Tables

---

# property_units

## Purpose

Represents the actual rentable accommodation.

Examples:

* Bedspace
* Shared Room
* Inside Room
* Cottage
* Self-Contained Room
* Full House

---

## Columns

| Column                  | Type                  |
| ----------------------- | --------------------- |
| id                      | UUID PK               |
| property_id             | UUID FK               |
| name                    | VARCHAR(255)          |
| unit_type               | unit_type             |
| accommodation_style     | accommodation_style   |
| monthly_rent            | DECIMAL(12,2)         |
| security_deposit        | DECIMAL(12,2)         |
| water_cost              | DECIMAL(12,2)         |
| electricity_cost        | DECIMAL(12,2)         |
| internet_cost           | DECIMAL(12,2)         |
| garbage_collection_cost | DECIMAL(12,2)         |
| other_charges           | DECIMAL(12,2)         |
| water_included          | BOOLEAN               |
| electricity_included    | BOOLEAN               |
| internet_included       | BOOLEAN               |
| garbage_included        | BOOLEAN               |
| shareable               | BOOLEAN               |
| occupancy_eligibility   | occupancy_eligibility |
| advance_months_required | INTEGER |
| minimum_stay_months | INTEGER |
| landlord_lives_on_property | BOOLEAN |
| occupancy_category | occupancy_category |
| gender_restriction      | gender_restriction    |
| max_occupants           | INTEGER               |
| available_spaces        | INTEGER               |
| is_self_contained       | BOOLEAN               |
| bathroom_type           | facility_access_type  |
| toilet_type             | facility_access_type  |
| kitchen_type            | facility_access_type  |
| visitor_policy          | visitor_policy        |
| has_curfew              | BOOLEAN               |
| curfew_time             | TIME NULL             |
| noise_level             | noise_level           |
| bedrooms                | INTEGER NULL          |
| bathrooms               | INTEGER NULL          |
| kitchens                | INTEGER NULL          |
| living_rooms            | INTEGER NULL          |
| parking_spaces          | INTEGER NULL          |
| availability_status     | availability_status   |
| created_at              | TIMESTAMP             |
| updated_at              | TIMESTAMP             |
| deleted_at              | TIMESTAMP NULL        |

---

## Indexes

```sql
INDEX(property_id)
INDEX(unit_type)
INDEX(accommodation_style)
INDEX(monthly_rent)
INDEX(availability_status)
INDEX(gender_restriction)
INDEX(occupancy_eligibility)
INDEX(is_self_contained)
INDEX(advance_months_required)
INDEX(minimum_stay_months)
INDEX(occupancy_category)
INDEX(landlord_lives_on_property)
```

---

# property_amenities

## Purpose

Stores amenities available for a specific property unit.

---

## Columns

| Column           | Type         |
| ---------------- | ------------ |
| id               | UUID PK      |
| property_unit_id | UUID FK      |
| amenity_name     | VARCHAR(255) |
| created_at       | TIMESTAMP    |

---

## Examples

```text
WiFi
Borehole
Parking
Study Area
Fridge
Bed
Wardrobe
Stove
Microwave
Backup Power
Air Conditioner
```

---

## Indexes

```sql
INDEX(property_unit_id)
INDEX(amenity_name)
```

---

# property_photos

## Columns

| Column           | Type         |
| ---------------- | ------------ |
| id               | UUID PK      |
| property_id      | UUID FK      |
| property_unit_id | UUID FK NULL |
| image_url        | TEXT         |
| image_type       | VARCHAR(100) |
| uploaded_at      | TIMESTAMP    |

---

## Indexes

```sql
INDEX(property_id)
INDEX(property_unit_id)
```

---

# ERD Part 1 Outcome

This section establishes the database foundation for:

* User Management
* Institution Management
* Property Management
* Property Discovery
* Search & Filtering
* Location Intelligence
* Property Unit Modeling
* Accommodation Classification
* Amenities Management

The design specifically supports real-world accommodation scenarios around UNZA, Ridgeway Campus, and future university expansions across Zambia.

Future search functionality will immediately support:

* Budget range
* Accommodation style
* Bedspaces
* Inside rooms
* Cottages
* Self-contained rooms
* Full houses
* Students only accommodation
* Workers only accommodation
* Mixed accommodation
* Gender restrictions
* Water availability
* Power source
* Landlord presence
* Visitor rules
* Curfew rules
* Nearby landmarks
* Distance to campus
* Security features
* Availability status
* Furnished accommodation
