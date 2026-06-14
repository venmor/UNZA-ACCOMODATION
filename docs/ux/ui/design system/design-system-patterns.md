# Design System Patterns

Version: 1.0

Status: Frozen

Document Type: Design System Patterns

---

# Purpose

This document defines the reusable interaction patterns, workflow patterns, trust patterns, confidence patterns, reservation patterns, payment patterns, operations patterns, support patterns, and dashboard patterns used across CampusStay Zambia.

The purpose of this document is to ensure:

* Consistent User Behavior
* Consistent Workflow Design
* Consistent Trust Communication
* Consistent Decision Support
* Consistent Error Recovery
* Consistent Operational Handling
* Consistent AI-Assisted Implementation

This document serves as the canonical behavioral reference for how CampusStay interfaces should work together.

---

# Relationship To Other Documents

Depends On:

* design-system-foundations.md
* design-system-components.md
* product-experience-principles.md
* user-personas-and-user-journeys.md
* mental-models-and-product-positioning.md
* information-architecture-part-1-foundations.md
* information-architecture-part-2-tenant-landlord.md
* information-architecture-part-3-operations.md

Informs:

* design-system-confidence-components.md
* tenant-experience-design.md
* landlord-experience-design.md
* onboarding-conversion-design.md
* trust-experience-design.md
* search-discovery-experience-design.md
* operations-experience-design.md

---

# Pattern Design Philosophy

Components are building blocks.

Patterns are behaviors.

---

A component answers:

```text id="j8q5fw"
What does this element look like and do?
```

---

A pattern answers:

```text id="1l8qz2"
How do these elements work together to solve a user problem?
```

---

CampusStay patterns must prioritize:

* Clarity
* Trust
* Confidence
* Guidance
* Predictability
* Accessibility
* Mobile Usability

---

# Pattern Structure Standard

Each pattern should define:

* Purpose
* Trigger
* When It Appears
* Required Components
* State Variants
* Success State
* Error State
* Empty State
* Mobile Behavior
* Trust Behavior
* Confidence Behavior
* Exit Path

---

# Pattern Categories

CampusStay patterns are organized into the following categories:

```text id="v5r0q9"
Discovery Patterns

Transaction Patterns

Trust Patterns

Confidence Patterns

Reservation Patterns

Escrow Patterns

Verification Patterns

Messaging Patterns

Support Patterns

Dispute Patterns

Operations Patterns

Dashboard Patterns

Empty State Patterns

Loading Patterns

Error Recovery Patterns

Notification Patterns

Analytics Patterns
```

---

# Discovery Patterns

Discovery patterns help users find and evaluate accommodation.

---

## Search Entry Pattern

### Purpose

Allow users to begin finding accommodation from any relevant surface.

---

### Trigger

User wants to search for a room, bedsitter, apartment, house, or family home.

---

### Entry Points

Search should be available from:

* Home
* Search Tab
* Recommendations
* Saved Searches
* Map View

---

### Behavior

The search flow should begin with intent before filters.

Example flow:

```text id="9n2jgh"
What are you looking for?
↓
Room / Bedsitter / Apartment / House
↓
Budget
↓
Location
↓
Availability
```

---

### Success State

User reaches a relevant search result set quickly.

---

## Search Refinement Pattern

### Purpose

Allow users to improve search results without restarting.

---

### Required Components

* Filter Chips
* Sort Dropdown
* Radius Selector
* Location Selector
* Availability Filters
* Occupancy Filters

---

### Behavior

Refinements should preserve search context.

The user should not lose the current result set when adjusting filters.

---

## Search Results Pattern

### Purpose

Help users compare accommodation options quickly.

---

### Required Information Order

1. Photo
2. Price
3. Location
4. Trust Zone
5. Relevance Signals
6. Primary Action

---

### Behavioral Rule

Search results should support fast scanning and comparison.

---

## Map-List Hybrid Pattern

### Purpose

Combine list-based browsing with location context.

---

### Behavior

Default to list view.

Allow the user to switch to map view when needed.

---

### Required Components

* Search Result List
* Map View
* Map Toggle
* Property Markers
* Radius Overlay

---

## Saved Search Pattern

### Purpose

Allow users to return to previous search behavior.

---

### Behavior

Users should be able to save, revisit, and refine previous searches.

Saved searches should work for:

* Students
* Professionals
* Families
* Returning renters

---

# Property Evaluation Patterns

Property evaluation patterns help users decide whether a listing is worth further attention.

---

## Property Card Evaluation Pattern

### Purpose

Enable quick property judgment at the search stage.

---

### Behavior

A property card should answer:

* What is it?
* Where is it?
* How much is it?
* Can I trust it?
* Is it relevant?

---

### Required Signals

* Image
* Price
* Location
* Trust Zone
* Fit Signals
* Primary Action

---

## Property Detail Evaluation Pattern

### Purpose

Support deeper evaluation once a property is selected.

---

### Recommended Information Order

1. Photos
2. Price
3. Location
4. Trust
5. Availability
6. Description
7. Amenities
8. Rules
9. Landlord
10. Nearby Context
11. Similar Properties

---

### Behavioral Rule

The property page should reduce uncertainty, not increase it.

---

## Compare Properties Pattern

### Purpose

Support comparison before commitment.

---

### Behavior

Users should be able to compare:

* Price
* Location
* Trust
* Amenities
* Occupancy
* Availability
* Suitability

---

### Important Use Cases

* Students comparing budget options
* Families comparing safety and space
* Professionals comparing convenience and privacy

---

## Shortlist Pattern

### Purpose

Support decision-making over time.

---

### Behavior

The shortlist should behave like a personal decision workspace.

Users should be able to:

* Save
* Compare
* Share
* Remove
* Revisit
* Continue decision making

---

# Trust and Confidence Patterns

These patterns are foundational to CampusStay.

---

## Trust Summary Pattern

### Purpose

Surface trust information in a compact form.

---

### Behavior

Trust summaries should appear early and prominently.

---

### Required Signals

* Verified Property
* Verified Landlord
* Escrow Protected
* Recently Verified
* Identity Verified

---

## Escrow Confidence Pattern

### Purpose

Reduce anxiety around payment.

---

### Behavior

Before payment, the system should explain:

* Why the money is held
* When it is released
* What happens if the reservation fails
* What the next step is

---

### Required Components

* Payment Protection Panel
* Escrow Badge
* Next Step Prompt

---

## Verification Explanation Pattern

### Purpose

Make verification meaningful.

---

### Behavior

Every verification signal should explain:

* What was verified
* When it was verified
* Why it matters

---

## Confidence Progress Pattern

### Purpose

Help users feel increasing confidence through the journey.

---

### Behavior

Confidence should increase as users move from:

* Search
* Property view
* Reservation
* Payment
* Confirmation
* Move-in

---

# Reservation Patterns

Reservation patterns govern the platform’s most important commitment flow.

---

## Reservation Request Pattern

### Purpose

Guide the user through a serious commitment.

---

### Behavior

The reservation request should clearly display:

* Property selected
* Price
* Deposit requirements
* Expiry window
* Next step
* Reservation consequences

---

## Reservation Offer Pattern

### Purpose

Help users understand landlord-initiated offers.

---

### Behavior

If the landlord offers a reservation, the UI should clearly show:

* What is being offered
* How long the offer remains valid
* What the user must do next

---

## Reservation Countdown Pattern

### Purpose

Create urgency without panic.

---

### Behavior

If a reservation has limited time, show a visible countdown.

The countdown should be calm, clear, and factual.

---

## Reservation Status Pattern

### Purpose

Keep reservation state understandable.

---

### Status Values

```text id="2fxv9x"
Pending
Offered
Accepted
Awaiting Payment
Confirmed
Expired
Cancelled
Completed
```

---

## Reservation Completion Pattern

### Purpose

Provide closure and next-step guidance.

---

### Behavior

A completed reservation should clearly state:

* What happened
* What comes next
* What support is available

---

# Payment and Escrow Patterns

Payment patterns must reduce fear and clarify money flow.

---

## Secure Deposit Pattern

### Purpose

Explain payment purpose before commitment.

---

### Behavior

The user should know:

* What they are paying
* Why they are paying
* What escrow does
* What happens if something fails

---

## Payment Processing Pattern

### Purpose

Show the state of the transaction.

---

### Behavior

The payment flow should always show:

* Processing state
* Success state
* Failure state
* Retry option

---

## Escrow Hold Pattern

### Purpose

Clarify that money is protected, not lost.

---

### Behavior

The system should make it obvious that funds are held safely until conditions are met.

---

## Refund Pattern

### Purpose

Make refund logic understandable.

---

### Behavior

Refunds should show:

* Reason
* Status
* Timeline
* Expected outcome

---

# Verification Patterns

Verification is both an operational workflow and a trust-building pattern.

---

## Property Verification Pattern

### Purpose

Show review progress and outcome.

---

### Required States

* Submitted
* In Review
* Approved
* Rejected
* Requires More Information

---

## Landlord Verification Pattern

### Purpose

Make landlord identity trust visible.

---

### Behavior

Verification must show the relationship between the landlord, their identity, and the property.

---

## Reverification Pattern

### Purpose

Support re-checks when trust changes.

---

### Triggers

* Information change
* Complaint
* Risk signal
* Manual review

---

# Messaging Patterns

Messaging should never feel generic.

---

## Contextual Conversation Pattern

### Purpose

Keep all conversations attached to a business context.

---

### Context Types

* Property
* Reservation
* Support Case
* Dispute
* Verification Case

---

## Response Waiting Pattern

### Purpose

Reduce uncertainty during communication delays.

---

### Behavior

Show:

* Who should respond
* What is expected
* What happens if no response arrives

---

## Notification to Conversation Pattern

### Purpose

Provide direct path from notification to context.

---

### Behavior

A notification should deep-link into the correct conversation or case.

---

# Support and Dispute Patterns

Support and dispute patterns must help users recover trust.

---

## Support Ticket Pattern

### Purpose

Make support status understandable.

---

### Required Information

* Issue type
* Priority
* Owner
* SLA
* Status
* Progress
* Outcome

---

## Dispute Pattern

### Purpose

Handle conflict resolution transparently.

---

### Required Information

* Case reason
* Evidence
* Timeline
* Stakeholders
* Decision
* Outcome

---

## Evidence Submission Pattern

### Purpose

Guide users to provide useful evidence.

---

### Supported Evidence Types

* Photo
* Screenshot
* Voice note
* Document
* Message proof

---

## Escalation Pattern

### Purpose

Explain when and why a case escalates.

---

### Behavior

An escalated case must show:

* Why it escalated
* Who now owns it
* What happens next

---

# Operations Patterns

Operations patterns help staff process work efficiently.

---

## Queue Management Pattern

### Purpose

Organize work by urgency and ownership.

---

### Required Fields

* Priority
* SLA
* Assignment
* Status
* Next action

---

## Review Decision Pattern

### Purpose

Enable structured operational decisions.

---

### Available Actions

* Approve
* Reject
* Escalate
* Request More Information
* Restrict
* Clear

---

## Reassignment Pattern

### Purpose

Support staff changes and handovers.

---

### Behavior

Case reassignment should preserve:

* History
* Ownership trail
* Action trail
* Escalation trail

---

# Dashboard Patterns

Dashboards should be action-oriented, not just informational.

---

## Tenant Dashboard Pattern

### Purpose

Help users continue their journey.

---

### Should Answer

* What should I do next?
* What is pending?
* What is recommended?

---

## Landlord Dashboard Pattern

### Purpose

Show property and revenue performance.

---

### Should Answer

* What needs attention?
* What is vacant?
* What is performing well?
* What should I do next?

---

## Operations Dashboard Pattern

### Purpose

Identify bottlenecks and overdue work.

---

### Should Answer

* What is overdue?
* What is at risk?
* What needs action now?

---

## Executive Dashboard Pattern

### Purpose

Help management make decisions.

---

### Should Answer

* What changed?
* Why did it change?
* What should we do?

---

# Empty State Patterns

Empty states should always be helpful.

---

## Empty State Standard

Every empty state should include:

* Explanation
* Suggestion
* Action

---

Examples:

* No Results Found
* No Reservations Yet
* No Messages Yet
* No Tickets Yet

---

# Loading Patterns

Loading patterns must improve perceived performance.

---

## Skeleton Loading Pattern

### Purpose

Show structure while data loads.

---

## Progressive Loading Pattern

### Purpose

Load essential content first, then supporting content.

---

## Progress Indicator Pattern

### Purpose

Show that work is moving forward.

---

## Guiding Principle

Prefer visible progress over ambiguous waiting.

---

# Error Recovery Patterns

Errors should never create panic.

---

## Error Standard

Every error should answer:

* What happened?
* Why did it happen?
* What should I do next?

---

## Recovery Behavior

If possible, the system should:

* Preserve user progress
* Suggest next steps
* Allow retry
* Preserve context

---

# Notification Patterns

Notifications should be concise, actionable, and context-aware.

---

## Critical Notification Pattern

Used for urgent events.

Examples:

* Reservation accepted
* Payment received
* Reservation expiring

---

## Important Notification Pattern

Used for meaningful but less urgent events.

Examples:

* Verification update
* Support response
* Landlord reply

---

## Informational Notification Pattern

Used for general awareness.

Examples:

* New listings nearby
* Weekly summary
* Recommendation update

---

# Analytics Patterns

Analytics patterns should interpret data, not just present it.

---

## Metric Interpretation Pattern

A metric should be paired with context when possible.

---

## Trend Explanation Pattern

Trends should be explained in plain language.

---

## Recommendation Output Pattern

If an insight suggests action, it should clearly say what the action is.

---

# Trust and Confidence Journey Pattern

### Purpose

Turn uncertainty into informed action.

---

### Journey Stages

1. Awareness of risk
2. Trust visibility
3. Trust explanation
4. Decision support
5. Commitment reinforcement
6. Post-decision reassurance

---

### Required Behaviors

Trust must appear repeatedly throughout the journey, not just once.

---

### Journey Output

The user should feel:

* Safe
* Guided
* Reassured
* Ready to act

---

# Reservation and Escrow Journey Pattern

### Purpose

Make the reservation and payment experience clear and protected.

---

### Journey Stages

1. Property selected
2. Reservation review
3. Reservation submitted
4. Landlord response
5. Escrow payment
6. Confirmation
7. Move-in or resolution

---

### Required Behaviors

The user must always know:

* Where the money is
* What happens next
* What condition releases funds
* What happens if the process fails

---

# Operations and Escalation Journey Pattern

### Purpose

Move issues from discovery to resolution with accountability.

---

### Journey Stages

1. Issue created
2. Classification
3. Assignment
4. Investigation
5. Escalation if needed
6. Decision
7. Closure

---

### Required Behaviors

Every case should show:

* Owner
* Priority
* SLA
* Status
* Next action
* Escalation history

---

# Interaction Guarantees

CampusStay patterns should guarantee the following behaviors:

* Search never loses context
* Reservation status always reflects current state
* Trust signals are never hidden
* Support cases always show ownership
* Payments always show protection state
* Dashboards always suggest next action
* Empty states always guide the user
* Errors always explain the next step

---

# Future Pattern Expansion

This architecture should support future patterns including:

* Reviews
* Roommate Matching
* Maintenance Requests
* Community Features
* Rental Insurance
* Service Marketplace
* Advanced AI Recommendations

without requiring pattern system redesign.

---

# Outcome

This document establishes:

1. Discovery Patterns
2. Property Evaluation Patterns
3. Trust and Confidence Patterns
4. Reservation Patterns
5. Payment and Escrow Patterns
6. Verification Patterns
7. Messaging Patterns
8. Support and Dispute Patterns
9. Operations Patterns
10. Dashboard Patterns
11. Empty State Patterns
12. Loading Patterns
13. Error Recovery Patterns
14. Notification Patterns
15. Analytics Patterns
16. Trust and Confidence Journey Pattern
17. Reservation and Escrow Journey Pattern
18. Operations and Escalation Journey Pattern
19. Interaction Guarantees
20. Future Pattern Expansion

and serves as the official behavioral and interaction pattern foundation for all CampusStay user experiences, operational systems, and intelligence surfaces.
