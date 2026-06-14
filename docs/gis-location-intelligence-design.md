# CampusStay Zambia GIS & Location Intelligence Design

Version: 1.0

Status: GIS Architecture Freeze

Document Type: GIS & Location Intelligence Design

---

# Purpose

This document defines the Geographic Information System (GIS) and Location Intelligence architecture used by CampusStay Zambia.

The purpose of this system is to transform location information into actionable intelligence for:

* Students
* Landlords
* Verification Officers
* Support Teams
* Operations Teams
* Executive Management

This document serves as the authoritative reference for:

* Property Location Management
* Landmark Intelligence
* Campus Distance Intelligence
* Transport Intelligence
* Location Search
* GIS Analytics
* Expansion Intelligence
* Safety Intelligence
* Location Verification

---

# Relationship To Other Documents

This document must be read together with:

```text
domain-model.md

database-design-erd-part-1.md

search-recommendation-engine-design.md

event-tracking-design.md

business-metrics-design.md

forecasting-intelligence-design.md
```

---

# GIS Philosophy

CampusStay does not treat location as a map coordinate only.

Location is business intelligence.

---

PATCH: Student-First Location Intelligence Model

## Purpose

Expand location intelligence beyond campuses while preserving CampusStay's student-first mission.

## Design Principle

CampusStay shall support accommodation discovery for:

```text
Students

Professionals

Graduates

General Renters
```

## Strategic Position

Campus proximity remains a core geographic signal.

However, campuses shall not be the only supported location anchor.

## Long-Term Vision

CampusStay shall evolve into a location-aware rental marketplace while maintaining student-focused experiences.

---

Students are typically asking:

```text
How close is it to campus?

Can I walk?

How much transport will cost?

Is it near a bus stop?

Is it near a market?

Is it safe?

How easy is it to reach?
```

rather than:

```text
What is the street address?
```

---

# GIS Objectives

The GIS system should answer:

```text
Where is the accommodation?

How close is it to campus?

How close is it to landmarks?

How easy is transport?

What is the effective cost of living there?

Which areas are experiencing demand growth?
```

---

# GIS Architecture

CampusStay GIS consists of:

```text
GeoLocation Management

Landmark Intelligence

Campus Distance Intelligence

Transport Intelligence

Safety Intelligence

Location Verification

GIS Analytics

Expansion Intelligence
```

---

# Location Model

## Purpose

Represent physical accommodation locations.

---

PATCH: Multi-Anchor Geographic Model

## Purpose

Support multiple location discovery patterns.

## Supported Geographic Anchors

The GIS platform shall support:

```text
Universities

Colleges

Campuses

Business Districts

Shopping Malls

Transport Hubs

Landmarks

Residential Areas
```

## University Examples

```text
UNZA

CBU

Mulungushi University

NIPA

Evelyn Hone
```

## Business District Examples

```text
Lusaka CBD

Northmead

Woodlands Commercial Area
```

## Landmark Examples

```text
Manda Hill

East Park Mall

Levy Junction
```

## Residential Area Examples

```text
Kalingalinga

Kabwata

Roma

Libala

Avondale

Meanwood
```

## Design Rule

Every property may be associated with multiple geographic anchors simultaneously.

---

# Entity: GeoLocation

Stores:

```text
Latitude

Longitude

Address

Area

City

Province
```

---

# GIS Design Principle

Location information should not be limited to:

```text
Street Address
```

---

Location should support:

```text
Street Address

Area

Landmark

Bus Stop

Market

Campus

Hospital

Police Post
```

---

# Landmark-Based Addressing

## Purpose

Support real-world Zambian accommodation discovery.

---

Examples

```text
Near UNZA Gate 2

Near Ridgeway Campus

Near Kalingalinga Market

Near UTH

Near Police Post

Near Levy Junction
```

---

Landmark references must be treated as first-class location data.

---

# Landmark Intelligence

## Purpose

Provide searchable location context.

---

# Entity: Landmark

## Attributes

```text
id

name

landmarkType

latitude

longitude

area

city

province

isVerified

createdAt
```

---

# Landmark Types

```text
CAMPUS

BUS_STOP

MARKET

HOSPITAL

POLICE_POST

SHOPPING_CENTER

CHURCH

FUEL_STATION

SCHOOL

OTHER
```

---

# Landmark Search

Examples:

```text
Near UTH

Near Kalingalinga Market

Near UNZA Main Campus

Near Kamwala Bus Stop
```

---

# Manual Landmark Management

## Purpose

Support local landmarks not available in map providers.

---

Administrators may create:

```text
Bus Stops

Markets

Police Posts

Community Landmarks
```

---

This is especially important for Zambia.

---

# Area Intelligence

## Purpose

Treat areas as business entities.

---

# Entity: Area

## Attributes

```text
id

name

city

province

isActive
```

---

Examples

```text
Kalingalinga

Kabwata

Libala

Mtendere

Kamwala

Roma

Mandevu
```

---

# Area Metrics

Track:

```text
Demand

Supply

Average Rent

Occupancy Rate

Reservation Volume

Revenue
```

---

# Campus Intelligence

## Purpose

Measure proximity to institutions.

---

# Entity: CampusDistance

Stores:

```text
Property

Campus

Walking Distance

Driving Distance

Public Transport Distance
```

---

# Distance Metrics

Store:

```text
Distance KM

Walking Minutes

Driving Minutes

Public Transport Minutes
```

---

PATCH: Persona-Aware Proximity Scoring

## Purpose

Improve relevance of geographic recommendations.

## Student Proximity Signals

Prioritize:

```text
Campus Distance

Walking Distance To Campus

Student Service Availability

Transport Access To Campus
```

## Professional Proximity Signals

Prioritize:

```text
Distance To Business District

Distance To Workplace Areas

Transport Accessibility

Commercial Area Access
```

## General Renter Proximity Signals

Prioritize:

```text
Area Preference

Landmark Access

Transport Accessibility

Lifestyle Preferences
```

## Design Rule

Geographic relevance shall be calculated based on tenant persona rather than campus proximity alone.

---

# Example

```text
UNZA Main Campus

Walking:
18 Minutes

Driving:
4 Minutes

Public Transport:
8 Minutes
```

---

# Transport Intelligence

## Purpose

Help students estimate travel effort.

---

# Transport Metrics

Track:

```text
Nearest Bus Stop

Walking Time To Bus Stop

Public Transport Time

Estimated Daily Commute
```

---

# Commute Cost Intelligence

## Purpose

Show the true cost of accommodation.

---

Example

```text
Monthly Rent:
K1,200

Estimated Daily Transport:
K30

Estimated Monthly Transport:
K660

Effective Monthly Cost:
K1,860
```

---

Students should be able to compare:

```text
Rent Cost

Transport Cost

Total Cost
```

---

# Bus Stop Intelligence

## Purpose

Support Zambia-specific navigation.

---

# Entity: BusStopDistance

Stores:

```text
Property

Bus Stop

Distance

Walking Minutes
```

---

Examples:

```text
Near Kalingalinga Turn Off

Near Kamwala Bus Stop

Near UNZA Bus Stop
```

---

# Catchment Zones

## Purpose

Associate properties with institutions.

---

Examples:

```text
UNZA Catchment

Ridgeway Catchment

CBU Catchment

NIPA Catchment
```

---

Uses:

```text
Recommendations

Analytics

Marketing
```

---

# Safety Intelligence

## Purpose

Provide contextual safety information.

---

CampusStay should not claim crime statistics.

---

Instead track:

```text
Nearby Police Post

Security Presence

Street Lighting

Verified Reviews

Area Reputation Indicators
```

---

# Safety Indicator

Possible Values:

```text
LOW

MODERATE

GOOD

HIGH
```

---

Generated using:

```text
Verification Reports

Student Reviews

Landmark Data
```

---

# Location Verification

## Purpose

Prevent fake listings.

---

Verification Officer confirms:

```text
Property Exists

Coordinates Correct

Photos Match Property

Location Matches Listing
```

---

# Location Verification Status

```text
PENDING

VERIFIED

REQUIRES_REVIEW

REJECTED
```

---

# Location Confidence Score

## Purpose

Measure confidence in coordinates.

---

Values:

```text
HIGH

MEDIUM

LOW
```

---

Factors:

```text
GPS Accuracy

Verification Status

Landlord Accuracy History
```

---

# Location Quality Score

## Purpose

Support analytics and recommendations.

---

Inputs:

```text
Distance To Campus

Transport Access

Landmark Density

Student Demand

Verification Status
```

---

Outputs:

```text
0 - 100 Score
```

---

# Search Radius Intelligence

## Purpose

Support proximity search.

---

Examples:

```text
Within 500m

Within 1km

Within 2km

Within 5km
```

---

Common Searches:

```text
Near Campus

Near Hospital

Near Market

Near Bus Stop
```

---

PATCH: Expanded Geographic Search

## Purpose

Support both student and non-student property discovery.

## Supported Search Patterns

Users may search by:

```text
Campus

University

Area

Landmark

Shopping Mall

Business District

Transport Hub
```

## Example Student Searches

```text
Near UNZA

Near CBU

Near Mulungushi University
```

## Example Professional Searches

```text
Near Lusaka CBD

Near East Park

Near Levy Junction
```

## Example General Searches

```text
Properties In Roma

Properties In Kabwata

Properties In Libala
```

## Design Principle

Search experiences must adapt to user intent rather than assume every search originates from a campus.

---

# Route Intelligence

## Purpose

Provide future-ready routing data.

---

Potential Indicators:

```text
Paved Road

Accessible During Rain

Known Transport Route

Street Lighting
```

---

Not required for launch.

Architecture must support it.

---

# GIS Recommendations

## Purpose

Support accommodation discovery.

---

Examples:

```text
Other Rooms Near This Property

Popular Rooms Nearby

Walking Distance Alternatives

Similar Accommodation Nearby
```

---

Integrates with:

```text
search-recommendation-engine-design.md
```

---

# GIS Analytics

## Purpose

Support business intelligence.

---

Track:

```text
Searches By Area

Reservations By Area

Move-Ins By Area

Revenue By Area

Occupancy By Area
```

---

PATCH: Market Segment Location Analytics

## Purpose

Understand geographic demand by tenant segment.

## Segment Demand Metrics

Track:

```text
Student Demand By Area

Professional Demand By Area

Graduate Demand By Area

General Rental Demand By Area
```

## Segment Supply Metrics

Track:

```text
Student Inventory By Area

Professional Inventory By Area

General Inventory By Area

Mixed Inventory By Area
```

## Strategic Questions

Answer:

```text
Where are students searching?

Where are professionals searching?

Which areas are underserved?

Which areas have supply shortages?
```

## Integration

Location analytics shall feed:

```text
Business Metrics

Operational Metrics

Forecasting Intelligence

Executive Intelligence
```

---

# GIS Event Tracking

Events include:

```text
landmark.search

area.search

radius.search

campus.search

location.viewed
```

---

Feeds:

```text
event-tracking-design.md
```

---

# Student Heat Maps

## Purpose

Visualize demand.

---

Track:

```text
Search Demand

Property Views

Reservations

Move-Ins
```

by area.

---

Used for:

```text
Marketing

Expansion

Landlord Recruitment
```

---

# Expansion Intelligence

## Purpose

Identify growth opportunities.

---

Questions answered:

```text
Which areas have high demand?

Which areas lack supply?

Where should we recruit landlords?

Which institutions need expansion?
```

---

# GIS Intelligence Dashboard

Display:

```text
Demand By Area

Supply By Area

Revenue By Area

Occupancy By Area

Landlord Growth By Area

Move-Ins By Area
```

---

# Executive GIS Dashboard

Display:

```text
High Demand Areas

Supply Gaps

Expansion Opportunities

Top Revenue Areas

Emerging Student Zones
```

---

# Offline Verification Support

## Purpose

Support field officers in low-connectivity areas.

---

Future capability:

```text
Cached Maps

Cached Coordinates

Offline Property Verification
```

---

# GIS Security

Location data access follows:

```text
authentication-authorization-design.md
```

---

Restricted Information:

```text
Exact Coordinates

Landlord Private Information

Verification Data
```

must be protected appropriately.

---

# Future GIS Readiness

Architecture must support:

```text
Map Clustering

Heat Maps

Route Planning

Live Transport Intelligence

Predictive Area Demand

Advanced GIS Analytics
```

without redesign.

---

PATCH: Rental Marketplace Geographic Expansion

## Purpose

Support future growth beyond student accommodation.

## Supported Markets

```text
Student Accommodation

Professional Rentals

Graduate Housing

General Rental Housing
```

## Geographic Expansion Readiness

The GIS architecture shall support future expansion into:

```text
Additional Cities

Additional Provinces

Non-Student Rental Markets
```

without requiring architectural redesign.

## Strategic Objective

Allow CampusStay to remain:

```text
Student-First
```

while becoming:

```text
Location-Aware

Market-Segment Aware

Expansion Ready
```

---

# Relationship To Analytics

GIS data feeds:

```text
business-metrics-design.md

executive-intelligence-design.md

forecasting-intelligence-design.md

search-recommendation-engine-design.md
```

---

# Outcome

This GIS & Location Intelligence Design establishes:

1. GeoLocation Architecture
2. Landmark Intelligence
3. Area Intelligence
4. Campus Distance Intelligence
5. Transport Intelligence
6. Commute Cost Intelligence
7. Safety Intelligence
8. Location Verification
9. GIS Analytics
10. Student Heat Maps
11. Expansion Intelligence
12. GIS Dashboards

and serves as the official geographic intelligence framework for CampusStay Zambia.
