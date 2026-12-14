# PRD: Instant Loan Top-Up Feature

## Document Control
* **Version:** 0.1
* **Status:** Draft
* **Author:** PM

## Problem Statement
We need to build a "Get Top-Up" button on the home screen using a microservice and Redis cache.

## Goals & Metrics
* Increase engagement.

## Functional Requirements
* **REQ-001:** The system should load offers fast and handle gracefully if the credit engine times out.
* **REQ-002:** Store the approved top-up loan amount as a `float` in the database so decimal interest calculations work easily.
* **REQ-003:** Target release date is TBD.

## State Machine
| Current State | Trigger | Next State |
| :--- | :--- | :--- |
| `INITIATED` | User submits | `PENDING` |
| `PENDING` | Bank callback | `APPROVED` |

## Compliance
* Retain all ICT and application system logs for 185 days per CERT-In guidelines.

## QA Test Matrix

| Test ID | Req ID | Category | Scenario | Expected Result |
| :--- | :--- | :--- | :--- | :--- |
| `QA-001` | `REQ-001` | Positive | User taps Get Top-Up and sees eligible offer | Offer card displays |

## User Stories
* **US-001:** Create the `topup_offers` PostgreSQL database table and indexes.
* **US-002:** Build the `/topup` REST API endpoint.
