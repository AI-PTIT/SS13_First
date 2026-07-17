# Software Requirements Specification (SRS)

## Hotel & Resort Management System (HRMS)

**Version:** 1.0  
**Date:** July 17, 2026  
**Prepared by:** IT Consultant & System Analyst  
**Document Standard:** IEEE 830-1998

---

## Document Revision History

| Version | Date           | Author               | Description                                      |
|---------|----------------|-----------------------|--------------------------------------------------|
| 0.1     | July 17, 2026  | System Analyst        | Initial draft — modules and actors identified     |
| 0.2     | July 17, 2026  | System Analyst        | Added User Stories and Use Case Diagram           |
| 0.3     | July 17, 2026  | System Analyst        | Added ERD, refined Use Cases, normalized database |
| 0.8     | July 17, 2026  | System Analyst        | Added architecture, API design, NFRs              |
| 1.0     | July 17, 2026  | System Analyst        | Final review, glossary, traceability matrix       |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall System Description](#2-overall-system-description)
3. [Functional Requirements](#3-functional-requirements)
4. [User Stories](#4-user-stories)
5. [Use Case Diagram](#5-use-case-diagram)
6. [Entity-Relationship Diagram (ERD)](#6-entity-relationship-diagram-erd)
7. [System Architecture](#7-system-architecture)
8. [REST API Design](#8-rest-api-design)
9. [Non-Functional Requirements](#9-non-functional-requirements)
10. [Security Requirements](#10-security-requirements)
11. [Traceability Matrix](#11-traceability-matrix)
12. [Glossary](#12-glossary)

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document provides a comprehensive description of the Hotel & Resort Management System (HRMS). It details the functional and non-functional requirements, system architecture, database design, and user interactions necessary to build a complete hotel management platform.

This document is intended for:
- Software development teams responsible for implementation
- Project managers overseeing the development lifecycle
- Quality assurance teams performing validation and testing
- Hotel stakeholders and business owners reviewing system capabilities

### 1.2 Scope

The Hotel & Resort Management System (HRMS) is a web-based platform designed to digitize and streamline operations for a mid-sized hotel chain operating 3–5 properties. Each property manages 50–200 rooms across multiple categories.

The system encompasses the following core capabilities:
- **Reservation & Booking Management** — End-to-end booking lifecycle from search to check-out
- **Room Management** — Real-time room inventory, status tracking, and categorization
- **Billing & Payment Processing** — Invoice generation, multi-method payments, and refunds
- **Guest Management** — Guest profiles, history, preferences, and loyalty tracking
- **Service Management** — Ancillary services (spa, restaurant, laundry, shuttle) ordering and tracking
- **Housekeeping Management** — Task assignment, status updates, and maintenance reporting

### 1.3 Definitions, Acronyms, and Abbreviations

| Term       | Definition                                                              |
|------------|-------------------------------------------------------------------------|
| HRMS       | Hotel & Resort Management System                                        |
| SRS        | Software Requirements Specification                                    |
| ERD        | Entity-Relationship Diagram                                            |
| API        | Application Programming Interface                                      |
| REST       | Representational State Transfer                                        |
| RBAC       | Role-Based Access Control                                               |
| JWT        | JSON Web Token                                                         |
| PMS        | Property Management System                                             |
| OTA        | Online Travel Agency (e.g., Booking.com, Agoda)                        |
| POS        | Point of Sale                                                          |
| CRUD       | Create, Read, Update, Delete                                           |
| ADR        | Average Daily Rate                                                     |
| RevPAR     | Revenue Per Available Room                                             |
| NFR        | Non-Functional Requirement                                             |

### 1.4 References

- IEEE 830-1998: IEEE Recommended Practice for Software Requirements Specifications
- ISO/IEC 25010:2011 — Systems and software Quality Requirements and Evaluation
- OWASP Top 10 — Web Application Security Risks
- OpenTravel Alliance (OTA) — Hospitality Industry Data Standards

### 1.5 Overview

The remainder of this document is organized as follows: Section 2 provides an overall description of the product. Section 3 details the functional requirements organized by module. Section 4 presents user stories. Sections 5 and 6 contain the Use Case and ERD diagrams respectively. Sections 7–10 cover architecture, API design, and quality attributes. Sections 11–12 provide traceability and terminology reference.

---

## 2. Overall System Description

### 2.1 Product Perspective

HRMS is a standalone web-based system that replaces manual and fragmented hotel management processes. It integrates with external services including payment gateways, OTA channel managers, and notification services, but operates as the central source of truth for all hotel operations.

### 2.2 Product Functions (Module Overview)

| Module                           | Description                                                                                                      |
|----------------------------------|------------------------------------------------------------------------------------------------------------------|
| **Reservation & Booking Mgmt**   | Handles the full booking lifecycle: search availability, create/modify/cancel reservations, check-in, check-out   |
| **Room Management**              | Manages room inventory, categories, pricing, real-time status (Available, Occupied, Maintenance, Cleaning)        |
| **Billing & Payment**            | Generates invoices, processes payments (cash, card, transfer), handles refunds, tracks financial transactions      |
| **Guest Management**             | Maintains guest profiles, contact details, stay history, preferences, and special requests                        |
| **Service Management**           | Manages ancillary services (spa, restaurant, laundry, shuttle), tracks service usage and charges per booking       |
| **Housekeeping Management**      | Assigns cleaning/maintenance tasks to staff, tracks task status and completion, manages housekeeping schedules     |

### 2.3 User Classes and Characteristics

| Actor                    | Description                                                                                         | Technical Skill |
|--------------------------|-----------------------------------------------------------------------------------------------------|-----------------|
| **Guest**                | Hotel customers who search rooms, make reservations, request services, and provide feedback online   | Low             |
| **Receptionist**         | Front-desk staff who handle check-in/check-out, walk-in bookings, invoicing, and guest inquiries     | Medium          |
| **Manager / Admin**      | Hotel managers who oversee operations, manage staff/rooms/pricing, and analyze reports & KPIs         | Medium-High     |
| **Housekeeping Staff**   | Cleaning and maintenance personnel who receive task assignments and update room readiness status      | Low             |

### 2.4 Operating Environment

| Component        | Specification                                         |
|------------------|-------------------------------------------------------|
| Server OS        | Linux (Ubuntu 22.04 LTS) on cloud infrastructure      |
| Runtime          | Java 17+ (Spring Boot 3.x)                            |
| Database         | PostgreSQL 15+                                        |
| Cache            | Redis 7+                                              |
| Web Server       | Nginx (reverse proxy + load balancer)                  |
| Client (Web)     | Modern browsers — Chrome, Firefox, Safari, Edge        |
| Client (Mobile)  | Android 10+ / iOS 14+ (React Native)                  |

### 2.5 Design and Implementation Constraints

- The system must comply with PCI-DSS standards for handling payment card data
- All personal guest data must be handled in compliance with GDPR and local data protection laws
- The system must support multi-property management from a single dashboard
- API response time must not exceed 500ms under normal load conditions
- The system must support Vietnamese and English languages (i18n)

### 2.6 Assumptions and Dependencies

- Each hotel property has reliable internet connectivity (minimum 10 Mbps)
- Staff will receive training on the system before deployment
- Integration with OTA platforms (Booking.com, Agoda) depends on their API availability
- Payment gateway (Stripe / VNPay) SDKs are available and maintained

---

## 3. Functional Requirements

### 3.1 Module 1: Reservation & Booking Management

| Req ID      | Requirement Description                                                                  | Priority |
|-------------|------------------------------------------------------------------------------------------|----------|
| FR-BK-001   | The system shall allow Guests to search available rooms by date range, room type, and number of guests | HIGH     |
| FR-BK-002   | The system shall allow Guests to create a new reservation with selected room and dates    | HIGH     |
| FR-BK-003   | The system shall send a booking confirmation email/SMS upon successful reservation         | HIGH     |
| FR-BK-004   | The system shall allow Guests to cancel a reservation up to 24 hours before check-in      | HIGH     |
| FR-BK-005   | The system shall allow Receptionists to process walk-in bookings                          | HIGH     |
| FR-BK-006   | The system shall support booking status transitions: PENDING → CONFIRMED → CHECKED_IN → CHECKED_OUT (or CANCELLED at any stage) | HIGH     |
| FR-BK-007   | The system shall allow Receptionists to process guest check-in with ID verification       | HIGH     |
| FR-BK-008   | The system shall allow Receptionists to process check-out and trigger invoice generation   | HIGH     |
| FR-BK-009   | The system shall allow Guests to modify reservation dates (subject to availability)        | MEDIUM   |
| FR-BK-010   | The system shall allow Guests to view their booking history and upcoming reservations      | MEDIUM   |
| FR-BK-011   | The system shall prevent double-booking of the same room for overlapping date ranges       | HIGH     |
| FR-BK-012   | The system shall support group bookings (multiple rooms under one reservation)             | LOW      |

### 3.2 Module 2: Room Management

| Req ID      | Requirement Description                                                                  | Priority |
|-------------|------------------------------------------------------------------------------------------|----------|
| FR-RM-001   | The system shall maintain a catalog of all rooms with attributes: number, floor, type, status | HIGH     |
| FR-RM-002   | The system shall track real-time room status: AVAILABLE, OCCUPIED, CLEANING, MAINTENANCE, OUT_OF_ORDER | HIGH     |
| FR-RM-003   | The system shall allow Managers to create and configure room types with base pricing      | HIGH     |
| FR-RM-004   | The system shall allow Managers to add, edit, or deactivate rooms                         | HIGH     |
| FR-RM-005   | The system shall display a visual room availability calendar / grid view                  | MEDIUM   |
| FR-RM-006   | The system shall automatically update room status to CLEANING after guest check-out       | HIGH     |
| FR-RM-007   | The system shall allow Managers to set seasonal pricing and promotional rates per room type | MEDIUM   |
| FR-RM-008   | The system shall support room search and filtering by type, floor, status, and capacity   | MEDIUM   |

### 3.3 Module 3: Billing & Payment Processing

| Req ID      | Requirement Description                                                                  | Priority |
|-------------|------------------------------------------------------------------------------------------|----------|
| FR-BL-001   | The system shall automatically generate an invoice upon guest check-out                   | HIGH     |
| FR-BL-002   | The invoice shall include: room charges, service charges, taxes, and total amount         | HIGH     |
| FR-BL-003   | The system shall support multiple payment methods: cash, credit/debit card, bank transfer  | HIGH     |
| FR-BL-004   | The system shall support split payments (partial payments across multiple methods)         | MEDIUM   |
| FR-BL-005   | The system shall process refunds for cancelled bookings according to cancellation policy   | HIGH     |
| FR-BL-006   | The system shall generate and email digital receipts to guests                            | MEDIUM   |
| FR-BL-007   | The system shall provide Managers with daily/monthly revenue reports                      | HIGH     |
| FR-BL-008   | The system shall track all financial transactions with audit trail                        | HIGH     |

### 3.4 Module 4: Guest Management

| Req ID      | Requirement Description                                                                  | Priority |
|-------------|------------------------------------------------------------------------------------------|----------|
| FR-GS-001   | The system shall allow Guests to register an account with email/phone verification        | HIGH     |
| FR-GS-002   | The system shall maintain guest profiles with: name, contact, ID, nationality, preferences | HIGH     |
| FR-GS-003   | The system shall track complete stay history for each guest                               | MEDIUM   |
| FR-GS-004   | The system shall allow Receptionists to search guests by name, email, phone, or ID number | HIGH     |
| FR-GS-005   | The system shall store guest preferences (room temperature, pillow type, dietary needs)   | LOW      |
| FR-GS-006   | The system shall allow Guests to submit feedback and ratings after check-out              | MEDIUM   |

### 3.5 Module 5: Service Management

| Req ID      | Requirement Description                                                                  | Priority |
|-------------|------------------------------------------------------------------------------------------|----------|
| FR-SV-001   | The system shall maintain a catalog of available hotel services with pricing               | HIGH     |
| FR-SV-002   | The system shall allow Guests to browse and request services during their stay             | HIGH     |
| FR-SV-003   | The system shall track service usage per booking (service, quantity, timestamp, charge)    | HIGH     |
| FR-SV-004   | The system shall allow Managers to add, edit, or deactivate services                      | MEDIUM   |
| FR-SV-005   | Service charges shall be automatically added to the guest's invoice                       | HIGH     |
| FR-SV-006   | The system shall categorize services (Spa, Restaurant, Laundry, Transport, Others)        | MEDIUM   |

### 3.6 Module 6: Housekeeping Management

| Req ID      | Requirement Description                                                                  | Priority |
|-------------|------------------------------------------------------------------------------------------|----------|
| FR-HK-001   | The system shall allow Managers to create and assign housekeeping tasks to staff           | HIGH     |
| FR-HK-002   | The system shall automatically create a cleaning task when a guest checks out              | HIGH     |
| FR-HK-003   | Housekeeping Staff shall be able to view their assigned task list                          | HIGH     |
| FR-HK-004   | Housekeeping Staff shall be able to update task status: PENDING → IN_PROGRESS → COMPLETED | HIGH     |
| FR-HK-005   | The system shall update room status to AVAILABLE when cleaning task is marked COMPLETED    | HIGH     |
| FR-HK-006   | Housekeeping Staff shall be able to report maintenance issues for a room                  | MEDIUM   |
| FR-HK-007   | The system shall allow Managers to view housekeeping performance metrics                  | LOW      |

---

## 4. User Stories

### 4.1 Guest User Stories

| ID      | User Story                                                                                                         | Priority | Acceptance Criteria                                                                                                |
|---------|---------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------|
| US-G-01 | As a **Guest**, I want to search for available rooms by date and room type, so that I can find a suitable room for my stay. | HIGH     | - Search returns only rooms available for the selected dates. - Results display room type, price, amenities, and images. - Empty results show a clear "no rooms available" message. |
| US-G-02 | As a **Guest**, I want to make an online reservation, so that I can secure my room in advance without calling the hotel. | HIGH     | - Booking is created with status PENDING. - Confirmation email is sent within 60 seconds. - Booking appears in guest's dashboard. |
| US-G-03 | As a **Guest**, I want to cancel my reservation online, so that I can adjust my travel plans without hassle.          | HIGH     | - Cancellation is allowed up to 24h before check-in. - Refund is processed per cancellation policy. - Status changes to CANCELLED. |
| US-G-04 | As a **Guest**, I want to request extra services (spa, laundry) during my stay, so that I can enjoy the hotel's amenities. | MEDIUM   | - Service catalog is browsable. - Request is logged with timestamp. - Charges appear on final invoice. |
| US-G-05 | As a **Guest**, I want to view my booking history, so that I can reference my past stays and receipts.               | MEDIUM   | - History shows all past and upcoming bookings. - Each entry shows dates, room, total amount, and status. |
| US-G-06 | As a **Guest**, I want to submit a review after my stay, so that I can share feedback about my experience.           | LOW      | - Rating (1-5 stars) and text review can be submitted. - Review is linked to the specific booking. |

### 4.2 Receptionist User Stories

| ID      | User Story                                                                                                         | Priority | Acceptance Criteria                                                                                                |
|---------|---------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------|
| US-R-01 | As a **Receptionist**, I want to process guest check-in, so that I can verify identity and hand over the room key.  | HIGH     | - Guest ID is verified against booking record. - Room status changes to OCCUPIED. - Booking status changes to CHECKED_IN. |
| US-R-02 | As a **Receptionist**, I want to process guest check-out, so that I can finalize the stay and generate the invoice.  | HIGH     | - Invoice is auto-generated with all charges. - Room status changes to CLEANING. - Booking status changes to CHECKED_OUT. |
| US-R-03 | As a **Receptionist**, I want to create walk-in bookings, so that I can accommodate guests without prior reservations. | HIGH     | - Available rooms are shown in real-time. - Booking is created with immediate CHECKED_IN status. - Guest profile is created if new. |
| US-R-04 | As a **Receptionist**, I want to assign a specific room to a booking, so that I can accommodate guest preferences.  | MEDIUM   | - Only available rooms of the booked type are shown. - Room assignment is saved and reflected on the dashboard. |
| US-R-05 | As a **Receptionist**, I want to process refunds for cancelled bookings, so that guests receive their money back promptly. | MEDIUM | - Refund amount is calculated per policy. - Payment reversal is initiated. - Transaction is logged. |

### 4.3 Manager / Admin User Stories

| ID      | User Story                                                                                                         | Priority | Acceptance Criteria                                                                                                |
|---------|---------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------|
| US-M-01 | As a **Manager**, I want to view a dashboard with occupancy rates, revenue, and KPIs, so that I can monitor hotel performance. | HIGH | - Dashboard shows: occupancy %, ADR, RevPAR, today's arrivals/departures. - Data refreshes in real-time. |
| US-M-02 | As a **Manager**, I want to manage room types and set pricing, so that I can optimize revenue based on demand.      | HIGH     | - Room types can be created/edited with base price. - Seasonal pricing can be configured per date range. |
| US-M-03 | As a **Manager**, I want to manage staff accounts and roles, so that I can control system access and responsibilities. | HIGH    | - Staff accounts can be created with role assignment. - RBAC permissions are enforced. |
| US-M-04 | As a **Manager**, I want to generate occupancy and revenue reports, so that I can make data-driven business decisions. | MEDIUM  | - Reports can be filtered by date range, property, room type. - Reports are exportable as PDF/CSV. |
| US-M-05 | As a **Manager**, I want to manage hotel services and pricing, so that ancillary revenue streams are optimized.     | MEDIUM   | - Services can be added/edited/deactivated. - Price changes take effect immediately. |

### 4.4 Housekeeping Staff User Stories

| ID      | User Story                                                                                                         | Priority | Acceptance Criteria                                                                                                |
|---------|---------------------------------------------------------------------------------------------------------------------|----------|--------------------------------------------------------------------------------------------------------------------|
| US-H-01 | As a **Housekeeping Staff**, I want to view my assigned tasks for today, so that I know which rooms need attention.  | HIGH     | - Task list shows room number, task type, priority, and deadline. - Tasks are sorted by priority. |
| US-H-02 | As a **Housekeeping Staff**, I want to update the cleaning status of a room, so that the front desk knows when a room is ready. | HIGH | - Status can be updated: PENDING → IN_PROGRESS → COMPLETED. - Room status auto-updates to AVAILABLE on completion. |
| US-H-03 | As a **Housekeeping Staff**, I want to report a maintenance issue, so that broken equipment gets fixed promptly.    | MEDIUM   | - Issue report includes room, description, and photo upload. - A maintenance task is auto-created. - Manager is notified. |
| US-H-04 | As a **Housekeeping Staff**, I want to request cleaning supplies, so that I can perform my tasks without delays.    | LOW      | - Supply request is sent to inventory manager. - Request status is trackable. |

---

## 5. Use Case Diagram

The following Use Case Diagram illustrates the interactions between the four primary actors and the system's main use cases, organized by module.

![Use Case Diagram](use_case_diagram.png)

```mermaid
graph TB
    subgraph Actors
        G["🧑 Guest"]
        R["👩‍💼 Receptionist"]
        M["👨‍💼 Manager / Admin"]
        H["🧹 Housekeeping Staff"]
    end

    subgraph UC_BOOKING["📋 Reservation & Booking Module"]
        UC1["Search Available Rooms"]
        UC2["Make Reservation"]
        UC3["Cancel Reservation"]
        UC4["Modify Reservation"]
        UC5["View Booking History"]
        UC6["Process Check-in"]
        UC7["Process Check-out"]
        UC8["Create Walk-in Booking"]
        UC9["Assign Room"]
    end

    subgraph UC_BILLING["💳 Billing & Payment Module"]
        UC10["Generate Invoice"]
        UC11["Process Payment"]
        UC12["Process Refund"]
        UC13["Email Digital Receipt"]
        UC14["View Revenue Reports"]
    end

    subgraph UC_SERVICE["🛎️ Service Management Module"]
        UC15["Browse Service Catalog"]
        UC16["Request Extra Service"]
        UC17["Manage Services & Pricing"]
    end

    subgraph UC_ROOM["🏨 Room Management Module"]
        UC18["Manage Room Inventory"]
        UC19["Manage Room Types & Pricing"]
        UC20["View Room Status Dashboard"]
        UC21["Set Promotions & Seasonal Rates"]
    end

    subgraph UC_HOUSEKEEPING["🧹 Housekeeping Module"]
        UC22["View Assigned Tasks"]
        UC23["Update Room Cleaning Status"]
        UC24["Report Maintenance Issue"]
        UC25["Assign Housekeeping Tasks"]
    end

    subgraph UC_GUEST_MGMT["👤 Guest Management Module"]
        UC26["Register Account"]
        UC27["Manage Guest Profile"]
        UC28["Submit Review & Feedback"]
        UC29["Search Guest Records"]
    end

    subgraph UC_REPORTS["📊 Reports & Analytics Module"]
        UC30["View Dashboard & KPIs"]
        UC31["Generate Occupancy Report"]
        UC32["Manage Staff Accounts"]
    end

    %% Guest connections
    G --> UC1
    G --> UC2
    G --> UC3
    G --> UC4
    G --> UC5
    G --> UC15
    G --> UC16
    G --> UC26
    G --> UC27
    G --> UC28

    %% Receptionist connections
    R --> UC6
    R --> UC7
    R --> UC8
    R --> UC9
    R --> UC10
    R --> UC11
    R --> UC12
    R --> UC29

    %% Manager connections
    M --> UC14
    M --> UC17
    M --> UC18
    M --> UC19
    M --> UC20
    M --> UC21
    M --> UC25
    M --> UC30
    M --> UC31
    M --> UC32

    %% Housekeeping connections
    H --> UC22
    H --> UC23
    H --> UC24

    %% Include relationships
    UC2 -.->|"«include»"| UC1
    UC7 -.->|"«include»"| UC10
    UC10 -.->|"«include»"| UC11
    UC3 -.->|"«extend»"| UC12
    UC6 -.->|"«extend»"| UC16
    UC7 -.->|"«extend»"| UC13

    style G fill:#4CAF50,color:#fff
    style R fill:#2196F3,color:#fff
    style M fill:#FF9800,color:#fff
    style H fill:#9C27B0,color:#fff
```

**Key Relationships:**
- **«include»**: Making a Reservation *includes* Searching Available Rooms; Check-out *includes* Invoice Generation; Invoice Generation *includes* Payment Processing
- **«extend»**: Cancel Reservation *extends* to Process Refund; Check-in *extends* to Request Extra Service; Check-out *extends* to Email Digital Receipt

---

## 6. Entity-Relationship Diagram (ERD)

The following ERD represents the normalized database schema (3NF) for the HRMS. All major entities include audit fields (`created_at`, `updated_at`).

![Entity-Relationship Diagram](erd_diagram.png)

```mermaid
erDiagram
    GUEST {
        int guest_id PK
        varchar full_name
        varchar email
        varchar phone
        varchar id_number
        varchar nationality
        varchar address
        text preferences
        datetime created_at
        datetime updated_at
    }

    ROOM_TYPE {
        int room_type_id PK
        varchar type_name
        text description
        decimal base_price
        int max_capacity
        text amenities
        datetime created_at
        datetime updated_at
    }

    ROOM {
        int room_id PK
        varchar room_number
        int floor
        int room_type_id FK
        enum status
        text notes
        datetime created_at
        datetime updated_at
    }

    BOOKING {
        int booking_id PK
        int guest_id FK
        int room_id FK
        date check_in_date
        date check_out_date
        enum status
        int num_guests
        decimal total_amount
        text special_requests
        varchar booking_source
        datetime created_at
        datetime updated_at
    }

    INVOICE {
        int invoice_id PK
        int booking_id FK
        decimal room_charges
        decimal service_charges
        decimal tax_amount
        decimal total_amount
        enum payment_status
        datetime issued_at
        datetime updated_at
    }

    PAYMENT {
        int payment_id PK
        int invoice_id FK
        decimal amount
        enum payment_method
        varchar transaction_ref
        enum status
        datetime paid_at
        datetime created_at
    }

    SERVICE {
        int service_id PK
        varchar service_name
        varchar category
        text description
        decimal price
        enum status
        datetime created_at
        datetime updated_at
    }

    SERVICE_USAGE {
        int usage_id PK
        int booking_id FK
        int service_id FK
        int quantity
        decimal unit_price
        decimal total_price
        datetime used_at
    }

    STAFF {
        int staff_id PK
        varchar full_name
        varchar email
        varchar phone
        enum role
        varchar department
        varchar password_hash
        boolean is_active
        datetime hire_date
        datetime created_at
    }

    HOUSEKEEPING_TASK {
        int task_id PK
        int room_id FK
        int staff_id FK
        enum task_type
        enum status
        enum priority
        text notes
        datetime scheduled_at
        datetime completed_at
        datetime created_at
    }

    REVIEW {
        int review_id PK
        int booking_id FK
        int guest_id FK
        int rating
        text comment
        datetime created_at
    }

    GUEST ||--o{ BOOKING : "makes"
    ROOM_TYPE ||--o{ ROOM : "categorizes"
    ROOM ||--o{ BOOKING : "reserved for"
    BOOKING ||--|| INVOICE : "generates"
    INVOICE ||--o{ PAYMENT : "paid via"
    BOOKING ||--o{ SERVICE_USAGE : "includes"
    SERVICE ||--o{ SERVICE_USAGE : "tracked in"
    ROOM ||--o{ HOUSEKEEPING_TASK : "requires"
    STAFF ||--o{ HOUSEKEEPING_TASK : "assigned to"
    BOOKING ||--o| REVIEW : "reviewed in"
    GUEST ||--o{ REVIEW : "writes"
```

**Entity Descriptions:**

| Entity             | Description                                                   | Key Relationships                    |
|--------------------|---------------------------------------------------------------|--------------------------------------|
| GUEST              | Stores guest personal information and preferences              | One Guest → Many Bookings           |
| ROOM_TYPE          | Defines room categories with base pricing and amenities        | One RoomType → Many Rooms           |
| ROOM               | Individual room units with status tracking                     | One Room → Many Bookings            |
| BOOKING            | Core transaction entity for reservations                       | Links Guest ↔ Room, generates Invoice |
| INVOICE            | Financial document generated at check-out                      | One Booking → One Invoice            |
| PAYMENT            | Individual payment transactions against an invoice             | One Invoice → Many Payments          |
| SERVICE            | Available hotel services (spa, restaurant, etc.)               | Referenced by ServiceUsage           |
| SERVICE_USAGE      | Junction table tracking service consumption per booking        | Links Booking ↔ Service              |
| STAFF              | Hotel employees with role-based access                         | Assigned to HousekeepingTasks        |
| HOUSEKEEPING_TASK  | Cleaning and maintenance task assignments                      | Links Room ↔ Staff                   |
| REVIEW             | Guest feedback and ratings per stay                            | Links Booking ↔ Guest                |

**ENUM Definitions:**

| Field               | Allowed Values                                                   |
|----------------------|------------------------------------------------------------------|
| ROOM.status          | AVAILABLE, OCCUPIED, CLEANING, MAINTENANCE, OUT_OF_ORDER         |
| BOOKING.status       | PENDING, CONFIRMED, CHECKED_IN, CHECKED_OUT, CANCELLED           |
| INVOICE.payment_status | UNPAID, PARTIALLY_PAID, PAID, REFUNDED                         |
| PAYMENT.payment_method | CASH, CREDIT_CARD, DEBIT_CARD, BANK_TRANSFER, DIGITAL_WALLET   |
| PAYMENT.status       | SUCCESS, PENDING, FAILED, REFUNDED                               |
| HOUSEKEEPING_TASK.task_type | CLEANING, DEEP_CLEANING, MAINTENANCE, INSPECTION           |
| HOUSEKEEPING_TASK.status | PENDING, IN_PROGRESS, COMPLETED, CANCELLED                    |
| HOUSEKEEPING_TASK.priority | LOW, MEDIUM, HIGH, URGENT                                    |
| STAFF.role           | RECEPTIONIST, MANAGER, HOUSEKEEPING, ADMIN                       |
| SERVICE.status       | ACTIVE, INACTIVE                                                 |

---

## 7. System Architecture

### 7.1 High-Level Architecture Diagram

The HRMS follows a three-tier architecture pattern with clear separation of concerns.

![System Architecture Diagram](architecture_diagram.png)

```mermaid
graph TB
    subgraph PRESENTATION["🖥️ Presentation Layer"]
        WEB["Web Dashboard<br/>(React 18)"]
        MOBILE["Mobile App<br/>(React Native)"]
        GUEST_PORTAL["Guest Booking Portal<br/>(Next.js)"]
    end

    subgraph BUSINESS["⚙️ Business Logic Layer"]
        GATEWAY["API Gateway<br/>(Spring Cloud Gateway)"]
        AUTH["Auth Service<br/>(JWT + OAuth2)"]
        BOOKING_SVC["Booking Service"]
        ROOM_SVC["Room Service"]
        BILLING_SVC["Billing Service"]
        GUEST_SVC["Guest Service"]
        SERVICE_SVC["Service Mgmt Service"]
        HOUSEKEEPING_SVC["Housekeeping Service"]
        NOTIFICATION_SVC["Notification Service"]
    end

    subgraph DATA["🗄️ Data Layer"]
        DB[("PostgreSQL<br/>Primary Database")]
        CACHE[("Redis<br/>Cache & Sessions")]
        STORAGE[("AWS S3<br/>File Storage")]
        MQ["RabbitMQ<br/>Message Queue"]
    end

    subgraph EXTERNAL["🌐 External Integrations"]
        PAY["Payment Gateway<br/>(Stripe / VNPay)"]
        EMAIL["Email Service<br/>(SendGrid)"]
        SMS["SMS Service<br/>(Twilio)"]
        OTA_API["OTA Channel Manager<br/>(Booking.com, Agoda)"]
    end

    WEB --> GATEWAY
    MOBILE --> GATEWAY
    GUEST_PORTAL --> GATEWAY

    GATEWAY --> AUTH
    GATEWAY --> BOOKING_SVC
    GATEWAY --> ROOM_SVC
    GATEWAY --> BILLING_SVC
    GATEWAY --> GUEST_SVC
    GATEWAY --> SERVICE_SVC
    GATEWAY --> HOUSEKEEPING_SVC

    BOOKING_SVC --> DB
    ROOM_SVC --> DB
    BILLING_SVC --> DB
    GUEST_SVC --> DB
    SERVICE_SVC --> DB
    HOUSEKEEPING_SVC --> DB

    BOOKING_SVC --> CACHE
    ROOM_SVC --> CACHE
    AUTH --> CACHE

    NOTIFICATION_SVC --> EMAIL
    NOTIFICATION_SVC --> SMS
    BILLING_SVC --> PAY
    BOOKING_SVC --> OTA_API

    BOOKING_SVC --> MQ
    MQ --> NOTIFICATION_SVC
    MQ --> HOUSEKEEPING_SVC

    GUEST_SVC --> STORAGE

    style PRESENTATION fill:#E3F2FD,stroke:#1565C0
    style BUSINESS fill:#FFF3E0,stroke:#E65100
    style DATA fill:#E8F5E9,stroke:#2E7D32
    style EXTERNAL fill:#F3E5F5,stroke:#6A1B9A
```

### 7.2 Technology Stack

| Layer              | Technology               | Justification                                                    |
|--------------------|--------------------------|------------------------------------------------------------------|
| Frontend (Web)     | React 18 + TypeScript    | Component-based architecture, large ecosystem, strong typing      |
| Frontend (Mobile)  | React Native             | Cross-platform (iOS/Android) with shared codebase                 |
| Guest Portal       | Next.js                  | SEO-optimized server-side rendering for the public booking page   |
| API Gateway        | Spring Cloud Gateway     | Centralized routing, rate limiting, load balancing                 |
| Backend Services   | Spring Boot 3.x (Java 17)| Enterprise-grade, robust ecosystem, microservice-ready            |
| Authentication     | Spring Security + JWT    | Industry-standard, stateless authentication with RBAC             |
| Primary Database   | PostgreSQL 15            | ACID-compliant, excellent for relational data, JSON support       |
| Caching            | Redis 7                  | In-memory caching for session, room availability, rate plans      |
| Message Queue      | RabbitMQ                 | Reliable async messaging for notifications, task creation          |
| File Storage       | AWS S3                   | Scalable object storage for guest documents, images                |
| Containerization   | Docker + Kubernetes      | Consistent deployments, auto-scaling, orchestration                |
| CI/CD              | GitHub Actions           | Automated testing, building, and deployment pipelines              |
| Monitoring         | Prometheus + Grafana     | Real-time metrics, alerting, and dashboard visualization           |

### 7.3 External Integration Points

| Integration          | Provider            | Purpose                                                      | Protocol    |
|----------------------|---------------------|--------------------------------------------------------------|-------------|
| Payment Gateway      | Stripe / VNPay      | Process credit card, debit card, and digital wallet payments  | REST API    |
| Email Notifications  | SendGrid            | Booking confirmations, invoices, promotional emails           | REST API    |
| SMS Notifications    | Twilio              | Check-in reminders, OTP verification                         | REST API    |
| OTA Channel Manager  | Booking.com, Agoda  | Sync room availability and rates with online travel agencies  | REST / XML  |
| Cloud Infrastructure | AWS (EC2, RDS, S3)  | Hosting, managed database, file storage                      | SDK         |

---

## 8. REST API Design

### 8.1 Booking Management API

| Method   | Endpoint                              | Description                              | Auth Required | Request Body Summary                           |
|----------|---------------------------------------|------------------------------------------|---------------|------------------------------------------------|
| GET      | `/api/v1/rooms/availability`          | Check room availability for date range   | No            | Query: `checkIn`, `checkOut`, `roomType`, `guests` |
| POST     | `/api/v1/bookings`                    | Create a new reservation                 | Yes (Guest)   | `{ guestId, roomId, checkIn, checkOut, numGuests, specialRequests }` |
| GET      | `/api/v1/bookings/{id}`               | Get booking details by ID                | Yes           | —                                              |
| GET      | `/api/v1/bookings`                    | List bookings with filters               | Yes (Staff)   | Query: `status`, `guestId`, `dateFrom`, `dateTo`, `page`, `size` |
| PUT      | `/api/v1/bookings/{id}`               | Update booking details                   | Yes           | `{ checkIn, checkOut, numGuests, specialRequests }` |
| PATCH    | `/api/v1/bookings/{id}/cancel`        | Cancel a booking                         | Yes           | `{ cancellationReason }`                       |
| PATCH    | `/api/v1/bookings/{id}/check-in`      | Process guest check-in                   | Yes (Staff)   | `{ idVerified, roomAssigned }`                 |
| PATCH    | `/api/v1/bookings/{id}/check-out`     | Process guest check-out                  | Yes (Staff)   | `{ latecheckoutApproved }`                     |
| GET      | `/api/v1/guests/{id}/bookings`        | Get booking history for a guest          | Yes           | Query: `status`, `page`, `size`                |

### 8.2 Room Management API

| Method   | Endpoint                              | Description                              | Auth Required | Request Body Summary                           |
|----------|---------------------------------------|------------------------------------------|---------------|------------------------------------------------|
| GET      | `/api/v1/rooms`                       | List all rooms with filters              | Yes (Staff)   | Query: `status`, `type`, `floor`, `page`, `size` |
| GET      | `/api/v1/rooms/{id}`                  | Get room details by ID                   | Yes (Staff)   | —                                              |
| POST     | `/api/v1/rooms`                       | Create a new room                        | Yes (Manager) | `{ roomNumber, floor, roomTypeId, notes }`     |
| PUT      | `/api/v1/rooms/{id}`                  | Update room details                      | Yes (Manager) | `{ roomNumber, floor, roomTypeId, notes }`     |
| PATCH    | `/api/v1/rooms/{id}/status`           | Update room status                       | Yes (Staff)   | `{ status }`                                   |
| DELETE   | `/api/v1/rooms/{id}`                  | Deactivate a room (soft delete)          | Yes (Manager) | —                                              |
| GET      | `/api/v1/room-types`                  | List all room types                      | No            | —                                              |
| POST     | `/api/v1/room-types`                  | Create a new room type                   | Yes (Manager) | `{ typeName, description, basePrice, maxCapacity, amenities }` |
| PUT      | `/api/v1/room-types/{id}`             | Update room type details                 | Yes (Manager) | `{ typeName, description, basePrice, maxCapacity, amenities }` |

### 8.3 Guest Management API

| Method   | Endpoint                              | Description                              | Auth Required | Request Body Summary                           |
|----------|---------------------------------------|------------------------------------------|---------------|------------------------------------------------|
| POST     | `/api/v1/guests/register`            | Register a new guest account              | No            | `{ fullName, email, phone, password }`         |
| POST     | `/api/v1/auth/login`                 | Guest / Staff login                       | No            | `{ email, password }`                          |
| GET      | `/api/v1/guests/{id}`                | Get guest profile                         | Yes           | —                                              |
| PUT      | `/api/v1/guests/{id}`                | Update guest profile                      | Yes           | `{ fullName, phone, address, preferences }`    |
| GET      | `/api/v1/guests`                     | Search guests                             | Yes (Staff)   | Query: `name`, `email`, `phone`, `idNumber`    |
| GET      | `/api/v1/guests/{id}/bookings`       | Get guest's booking history               | Yes           | Query: `page`, `size`                          |
| POST     | `/api/v1/bookings/{id}/reviews`      | Submit review for a booking               | Yes (Guest)   | `{ rating, comment }`                          |

---

## 9. Non-Functional Requirements

### 9.1 Performance

| NFR ID    | Requirement                                                                    | Target              |
|-----------|--------------------------------------------------------------------------------|----------------------|
| NFR-P-01  | API response time for standard queries (GET)                                   | ≤ 200ms (p95)       |
| NFR-P-02  | API response time for complex operations (POST/PUT with business logic)         | ≤ 500ms (p95)       |
| NFR-P-03  | System shall support concurrent users per property                              | ≥ 500 simultaneous  |
| NFR-P-04  | Room availability search response time                                         | ≤ 300ms             |
| NFR-P-05  | Database query execution time                                                  | ≤ 100ms (p95)       |

### 9.2 Scalability

| NFR ID    | Requirement                                                                    | Target              |
|-----------|--------------------------------------------------------------------------------|----------------------|
| NFR-S-01  | System shall scale horizontally to handle increased load                       | Auto-scaling via K8s |
| NFR-S-02  | Database shall support data growth over 5+ years                               | Partitioning ready   |
| NFR-S-03  | System shall support multi-property expansion without architectural changes     | Tenant-based config  |

### 9.3 Availability & Reliability

| NFR ID    | Requirement                                                                    | Target              |
|-----------|--------------------------------------------------------------------------------|----------------------|
| NFR-A-01  | System uptime                                                                  | ≥ 99.9% (8.76h/year downtime) |
| NFR-A-02  | Recovery Time Objective (RTO) in case of failure                                | ≤ 15 minutes        |
| NFR-A-03  | Recovery Point Objective (RPO)                                                  | ≤ 5 minutes         |
| NFR-A-04  | Automated database backups                                                     | Every 6 hours       |

### 9.4 Usability

| NFR ID    | Requirement                                                                    | Target              |
|-----------|--------------------------------------------------------------------------------|----------------------|
| NFR-U-01  | New receptionist should complete basic training                                | ≤ 2 hours            |
| NFR-U-02  | Guest booking flow (search to confirmation)                                    | ≤ 5 clicks           |
| NFR-U-03  | System shall be responsive across devices                                      | Desktop, Tablet, Mobile |
| NFR-U-04  | System shall support multiple languages                                        | Vietnamese, English   |

---

## 10. Security Requirements

| Sec ID    | Requirement                                                                    | Implementation                         |
|-----------|--------------------------------------------------------------------------------|----------------------------------------|
| SEC-01    | Authentication shall use industry-standard token-based mechanism                | JWT with RS256 signing, 15min expiry + refresh tokens |
| SEC-02    | Authorization shall enforce Role-Based Access Control (RBAC)                   | Spring Security with 4 roles: GUEST, RECEPTIONIST, MANAGER, ADMIN |
| SEC-03    | All API communication shall be encrypted in transit                             | TLS 1.3 (HTTPS) enforced              |
| SEC-04    | Sensitive data shall be encrypted at rest                                       | AES-256 for PII, bcrypt for passwords |
| SEC-05    | All state-changing operations shall be logged for audit                         | Audit log table with user, action, timestamp, IP address |
| SEC-06    | Payment processing shall comply with PCI-DSS                                   | Tokenized payment via Stripe SDK, no card data stored locally |
| SEC-07    | System shall implement rate limiting to prevent abuse                           | 100 req/min per user, 1000 req/min per IP |
| SEC-08    | System shall protect against OWASP Top 10 vulnerabilities                      | Input validation, parameterized queries, CSRF tokens, CSP headers |
| SEC-09    | Session management shall implement secure practices                            | HttpOnly cookies, SameSite=Strict, automatic session timeout (30min) |
| SEC-10    | Guest personal data shall comply with GDPR                                     | Right to erasure, data export, consent management |

---

## 11. Traceability Matrix

The following matrix maps User Stories to their corresponding Functional Requirements, Use Cases, and Database Entities to ensure complete coverage.

| User Story | Functional Req      | Use Cases                                  | Database Entities                       |
|------------|----------------------|--------------------------------------------|-----------------------------------------|
| US-G-01    | FR-BK-001           | Search Available Rooms                     | ROOM, ROOM_TYPE, BOOKING               |
| US-G-02    | FR-BK-002, FR-BK-003, FR-BK-011 | Make Reservation                | BOOKING, GUEST, ROOM                    |
| US-G-03    | FR-BK-004           | Cancel Reservation, Process Refund         | BOOKING, INVOICE, PAYMENT              |
| US-G-04    | FR-SV-002, FR-SV-005 | Request Extra Service                     | SERVICE, SERVICE_USAGE, BOOKING         |
| US-G-05    | FR-BK-010           | View Booking History                       | BOOKING, GUEST                          |
| US-G-06    | FR-GS-006           | Submit Review & Feedback                   | REVIEW, BOOKING, GUEST                  |
| US-R-01    | FR-BK-006, FR-BK-007 | Process Check-in                          | BOOKING, ROOM, GUEST                    |
| US-R-02    | FR-BK-008, FR-BL-001 | Process Check-out, Generate Invoice        | BOOKING, INVOICE, ROOM, HOUSEKEEPING_TASK |
| US-R-03    | FR-BK-005           | Create Walk-in Booking                     | BOOKING, GUEST, ROOM                    |
| US-R-04    | FR-BK-007           | Assign Room                                | BOOKING, ROOM                           |
| US-R-05    | FR-BL-005           | Process Refund                             | PAYMENT, INVOICE, BOOKING              |
| US-M-01    | FR-BL-007           | View Dashboard & KPIs                      | BOOKING, INVOICE, ROOM                  |
| US-M-02    | FR-RM-003, FR-RM-007 | Manage Room Types & Pricing               | ROOM_TYPE                               |
| US-M-03    | —                    | Manage Staff Accounts                      | STAFF                                   |
| US-M-04    | FR-BL-007           | Generate Occupancy Report                  | BOOKING, ROOM                           |
| US-M-05    | FR-SV-004           | Manage Services & Pricing                  | SERVICE                                 |
| US-H-01    | FR-HK-003           | View Assigned Tasks                        | HOUSEKEEPING_TASK, ROOM, STAFF          |
| US-H-02    | FR-HK-004, FR-HK-005 | Update Room Cleaning Status               | HOUSEKEEPING_TASK, ROOM                 |
| US-H-03    | FR-HK-006           | Report Maintenance Issue                   | HOUSEKEEPING_TASK, ROOM                 |

---

## 12. Glossary

| Term                  | Definition                                                                                           |
|-----------------------|------------------------------------------------------------------------------------------------------|
| ADR                   | Average Daily Rate — the average rental income per paid occupied room in a given time period           |
| RevPAR                | Revenue Per Available Room — total room revenue divided by the total number of available rooms         |
| OTA                   | Online Travel Agency — third-party platforms (Booking.com, Agoda) that sell hotel rooms online         |
| Walk-in               | A guest who arrives at the hotel without a prior reservation                                          |
| Check-in              | The process of registering a guest upon arrival and handing over the room key                         |
| Check-out             | The process of settling the guest's bill and formally ending their stay                               |
| Housekeeping          | Hotel department responsible for cleaning rooms, maintaining hygiene, and room readiness              |
| Channel Manager       | Software that synchronizes room availability and pricing across multiple OTA platforms simultaneously  |
| PCI-DSS               | Payment Card Industry Data Security Standard — security standard for organizations that handle credit cards |
| Soft Delete           | Marking a record as inactive/deleted without physically removing it from the database                 |
| Junction Table        | A database table that resolves a many-to-many relationship between two entities                       |
| Idempotent            | An API operation that produces the same result regardless of how many times it is called               |
| Rate Limiting         | Restricting the number of API requests a user can make within a specified time window                  |

---

*— End of Document —*
