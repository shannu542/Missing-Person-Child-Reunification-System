# FINDORA – Missing Person and Child Reunification System for Mass Gatherings

<p align="center">
  <strong>A Smart Pilgrim Registration, QR Wristband and AI-Assisted Reunification Platform</strong>
</p>

## 📌 About the Project

FINDORA is a smart missing-person and child reunification system designed for large public gatherings, particularly Godavari Pushkaralu.

During massive gatherings, children, elderly pilgrims and other visitors can become separated from their families. Reports made at different helpdesks may remain disconnected, making identification and reunification difficult.

FINDORA addresses this challenge through a unified digital platform that combines pilgrim registration, QR-based wristbands, physical registration kiosks, an Android application, a responsive website, shared helpdesk reporting and AI-assisted photo matching.

The system helps authorised volunteers and helpdesk operators identify registered pilgrims and coordinate safe reunification with their families.

## 🎯 Problem Statement

**Missing Person and Child Reunification System for Mass Gatherings**

During large religious gatherings, crowded environments increase the possibility of children, elderly people and other pilgrims becoming separated from their families.

Traditional helpdesk systems may operate independently, resulting in:
- Disconnected missing-person reports.
- Delays in identifying separated individuals.
- Difficulty identifying people who cannot communicate.
- Problems when QR wristbands are lost.
- Limited coordination between different help points.
- Challenges for people who cannot independently complete digital registration.

FINDORA proposes a unified system to address these problems.

## 💡 Proposed Solution

FINDORA provides a shared digital platform with:

1. **Self-Service Registration Kiosks:** Pilgrims can register themselves at designated locations.
2. **Staffed Helpdesks:** Volunteers assist people who need help with registration.
3. **Android Application:** Supports pilgrim and volunteer workflows, including QR scanning and reporting.
4. **Responsive Website:** Provides registration and missing/found case management.
5. **QR Wristband Printing:** Generates a unique QR token and prints it on a physical wristband.
6. **AI-Assisted Photo Matching:** Helps authorised volunteers find possible registered matches when a wristband is unavailable.
7. **Shared Database:** Connects registration records and reports across different help points.

All channels communicate with a common backend and case-management system.

## ✨ Key Features

### 1. Pilgrim Registration
- Register pilgrims through kiosks, website, Android app or helpdesk.
- Collect name, age, guardian name and guardian contact number.
- Capture a live photograph.
- Save registration details securely.
- Generate a unique QR code after successful registration.

### 2. QR-Based Wristband System
- Generate a unique QR token for each registration.
- Print QR codes on physical wristbands.
- Allow authorised volunteers to scan wristbands.
- Retrieve authorised registration information.
- Support controlled wristband reissue and reprinting.

### 3. Missing Person Reporting
- Allow authorised family members or volunteers to report missing persons.
- Record available personal details and photographs.
- Connect missing reports with existing registration records.
- Make reports accessible across connected helpdesks.

### 4. Found Person Reporting
- Allow volunteers to register details of found individuals.
- Record the help point and relevant case information.
- Scan the person's QR wristband when available.
- Connect found reports with possible missing-person cases.

### 5. AI-Assisted Photo Matching
- Capture or upload a photograph of an unidentified person.
- Compare it with authorised registered photographs.
- Generate a ranked list of possible matches.
- Help volunteers retrieve relevant records.
- Require human verification before confirming identity or reunification.

**Important:** AI matching provides candidate suggestions only. It does not independently confirm identity or authorise handover.

### 6. Physical Wristband Vending and Printing Kiosk
- Provide a touchscreen-based registration interface.
- Capture pilgrim details and photographs.
- Generate QR codes.
- Print QR wristbands using a thermal printer.
- Allow printing to be retried if the printer fails.

**Print-failure protection:** Registration is saved independently of the printing process. A printer failure must not delete or cancel a successfully saved registration.

### 7. Multilingual and Assisted Registration
- Provide a guided registration experience.
- Support multilingual interface development.
- Allow helpdesk staff to assist users who cannot independently complete registration.

### 8. Offline Support
- Maintain pending operations in local device storage.
- Display pending synchronisation status.
- Synchronise records when connectivity returns.
- Reduce duplicate submissions during synchronisation.

## 🔄 System Workflow

The complete FINDORA workflow follows these stages:

**Step 1 – Registration**

A pilgrim or guardian registers through a kiosk, Android application, website or staffed helpdesk.

**Step 2 – Data Storage**

The backend validates and saves the registration details and photograph.

**Step 3 – QR Generation**

A unique QR token is generated for the registered pilgrim.

**Step 4 – Wristband Printing**

The kiosk prints the QR token on a physical wristband. If printing fails, the registration remains saved and printing can be retried.

**Step 5 – Missing Person Report**

If someone becomes separated from their family, an authorised family member or volunteer creates a missing-person report.

**Step 6 – Identification**

A volunteer scans the QR wristband. If the wristband is unavailable, an authorised volunteer can use AI-assisted photo matching to retrieve possible records.

**Step 7 – Verification**

The volunteer or supervisor verifies the possible match and guardian relationship according to the approved safeguarding procedure.

**Step 8 – Reunification**

Authorised staff record the handover and close the case.

## 🏗️ System Architecture

FINDORA follows a layered architecture:

| Layer | Components | Responsibilities |
|---|---|---|
| Client Layer | Android app, website, kiosk interface | Registration, scanning and reporting |
| API Layer | Authentication, registration and case APIs | Validation, authorisation and communication |
| Service Layer | Registration, QR, printing and AI services | Core application logic |
| Data Layer | PostgreSQL, private object storage | Records, photographs and audit history |
| Hardware Layer | Camera, QR scanner and thermal printer | Image capture, scanning and printing |
| Operations Layer | Admin dashboard and monitoring | Help-point and operational management |

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Android Application | Kotlin, Jetpack Compose |
| Website and Kiosk Interface | React, TypeScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Photo Storage | Private Object Storage |
| AI/ML | Python Image Embeddings and Similarity Matching |
| QR Generation | QR Code Library |
| Android Offline Storage | Room / SQLite |
| Website Offline Storage | IndexedDB |
| Hardware | Touchscreen Kiosk, Camera, Thermal Wristband Printer |
| Deployment | Docker Compose |
| UI/UX Design | Figma |
| API Testing | Postman |
| Version Control | Git and GitHub |

## 🧩 Core Modules

1. Identity and Access Management
2. Pilgrim Registration Management
3. QR Code and Token Management
4. Wristband Printing Management
5. Missing Person Case Management
6. Found Person Case Management
7. AI Photo Candidate Search
8. Offline Data Synchronisation
9. Admin Dashboard and Analytics
10. Audit and Verification Management

## 👥 Target Users

- Pilgrims and visitors.
- Parents and guardians.
- Children and elderly pilgrims.
- Volunteers.
- Helpdesk operators.
- Police and event administrators.

## 🔐 Security, Privacy and Safety

FINDORA handles personal information and photographs, so privacy and safeguarding are important.

The proposed system includes:

- Role-based access control.
- Restricted access to personal records.
- Protected photograph storage.
- QR tokens that do not expose personal details directly.
- Audit logs for important operations.
- Human verification before reunification.
- Consent-based and authorised photograph processing.
- Appropriate data retention and deletion policies.

FINDORA does not continuously track pilgrims, publish a public photo directory or use AI as an independent identity-decision system.

## 📱 Proposed Platforms

- Android mobile application.
- Responsive website.
- Self-service registration kiosk.
- Physical QR wristband printing machine.
- Centralised helpdesk and administration interface.

## 🚀 Expected Impact

FINDORA aims to:

- Reduce delays in identifying separated pilgrims.
- Improve coordination between multiple helpdesks.
- Make registration easier through self-service and assisted channels.
- Enable faster retrieval of authorised registration records.
- Support identification when a wristband is lost.
- Improve communication between volunteers and supervisors.
- Maintain organised and auditable reunification records.

## 🔮 Future Enhancements

- NFC-enabled wristbands.
- Additional Indian language support.
- SMS and voice notifications, subject to approval.
- Improved offline functionality.
- Helpdesk analytics and operational dashboards.
- Approved integration with emergency response systems.
- Independent evaluation of AI matching accuracy.
- Scalability improvements for larger gatherings.

## 👨‍💻 Team FINDORA

**Team Leader**
- LENKA SHANMUKHA RAO – N230523 – ECE

**Team Members**
1. JANGAM GAYATRI – N230565 – ECE
2. BANDI POOJITHA – N230529 – ECE
3. LENINA NAIDU – N230582 – ECE
4. RAHUL KUMAR – N230337 – ECE

**Institution:** RGUKT Nuzvid

## 📌 Project Information

| Field | Details |
|---|---|
| Project Name | FINDORA |
| Domain | Crowd Management and Public Safety |
| Problem Statement | Missing Person and Child Reunification System for Mass Gatherings |
| Project Type | Android + Web + AI + Hardware |
| Event | Godavari Pushkaralu Hackathon |
| Development Stage | Student Prototype |

## 📂 Repository Structure

The following is a suggested project organisation. Update it to match the actual folders in this repository.

```text
FINDORA/
│
├── frontend/
│   ├── website/
│   └── mobile/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── services/
│
├── ai-service/
│   ├── embeddings/
│   └── matching/
│
├── hardware/
│   ├── kiosk-service/
│   └── printer/
│
├── database/
│   └── migrations/
│
├── docs/
│
├── tests/
│
├── docker-compose.yml
└── README.md
```

## ⚙️ Installation and Setup

The exact installation commands depend on the source code and configuration files committed to this repository.

The proposed development environment includes:

- Android Studio for Android development.
- Node.js and npm for the React website.
- Python for the FastAPI backend and AI service.
- PostgreSQL for database management.
- Docker Compose for local demonstration deployment.

Refer to the individual module folders and their configuration files for implementation-specific setup instructions.

**Important:** Do not commit passwords, API keys, database credentials or private pilgrim photographs to GitHub.

## 🧪 Testing and Demonstration

The prototype should be tested for:

- Successful and unsuccessful pilgrim registration.
- QR generation and scanning.
- Wristband printing and retry after printer failure.
- Missing and found report creation.
- Shared case visibility across helpdesks.
- AI candidate retrieval and false-match handling.
- Human verification and authorised case closure.
- Offline data storage and synchronisation.
- Role-based access and photograph protection.

## 📄 Documentation

The project documentation includes the FINDORA Ideation and Product Requirements Document (PRD), technical implementation blueprint, system architecture, module breakdown, database design, API planning and development workflow.

## ❤️ Acknowledgement

FINDORA is developed as a student project for the Godavari Pushkaralu Hackathon at RGUKT Nuzvid.

Our goal is to use technology to make large public gatherings safer by improving pilgrim identification, missing-person reporting and family reunification.

**FINDORA – Every Pilgrim Matters. Every Reunion Counts.**
