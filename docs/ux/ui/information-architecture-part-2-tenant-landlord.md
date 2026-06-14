# Information Architecture Part 2: Tenant & Landlord Experience

Version: 1.0

Status: Frozen

Document Type: Information Architecture

---

# Purpose

This document defines the information architecture for tenant and landlord experiences within CampusStay Zambia.

This document specifies:

* Navigation Structure
* Dashboard Structure
* Search Structure
* Reservation Structure
* Messaging Structure
* Account Structure
* Property Management Structure
* Journey Continuation Structure

for all tenant and landlord users.

---

# Relationship To Other Documents

Depends On:

* product-experience-principles.md
* user-personas-and-user-journeys.md
* information-architecture-part-1-foundations.md

Informs:

* tenant-experience-design.md
* landlord-experience-design.md
* search-discovery-experience-design.md
* onboarding-conversion-design.md
* trust-experience-design.md

---

# Tenant Experience Architecture

---

# Tenant Primary Job

The tenant experience exists to help users:

```text
Find
Evaluate
Reserve
Secure
Move Into
```

accommodation with confidence.

---

# Tenant Navigation Architecture

CampusStay shall use bottom navigation for tenant users.

---

# Tenant Primary Navigation

```text
Home
Search
Reservations
Messages
Account
```

---

# Navigation Philosophy

Each navigation item represents a user goal.

Not a system feature.

---

# Home

Purpose:

```text
What should I do next?
```

---

Contains:

* Search Entry
* Journey Continuation
* Recommendations
* Recently Viewed
* Saved Searches
* Popular Areas
* Important Notifications

---

Examples:

Continue Reservation

Continue Search

Complete Verification

Complete Profile

---

# Search

Purpose:

```text
Find Accommodation
```

---

Contains:

* Global Search
* Filters
* Map View
* Search Results
* Saved Searches
* Recent Searches

---

Search must remain accessible globally.

---

# Reservations

Purpose:

```text
Track Accommodation Requests
```

---

Contains:

## Active Reservations

Examples:

```text
Pending

Accepted

Awaiting Payment

Move-In Pending
```

---

## Completed Reservations

Examples:

```text
Successful

Moved In

Closed
```

---

## Expired Reservations

Examples:

```text
Expired

Rejected

Cancelled
```

---

Users should never wonder:

```text
What happened to my reservation?
```

---

# Messages

Purpose:

```text
Communicate
```

---

Contains:

## Property Conversations

Messages linked to specific properties.

---

## Reservation Conversations

Messages linked to reservations.

---

## Support Conversations

Messages linked to support cases.

---

Messages should always maintain context.

---

Bad:

```text
Generic Inbox
```

---

Good:

```text
Property → Conversation

Reservation → Conversation

Support Ticket → Conversation
```

---

# Account

Purpose:

```text
Manage Identity
```

---

Contains:

## Profile

Personal information.

---

## Verification

Identity verification progress.

---

## Saved Properties

User shortlist.

---

## Saved Searches

Saved search criteria.

---

## Payment Methods

Stored payment preferences.

---

## Notifications

Notification preferences.

---

## Settings

Account settings.

---

## Help & Support

Support access.

---

# Tenant Dashboard Architecture

---

# Dashboard Purpose

Answer:

```text
What should I do next?
```

---

Not:

```text
What features does CampusStay have?
```

---

# Dashboard Sections

Ordered by priority.

---

## Section 1

Search Entry

---

Purpose:

Immediate discovery.

---

Examples:

```text
Search For Accommodation

Search By Area

Search By Campus

Search By Workplace
```

---

## Section 2

Journey Continuation

Highest priority section.

---

Examples:

```text
Continue Reservation

Continue Search

Complete Verification

Respond To Landlord
```

---

Only displayed when relevant.

---

## Section 3

Recommended Properties

Personalized recommendations.

---

Based on:

* Search History
* Saved Properties
* Budget
* Intent
* Location

---

## Section 4

Popular Areas

Examples:

```text
Kalingalinga

Libala

Roma

Kabwata

Woodlands
```

---

Future expansion:

Popular campuses and neighborhoods.

---

## Section 5

Recently Viewed

Purpose:

Reduce repeated searching.

---

## Section 6

Saved Searches

Purpose:

Resume exploration quickly.

---

# Tenant Search Architecture

---

# Search Philosophy

Search is the most important tenant capability.

---

Search begins with:

```text
Intent
```

before:

```text
Filters
```

---

# Step 1

Intent Selection

Examples:

```text
Room

Bedsitter

Studio

Apartment

House

Shared Accommodation
```

---

# Step 2

Primary Filters

Examples:

```text
Budget

Location

Availability
```

---

# Step 3

Advanced Filters

Examples:

```text
Wi-Fi

Water Included

Parking

Security

Furnished

Family Friendly
```

---

Advanced filters remain hidden until requested.

---

# Search Results Architecture

Default:

```text
List View
```

---

Secondary:

```text
Map View
```

---

Property cards should prioritize:

```text
Photos

Price

Location

Trust Indicators
```

---

# Property Details Architecture

Property details are decision pages.

---

# Section Order

## Photos

---

## Price

---

## Location

---

## Trust Indicators

Examples:

```text
Verified Property

Verified Landlord

Escrow Protection
```

---

## Availability

---

## Description

---

## Amenities

---

## Property Rules

---

## Landlord Information

---

## Nearby Locations

Examples:

```text
Campus

Workplace

Shops

Hospitals

Transport
```

---

## Recommended Similar Properties

---

# Tenant Journey Continuation Architecture

The platform should remember:

* Searches
* Reservations
* Draft Actions
* Conversations

---

Examples:

```text
Continue Search

Continue Reservation

Resume Conversation
```

---

# Landlord Experience Architecture

---

# Landlord Primary Job

The landlord experience exists to help users:

```text
Advertise

Manage

Fill Vacancies

Communicate

Earn Revenue
```

---

# Landlord Navigation Architecture

Bottom navigation remains.

---

# Landlord Primary Navigation

```text
Home

Properties

Reservations

Messages

Account
```

---

# Home

Purpose:

```text
What requires my attention?
```

---

Contains:

* Occupancy Summary
* Pending Reservations
* New Messages
* Property Performance
* Verification Tasks

---

# Properties

Purpose:

```text
Manage Inventory
```

---

Contains:

## Active Listings

---

## Draft Listings

---

## Verification Status

---

## Archived Listings

---

## Create Property

Primary action.

---

# Reservations

Purpose:

```text
Manage Tenant Requests
```

---

Contains:

## Pending Requests

---

## Accepted Reservations

---

## Completed Reservations

---

## Cancelled Reservations

---

Landlords must always understand reservation status.

---

# Messages

Purpose:

```text
Communicate With Tenants
```

---

Messages remain context-based.

---

Linked to:

* Property
* Reservation
* Support Case

---

# Account

Purpose:

```text
Manage Landlord Identity
```

---

Contains:

* Profile
* Verification
* Payment Details
* Settings
* Support
* Notification Preferences

---

# Landlord Dashboard Architecture

---

# Dashboard Purpose

Answer:

```text
How are my properties performing?
```

---

# Dashboard Sections

---

## Occupancy Summary

Examples:

```text
Occupied Units

Vacant Units

Occupancy Rate
```

---

## Pending Reservations

Requires immediate action.

---

## New Messages

Requires immediate attention.

---

## Property Performance

Examples:

```text
Views

Saves

Reservation Requests
```

---

## Action Center

Examples:

```text
Complete Verification

Upload Missing Photos

Respond To Reservation
```

---

# Property Management Architecture

---

Each property becomes a management workspace.

---

Contains:

## Property Overview

---

## Performance Metrics

---

## Reservation Activity

---

## Messages

---

## Verification Status

---

## Media Management

---

## Edit Listing

---

# Property Creation Architecture

Property creation should support:

* Auto Save
* Drafts
* Progress Tracking

---

Progress examples:

```text
Property Information

Photos

Pricing

Amenities

Verification

Publish
```

---

Users should always know:

```text
What remains to be completed?
```

---

# Landlord Journey Continuation Architecture

Examples:

```text
Complete Listing

Respond To Reservation

Upload Verification Evidence

Respond To Message
```

---

Highest priority tasks should appear first.

---

# Shared Architecture Principles

Tenant and landlord experiences shall both support:

* Saved Progress
* Journey Continuation
* Contextual Messaging
* Trust Indicators
* Persistent Search
* Notification Awareness

---

# Outcome

This document establishes:

1. Tenant Navigation Architecture
2. Tenant Dashboard Architecture
3. Tenant Search Architecture
4. Tenant Reservation Architecture
5. Tenant Messaging Architecture
6. Landlord Navigation Architecture
7. Landlord Dashboard Architecture
8. Property Management Architecture
9. Property Creation Architecture
10. Shared User Experience Standards

and serves as the official information architecture specification for all tenant and landlord experiences within CampusStay Zambia.
