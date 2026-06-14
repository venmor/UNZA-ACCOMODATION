# CampusStay Zambia Property Verification & Inspection Design

Version: 1.0

Status: Verification Operations Freeze

Document Type: Property Verification & Inspection Design

---

# Purpose

This document defines the complete property verification, inspection, approval, re-verification, and fraud prevention framework for CampusStay Zambia.

This document serves as the authoritative reference for:

* Landlord Verification
* Property Verification
* Property Inspection
* Verification Officer Operations
* Property Approval Workflow
* Verification Reporting
* Safety Assessments
* Property Photography Standards
* Re-Verification Processes
* Fraud Detection

---

# Core Principles

## Principle 1: Trust Before Listing

Properties must be verified before publication.

CampusStay does not operate as an open listing platform.

---

## Principle 2: Physical Verification

Verified properties must be physically inspected.

Verification cannot rely solely on landlord-provided information.

---

## Principle 3: Accurate Representation

Published listings must accurately reflect:

* Property Location
* Accommodation Type
* Pricing
* Amenities
* Occupancy Rules
* Safety Conditions

---

## Principle 4: Continuous Trust

Verification is not permanent.

Properties may require re-verification.

---

## Principle 5: Fraud Prevention

The verification process must actively prevent:

* Fake Listings
* Misleading Photos
* False Pricing
* Wrong Locations
* Duplicate Listings

---

# Verification Levels

CampusStay supports multiple verification levels.

---

# Level 1: Identity Verified

Purpose:

Verify landlord identity.

---

Requirements

```text
Phone Verified

NRC Verified

Account Approved
```

---

Badge

```text
Identity Verified
```

---

# Level 2: Property Verified

Purpose:

Verify physical existence of property.

---

Requirements

```text
Physical Inspection

GPS Verification

Property Photography

Property Report
```

---

Badge

```text
Property Verified
```

---

# Level 3: Premium Verified

Purpose:

Highest verification standard.

---

Requirements

```text
Property Verification

Safety Assessment

Utility Verification

Amenity Verification

Occupancy Verification
```

---

Badge

```text
Premium Verified
```

---

# Property Verification Workflow

---

## Step 1

Landlord Creates Property.

Status:

```text
DRAFT
```

---

## Step 2

Landlord Submits Property.

Status:

```text
PENDING_VERIFICATION
```

---

## Step 3

Property enters Verification Queue.

---

## Step 4

Verification Officer Assigned.

---

## Step 5

Inspection Scheduled.

---

## Step 6

Physical Inspection Conducted.

---

## Step 7

Verification Report Submitted.

---

## Step 8

Administrative Review.

---

## Step 9

Property Approved or Rejected.

---

## Step 10

Property Published.

Status:

```text
PUBLISHED
```

---

# Verification Queue Management

Properties awaiting inspection enter the verification queue.

---

Queue Priorities

```text
Normal

Priority

Premium
```

---

Priority may depend on:

```text
Listing Package

Business Rules

Administrative Overrides
```

---

# Verification Officer Assignment

Version 1:

Manual assignment by Operations Team.

---

Future Versions:

```text
Location-Based Assignment

Workload Balancing

Nearest Officer Assignment
```

---

# GPS Verification

Purpose:

Ensure property exists at advertised location.

---

Verification Officer Records:

```text
Latitude

Longitude

Inspection Timestamp
```

---

Verified coordinates become:

```text
Official Property Coordinates
```

---

Landlords cannot freely modify verified coordinates.

---

# Property Photography Standards

Verified properties must include CampusStay-approved photographs.

---

# Required Property Photos

Minimum:

```text
Front View

Building Exterior

Street View
```

---

# Required Unit Photos

When applicable:

```text
Bedroom

Bathroom

Toilet

Kitchen

Living Area
```

---

# Photo Metadata

Stored Information:

```text
Photographer

Capture Date

Property

Verification Report
```

---

# Prohibited Photos

```text
Internet Photos

Stock Photos

Watermarked Images

AI Generated Property Images
```

---

# Accommodation Verification

Verification Officer confirms:

```text
Property Type

Unit Types

Available Spaces

Occupancy Rules

Gender Restrictions
```

---

# Occupancy Verification

Officer confirms:

```text
Students Only

Working Professionals Only

Mixed Occupancy
```

---

Officer also confirms:

```text
Landlord Lives On Property
```

---

# Utility Verification

Officer verifies:

```text
Electricity

Water

Internet

Borehole

Backup Power
```

---

Verification status recorded.

---

# Amenity Verification

Officer confirms availability of:

```text
WiFi

Parking

Security Guard

Study Area

Bed

Wardrobe

Fridge

Stove

Air Conditioner
```

---

Amenities become:

```text
Verified Amenities
```

---

# Hidden Cost Verification

Officer records all known charges.

Examples:

```text
Security Deposit

Water Fee

Electricity Fee

Garbage Collection Fee

Internet Fee

Other Charges
```

---

Published listings must display these costs.

---

# Safety Assessment

Purpose:

Provide students with safety information.

---

# Safety Categories

Officer scores:

```text
Property Security

Lighting

Road Access

Neighborhood Safety

Fire Risk
```

---

# Safety Score

Scale:

```text
0 - 100
```

---

Displayed publicly.

---

# Local Landmark Verification

Important for Zambia.

---

Officer records:

```text
Nearest Bus Stop

Nearest Market

Nearest Hospital

Nearest Clinic

Nearest Police Post

Nearest Shopping Area
```

---

# Local Directions

Officer may record:

```text
Common Local Landmarks

Popular Area Names

Transport References
```

---

Examples:

```text
Near Kalingalinga Market

Near UNZA East Gate

Near Ridgeway Campus
```

---

# Verification Report

Every inspection generates a report.

---

Report Includes

```text
Property Information

GPS Verification

Photo Evidence

Utility Assessment

Safety Assessment

Amenity Verification

Occupancy Verification

Recommendations
```

---

# Verification Outcomes

---

## Approved

Property passes verification.

Status:

```text
APPROVED
```

---

## Conditionally Approved

Minor issues identified.

Status:

```text
CONDITIONAL_APPROVAL
```

---

Landlord required to address issues.

---

## Rejected

Property fails verification.

Status:

```text
REJECTED
```

---

# Rejection Reasons

Examples:

```text
Property Not Found

Incorrect Location

Safety Concerns

Insufficient Photos

False Information

Duplicate Listing

Verification Access Denied
```

---

# Fraud Detection

Verification process actively identifies fraud.

---

Fraud Indicators

```text
Fake Photos

Wrong Coordinates

Duplicate Listings

False Amenities

False Pricing

Fake Availability
```

---

# Fraud Escalation

If fraud suspected:

```text
Verification Hold

Administrative Review

Potential Account Suspension
```

---

# Duplicate Listing Detection

System should detect:

```text
Same Coordinates

Same Photos

Same Property Description
```

---

Potential duplicates flagged for review.

---

# Re-Verification

Verification expires over time.

---

Default Re-Verification Period

```text
12 Months
```

---

Must be configurable.

---

# Automatic Re-Verification Triggers

Examples:

```text
Major Listing Changes

Multiple Complaints

Safety Reports

Administrative Review
```

---

# Complaint-Based Re-Inspection

Student complaints may trigger re-inspection.

---

Examples

```text
Misleading Photos

False Amenities

Unsafe Conditions

Wrong Pricing
```

---

Thresholds should be configurable.

Example:

```text
3 Valid Complaints
```

---

Creates:

```text
Re-Inspection Request
```

---

# Verification SLA Management

---

Inspection Assignment

Target:

```text
24 Hours
```

---

Property Inspection

Target:

```text
72 Hours
```

---

Report Submission

Target:

```text
24 Hours
```

---

Administrative Review

Target:

```text
24 Hours
```

---

All values configurable.

---

# Verification Notifications

---

## Landlord Notifications

```text
Verification Scheduled

Verification Approved

Verification Rejected

Re-Verification Required
```

---

## Verification Officer Notifications

```text
New Assignment

Assignment Reminder

Overdue Inspection
```

---

## Operations Notifications

```text
SLA Breach

Verification Escalation

Verification Expiry
```

---

# Verification Revenue

CampusStay may offer:

```text
Basic Verification

Premium Verification

Professional Photography
```

---

Revenue events recorded for analytics.

---

# Verification Confidence Score

Purpose:

Provide transparent trust indicators.

---

Score Influenced By

```text
GPS Match

Photo Quality

Officer Report

Complaint History

Verification Age
```

---

Scale:

```text
0 - 100
```

---

Displayed publicly.

---

# Verification Analytics

Track:

```text
Properties Submitted

Properties Approved

Properties Rejected

Verification Time

Officer Productivity

Fraud Cases

Re-Verification Rate
```

---

# Administrative Verification Dashboard

Dashboard should display:

```text
Verification Queue

Assigned Inspections

Pending Reviews

Rejected Properties

Expired Verifications

Fraud Investigations
```

---

# Future Enhancements

Planned Features

```text
AI Photo Validation

Automated Duplicate Detection

GPS Boundary Validation

Officer Route Optimization

Verification Quality Audits
```

---

# Outcome

This Property Verification & Inspection Design establishes:

1. Verification Levels
2. Property Inspection Workflows
3. GPS Verification
4. Property Photography Standards
5. Utility Verification
6. Amenity Verification
7. Safety Assessments
8. Fraud Detection Controls
9. Re-Verification Processes
10. Verification SLAs
11. Verification Revenue Models
12. Verification Analytics

and serves as the official verification operations blueprint for CampusStay Zambia Version 1.
