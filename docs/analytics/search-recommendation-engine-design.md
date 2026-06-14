# CampusStay Zambia Search & Recommendation Engine Design

Version: 1.0

Status: Search Architecture Freeze

Document Type: Search & Recommendation Engine Design

---

# Purpose

This document defines the search architecture, ranking algorithms, recommendation systems, discovery workflows, personalization rules, search analytics integration, and search governance used by CampusStay Zambia.

This document serves as the authoritative reference for:

* Property Search
* Property Discovery
* Recommendation Systems
* Ranking Algorithms
* Search Filters
* Search Personalization
* Demand-Aware Search
* Campus-Based Search
* Search Analytics
* Future AI Recommendation Systems

---

# Relationship To Other Documents

This document depends on:

```text
domain-model.md

feature-specification.md

database-design-erd-part-1.md

event-tracking-design.md

analytics-foundation.md

business-metrics-design.md
```

---

# Search Philosophy

CampusStay search exists to help users find suitable accommodation quickly and accurately.

Search should optimize for:

```text
Relevance

Availability

Accuracy

Trust

Fairness

Speed
```

---

Search should not optimize solely for:

```text
Most Viewed Listings

Highest Paying Landlords

Most Recent Listings
```

unless those factors contribute to user relevance.

---

# Core Search Objectives

The search engine should answer:

```text
What accommodation best matches the student's needs?

Which listings are currently available?

Which listings are closest to the student's institution?

Which listings fit the student's budget?

Which listings are most likely to satisfy the student?
```

---

# Search Architecture

CampusStay search consists of:

```text
Keyword Search

Filter Search

Location Search

Campus Search

Recommendation Engine

Ranking Engine

Availability Engine

Search Analytics Engine
```

---

# Search Sources

Search indexes should include:

```text
Properties

Property Units

Landlords

Amenities

Locations

Landmarks

Institutions

Campuses
```

---

# Searchable Property Fields

## Property Information

```text
Title

Description

Area

Address

Property Type
```

---

## Property Unit Information

```text
Unit Type

Monthly Rent

Advance Months Required

Minimum Stay Months

Gender Restrictions

Occupancy Category
```

---

## Amenities

Examples:

```text
WiFi

Borehole

Security Guard

Parking

Study Area

Fridge

Bed

Wardrobe

Backup Power
```

---

# Zambia-Specific Location Search

## Purpose

Support local accommodation discovery.

Many Zambian accommodations are identified by landmarks rather than formal addresses.

---

PATCH: Multi-Anchor Location Intelligence

## Purpose

Remove dependency on campus-only discovery.

## Supported Location Anchors

Recommendations may use:

```text
Campuses

Universities

Colleges

Business Districts

Landmarks

Shopping Malls

Transport Hubs

Residential Areas
```

## Campus Examples

```text
UNZA

CBU

Mulungushi University
```

## Non-Campus Examples

```text
CBD

Levy Junction

East Park Mall

Manda Hill

Woodlands

Kalingalinga

Roma
```

## Design Principle

Campus proximity is an important signal but must not be the only geographic recommendation signal.

---

# Supported Location Types

```text
Area

Road

Bus Stop

Market

Hospital

Police Post

School

Shopping Center

Campus
```

---

# Examples

```text
Kalingalinga

Mtendere

Kabwata

Libala

Mandevu

Kamwala

Ridgeway
```

---

Searches should support:

```text
Near UNZA

Near Ridgeway Campus

Near Levy Junction

Near Kalingalinga Market

Near UTH

Near Police Post
```

---

# Search Filters

## Institution Filters

```text
Institution

Campus
```

---

## Location Filters

```text
Area

Distance From Campus

Nearby Landmark
```

---

## Property Filters

```text
Property Type

Unit Type
```

---

## Price Filters

```text
Minimum Rent

Maximum Rent

Security Deposit

Advance Months Required
```

---

# Occupancy Filters

```text
Male Only

Female Only

Mixed

Students Only

Workers Only

Mixed Occupancy

Landlord Lives On Property
```

---

# Accommodation Filters

```text
Private Room

Shared Room

Bedspace

Self Contained

Full House
```

---

# Utility Filters

```text
Water Included

Electricity Included

Internet Included

Garbage Collection Included
```

---

# Facility Filters

```text
Private Bathroom

Shared Bathroom

Private Toilet

Shared Toilet

Private Kitchen

Shared Kitchen
```

---

# Availability Filters

```text
Available Now

Reserved

Recently Added

Recently Updated
```

---

# Search Ranking Engine

## Purpose

Determine result ordering.

---

# Ranking Factors

Search ranking should consider:

```text
Availability

Location Relevance

Budget Match

Search Match Quality

Property Quality

Verification Status

Review Score

Reservation Success Rate
```

---

# Ranking Priority Order

## Highest Priority

```text
Availability Status

Verification Status
```

---

## High Priority

```text
Search Relevance

Location Relevance

Budget Match
```

---

## Medium Priority

```text
Review Score

Reservation Success Rate

Property Quality
```

---

## Low Priority

```text
Popularity

Views

Favorites
```

---

PATCH: Persona-Aware Ranking Signals

## Additional Ranking Factors

The recommendation engine shall consider:

```text
Tenant Persona

Target Tenant Audience

Occupancy Category

Advance Months Required

Minimum Stay Duration

Landlord Lives On Property
```

## Student Ranking Signals

Additional ranking weight for:

```text
Campus Proximity

Student-Friendly Properties

Affordable Listings

Student Occupancy
```

## Professional Ranking Signals

Additional ranking weight for:

```text
Business District Access

Private Facilities

Self Contained Units

Professional Occupancy
```

## General Renter Ranking Signals

Additional ranking weight for:

```text
Area Preference

Property Features

Budget Compatibility

Transport Accessibility
```

## Mixed Audience Properties

Mixed audience properties may be recommended to all compatible personas.

---

# Availability Engine

Purpose:

Prevent students from wasting time.

---

Listings should be downgraded or hidden when:

```text
Unit Full

Unit Reserved

Listing Suspended

Verification Expired
```

---

# Real-Time Availability

Search results should update when:

```text
Reservation Made

Reservation Cancelled

Move-In Confirmed

Availability Updated
```

---

# Recommendation Engine

## Purpose

Suggest relevant accommodation.

---

# Recommendation Sources

```text
Search History

View History

Favorites

Reservations

Campus Selection

Budget Preferences
```

---

# Recommendation Categories

## Similar Listings

Example:

```text
Users viewing this room also viewed...
```

---

## Nearby Listings

Example:

```text
Other accommodations near UNZA Main Campus
```

---

## Budget-Based Recommendations

Example:

```text
Rooms within your preferred budget range
```

---

## Campus Recommendations

Example:

```text
Popular accommodations for Ridgeway students
```

---

## Area Recommendations

Example:

```text
Popular accommodations in Kalingalinga
```

---

# Personalization Engine

## Purpose

Improve search relevance over time.

---

PATCH: Tenant Preference Profiles

## User Profile Attributes

Recommendation profiles should maintain:

```text
Tenant Persona

Budget Range

Preferred Areas

Preferred Campuses

Preferred Landmarks

Preferred Property Types

Preferred Occupancy Category
```

## Behavioral Signals

Track:

```text
Property Views

Searches

Favorites

Reservations

Inquiry Activity
```

## Preference Learning

The recommendation engine should continuously refine user preferences based on observed behavior.

## Cold Start Strategy

When insufficient history exists:

```text
Use Tenant Persona

Use Registration Information

Use Popular Nearby Listings

Use Area Demand Signals
```

to generate recommendations.

---

# Student Preference Signals

Track:

```text
Search Filters

Viewed Properties

Favorites

Reservations

Campus Preference

Budget Preference
```

---

# Personalized Recommendations

Examples:

```text
Recommended For You

Because You Viewed

Because You Reserved

Because You Favorited
```

---

PATCH: Tenant Persona Intelligence

## Purpose

Expand recommendations beyond student-only accommodation while preserving the student-first platform strategy.

## Tenant Persona Model

The recommendation engine shall classify users into:

```text
STUDENT

PROFESSIONAL

GRADUATE

GENERAL
```

## Recommendation Principle

Recommendations must prioritize:

```text
User Needs

Location Preferences

Budget Constraints

Occupancy Compatibility

Lifestyle Preferences
```

before recommending properties.

## Student-First Strategy

Students remain the primary target audience.

Student-oriented recommendations should receive additional ranking boosts when applicable.

## Future Expansion

Additional tenant personas may be introduced without redesigning the recommendation architecture.

---

# Demand-Aware Recommendations

Purpose:

Surface areas experiencing strong demand.

---

Examples:

```text
Trending Near UNZA

Popular This Week

High Demand Areas
```

---

# Supply-Aware Recommendations

Purpose:

Prevent overcrowding of demand.

---

Examples:

```text
Similar Options Nearby

Alternative Areas

Newly Available Listings
```

---

# Fair Exposure Rules

## Purpose

Prevent large landlords from dominating search results.

---

Search ranking must not be determined solely by:

```text
Number Of Listings

Landlord Size

Advertising Spend
```

---

Search should maintain:

```text
Relevance

Fairness

Diversity
```

---

# Featured Listings

Purpose:

Allow premium visibility.

---

Rules:

```text
Clearly Marked

Limited Placement

Cannot Completely Override Relevance
```

---

# Fraud-Aware Search Controls

Purpose:

Protect students.

---

Search should prioritize:

```text
Verified Listings

Verified Landlords

High Trust Listings
```

---

Potentially suspicious listings may be:

```text
Flagged

Reduced In Ranking

Temporarily Hidden
```

---

# Search Analytics Integration

Purpose:

Understand demand patterns.

---

Track:

```text
Search Volume

Search Terms

Filter Usage

No Result Searches

Property Clicks

Reservations
```

---

# Search Intelligence Metrics

Examples:

```text
Most Searched Areas

Most Searched Campuses

Most Used Filters

Most Viewed Properties

Highest Conversion Listings
```

---

# Search Suggestions

Purpose:

Help users discover accommodation faster.

---

Examples:

```text
Popular Areas

Nearby Campuses

Recent Searches

Trending Searches
```

---

# Search Performance Requirements

Target response times:

```text
Basic Search
< 500ms

Filtered Search
< 1 second

Recommendations
< 2 seconds
```

---

# Mobile Search Experience

Mobile users should prioritize:

```text
Location

Price

Availability

Distance To Campus
```

---

# Search Security

Search must respect:

```text
Authentication Rules

Subscription Rules

Role Permissions
```

---

Example:

```text
Contact Information Hidden
Until Subscription Requirements Met
```

---

# Future AI Readiness

Search architecture must support:

```text
Semantic Search

Natural Language Search

AI Recommendations

Demand Prediction

Conversational Search
```

without major redesign.

---

PATCH: Market Segment Intelligence

## Purpose

Enable recommendations across multiple rental market segments.

## Supported Segments

```text
Student Market

Professional Market

General Rental Market

Mixed Occupancy Market
```

## Segment Analytics

Track:

```text
Reservation Rates

Conversion Rates

Search Activity

Occupancy Trends
```

per segment.

## Strategic Objective

Allow CampusStay to grow from:

```text
Student Accommodation Platform

to:

Student-First Rental Marketplace
```

without redesigning recommendation infrastructure.

## Reporting Integration

Market segment performance should feed:

```text
Business Metrics

Operational Metrics

Forecasting

Executive Intelligence
```

---

# Example Future Searches

```text
Show me a self-contained room near UNZA under K1,500.

Find a female-only room in Kalingalinga.

Show accommodation within walking distance of Ridgeway Campus.

Find rooms where the landlord does not live on the property.
```

---

# Relationship To Analytics

Search data feeds:

```text
business-metrics-design.md

executive-intelligence-design.md

forecasting-intelligence-design.md
```

---

# Outcome

This Search & Recommendation Engine Design establishes:

1. Search Architecture
2. Search Filters
3. Zambia-Specific Location Search
4. Search Ranking Engine
5. Availability Engine
6. Recommendation Engine
7. Personalization Engine
8. Demand-Aware Recommendations
9. Fraud-Aware Search Controls
10. Search Analytics Integration
11. Fair Exposure Rules
12. Future AI Search Readiness

and serves as the official accommodation discovery and recommendation framework for CampusStay Zambia.
