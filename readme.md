# ClinicOS

**A Multi-Tenant, Web-Based Clinic Management System (SaaS) for Independent Doctors & Private Clinics**

![Stack](https://img.shields.io/badge/Stack-MERN-00ADD8?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Tenant%20SaaS-4CAF50?style=for-the-badge)
![Auth](https://img.shields.io/badge/Auth-JWT%20%2B%20OTP%20%2B%20RBAC-FF9800?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active%20Development-blue?style=for-the-badge)

ClinicOS is a cloud-based Software-as-a-Service (SaaS) platform built with the **MERN stack** (MongoDB, Express.js, React.js, Node.js). Designed specifically for independent medical practitioners and small-to-medium private clinics, it replaces paper-based workflows and complex Hospital Management Systems (HMS) with an affordable, centralized digital ecosystem for appointments, Electronic Medical Records (EMR), digital prescriptions, billing, and patient communication.

---

## Table of Contents

- [Overview](#-overview)
- [User Roles & Access Control](#-user-roles--access-control)
- [Core Features](#-core-features)
  - [Authentication & OTP Verification](#1-authentication--otp-verification)
  - [Role-Based Dashboards](#2-role-based-dashboards)
  - [Clinic, Service & Package Management](#3-clinic-service--package-management)
  - [Appointment Booking & Scheduling](#4-appointment-booking--scheduling)
  - [Electronic Medical Records (EMR) & SOAP Notes](#5-electronic-medical-records-emr--soap-notes)
  - [Digital Prescription Generator](#6-digital-prescription-generator)
  - [Payment, Invoicing & Checkout](#7-payment-invoicing--checkout)
  - [Direct Messaging & Notifications](#8-direct-messaging--notifications)
  - [Ratings, Reviews & Moderation](#9-ratings-reviews--moderation)
  - [Platform Administration & SaaS Subscriptions](#10-platform-administration--saas-subscriptions)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Database Overview](#-database-overview)
- [Non-Functional & Security Standards](#-non-functional--security-standards)
- [Getting Started](#-getting-started)
- [Development Roadmap](#-development-roadmap)

---

## Overview

Traditional Hospital Management Systems are built for large, multi-departmental hospitals and are often too costly and complex for solo practitioners or small clinics. **ClinicOS** bridges this gap using a **multi-tenant SaaS architecture**:

- **Complete Data Isolation:** Each clinic operates independently with its own patients, staff, appointments, services, and billing records.
- **Unified Patient Portal:** Patients can discover clinics, book in-person or video consultations, view prescriptions and medical history, pay invoices, and leave feedback from a single portal.
- **Streamlined Clinical Workflow:** Doctors and clinic assistants get dedicated workspaces to manage daily schedules, SOAP-based EMRs, itemized prescriptions, and clinic revenue.

---

## User Roles & Access Control

ClinicOS enforces **Role-Based Access Control (RBAC)** across four distinct user classes:

| Role | Primary Responsibilities | Access Scope |
| :--- | :--- | :--- |
| **Patient** | Discover clinics/doctors, book/reschedule/cancel appointments, view prescriptions & medical history, pay invoices, message doctors, submit ratings/reviews | Self-service Patient Portal; read-only access to non-confidential medical records |
| **Doctor (Clinic Owner)** | Create & manage clinics, configure schedules/services/packages, manage staff, document EMRs/SOAP notes, issue digital prescriptions, track revenue & analytics | Full clinical & administrative control over owned clinic(s) |
| **Clinic Assistant** | Register patients, manage appointment calendars, update patient profiles, upload medical reports | Operational & administrative support; cannot alter clinic ownership or subscriptions |
| **Platform Administrator** | Verify/approve/suspend clinics, manage users & subscription tiers, monitor MRR & platform analytics, moderate reviews | Platform-wide governance; restricted from confidential clinical treatment data |

---

## Core Features

### 1. Authentication & OTP Verification
- **Role-Aware Registration:** Users sign up with name, email, password, optional phone number, and role selection (`Doctor` or `Patient`). Duplicate emails are blocked.
- **6-Digit Email OTP Verification:** Upon registration, a 6-digit OTP is emailed with a **1-hour expiry** and a **60-second resend cooldown**. The verification UI features 6 auto-focusing digit inputs.
- **Verification Gate & JWT Sessions:** Unverified accounts are blocked from logging in. Authenticated users receive a JWT for persistent sessions and are automatically routed to their role-specific dashboard.
- **Password Recovery:** Email-verified password reset flow.

### 2. Role-Based Dashboards
- **Doctor Dashboard:** Daily KPI overview (today's appointments, total patients, revenue, monthly trend charts), full appointment calendar, patient directory, EMR & prescriptions, billing, clinic/staff/service/package management, analytics, notifications, and settings.
- **Patient Portal (`My Health`):** Summary of next appointment, visit count, total records, pending invoices, current medications, and last-visit vitals (blood pressure, heart rate, temperature, weight, BMI), plus dedicated tabs for appointments, records, prescriptions, invoices, and profile management.
- **Admin Panel:** Platform-wide metrics, clinic verification queue, subscription tier tracking, and review moderation.

### 3. Clinic, Service & Package Management
- Doctors can create and manage one or more digital clinics with custom branding (logos and banners), operating hours, and consultation schedules.
- Configure individual medical services (name, duration, price, availability) and bundle them into discounted **consultation packages**.
- Add or remove clinic assistants and collaborating doctors.

### 4. Appointment Booking & Scheduling
- **Service & Slot Selection:** Patients browse active clinic services with transparent pricing/duration and pick available dates and time slots from the clinic's live schedule.
- **Consultation Type & Notes:** Toggle between **In-Person** and **Video Consultation**, and attach primary symptoms or visit notes.
- **Real-Time Sync & Lifecycle:** Bookings immediately appear on the doctor's schedule as `Scheduled` and support confirmation, rescheduling, completion, and cancellation with automated notifications.

### 5. Electronic Medical Records (EMR) & SOAP Notes
- **Standardized SOAP Framework:** Structured clinical documentation covering **Subjective** (complaints), **Objective** (vitals & exam findings), **Assessment** (diagnosis), and **Plan** (treatment regimen & follow-up dates).
- **Chronological History:** Doctors can review a patient's full visit history across encounters.
- **Confidentiality Controls & Portal Sync:** Notes can be flagged as confidential to restrict access; finalized non-confidential records automatically sync to the Patient Portal.

### 6. Digital Prescription Generator
- **Itemized Medication Table:** Dynamic rows for medicine name, dosage (e.g., `5mg`), frequency (e.g., `twice daily`), duration (e.g., `10 days`), and administration instructions.
- **Diagnosis Linkage:** Ties directly to the primary consultation diagnosis.
- **Patient Access & Export:** Issued prescriptions appear immediately in the Patient Portal with `Active` / `Completed` status and downloadable formatting.

### 7. Payment, Invoicing & Checkout
- **Automated Invoice Generation:** Calculates consultation fees, service breakdowns, and applicable discounts.
- **Status Tracking:** Live status tags for `Pending`, `Paid`, and `Overdue` invoices across Doctor and Patient views.
- **Online Checkout:** Supports simulated Credit/Debit Card and Mobile Banking (**bKash / Nagad**) payment flows (designed for Stripe / SSLCommerz integration), updating invoice status to `Paid` upon completion.

### 8. Direct Messaging & Notifications
- **Doctor-Patient Messaging:** Direct message threads for follow-up questions and lab result discussions, complete with organized inboxes and unread notification badges.
- **Email & System Alerts:** Automated email notifications (via Nodemailer/SMTP) and in-app alerts for account verification, appointment confirmations, cancellations, reminders, and billing updates.

### 9. Ratings, Reviews & Moderation
- **Patient Feedback:** Verified patients can submit 1–5 star ratings and written reviews after completed consultations.
- **Clinic Insights & Moderation:** Doctors view individual reviews and average ratings on their dashboard, while Platform Administrators can moderate flagged feedback.

### 10. Platform Administration & SaaS Subscriptions
- **Subscription Tiers:** Supports **Starter**, **Pro**, and **Enterprise** plans with feature gating, renewal tracking, and expiration management.
- **MRR & Platform Analytics:** Super-admins monitor total clinics, active doctors, total patients, Monthly Recurring Revenue (MRR), and approve or suspend tenant clinics.

---

## System Architecture

ClinicOS follows a **Three-Tier Architecture** with strict tenant data isolation:

```mermaid
flowchart TB
    subgraph Client ["Presentation Layer (React.js)"]
        P[Patient Portal]
        D[Doctor & Assistant Dashboard]
        A[Admin Panel]
    end

    subgraph Server ["Application Layer (Node.js + Express.js)"]
        API[RESTful API Gateway / HTTPS]
        AUTH[JWT Auth & RBAC Middleware]
        BL[Business Logic: Clinics, EMR, Rx, Billing, Messaging]
    end

    subgraph Data ["Data & External Services Layer"]
        DB[(MongoDB Atlas)]
        CLOUD[Cloudinary / AWS S3]
        MAIL[Nodemailer / SMTP]
        PAY[Stripe / SSLCommerz]
        MAPS[Google Maps API]
    end

    Client -->|JSON over HTTPS| API
    API --> AUTH --> BL
    BL --> DB
    BL --> CLOUD
    BL --> MAIL
    BL --> PAY
    Client --> MAPS
```

---

## Technology Stack

### Core MERN Stack
| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Frontend** | React.js, Bootstrap / Tailwind CSS | Responsive, role-specific single-page web interfaces |
| **Backend** | Node.js, Express.js | RESTful APIs, business logic, validation, and RBAC |
| **Database** | MongoDB (MongoDB Atlas) | Multi-tenant NoSQL document storage |

### Security & Third-Party Integrations
- **Authentication & Security:** JSON Web Tokens (JWT), Bcrypt password hashing, HTTPS (SSL/TLS)
- **Media & Document Storage:** Cloudinary or AWS S3 (clinic branding, medical reports)
- **Email Service:** Nodemailer / SMTP (OTP verification, appointment & account alerts)
- **Payments:** Stripe / SSLCommerz (online checkout & invoicing)
- **Location Services:** Google Maps API (clinic discovery & location)

---

## Database Overview

The MongoDB database is structured around eight core collections:

| Collection | Description |
| :--- | :--- |
| `Users` | Account credentials, roles (`Patient`, `Doctor`, `Assistant`, `Admin`), verification status, and profile info |
| `Clinics` | Clinic profiles, branding assets, operating hours, services, packages, and contact details |
| `Appointments` | Scheduled consultations, time slots, consultation type (`In-Person` / `Video`), symptoms, and status |
| `Medical Records` | SOAP notes (Subjective, Objective, Assessment, Plan), vitals, confidentiality flags, and visit history |
| `Prescriptions` | Itemized medications, dosage/frequency/duration, instructions, and linked diagnoses |
| `Payments` | Invoices, fee breakdowns, discounts, transaction history, and payment status (`Pending`, `Paid`, `Overdue`) |
| `Reviews` | Patient star ratings (1–5), written feedback, and moderation status |
| `Subscriptions` | Clinic SaaS plans (`Starter`, `Pro`, `Enterprise`), billing cycles, and expiration dates |

---

## Non-Functional & Security Standards

- **Performance:** Target average page response time under **3 seconds** under normal load, supporting concurrent multi-clinic usage.
- **Security:** Mandatory HTTPS/TLS, Bcrypt-hashed passwords, RBAC enforcement on all protected endpoints, automatic session expiration on inactivity, and strict tenant data isolation.
- **Availability & Scalability:** Designed for **99.9% availability** with regular cloud backups and horizontal/vertical scaling.
- **Usability:** Fully responsive UI across desktop, laptop, tablet, and smartphone browsers (Chrome, Firefox, Edge, Safari).

---

## Getting Started

### Prerequisites
- **Node.js** (v18+ recommended) & **npm**
- **MongoDB Atlas** URI (or local MongoDB instance)
- **SMTP credentials** for OTP and notification emails
- **Cloudinary / AWS S3** account (for file & branding uploads)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/clinicOS.git
   cd clinicOS
   ```

2. **Install dependencies** (for backend and frontend directories once initialized)
   ```bash
   # Backend
   cd server && npm install

   # Frontend
   cd ../client && npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the server directory:
   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   JWT_EXPIRES_IN=7d

   # Email (Nodemailer / SMTP)
   SMTP_HOST=smtp.example.com
   SMTP_PORT=587
   SMTP_USER=your_email@example.com
   SMTP_PASS=your_email_password

   # Cloud Storage (Cloudinary)
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret

   # Payment Gateway (Stripe / SSLCommerz)
   PAYMENT_SECRET_KEY=your_payment_gateway_key
   ```

4. **Run the application**
   ```bash
   # Start backend server
   cd server && npm run dev

   # Start frontend client
   cd client && npm start
   ```

---

## Development Roadmap

- [x] **Sprint 1 — Foundation & Core Portals**
  - User registration, role selection, and 6-digit email OTP verification
  - JWT login with role-based redirection and verification gate
  - Doctor Dashboard & Patient Portal (`My Health`)
- [x] **Sprint 2 — Clinical, Billing & Platform Modules**
  - Online appointment booking & real-time schedule sync
  - EMR management with SOAP notes & confidentiality flags
  - Digital prescription generator with itemized medications
  - Automated invoicing & simulated online checkout (Card / bKash / Nagad)
  - Doctor-patient direct messaging, ratings/reviews, and Platform Admin Panel
- [ ] **Future Enhancements**
  - Live **Video Consultations** via WebRTC
  - Real-time messaging via **WebSockets**
  - AI-assisted clinical summaries & healthcare insights
  - Dedicated **Mobile Applications** with push notifications
