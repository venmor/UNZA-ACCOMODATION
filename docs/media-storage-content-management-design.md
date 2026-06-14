# CampusStay Zambia Media Storage & Content Management Design

Version: 1.0

Status: Media Architecture Freeze

Document Type: Media Storage & Content Management Design

---

# Purpose

This document defines the media storage, content management, media governance, evidence preservation, media moderation, media security, and media intelligence architecture used by CampusStay Zambia.

The purpose of this system is to ensure that all media assets are:

* Secure
* Traceable
* Auditable
* Scalable
* Searchable
* Protected From Abuse

This document serves as the authoritative reference for:

* Property Photos
* Property Videos
* Profile Photos
* Verification Media
* Support Evidence
* Dispute Evidence
* Fraud Evidence
* Voice Notes
* Media Moderation
* Media Retention
* Media Analytics

---

# Relationship To Other Documents

This document must be read together with:

```text
property-verification-design.md

support-ticket-dispute-management-design.md

fraud-risk-management-design.md

audit-compliance-design.md

authentication-authorization-design.md

notification-service-design.md
```

---

# Media Philosophy

Media is not simply content.

Media is evidence.

Media is trust.

Media is business intelligence.

---

Media must support:

```text
Listings

Verification

Support

Fraud Prevention

Disputes

Appeals

Analytics
```

---

# Core Objectives

The Media System exists to:

```text
Store Media Securely

Protect Ownership

Prevent Abuse

Support Investigations

Support Verification

Reduce Fraud

Scale Efficiently
```

---

# Media Architecture Overview

CampusStay Media Architecture consists of:

```text
Media Storage Layer

Media Metadata Layer

Media Access Layer

Media Moderation Layer

Media Intelligence Layer

Media Analytics Layer

Evidence Preservation Layer
```

---

# Storage Architecture

## Design Principle

Never store media files inside PostgreSQL.

---

Store:

```text
Media Metadata
```

inside database.

---

Store:

```text
Actual Files
```

inside object storage.

---

# Architecture

```text
Application

      ↓

Media Metadata Database

      ↓

Object Storage

      ↓

CDN

      ↓

End User
```

---

# Universal Media Asset Model

## Purpose

Provide a single media architecture.

---

# Entity: MediaAsset

Represents all uploaded media.

---

# Attributes

```text
id

ownerType

ownerId

mediaType

mediaCategory

storageKey

originalFilename

mimeType

fileSize

checksum

uploadedBy

uploadedAt

status
```

---

# Supported Media Types

```text
IMAGE

VIDEO

AUDIO

DOCUMENT
```

---

# Media Categories

Every media asset must have a business purpose.

---

# Supported Categories

```text
PROPERTY_PHOTO

PROPERTY_VIDEO

PROFILE_PHOTO

VERIFICATION_PHOTO

VERIFICATION_VIDEO

REVIEW_PHOTO

SUPPORT_EVIDENCE

DISPUTE_EVIDENCE

FRAUD_EVIDENCE

VOICE_NOTE

APPEAL_EVIDENCE

DOCUMENT_ATTACHMENT
```

---

# Media Ownership

## Purpose

Maintain accountability.

---

Every media asset must record:

```text
Owner Type

Owner Id

Uploader

Upload Time
```

---

# Ownership Examples

```text
Property

Property Unit

Support Case

Dispute Case

Fraud Case

Verification Report

User Profile
```

---

# Media Provenance

## Purpose

Track origin of media.

---

Store:

```text
Original Filename

Upload Timestamp

Uploader

Device Information

IP Address

Checksum
```

---

Used for:

```text
Fraud Investigations

Audit Reviews

Evidence Validation
```

---

# Property Media Requirements

## Purpose

Improve listing quality.

---

Recommended minimum property media:

```text
Front View

Primary Room

Bathroom

Kitchen

Exterior Environment
```

---

Requirements must be configurable.

---

# Property Video Support

## Purpose

Increase trust.

---

Supported Content:

```text
Room Walkthrough

Property Tour

Facility Tour
```

---

# Video Processing

Automatically:

```text
Compress

Optimize

Generate Preview Thumbnail
```

---

# Property Photo Ordering

## Purpose

Control listing presentation.

---

Store:

```text
Display Order
```

---

Examples:

```text
Cover Photo

Room Photos

Bathroom Photos

Kitchen Photos

Exterior Photos
```

---

Upload order must not determine display order.

---

# Verification Media Requirements

## Purpose

Provide verification evidence.

---

Verification Officers should upload:

```text
Front View

Interior Photos

Utilities

Facilities

Surrounding Area

Location Verification Photos
```

---

Verification evidence becomes permanent records.

---

# Voice Note Support

## Purpose

Support local communication patterns.

---

Supported Use Cases:

```text
Support Cases

Disputes

Fraud Investigations

Appeals
```

---

Many users may communicate more effectively through voice than text.

---

# Watermark Strategy

## Purpose

Discourage image theft.

---

All publicly displayed property images should receive:

```text
CampusStay Watermark
```

---

Watermark may include:

```text
CampusStay

Listing Identifier

Property Identifier
```

---

# Original vs Public Versions

## Purpose

Preserve evidence quality.

---

Store:

```text
Original Version

Public Watermarked Version
```

---

Public Users:

```text
Watermarked Version
```

---

Verification Officers:

```text
Original Version
```

---

Trust & Safety:

```text
Original Version
```

---

# Duplicate Image Detection

## Purpose

Detect stolen or reused media.

---

Every uploaded image generates:

```text
Image Hash
```

---

Monitor:

```text
Duplicate Images

Near-Duplicate Images

Cross Listing Reuse
```

---

Possible Actions:

```text
Flag Listing

Require Verification

Open Review
```

---

# Media Moderation

## Purpose

Prevent abuse.

---

Moderation targets:

```text
Inappropriate Images

Spam Content

Misleading Content

Unrelated Content

Fraudulent Media
```

---

# Moderation Workflow

```text
Uploaded

Review Required

Approved

Rejected
```

---

# Moderation Outcomes

```text
Approved

Rejected

Escalated

Fraud Review
```

---

# Evidence Preservation

## Purpose

Protect investigations.

---

Evidence includes:

```text
Dispute Evidence

Fraud Evidence

Verification Evidence

Appeal Evidence
```

---

Evidence must never disappear.

---

# Evidence Locking

## Purpose

Protect integrity.

---

When media becomes part of:

```text
Dispute

Fraud Investigation

Appeal
```

---

Media status becomes:

```text
LOCKED
```

---

Locked media:

```text
Cannot Be Edited

Cannot Be Replaced

Cannot Be Deleted
```

---

# Media Lifecycle

## Purpose

Manage storage responsibly.

---

# Lifecycle States

```text
DRAFT

ACTIVE

ARCHIVED

LOCKED

DELETED
```

---

Important:

```text
DELETED
```

does not necessarily mean:

```text
Physically Removed
```

---

# Media Access Control

## Purpose

Protect sensitive content.

---

# Public Access

```text
Property Photos

Property Videos
```

---

# Support Access

```text
Support Evidence

Customer Attachments
```

---

# Verification Access

```text
Verification Media
```

---

# Trust & Safety Access

```text
Fraud Evidence

Investigation Media
```

---

Permissions must follow:

```text
authentication-authorization-design.md
```

---

# Retention Policy

## Purpose

Support compliance.

---

# Property Media

Retain while listing is active.

---

# Verification Media

Minimum:

```text
7 Years
```

---

# Fraud Evidence

Minimum:

```text
7 Years
```

---

# Appeal Evidence

Minimum:

```text
7 Years
```

---

# Audit Evidence

Minimum:

```text
7 Years
```

---

# CDN Strategy

## Purpose

Improve performance.

---

Benefits:

```text
Fast Loading

Lower Latency

Reduced Infrastructure Load

Better User Experience
```

---

All publicly accessible property media should be delivered through CDN.

---

# Media Analytics

## Purpose

Measure media effectiveness.

---

Track:

```text
Photo Views

Video Plays

Shares

Uploads

Storage Consumption
```

---

# Media Intelligence Layer

## Purpose

Generate insights from media activity.

---

Consumes:

```text
Uploads

Moderation Results

Fraud Signals

Verification Results
```

---

Produces:

```text
Duplicate Detection

Quality Scores

Fraud Signals

Storage Insights
```

---

# Media Quality Scoring

## Purpose

Improve listing quality.

---

Potential Factors:

```text
Resolution

Brightness

Sharpness

Coverage

Completeness
```

---

Output:

```text
Media Quality Score
```

Range:

```text
0 - 100
```

---

# Storage Cost Intelligence

## Purpose

Control infrastructure costs.

---

Track:

```text
Storage Usage

Bandwidth Usage

Growth Rate

Average Media Size
```

---

# Media Intelligence Dashboard

Display:

```text
Uploads

Storage Consumption

Moderation Queue

Duplicate Images

Verification Media Volume

Fraud Media Volume
```

---

# Trust & Safety Integration

Media system integrates with:

```text
fraud-risk-management-design.md
```

---

Supports:

```text
Duplicate Detection

Evidence Preservation

Media Investigations

Image Abuse Detection
```

---

# Support Integration

Media system integrates with:

```text
support-ticket-dispute-management-design.md
```

---

Supports:

```text
Evidence Uploads

Voice Notes

Screenshots

Case Attachments
```

---

# Audit Requirements

All media actions must be auditable.

Examples:

```text
Upload

Deletion Request

Moderation Action

Access Event

Evidence Locking

Retention Action
```

---

# Future Readiness

Architecture must support:

```text
AI Moderation

Image Similarity Analysis

Property Classification

Room Classification

Fraud Detection

Automated Quality Assessment
```

without redesign.

---

# Relationship To Analytics

Media data feeds:

```text
operational-metrics-design.md

executive-intelligence-design.md

fraud-risk-management-design.md

data-warehouse-analytics-schema.md
```

---

# Outcome

This Media Storage & Content Management Design establishes:

1. Universal Media Architecture
2. Media Ownership Model
3. Property Media Management
4. Verification Media Management
5. Evidence Preservation
6. Watermarking Strategy
7. Duplicate Image Detection
8. Media Moderation
9. Voice Note Support
10. Media Lifecycle Management
11. Media Access Control
12. Media Intelligence Layer
13. Storage Cost Intelligence
14. Media Analytics
15. Future AI Media Readiness

and serves as the official media storage, content governance, evidence preservation, and media intelligence framework for CampusStay Zambia.
