# Screen Inventory

Version: 1.1

Status: Frozen

Document Type: UX/UI Architecture Specification

---

# Purpose

This document defines the authoritative screen ecosystem for CampusStay.

The inventory exists to eliminate ambiguity in frontend architecture by establishing:

- Screen ownership
- Surface ownership
- Workspace ownership
- Mission alignment
- Navigation boundaries
- Future expansion rules

This document serves as the source of truth for:

- Mobile App Architecture
- Web App Architecture
- User Flow Catalog
- Wireframes
- Screen Specifications
- Frontend Engineering
- AI Agent Development

---

# Core Principle

CampusStay is organized around missions, not pages.

Screens are implementation units.

Workspaces are mission environments.

Product Surfaces are mission domains.

Every screen must support a clearly defined user outcome.

---

# Architecture Hierarchy

Platform
↓
Product Surface
↓
Experience Area
↓
Workspace
↓
Screen
↓
Component

---

# Workspace vs Screen Classification Rules

## Workspace Definition

A Workspace is a mission environment containing multiple screens, views, widgets, panels, workflows, or decision tools.

Examples:

- Decision Center Workspace
- Executive Command Center Workspace
- Trust Intelligence Workspace
- Occupancy Management Workspace

## Screen Definition

A Screen is a single navigable destination with one primary mission.

A screen should satisfy:

- One primary purpose
- One primary context
- One primary destination

## Screen Test

If an experience contains:

- Multiple dashboards
- Multiple navigation layers
- Multiple unrelated contexts

it should be classified as a Workspace.

---

# Cross-Surface Workspaces

Certain mission ecosystems span multiple surfaces.

Screens remain singly owned.

Workspaces may participate across multiple surfaces.

## Reservation Ecosystem

Participating Surfaces:

- Tenant
- Landlord
- Operations

## Escrow Ecosystem

Participating Surfaces:

- Tenant
- Landlord
- Operations
- Management

## Messaging Ecosystem

Participating Surfaces:

- Tenant
- Landlord
- Operations
- Management

## Trust Ecosystem

Participating Surfaces:

- Tenant
- Landlord
- Operations
- Management

## Notification Ecosystem

Participating Surfaces:

- All platform roles

---

# Screen Metadata Standard

Every future screen specification must include:

- Screen ID
- Screen Name
- Surface Owner
- Experience Area
- Workspace
- Mission
- Primary Device
- Entry Points
- Exit Paths
- Criticality

## Criticality Levels

### Critical

Directly affects conversion, trust, revenue, occupancy, operations, or strategic decisions.

### Important

Supports primary workflows.

### Supporting

Improves experience but is not mission critical.

---

# Shared Platform Screen Inventory

## Identity Surface

### Authentication Workspace

- Splash Screen
- Welcome Screen
- Login Screen
- Registration Screen
- Role Selection Screen
- Password Recovery Screen
- Session Recovery Screen

### Identity Workspace

- Profile Creation Screen
- Profile Completion Screen
- Identity Verification Screen
- Verification Status Screen
- Verification History Screen

### Security Workspace

- Security Center
- Password Management Screen
- Multi-Factor Authentication Screen
- Active Sessions Screen

---

## Communication Surface

### Messaging Workspace

- Inbox Screen
- Conversation List Screen
- Conversation Detail Screen
- Media Viewer Screen
- Shared Documents Screen

---

## Notification Surface

### Notification Workspace

- Notification Center
- Notification Detail Screen
- Notification Preferences Screen

---

## Trust Surface

### Trust Workspace

- Trust Dashboard
- Trust Score Screen
- Trust History Screen
- Appeals Screen

---

## Settings Surface

### Settings Workspace

- Account Settings
- Privacy Settings
- Security Settings
- Language Settings
- Accessibility Settings

---

## System State Screens

- Offline State Screen
- Maintenance Screen
- Session Expired Screen
- Permission Denied Screen
- Error Recovery Screen
- Empty State Templates

---

# Tenant Screen Inventory

## Discovery Surface

### Discovery Workspace

- Tenant Home Dashboard
- Search Workspace Screen
- Search Results Screen
- Map Explorer Screen
- Area Explorer Screen
- Recommendation Center Screen
- Saved Properties Screen
- Recently Viewed Screen

## Decision Surface

### Property Evaluation Workspace

- Property Details Screen
- Property Gallery Screen
- Property Reviews Screen
- Landlord Profile Screen
- Amenities Screen

### Decision Center Workspace

- Property Comparison Screen
- Cost Breakdown Screen
- Trust Assessment Screen
- Recommended Choice Screen

## Reservation Surface

### Reservation Workspace

- Reservation Dashboard
- Reservation Wizard Screen
- Reservation Summary Screen
- Reservation Timeline Screen

### Escrow Workspace

- Escrow Center Screen
- Escrow Status Screen
- Payment Confirmation Screen

### Agreement Workspace

- Agreement Review Screen
- Agreement Acceptance Screen

### Move-In Workspace

- Move-In Preparation Screen
- Move-In Checklist Screen

## Resident Surface

### Resident Workspace

- Resident Dashboard
- Resident Notifications Screen
- Support Center Screen
- Support Ticket Screen
- Renewal Center Screen
- Renewal Decision Screen

---

# Landlord Screen Inventory

## Property Surface

### Property Management Workspace

- Landlord Dashboard
- Portfolio Overview Screen
- Property Workspace Screen
- Property Detail Management Screen
- Property Media Management Screen
- Availability Management Screen
- Listing Quality Center Screen

## Occupancy Surface

### Occupancy Management Workspace

- Occupancy Dashboard
- Reservation Requests Screen
- Reservation Review Screen
- Tenant Profiles Screen
- Active Occupancy Screen
- Vacancy Management Screen

## Revenue Surface

### Revenue Workspace

- Revenue Dashboard
- Earnings Analytics Screen
- Escrow Monitoring Screen
- Payment History Screen
- Revenue Forecast Screen

## Growth Surface

### Growth Workspace

- Market Intelligence Screen
- Demand Insights Screen
- Portfolio Expansion Screen
- Competitive Benchmark Screen

---

# Operations Screen Inventory

## Verification Surface

### Verification Workspace

- Verification Dashboard
- Verification Queue Screen
- Verification Review Screen
- Verification Detail Screen
- Verification Escalation Screen
- Verification Analytics Screen

## Support Surface

### Support Workspace

- Support Dashboard
- Ticket Queue Screen
- Ticket Detail Screen
- User History Screen
- Escalation Center Screen

## Investigation Surface

### Investigation Workspace

- Incident Dashboard
- Incident Detail Screen
- Fraud Investigation Screen
- Evidence Review Screen
- Investigation Timeline Screen
- Case Resolution Screen

## Trust Surface

### Trust Operations Workspace

- Trust Monitoring Dashboard
- Trust Alerts Screen
- Trust Intelligence Screen
- Trust Analytics Screen
- Risk Monitoring Screen

## Administration Workspace

- Operations Dashboard
- Audit Logs Screen
- Workflow Monitoring Screen
- Staff Activity Screen

---

# Management Screen Inventory

## Executive Surface

### Executive Command Center Workspace

- Executive Briefing Screen
- Critical Risks Screen
- Strategic Opportunities Screen

## Intelligence Surface

### Business Intelligence Workspace

- Marketplace Health Screen
- Revenue Intelligence Screen
- Trust Intelligence Screen
- Expansion Intelligence Screen
- Organizational Intelligence Screen

## Forecasting Surface

### Forecast Workspace

- Forecast Center Screen
- Demand Forecast Screen
- Revenue Forecast Screen
- Capacity Forecast Screen
- Scenario Modeling Screen

## Governance Surface

### Governance Workspace

- Governance Dashboard
- Strategic Initiatives Screen
- Decision Tracker Screen
- Organizational Performance Screen
- Executive Reviews Screen

---

# Device Ownership Model

## Mobile Primary

- Tenant Experiences
- Shared Platform Experiences
- Core Landlord Experiences

## Desktop Primary

- Operations Experiences
- Management Experiences
- Advanced Landlord Analytics

## Shared Device Experiences

- Messaging
- Notifications
- Identity
- Trust

---

# Governance Rules

1. Every screen must have one surface owner.
2. Every screen must belong to one workspace.
3. Workspaces may span multiple surfaces.
4. Duplicate missions are prohibited.
5. New screens require architectural review.
6. Components must not be promoted to screens without satisfying classification rules.

---

# Future Expansion Strategy

The inventory must support future expansion into:

- Multiple Universities
- Working Professionals
- Families
- Apartments
- Hostels
- Additional Housing Categories

without requiring structural redesign.

---

# Outcome

This document defines the complete screen ecosystem of CampusStay and serves as the authoritative reference for all future UX architecture, screen specifications, navigation systems, wireframes, mobile applications, web applications, and AI-assisted implementation.