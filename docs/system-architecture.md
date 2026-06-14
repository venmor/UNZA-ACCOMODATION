# CampusStay Zambia System Architecture

Version: 1.0

Status: Architecture Freeze

Document Type: System Architecture

---

# Purpose

This document defines the technical architecture of CampusStay Zambia.

It serves as the blueprint for:

* Backend Development
* Mobile Development
* Web Development
* Database Integration
* Payment Integration
* Notification Services
* Infrastructure Deployment
* Security Design
* Scalability Planning

This architecture is designed to support:

* Students
* Landlords
* Verification Officers
* Administrators

while remaining cost-effective, maintainable, scalable, and suitable for early-stage startup operations.

---

# Architecture Principles

CampusStay follows the following principles:

## Simplicity First

Avoid unnecessary complexity.

The platform should be easy to maintain by a small team.

---

## Mobile First

Most users will access CampusStay using smartphones.

All core user journeys must be optimized for mobile.

---

## Web Accessible

The platform must remain accessible through web browsers for:

* iPhone users
* Landlords
* Administrators

---

## Scalable Design

The architecture should support growth from:

```text
100 Users
```

to

```text
50,000+ Users
```

without major redesign.

---

## Security by Default

All sensitive operations must be protected through:

* Authentication
* Authorization
* Encryption
* Auditing

---

# High-Level Architecture

```text
Mobile Applications
(Web Applications)
        |
        ▼
     Cloudflare
        |
        ▼
       Nginx
        |
        ▼
     NestJS API
        |
 ┌──────┼───────────────┐
 │      │               │
 ▼      ▼               ▼

PostgreSQL   Redis    Cloudflare R2
(PostGIS)    Cache    Object Storage

 │
 ▼

External Services

 ├── Mobile Money
 ├── SMS Provider
 ├── Push Notifications
 └── Monitoring Services
```

---

# Frontend Architecture

## Mobile Applications

Technology:

```text
Flutter
```

---

## Supported Roles

### Student

Functions:

* Registration
* Search Accommodation
* View Listings
* View Maps
* Favorites
* Reservations
* Messaging
* Reviews

---

### Landlord

Functions:

* Property Management
* Unit Management
* Reservation Management
* Messaging
* Availability Updates

---

### Verification Officer

Functions:

* Property Inspection
* Verification Reports
* Photo Uploads
* Safety Assessments

---

## Mobile Strategy

Primary Platform:

```text
Android
```

---

Future Platform:

```text
iOS
```

---

# Web Architecture

## Public Website

Purpose:

* SEO
* Listing Discovery
* iPhone Access
* Marketing

---

Functions:

* Search Listings
* Browse Listings
* Registration
* Login

---

## Landlord Portal

Purpose:

Desktop access for landlords.

Functions:

* Upload Photos
* Manage Properties
* Manage Reservations
* View Analytics

---

## Admin Portal

Purpose:

Administrative operations.

Functions:

* Verification Management
* Dispute Resolution
* Revenue Monitoring
* User Management
* Reporting
* Analytics

---

## Responsive Design

All portals must support:

```text
Desktop
Tablet
Mobile Browser
```

to support field operations.

---

# Backend Architecture

Technology:

```text
NestJS
TypeScript
```

---

## Architecture Style

Modular Monolith

---

## Core Modules

### Authentication Module

Handles:

* Registration
* Login
* JWT
* OTP Verification

---

### User Module

Handles:

* Students
* Landlords
* Officers
* Administrators

---

### Institution Module

Handles:

* Universities
* Campuses

---

### Property Module

Handles:

* Properties
* Property Units
* Amenities
* Photos

---

### Reservation Module

Handles:

* Reservations
* Acknowledgements
* Reservation Events

---

### Escrow Module

Handles:

* Deposits
* Escrow Transactions
* Refunds
* Disputes

---

### Payment Module

Handles:

* Mobile Money
* Subscriptions
* Verification Payments

---

### Messaging Module

Handles:

* Conversations
* Messages
* Attachments

---

### Notification Module

Handles:

* In-App Notifications
* SMS Notifications
* Push Notifications

---

### Verification Module

Handles:

* Property Verification
* Officer Assignments
* Inspection Reports

---

### Analytics Module

Handles:

* Revenue Tracking
* Campus Analytics
* Operational Metrics

---

# Database Architecture

Technology:

```text
PostgreSQL 16+
```

---

## GIS Extension

Technology:

```text
PostGIS
```

---

Purpose:

* Distance Calculations
* Radius Searches
* Nearby Landmarks
* Map Intelligence

---

## Benefits

Supports:

* Nearby Bus Stops
* Nearby Markets
* Nearby Hospitals
* Nearby Police Posts
* Nearby Campuses

---

# Caching Architecture

Technology:

```text
Redis
```

---

## Cached Data

### Property Listings

Examples:

* Trending Listings
* New Listings
* Popular Listings

---

### Search Results

Examples:

* Female Only
* Near Campus
* Self-Contained

---

### Campus Data

Examples:

* Institutions
* Campuses
* Distance Metrics

---

## Benefits

* Faster Searches
* Reduced Database Load
* Better User Experience

---

# Queue Architecture

Technology:

```text
Redis
BullMQ
```

---

## Background Jobs

### SMS Sending

---

### Push Notifications

---

### Image Watermarking

---

### Reservation Expiry Processing

---

### Payment Verification

---

### Distance Calculations

---

### Analytics Processing

---

# Storage Architecture

Technology:

```text
Cloudflare R2
```

---

## Stored Assets

### Property Photos

---

### Verification Photos

---

### Message Attachments

---

### User Profile Photos

---

## Database Storage Strategy

Only URLs are stored inside PostgreSQL.

Files remain in object storage.

---

# Maps Architecture

## Mapping Engine

Technology:

```text
OpenStreetMap
Leaflet
```

---

## Features

### Property Location

---

### Nearby Landmarks

Examples:

* Bus Stops
* Markets
* Hospitals
* Police Posts
* Shopping Areas

---

### Campus Distance Calculations

---

### Route Visualization

---

# Authentication Architecture

## Authentication Method

```text
JWT
```

---

## Access Token

```text
15 Minutes
```

---

## Refresh Token

```text
30 Days
```

---

## Verification

### Phone OTP

Required for:

* Students
* Landlords
* Verification Officers

---

## Password Security

Algorithm:

```text
Argon2
```

---

# Authorization Architecture

Role-Based Access Control (RBAC)

---

## Roles

```text
STUDENT

LANDLORD

VERIFICATION_OFFICER

ADMIN
```

---

Each role receives only the permissions required for its responsibilities.

---

# Real-Time Architecture

Technology:

```text
Socket.IO
```

---

## Real-Time Events

### New Messages

---

### Reservation Requests

---

### Reservation Acceptance

---

### Reservation Rejections

---

### Deposit Confirmation

---

### Escrow Release

---

### Critical Notifications

---

# Notification Architecture

## Channels

### In-App

---

### Push Notification

---

### SMS

---

## Critical Events

Examples:

* Reservation Request
* Reservation Accepted
* Reservation Rejected
* Escrow Dispute
* Move-In Confirmation

---

Critical events may use:

```text
Push + SMS + In-App
```

simultaneously.

---

# Mobile Money Architecture

## Supported Providers

```text
MTN Money

Airtel Money

Zamtel Kwacha
```

---

## Provider Abstraction Layer

All providers must implement:

```text
Create Payment

Verify Payment

Refund Payment

Query Transaction
```

---

Benefits:

Future integrations become easier.

---

# Media Protection Strategy

## Watermarking

All listing images should contain:

```text
CampusStay Zambia
```

or

```text
CampusStay Verified
```

watermarks.

---

## Sharing

Allowed:

```text
Listing Links
```

---

Discouraged:

```text
Direct Image Downloads
```

---

# Rate Limiting Strategy

Purpose:

Protect against abuse.

---

## Login

```text
5 Attempts / 10 Minutes
```

---

## OTP Requests

```text
5 Requests / Hour
```

---

## Reservations

```text
5 Requests / Hour
```

---

## Search APIs

```text
100 Requests / Minute
```

---

# Security Architecture

## HTTPS

Mandatory.

---

## JWT Authentication

Mandatory.

---

## Password Hashing

Argon2.

---

## Audit Logging

All administrative actions must be logged.

---

## Secure File Access

Signed URLs may be introduced in future versions.

---

# Monitoring & Observability

## Error Monitoring

Technology:

```text
Sentry
```

---

Tracks:

* Exceptions
* Crashes
* API Failures

---

## Uptime Monitoring

Technology:

```text
Uptime Kuma
```

---

Tracks:

* API Availability
* Database Availability
* Website Availability

---

# Backup Strategy

## Database Backups

Frequency:

```text
Daily
```

---

Recommended Time:

```text
02:00 AM
```

---

Retention:

```text
30 Days
```

---

## Storage Backups

Cloudflare R2 redundancy plus scheduled export backups.

---

# Deployment Architecture

## Hosting

Recommended:

```text
Hetzner VPS
```

Alternative:

```text
DigitalOcean
```

---

## Infrastructure

```text
Ubuntu Linux

Docker

Nginx

NestJS

PostgreSQL

Redis
```

---

# Scalability Strategy

## Current Target

```text
100 - 10,000 Users
```

---

## Future Target

```text
50,000+ Users
```

---

Scaling Path:

### Phase 1

Single Server

---

### Phase 2

Dedicated Database Server

---

### Phase 3

Separate Queue Workers

---

### Phase 4

Load Balancing

---

### Phase 5

Multi-Server Deployment

---

# University Expansion Strategy

CampusStay must never be hardcoded to:

```text
UNZA
```

or

```text
Ridgeway
```

---

All institutions are data-driven through:

```text
institutions
campuses
```

---

Expansion to:

* CBU
* Mulungushi
* NIPA
* Evelyn Hone
* Northrise

requires database records only.

No application code changes.

---

# Architecture Outcome

This architecture provides the foundation for:

1. Mobile Applications
2. Web Applications
3. Real-Time Messaging
4. GIS-Based Accommodation Discovery
5. Escrow Reservations
6. Mobile Money Payments
7. Verification Operations
8. Revenue Analytics
9. Administrative Operations
10. University Expansion
11. Secure Media Storage
12. Scalable Infrastructure

and serves as the official engineering blueprint for CampusStay Zambia Version 1.
