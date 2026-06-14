# Web App Architecture

Version: 1.0

Status: Frozen

Document Type: Web Experience Architecture Specification

---

# Purpose

This document defines the desktop and web operating architecture of CampusStay.

It establishes how workspaces are organized, how users perform operational work, how intelligence is surfaced, how context is preserved, and how strategic decisions are supported across the platform.

This document is not a website specification.

This document defines the Workspace Operating System that powers CampusStay.

---

# Core Philosophy

Mobile experiences optimize journeys.

Desktop experiences optimize work.

CampusStay Web exists to help users:

- Manage accommodation operations
- Make housing decisions
- Run property businesses
- Protect marketplace trust
- Execute strategic decisions

The platform should behave as a Workspace Operating System rather than a collection of pages.

---

# Foundational Architecture Principle

Traditional Architecture:

Navigation
↓
Page
↓
Content

CampusStay Architecture:

Workspace
↓
Tools
↓
Panels
↓
Actions
↓
Outcomes

---

# Web Architecture Principles

## Principle 1

Users enter workspaces, not pages.

## Principle 2

Workspaces own missions.

## Principle 3

Dashboards never hide actionable work.

## Principle 4

Context must persist.

## Principle 5

Search is platform infrastructure.

## Principle 6

Intelligence must accompany decisions.

## Principle 7

Every workspace must contain:

- Data
- Actions
- Context
- Intelligence

---

# Workspace Operating System Model

## Workspace Definition

A Workspace is a persistent mission environment containing all information, actions, intelligence, context, and workflows required to complete a business objective.

---

## Workspace Hierarchy

Platform
↓
Surface
↓
Workspace
↓
View
↓
Panel
↓
Component

This hierarchy is mandatory across the platform.

---

# Workspace Switcher

The Workspace Switcher is the primary navigation mechanism.

Users should think:

"I am entering a workspace"

rather than:

"I am opening a page"

---

## Workspace Switcher Location

Global Top Bar

Top Left Position

Persistent Across Platform

---

# Workspace Persistence Architecture

CampusStay must preserve working context.

Users should resume work rather than restart work.

---

## Persisted State

The platform stores:

- Active Workspace
- Active View
- Filters
- Sorting State
- Selected Entity
- Open Panels
- Workspace Layout
- Scroll Position

---

## Resume Previous Workspace

Returning users should resume:

- Previous Workspace
- Previous Context
- Previous Working State

where appropriate.

---

# Global Web Shell

The Global Shell defines persistent platform structure.

---

## Top Bar

Contains:

- Workspace Switcher
- Universal Search
- Notifications
- Messages
- Profile

Always visible.

---

## Left Navigation Rail

Contains:

- Workspace Navigation
- Pinned Views
- Recent Views
- Workspace Shortcuts

---

## Main Canvas

Contains:

- Active Workspace
- Workspace Tools
- Workspace Views

---

## Right Context Rail

Contains:

- Decision Support
- Context Information
- Trust Signals
- Related Entities
- Suggested Actions

The Context Rail functions as a Decision Assistant.

---

# Three Layer Workspace Model

Every major workspace should support:

Layer 1:

Navigation Layer

Layer 2:

Primary Work Layer

Layer 3:

Context & Intelligence Layer

This is the preferred desktop architecture pattern.

---

# Tenant Desktop Architecture

Desktop tenant experiences are decision-centric.

Not mobile replicas.

---

## Discover Workspace

Supports:

- Search
- Area Research
- Recommendations
- Property Exploration

---

## Compare Workspace

Supports:

- Multi-property comparison
- Cost analysis
- Trust analysis
- Recommendation ranking

Desktop allows simultaneous comparison views.

---

## Reserve Workspace

Supports:

- Reservation workflows
- Agreement review
- Escrow visibility
- Reservation tracking

---

## Resident Workspace

Supports:

- Active accommodation management
- Support
- Move-In
- Renewals

---

# Landlord Desktop Architecture

Landlord experiences are business operating environments.

---

# Occupancy Command Center

Primary landlord workspace.

Default landing environment.

Mission:

Maximize occupancy.

---

## Occupancy Command Center Components

- Live Occupancy
- Pending Reservations
- Upcoming Move-Ins
- Upcoming Move-Outs
- Vacancy Risk
- Occupancy Forecast
- Occupancy Actions

Occupancy is the landlord operating system.

---

# Portfolio Management Workspace

Mission:

Manage the complete property lifecycle.

Lifecycle Stages:

- Create
- Verify
- Publish
- Optimize
- Maintain
- Expand

---

## Portfolio Components

- Property Inventory
- Media Management
- Listing Quality
- Availability Management
- Property Performance

---

# Revenue Workspace

Mission:

Provide revenue intelligence.

---

## Revenue Components

- Revenue Health
- Escrow Pipeline
- Payment Reliability
- Revenue Forecasts
- Occupancy-Revenue Correlation
- Earnings Analytics

Revenue is a decision support environment.

---

# Growth Workspace

Mission:

Improve business performance.

Contains:

- Demand Insights
- Competitive Analysis
- Expansion Opportunities
- Market Intelligence

---

# Operations Desktop Architecture

Operations experiences are workbench-driven.

Not dashboard-driven.

---

# Investigation Workbench

Mission:

Resolve incidents and investigate marketplace risk.

---

## Investigation Workbench Layout

Left Panel:

Case Queue

Center Panel:

Investigation Workspace

Right Panel:

Evidence & Context

---

## Investigation Components

- Case Queue
- Timeline Panel
- Evidence Viewer
- Related Entities
- Actions Panel
- Resolution Controls

Investigations should be multi-panel environments.

---

# Verification Workspace

Mission:

Manage trust verification workflows.

---

## Verification Workflow States

- Incoming Queue
- In Progress
- Awaiting Response
- Escalated
- Completed

Verification is workflow management, not simple approval management.

---

# Support Operations Workspace

Mission:

Reduce marketplace friction.

---

## Support Components

- Active Issues
- User History
- Escalation Trends
- Resolution Suggestions
- Satisfaction Indicators

Support functions as operational intelligence.

---

# Trust Operations Workspace

Mission:

Protect marketplace trust.

Contains:

- Trust Monitoring
- Risk Monitoring
- Fraud Signals
- Trust Analytics

---

# Management Desktop Architecture

Management experiences are intelligence-driven.

---

# Executive Command Center

Primary management workspace.

Mission:

Guide strategic decision making.

---

## Executive Priority Order

1. Critical Risks
2. Strategic Opportunities
3. Decisions Awaiting Action
4. Marketplace KPIs

Executives begin with decisions, not metrics.

---

# Strategic Intelligence Layer

Management consumes intelligence rather than raw data.

---

## Intelligence Domains

- Marketplace Intelligence
- Revenue Intelligence
- Trust Intelligence
- Expansion Intelligence
- Competitive Intelligence

---

# Forecasting Workspace

Mission:

Simulate future outcomes.

Forecasting is a modeling environment.

---

## Forecasting Components

- Demand Scenarios
- Revenue Scenarios
- Expansion Scenarios
- Risk Scenarios
- University Growth Scenarios

Forecasting should support simulation and exploration.

---

# Universal Search Architecture

## Principle

Search is platform infrastructure.

Not a standalone feature.

---

# Searchable Entities

Universal Search must support:

- Properties
- Landlords
- Tenants
- Reservations
- Messages
- Tickets
- Incidents
- Verifications
- Areas
- Universities

---

# Search Behavior

Search should understand user intent.

Examples:

Housing Search
→ Property Results

Reservation Search
→ Reservation Results

User Search
→ User Results

---

# Notifications Architecture

Notifications function as context restoration mechanisms.

---

## Notification Rule

Notification
↓
Workspace
↓
Relevant Context
↓
Action

Notifications must never terminate at notification pages.

---

# Messaging Architecture

Messaging functions as a persistent collaboration layer.

Users should not leave active workspaces to communicate.

Messaging should remain globally accessible.

---

# Context Rail Architecture

The Context Rail serves as a dynamic decision assistant.

---

## Context Types

Depending on active entity:

- Property Context
- Reservation Context
- User Context
- Trust Context
- Incident Context
- Revenue Context

---

## Context Rail Responsibilities

- Context Awareness
- Related Information
- Suggested Actions
- Trust Signals
- Decision Support

---

# Active Work First Rule

Dashboards must never hide actionable work.

Where possible:

Users should enter:

- Active Tasks
- Active Cases
- Active Reservations
- Active Decisions

before summary reporting views.

---

# Future Expansion Readiness

Architecture must support:

- Multiple Universities
- Multiple Cities
- Expanded Housing Categories
- Professional Housing
- Additional Operations Teams
- Larger Marketplace Scale

without structural redesign.

---

# Outcome

CampusStay Web is a Workspace Operating System designed to support accommodation decisions, property operations, trust management, marketplace intelligence, and strategic leadership through persistent workspaces, intelligent context, operational efficiency, and mission-driven workflows.