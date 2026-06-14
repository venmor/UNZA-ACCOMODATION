# Design System Components

Version: 1.0

Status: Frozen

Document Type: Design System Components

---

# Purpose

This document defines the reusable UI components, domain-specific interface components, workflow components, trust components, confidence components, operations components, and system interaction components for CampusStay Zambia.

The purpose of this document is to ensure:

* Component Reusability
* Visual Consistency
* Behavioral Consistency
* Trust Consistency
* Confidence Consistency
* Accessibility Consistency
* Faster Frontend Development
* Lower UI Ambiguity
* Better AI-Assisted Development

This document serves as the canonical reference for all shared user interface components used across the platform.

---

# Relationship To Other Documents

Depends On:

* design-system-foundations.md
* product-experience-principles.md
* user-personas-and-user-journeys.md
* mental-models-and-product-positioning.md
* information-architecture-part-1-foundations.md
* information-architecture-part-2-tenant-landlord.md
* information-architecture-part-3-operations.md

Informs:

* design-system-patterns.md
* design-system-confidence-components.md
* tenant-experience-design.md
* landlord-experience-design.md
* operations-experience-design.md
* search-discovery-experience-design.md
* onboarding-conversion-design.md

---

# Component Architecture Philosophy

Components should be designed by:

```text id="v1d3nn"
Function
```

not by:

```text id="n8v0re"
Page
```

---

A component should be reusable across multiple contexts.

If a component only works in one screen, it may be a pattern or page-specific element, not a true shared component.

---

# Component Design Principles

## Principle 1

Reusable By Function

---

## Principle 2

Consistent By Default

---

## Principle 3

Accessible By Default

---

## Principle 4

Trust-Aware

---

## Principle 5

Confidence-Aware

---

## Principle 6

Role-Aware

---

## Principle 7

Mobile-Friendly

---

## Principle 8

AI-Implementation Friendly

---

# Component Categories

CampusStay components are organized into the following categories:

```text id="4mwzbd"
Core Components

Navigation Components

Action Components

Input Components

Card Components

Status Components

Trust Components

Confidence Components

Search Components

Recommendation Components

Timeline Components

Messaging Components

Media Components

Map Components

Analytics Components

Operations Components

Workflow Components

Empty State Components

Error Components

Loading Components

Confirmation Components
```

---

# Core Components

Core components are used everywhere in the platform.

---

## Buttons

Buttons shall follow a strict hierarchy.

### Button Types

```text id="8d2vpp"
Primary Button

Secondary Button

Tertiary Button

Destructive Button

Icon Button

Sticky Primary Action Button
```

---

### Button Behavior

Primary buttons should represent the main action on the screen.

Secondary buttons should support the main action.

Destructive buttons should be used only for irreversible or risky actions.

---

### Button Standards

Buttons must support:

* Disabled State
* Loading State
* Success Feedback
* Focus State
* Accessibility Labels

---

## Inputs

Inputs must support all major platform forms and filters.

### Input Types

```text id="qyx0ce"
Text Input

Password Input

Phone Number Input

Currency Input

Date Picker

Select Dropdown

Multi-Select

Text Area

Search Input

Checkbox

Radio Group

Toggle Switch
```

---

### Input Standards

All inputs must include:

* Label
* Helper Text
* Validation Feedback
* Error State
* Disabled State
* Focus State

---

## Cards

Cards are one of the most important UI primitives in CampusStay.

### Card Types

```text id="q9kr0d"
Standard Card

Elevated Card

Interactive Card

Summary Card

Information Card

Action Card
```

---

### Card Standards

Cards should support:

* Header
* Body
* Meta Section
* Footer
* Optional Trust Zone
* Optional Action Zone

---

## Modals

Modals should be used sparingly for critical tasks.

### Modal Types

```text id="e3l7vw"
Confirmation Modal

Information Modal

Form Modal

Alert Modal

Media Preview Modal
```

---

### Modal Standards

Modals should always:

* Have Clear Title
* Have Clear Close Action
* Preserve Context
* Avoid Overuse

---

## Drawers

Drawers are useful for secondary actions and details.

### Drawer Types

```text id="w3kz0n"
Side Drawer

Bottom Drawer

Filter Drawer

Details Drawer
```

---

## Badges

Badges communicate concise status or trust signals.

### Badge Types

```text id="aq7m3k"
Status Badge

Trust Badge

Confidence Badge

Notification Badge

Category Badge
```

---

## Chips

Chips are used for compact filters and tags.

### Chip Types

```text id="j4hxv1"
Filter Chip

Tag Chip

Suggestion Chip

Action Chip
```

---

## Tabs

Tabs organize related content into manageable sections.

### Tabs Use Cases

```text id="r8f4ab"
Property Details

Reservation Details

Support Cases

Dashboard Views
```

---

## Accordions

Accordions should be used to progressively disclose secondary information.

Useful for:

* FAQs
* Rules
* Policies
* Long Descriptions
* Advanced Filters

---

## Tables

Tables should be used for structured operational or analytical data.

Useful for:

* Management Reports
* Finance Reconciliation
* Operations Queues
* Audit Logs
* Risk Lists

---

## Lists

Lists should be used for ranked or sequential content.

Useful for:

* Search Results
* Messages
* Notifications
* Tasks
* Saved Items

---

# Navigation Components

Navigation components control user orientation and access.

---

## Bottom Navigation

Used primarily for tenant and landlord mobile experiences.

### Recommended Tabs

```text id="c2h4rm"
Home
Search / Properties
Reservations
Messages
Account
```

---

## Sidebar Navigation

Used primarily for staff, managers, administrators, and executives.

### Recommended Sidebar Items

```text id="t91b3q"
Dashboard

Queues

Cases

Messages

Reports

Administration

Account
```

---

## Tab Navigation

Used for content grouping inside a page.

Examples:

```text id="m0n6ks"
Overview

Photos

Trust

Location

Amenities
```

---

## Breadcrumbs

Used for hierarchical navigation in deeper workflows.

Examples:

```text id="e1h4cv"
Home > Reservations > Reservation Details
```

---

## Contextual Menus

Used for secondary actions and item-specific actions.

Examples:

* Edit
* Archive
* Reassign
* Share
* Escalate

---

## Sticky Action Bar

Used on long forms and critical action pages.

Examples:

* Reserve Now
* Save Draft
* Submit Review
* Confirm Decision

---

# Action Components

Action components support user decisions and workflows.

---

## Primary Action Button

The dominant action on a screen.

---

## Secondary Action Button

Supports the main action.

---

## Tertiary Action Button

Used for lower priority options.

---

## Destructive Action Button

Used for risky or irreversible actions.

Examples:

* Remove Listing
* Reject Reservation
* Suspend Account

---

## Floating Action Button

May be used sparingly in mobile experiences for high-frequency actions.

---

# Input Component Standards

Input components must be:

* Clear
* Accessible
* Error-Aware
* Mobile-Friendly
* Validation Ready

---

## Search Input

One of the most important inputs in CampusStay.

It should support:

* Intent Search
* Keyword Search
* Location Search
* Campus Search
* Area Search

---

## Currency Input

Must support local currency formats and clear numeric entry.

---

## Date Picker

Must support:

* Move-In Date
* Reservation Date
* Verification Date
* Report Date Ranges

---

# Card Components

Cards will dominate the CampusStay experience.

---

## Property Card

This is the most important card in the tenant experience.

### Property Card Goal

A property card must answer:

```text id="xh1p9k"
What is it?
Where is it?
How much is it?
Can I trust it?
Is it relevant?
```

---

### Property Card Information Order

1. Photo
2. Price
3. Location
4. Trust Zone
5. Relevance Signals
6. Primary Action

---

### Property Card Trust Zone

The trust zone should visibly show:

* Verified Property
* Verified Landlord
* Escrow Protected
* Recently Verified

---

### Property Card Variants

#### Student Property Card

Emphasize:

* Price
* Distance to campus
* Trust
* Occupancy type

---

#### Professional Property Card

Emphasize:

* Price
* Commute convenience
* Privacy
* Availability

---

#### Family Property Card

Emphasize:

* Safety
* Space
* Area quality
* Trust

---

## Landlord Profile Card

Used to summarize landlord trust and responsiveness.

Possible fields:

* Verification status
* Response rate
* Active listings
* Reliability indicators

---

## Reservation Card

Shows reservation status and next action.

Must include:

* Status
* Progress
* Timeline
* Next Step
* Deadline if applicable

---

## Message Card

Displays a message summary with context.

Must show:

* Linked property
* Linked reservation
* Linked case
* Timestamp
* Unread indicator

---

## Insight Card

Used in dashboards, analytics, and executive surfaces.

Must show:

* Metric
* Trend
* Summary
* Optional recommendation

---

## Alert Card

Used for urgent operational or business alerts.

Must show:

* Severity
* Summary
* Recommended action
* Timestamp

---

## Area Card

Used in GIS, search, and analytics.

Must show:

* Area name
* Demand indicator
* Supply indicator
* Trust or safety signal if relevant

---

# Status Components

Status components communicate lifecycle and progress.

---

## Status Chip

Compact textual status indicator.

Examples:

* Pending
* Accepted
* Verified
* Rejected
* Escalated

---

## Status Badge

Stronger visual version of status chip.

Useful for:

* Trust states
* Operational states
* Reservation states
* Verification states

---

## Status Banner

Used for more prominent status messaging.

Examples:

* Payment processing
* Verification pending
* Support escalation
* Reservation expiry warning

---

## Status Stepper

Used for multi-step flows.

Examples:

* Property Creation
* Reservation Process
* Verification Review
* Dispute Workflow

---

# Trust Components

Trust components are a core CampusStay differentiator.

They must feel factual, calm, and credible.

---

## Verified Badge

Used when a property, landlord, user, or location has been verified.

---

## Escrow Badge

Used when payment is protected by escrow.

This is one of the strongest trust signals in the platform.

---

## Identity Verified Badge

Used when identity has been validated.

---

## Location Verified Badge

Used when a property location has been validated.

---

## Recently Verified Badge

Used to show freshness of verification.

---

## Fast Responder Badge

Used to indicate responsiveness of a landlord or staff member.

---

## Trust Summary Card

A compact trust summary of the strongest trust indicators.

Examples:

* Property verified
* Landlord verified
* Location verified
* Escrow protected

---

# Confidence Components

Confidence components help users decide.

They are not decorative.

They are decision aids.

---

## Decision Confidence Panel

Explains why a property is a good match.

Example reasons:

* Matches budget
* Near preferred area
* Available now
* Verified landlord

---

## Payment Protection Panel

Explains how escrow protects the payment.

---

## Property Completeness Indicator

Shows how complete a listing is.

Possible elements:

* Photos complete
* Pricing complete
* Location complete
* Rules complete
* Verification complete

---

## Area Confidence Panel

Helps users evaluate the neighborhood.

Possible signals:

* Nearby schools
* Nearby clinics
* Transport access
* Safety context
* Landmark access

---

## Recommendation Explanation Card

Explains why a property or area is being recommended.

This is critical for trust and transparency.

---

## Progress Confidence Indicator

Used in long workflows to show progress and reduce uncertainty.

---

# Search Components

Search is a core platform capability.

---

## Search Bar

Must support:

* Text Search
* Location Search
* Intent Search
* Campus Search
* Area Search

---

## Advanced Filter Panel

Used to progressively reveal advanced filters.

---

## Filter Chip

Used for active filters and quick toggles.

---

## Sort Dropdown

Used to control ranking preferences.

Examples:

* Best Match
* Lowest Price
* Nearest
* Most Trusted

---

## Map Toggle

Switches between list and map views.

---

## Recent Search Row

Shows recent user search history.

---

## Saved Search Card

Shows saved search definitions and quick access.

---

# Recommendation Components

Recommendations must feel intentional and explainable.

---

## Recommended Property Card

A property card with explicit recommendation context.

---

## Similar Properties Row

Used to show alternatives after a property view.

---

## Best Match Badge

Used to indicate a strong fit.

---

## Recommendation Explanation Card

Explains why the recommendation exists.

This should always be present where possible.

---

# Timeline Components

Timelines are critical for operations, reservations, verification, support, disputes, and fraud.

---

## Reservation Timeline

Shows stages of reservation progress.

---

## Verification Timeline

Shows verification stage progress.

---

## Support Timeline

Shows ticket or case progress.

---

## Dispute Timeline

Shows dispute investigation progress.

---

## Fraud Investigation Timeline

Shows risk review and action progress.

---

## Progress Stepper

A reusable step indicator for any multi-stage workflow.

---

# Messaging Components

Messaging must remain contextual.

---

## Conversation List Item

Shows one conversation preview.

---

## Message Bubble

Displays sent and received messages.

---

## System Message

Used for automated or platform-generated messages.

---

## Unread Badge

Indicates unread messages.

---

## Typing Indicator

May be used in live message experiences.

---

## Attachment Preview

Used for images, documents, and other attachments.

---

## Context Banner

Should show what the conversation is about.

Examples:

* Property Conversation
* Reservation Conversation
* Support Case Conversation
* Dispute Conversation

---

# Media Components

Media is central to trust, verification, and discovery.

---

## Image Gallery

Used for property images and evidence images.

---

## Thumbnail Strip

Used for fast visual browsing.

---

## Cover Image Card

Used to showcase the primary image.

---

## Video Preview

Used where property videos are supported.

---

## Upload Progress Card

Used during media uploads.

---

## Media Placeholder

Used when media has not yet been uploaded.

---

## Media Warning Banner

Used when media quality or content needs attention.

---

# Map Components

Maps are essential to search and GIS.

---

## Map View

Full or partial map experience.

---

## Map Marker

Represents a specific property or location.

---

## Cluster Marker

Used when multiple items are close together.

---

## Radius Overlay

Used for search radius and proximity.

---

## Campus Pin

Used for universities and campuses.

---

## Landmark Pin

Used for markets, malls, bus stops, hospitals, and other anchors.

---

## Area Boundary Layer

Used to show area-level boundaries and zones.

---

# Analytics Components

Analytics components support dashboards, reports, and intelligence views.

---

## Metric Card

Shows a single KPI.

---

## Trend Card

Shows change over time.

---

## Comparison Card

Shows relative performance.

---

## Insight Card

Shows interpreted information.

---

## Forecast Card

Shows prediction outputs.

---

## Recommendation Card

Shows a recommended action or response.

---

## Alert Card

Shows urgent or important notifications.

---

# Operations Components

Operations components are used by verification, support, fraud, administration, and management.

---

## Queue Card

Represents a work queue or work item.

---

## Case Summary Card

Summarizes a support, verification, dispute, or fraud case.

---

## Priority Badge

Shows urgency or priority.

---

## SLA Timer

Shows time remaining before deadline or breach.

---

## Assignment Panel

Shows current owner and reassignment details.

---

## Escalation Banner

Used when a case requires elevated attention.

---

## Reviewer Notes Panel

Used for internal notes and decision support.

---

## Decision Panel

Used for formal action.

Examples:

* Approve
* Reject
* Escalate
* Restrict
* Clear
* Refund

---

# Workflow Components

Workflow components guide users through structured processes.

---

## Step Indicator

Shows current step in a process.

---

## Multi-Step Form Shell

Provides structure for guided workflows.

---

## Autosave Indicator

Shows that progress has been saved.

---

## Draft Saved Banner

Confirms in-progress work is preserved.

---

## Validation Summary

Aggregates form errors or warnings.

---

## Review Screen

Allows users to review before final submission.

---

## Confirmation Screen

Confirms a successful workflow completion.

---

# Empty State Components

Empty states must be helpful and action-oriented.

---

## No Results State

Used when search returns no listings.

---

## No Reservations State

Used when a tenant has no reservations.

---

## No Messages State

Used when there are no conversations yet.

---

## No Saved Properties State

Used when shortlist is empty.

---

## No Cases State

Used for staff and operations screens.

---

Every empty state should include:

* Explanation
* Action
* Guidance

---

# Error Components

Errors should reduce anxiety.

---

## Inline Error

Used near the problematic field.

---

## Banner Error

Used for screen-level error messaging.

---

## Modal Error

Used for critical blocking issues.

---

## Payment Error State

Used for failed payment flows.

---

## Upload Error State

Used for media or file upload failures.

---

## Network Error State

Used when connectivity is interrupted.

---

Every error component must explain:

* What happened
* Why it happened
* What happens next

---

# Loading Components

Loading components should improve perceived performance.

---

## Skeleton Card

Used while card content loads.

---

## Skeleton List

Used for list-heavy screens.

---

## Shimmer Placeholder

Used when loading content progressively.

---

## Progress Bar

Used for workflows and uploads.

---

## Incremental Loader

Used when data arrives in parts.

---

## Loading Bar

Used for long-running actions.

---

# Confirmation Components

These components provide emotional closure.

---

## Success Banner

Shows success after a completed action.

---

## Completion Card

Summarizes a completed workflow.

---

## Next Step Prompt

Guides the user to the next action.

---

## Celebration State

Used sparingly for major completions.

---

# Design Rules By Component Family

---

## Rule 1

A component should have a single primary purpose.

---

## Rule 2

A component should support accessibility by default.

---

## Rule 3

A component should be reusable across multiple roles where appropriate.

---

## Rule 4

A component should not carry unnecessary visual noise.

---

## Rule 5

A component should reinforce trust whenever relevant.

---

## Rule 6

A component should support mobile-first use cases.

---

## Rule 7

A component should be semantically clear enough for future AI-assisted development.

---

# Component Variant Strategy

Many CampusStay components should support variants.

Examples:

* Tenant Variant
* Landlord Variant
* Operations Variant
* Management Variant
* Trust Variant
* Confidence Variant

---

Variants should alter:

* Ordering
* Emphasis
* Messaging
* Trust Signals
* Actions

without breaking the underlying component identity.

---

# Future Component Expansion

This architecture should support future components including:

* Reviews
* Maintenance Requests
* Roommate Matching
* Community Tools
* Services Marketplace
* Insurance
* Advanced AI Recommendations

without redesigning the component system.

---

# Outcome

This document establishes:

1. Core Components
2. Navigation Components
3. Action Components
4. Input Components
5. Card Components
6. Status Components
7. Trust Components
8. Confidence Components
9. Search Components
10. Recommendation Components
11. Timeline Components
12. Messaging Components
13. Media Components
14. Map Components
15. Analytics Components
16. Operations Components
17. Workflow Components
18. Empty State Components
19. Error Components
20. Loading Components
21. Confirmation Components
22. Variant Strategy
23. Future Expansion Support

and serves as the official reusable component foundation for all CampusStay user experiences, operational tools, and intelligence surfaces.
