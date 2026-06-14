# Mobile App Architecture

Version: 1.0

Status: Frozen

Document Type: Mobile Experience Architecture Specification

---

# Purpose

This document defines the mobile operating architecture of CampusStay.

It establishes how users navigate, switch contexts, continue missions, recover progress, operate under poor connectivity, and move between platform experiences.

This is not a navigation document.

It is the operating system specification for the CampusStay mobile experience.

---

# Core Philosophy

Most accommodation platforms optimize browsing.

CampusStay optimizes confident housing decisions.

The mobile architecture therefore prioritizes:

- Decision velocity
- Decision confidence
- Mission completion
- Context preservation
- Trust
- Reduced cognitive load

The platform should feel like a Housing Decision Assistant rather than a Property Marketplace.

---

# Mobile Architecture Principles

## Principle 1

Users enter missions, not dashboards.

## Principle 2

Search is an action, not a destination.

## Principle 3

Navigation must follow the housing journey.

## Principle 4

Notifications must restore context.

## Principle 5

Users should continue where they left off.

## Principle 6

Connectivity must not be assumed.

## Principle 7

Role is context, not identity.

---

# Application Model

## Recommended Model

Single Application

Single Identity

Multiple Roles

Dynamic Role Switching

---

## Rejected Model

Separate Tenant App

Separate Landlord App

Reason:

- Duplicate onboarding
- Duplicate trust systems
- Duplicate messaging systems
- Duplicate identity systems
- Poor role switching
- Higher maintenance cost

---

# Identity Architecture

User
↓
Verified Identity
↓
Role Assignments

Example:

User
↓
Verified Identity
↓
Tenant
Landlord

---

# Role Architecture

## Supported Roles

- Tenant
- Landlord
- Operations (Companion Access)
- Management (Companion Access)

Future:

- University Staff
- Housing Partners
- External Organizations

---

# Role Switching Architecture

## Rule

Role switching must never require logout.

Users change context.

Users do not change identity.

---

## Entry Selection

During onboarding users may choose:

- Tenant
- Landlord
- Both

---

## Switching Methods

### Profile Switcher

Primary switching mechanism.

### Quick Switch

Accessible from global profile controls.

### Smart Suggestions

Future enhancement for multi-role users.

---

# Tenant Mobile Architecture

## Bottom Navigation Model

Discover
My Choices
Activity
Profile

---

# Discover Workspace

Mission:

Find accommodation opportunities.

Contains:

- Search
- Recommendations
- Map Explorer
- Area Explorer
- Saved Properties
- Recently Viewed

---

# My Choices Workspace

Mission:

Help tenants make confident decisions.

Contains:

- Property Comparison
- Shortlists
- Top Picks
- Cost Analysis
- Trust Analysis
- Decision Assistance
- Recommendation Ranking

This workspace represents the Decision Center of CampusStay.

---

# Activity Workspace

Mission:

Track active housing activity.

Contains:

- Reservations
- Messages
- Notifications
- Escrow
- Agreements
- Move-In Progress
- Support

---

# Profile Workspace

Mission:

Manage identity and preferences.

Contains:

- Verification
- Account
- Settings
- Trust Status
- Role Switching

---

# Landlord Mobile Architecture

## Bottom Navigation Model

Occupancy
Properties
Revenue
Growth
Profile

---

# Occupancy Workspace

Primary landlord workspace.

Mission:

Maximize occupancy and manage active tenants.

Contains:

- Reservation Requests
- Active Occupancy
- Vacancy Management
- Tenant Profiles

---

# Properties Workspace

Mission:

Manage property inventory.

Contains:

- Listings
- Availability
- Media Management
- Listing Quality

---

# Revenue Workspace

Mission:

Monitor earnings and payments.

Contains:

- Earnings
- Escrow Monitoring
- Revenue Analytics
- Forecasts

---

# Growth Workspace

Mission:

Improve portfolio performance.

Contains:

- Demand Insights
- Market Intelligence
- Expansion Opportunities

---

# Operations Mobile Companion

Operations is desktop-first.

Mobile serves as an awareness and response layer.

Supports:

- Critical Alerts
- Escalations
- Verification Approvals
- Incident Notifications

Does not support full investigation workflows.

---

# Management Mobile Companion

Management is desktop-first.

Mobile serves as an executive awareness layer.

Supports:

- Marketplace Health
- Revenue Snapshot
- Trust Snapshot
- Critical Risks
- Strategic Alerts

---

# Context Preservation Architecture

## Core Principle

The application should remember user intent.

Users should not restart unfinished journeys.

---

# Stored Context

The platform stores:

- Last Workspace
- Last Screen
- Last Property
- Last Comparison
- Last Reservation Step
- Last Escrow Step
- Last Support Context

---

# Resume Mission Architecture

Examples:

Property Comparison
→ Resume Comparison

Reservation Process
→ Resume Reservation

Move-In Checklist
→ Resume Move-In

Support Ticket
→ Resume Support Flow

---

# Continue Where You Left Off

The platform homepage may surface:

Continue Previous Mission

as a primary experience block.

---

# Notification Architecture

## Principle

Notifications are context restoration mechanisms.

Notifications are not destinations.

---

## Notification Routing Rule

Notification
↓
Relevant Workspace
↓
Relevant Screen

---

# Awareness Notifications

Example:

New Property Available

Destination:

Property Details

---

# Decision Notifications

Example:

Better Match Found

Destination:

My Choices Workspace

---

# Reservation Notifications

Example:

Reservation Approved

Destination:

Reservation Timeline

---

# Escrow Notifications

Example:

Payment Released

Destination:

Escrow Status

---

# Support Notifications

Example:

Ticket Updated

Destination:

Support Ticket

---

# Deep Linking Architecture

Every major mission state must support deep linking.

Supported Targets:

- Property Details
- Property Comparison
- Reservation Timeline
- Escrow Status
- Move-In Checklist
- Support Tickets
- Verification Requests

---

# Offline First Architecture

## Principle

Student connectivity is inconsistent.

CampusStay must continue functioning under weak network conditions.

---

# Offline Read Support

Cached Data:

- Saved Properties
- Property Details
- Messages
- Reservations
- Move-In Instructions
- Support Tickets
- Verification Status

---

# Image Caching Strategy

Always Cache:

- Property Thumbnails

Conditionally Cache:

- Full Resolution Property Images

This reduces bandwidth usage.

---

# Offline Action Queue

Users may perform actions while offline.

Examples:

- Save Property
- Send Message
- Create Support Ticket
- Update Profile

Actions are stored locally.

---

# Sync Architecture

## Immediate Sync

When connectivity exists.

## Background Sync

When connectivity returns.

## Conflict Resolution

If data changes while offline:

System informs users before applying updates.

Trust must be preserved.

---

# Data Saver Mode

Student-focused optimization mode.

May:

- Lower image quality
- Reduce map requests
- Delay large downloads
- Prioritize essential content

---

# Mission First Entry Architecture

Users should enter their active mission.

Not a generic dashboard.

Examples:

Comparing Properties
→ Comparison Workspace

Reservation In Progress
→ Reservation Timeline

Move-In Preparation
→ Move-In Checklist

Support Resolution
→ Support Context

---

# Future Expansion Readiness

The architecture must support:

- Multiple Universities
- Multiple Cities
- Professional Housing
- Apartments
- Hostels
- Family Housing

without redesigning navigation.

---

# Outcome

This architecture establishes CampusStay as a mission-driven housing platform where navigation, notifications, context preservation, and offline support work together to help users make confident housing decisions and successfully complete accommodation journeys.