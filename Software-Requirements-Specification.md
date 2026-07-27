# Chapter 1: Introduction

## 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) is to define the functional and non-functional requirements of **Sweep**, a digital marketplace for recyclable waste.

This document serves as a formal reference for developers, designers, testers, project managers, and other stakeholders throughout the software development lifecycle. It establishes a clear understanding of the system’s objectives, scope, features, constraints, and expected behavior, ensuring consistency in design, implementation, testing, and maintenance.

Additionally, the system supports environmental sustainability by providing analytics and reports related to waste reduction and carbon impact, promoting informed decision-making and encouraging sustainable waste management practices.

---

# 1.2 Intended Audience

This Software Requirements Specification (SRS) is intended for all stakeholders involved in the planning, development, testing, deployment, and maintenance of the **Sweep** platform.

It serves as the primary reference document to ensure every stakeholder has a clear understanding of the system’s objectives, requirements, and expected behavior.

| Audience | Detailed Description |
|----------|----------------------|
| **Product Managers** | Use the SRS to understand business goals, business strategy, product quality expectations, and overall project vision. Define project scope, prioritize features, assign tasks to team members, and manage the product roadmap. |
| **Software Engineers (Developers)** | Use the SRS as a guide for developing the web platform and mobile applications according to specified functional and non-functional requirements. Ensure implementation follows the defined system architecture, business logic, and technical specifications. |
| **Quality Assurance (QA) Engineers** | Prepare test plans, test cases, and testing strategies. Verify that implemented features satisfy functional and non-functional requirements and meet defined acceptance criteria. |
| **UI/UX Designers** | Understand user roles, user journeys, and system workflows to design intuitive, responsive, accessible, and user-friendly interfaces for web and mobile applications. |
| **Project Managers** | Estimate project cost and development timeline, allocate resources efficiently, optimize project expenses, manage human resources, monitor progress, and identify project risks. |
| **Business Stakeholders** | Ensure that the platform aligns with business objectives, market needs, and sustainability goals while delivering value to households, garbage collectors, recycling companies, and other stakeholders. |
| **Compliance & Legal Teams** | Verify that the platform complies with environmental regulations, data privacy laws, payment regulations, cybersecurity standards, and other applicable legal requirements. |
| **System Administrators** | Understand deployment architecture, server configuration, monitoring, backup and recovery procedures, system updates, security management, and maintenance requirements. |
| **Future Maintenance Teams** | Use the SRS as a reference for troubleshooting, debugging, maintaining the system, implementing updates, and developing future features without affecting existing functionality. |

---

# 1.3 Intended Use

This Software Requirements Specification (SRS) is intended for all stakeholders involved in the development and management of the **Sweep** platform.

It provides a common reference to ensure that everyone has a shared understanding of the system’s requirements and expected functionality.

- **Developers** will use this document to implement the system according to specified functional and non-functional requirements.

- **Testers and Quality Assurance (QA) Engineers** will use it to design test cases and verify that the system satisfies documented requirements.

- **Project Managers** will use it to plan, monitor, and coordinate project activities while ensuring development aligns with agreed requirements.

- **UI/UX Designers** will refer to it when designing interfaces that satisfy user and system requirements.

- **Stakeholders**, including clients, supervisors, and leadership teams, will use this document to review, validate, and approve system requirements before and during development.

---

# 1.4 Product Scope

The **Household Waste Recycling Marketplace (Sweep)** is a web-based platform designed to streamline the collection, management, and trading of recyclable household waste by connecting households, waste collectors, recycling companies, and platform administrators within a unified digital ecosystem.

The system addresses challenges of fragmented waste collection and inefficient recycling by providing a centralized marketplace where recyclable materials can be listed, verified, collected, and sold.

By integrating all major stakeholders into a single platform, the system aims to promote sustainable waste management practices while supporting the development of a circular economy.

## Core Functionalities

The platform enables:

### Households
- Create recyclable waste listings.
- Schedule waste pickups or drop-offs.
- Track collection status.
- Receive payments through a digital wallet.
- Earn rewards for responsible recycling practices.

### Waste Collectors
- Manage pickup requests.
- Optimize collection routes.
- Aggregate waste from multiple sources.
- Monitor earnings and transaction history.

### Recycling Companies
- Subscribe to the platform.
- Purchase verified waste in bulk.
- Monitor available waste inventory.
- Analyze supply trends.

### Platform Administrators
- Manage user accounts.
- Monitor transactions.
- Detect fraudulent activities.
- Manage system-wide analytics.

## Additional Features

The platform incorporates:

- AI-assisted waste classification.
- QR code-based verification.
- Digital payment processing.
- Live pickup tracking.
- Reward mechanisms.

Overall, the platform aims to simplify recycling processes, encourage household participation, optimize waste collection logistics, and create a reliable digital marketplace benefiting both the recycling industry and the environment.

---

# 1.5 Risk Definition

The **Household Waste Recycling Marketplace (Sweep)** is a multi-stakeholder platform involving households, waste collectors, recycling companies, payment services, and system administrators.

Due to interactions between software services and real-world waste collection operations, various risks may affect successful development, deployment, and operation of the system.

In this SRS, a **risk** is defined as:

> Any uncertain event or condition that may negatively impact the system’s functionality, security, performance, reliability, user experience, or business objectives.

To ensure consistent identification and evaluation, risks are categorized as follows:

---

## Technical Risk

Risks arising from:

- Software defects.
- Database failures.
- Third-party API integration issues.
- Network outages.
- System performance problems.

These risks may affect the overall functionality of the platform.

---

## Operational Risk

Risks associated with daily platform operations, including:

- Waste verification failures.
- Incorrect data entry.
- Inefficient workflow management.
- Service interruptions.

---

## Logistics Risk

Risks related to physical waste collection and transportation, including:

- Missed pickups.
- Inefficient routes.
- Collector unavailability.
- Traffic conditions.
- Delays in waste transfer.

---

## Security and Privacy Risk

Risks involving:

- Unauthorized access.
- Data breaches.
- Fraudulent activities.
- Identity theft.
- Misuse of sensitive user and financial information.

---

## Financial Risk

Risks affecting financial transactions, including:

- Payment gateway failures.
- Incorrect payment processing.
- Subscription billing issues.
- Fluctuation in recyclable material prices.
- Transaction value disputes.

---

## Data Integrity Risk

Risks resulting from:

- Incorrect waste classification.
- False weight reporting.
- Duplicate listings.
- Inconsistent transaction records.
- Manipulated data.

---

## User Adoption Risk

Risks related to:

- Low participation from households, collectors, or recycling companies.
- Resistance to adopting digital waste management practices.
- Lack of awareness about the platform.

---

## Regulatory and Environmental Risk

Risks arising from:

- Changes in environmental regulations.
- Waste management policies.
- Legal compliance requirements.
- Sustainability standards.

---

# Risk Evaluation Criteria

Each identified risk is evaluated based on two criteria:

| Criteria | Description |
|----------|-------------|
| **Probability** | Likelihood of the risk occurring. |
| **Impact** | Severity of consequences if the risk occurs. |

Both criteria are classified into three levels:

- **Low**
- **Medium**
- **High**

This classification supports consistent risk assessment and prioritization throughout the software development lifecycle.

Appropriate risk mitigation strategies should be established to reduce the probability or impact of identified risks.

Additionally, contingency plans should define the actions required if a risk occurs.

# Chapter 2: Overall Description

## 2.1 User Classes and Characteristics

This section identifies the four distinct user classes that interact with **SWEEP**, along with their defining characteristics, technical proficiency, access levels, and verification requirements.

---

## 2.1.1 Household User

| Attribute | Description |
|-----------|-------------|
| **Definition** | Individual or family unit that generates recyclable household waste and wishes to sell it. |
| **Technical Proficiency** | Low to moderate; primary interaction via mobile application. |
| **Frequency of Use** | Occasional to regular (weekly or bi-weekly). |
| **Access Level** | Restricted — can create listings, schedule pickups, manage wallet, and review counterparties. |
| **Language** | Bengali (primary), English (secondary). |
| **Device** | Smartphone (Android primary). |
| **Location** | Urban and peri-urban residential areas. |
| **Age Range** | 18–60 years. |
| **Verification** | Phone number and email verification required; no KYC required. |

---

## 2.1.2 Collector

| Attribute | Description |
|-----------|-------------|
| **Definition** | Individual or small business that collects waste from households, aggregates it, and resells to recycling companies. |
| **Technical Proficiency** | Low to moderate; uses mobile application in the field. |
| **Frequency of Use** | Daily operational use. |
| **Access Level** | Restricted — can accept pickups, manage routes, track collections, and list bulk inventory. |
| **Language** | Bengali (primary). |
| **Device** | Smartphone (Android primary). |
| **Location** | Operates within assigned zones/wards. |
| **Age Range** | 20–55 years. |
| **Verification** | Full KYC required — NID, photo, vehicle registration; admin approval required before activation. |

---

## 2.1.3 Recycling Company

| Attribute | Description |
|-----------|-------------|
| **Definition** | Registered business entity that purchases recyclable materials from households and collectors for processing. |
| **Technical Proficiency** | Moderate to high; uses both web and mobile interfaces. |
| **Frequency of Use** | Daily — browsing, purchasing, and reporting. |
| **Access Level** | Subscription-gated — full marketplace access, purchase orders, and analytics are unlocked through an active subscription plan. |
| **Language** | Bengali and/or English. |
| **Device** | Desktop/web (primary), mobile (secondary). |
| **Location** | Industrial or commercial zones. |
| **Age Range** | Business account; individual operators typically 25–55 years. |
| **Verification** | Trade license, company registration, and e-waste handling license where applicable; admin reviewed. |

---

## 2.1.4 Platform Administrator

| Attribute | Description |
|-----------|-------------|
| **Definition** | Internal SWEEP staff responsible for platform operations, user management, compliance, and configuration. |
| **Technical Proficiency** | High; uses admin dashboard through web browser. |
| **Frequency of Use** | Daily operational management. |
| **Access Level** | Full — access to platform data, user controls, financial records, configurations, and audit logs. |
| **Language** | English (primary). |
| **Device** | Desktop/web. |
| **Location** | Internal (office or remote). |
| **Age Range** | Not applicable (internal staff role). |
| **Verification** | Secure internal credentials with multi-factor authentication enforced. |

---

# 2.2 User Needs

This section describes the core needs of each SWEEP user class and the functionalities required to deliver value.

---

# 2.2.1 Household User Needs

## 1. Account & Identity

The household user needs to register using phone number and email, select their role, and verify their account to securely access the platform.

## 2. Waste Listing

The household user needs to create waste listings with category, quantity, photos, and expected price so that buyers can discover and purchase recyclable materials.

## 3. Pickup Scheduling

The household user needs to select a convenient date and time window for collection so that collectors can arrive without disrupting their routine.

## 4. Price Guidance

The household user needs suggested market prices for waste categories to set competitive and fair listing prices.

## 5. Earnings & Wallet

The household user needs to track earnings, view transaction history, and withdraw funds through mobile banking services.

## 6. Status Visibility

The household user needs real-time updates regarding listing status, pickup progress, and payment settlement.

## 7. Trust & Safety

The household user needs to rate and review collectors and recycling companies after completed transactions to maintain service quality.

## 8. Accessibility

The household user needs Bengali language support and reliable operation on low-end Android devices with limited connectivity.

---

# 2.2.2 Collector Needs

## 1. Onboarding & Verification

Collectors need to submit identity and vehicle documents and receive admin approval before operating on the platform.

## 2. Zone & Capacity Control

Collectors need to define service zones and daily collection capacity to receive manageable pickup requests.

## 3. Pickup Queue Management

Collectors need to view, accept, or decline pickup requests with reasons to efficiently plan daily operations.

## 4. Route Efficiency

Collectors need optimized daily routes for accepted pickups to reduce travel time and fuel costs.

## 5. Collection Verification

Collectors need to record collected weight, upload proof images, and update pickup status in real time.

## 6. Bulk Inventory & Resale

Collectors need to aggregate collected waste into category-based lots and sell them to recycling companies.

## 7. Earnings Visibility

Collectors need dashboards showing revenue, platform commissions, and net payouts.

---

# 2.2.3 Recycling Company Needs

## 1. Subscription Access

Recycling companies need subscription management features to maintain uninterrupted marketplace access.

## 2. Supply Discovery

Companies need to browse, search, and filter waste listings based on:

- Category
- Quantity
- Price
- Distance
- Seller rating

## 3. Demand Broadcasting

Companies need to publish material requirements including category, quantity, price, and location radius.

## 4. Order & Payment Management

Companies need purchase orders, escrow payment holding, and delivery confirmation mechanisms.

## 5. Recurring Supply

Companies need recurring inventory requests to maintain continuous supply chains.

## 6. Procurement Reporting

Companies need dashboards showing:

- Purchase volume
- Spending
- Supplier distribution
- Environmental impact

---

# 2.2.4 Platform Administrator Needs

## 1. User Lifecycle Management

Administrators need to:

- Search users
- View profiles
- Approve accounts
- Suspend accounts
- Ban users
- Reinstate accounts

with proper reasons.

## 2. KYC Approval

Administrators need verification queues for collector and recycling company documents.

## 3. Fraud Control

Administrators need automated fraud detection alerts and review systems for:

- Weight fraud
- Fake listings
- Payment abuse

## 4. Pricing & Commission Configuration

Administrators need to configure:

- Waste category prices
- Commission percentages
- Transaction-based pricing rules

## 5. Subscription Oversight

Administrators need to create, edit, and archive subscription plans.

## 6. Audit & Compliance

Administrators need searchable and exportable audit logs for sensitive activities.

## 7. Operational Reporting

Administrators need analytics regarding:

- Collection volume
- Revenue
- Environmental impact

---

# 2.3 Operating Environment

The SWEEP platform is designed as a cloud-based web and mobile application supporting waste collection, recycling management, logistics coordination, and marketplace operations.

| Environment Component | Detailed Specification |
|----------------------|----------------------|
| **Mobile Application** | Android 8.0 or later and iOS 14 or later with responsive support for smartphones and tablets. |
| **Web Application** | Supports Google Chrome 100+, Mozilla Firefox 100+, Safari 15+, and Microsoft Edge 100+. |
| **Backend Server** | Cloud-hosted using AWS or Google Cloud Platform with containerized microservices and RESTful APIs. |
| **Database** | PostgreSQL for transactional data and NoSQL database for analytics, logging, and reporting. |
| **Payment Gateway** | Integration with bKash, Nagad, Rocket, and bank transfer services. |
| **Maps & Route Optimization** | Google Maps Platform for geolocation, navigation, routing, and distance calculation. |
| **SMS Gateway** | Local SMS gateway providers for OTP verification and notifications. |
| **Push Notifications** | Firebase Cloud Messaging (FCM). |
| **Internet Connectivity** | Optimized for 3G, 4G, and 5G networks with low-bandwidth support. |
| **Localization** | Bengali and English language support with BDT currency. |
| **Security Environment** | HTTPS with TLS 1.2+, password hashing, authentication, authorization, and RBAC. |
| **Hardware Requirements** | Mobile devices with minimum 2 GB RAM and 100 MB available storage. |
| **Availability** | Target uptime of 99.9% with 24/7 operation. |
| **Scalability** | Horizontal scaling support for increasing users and transactions. |
| **Backup & Disaster Recovery** | Automated daily backups, database replication, and recovery procedures. |

---

# 2.4 Constraints

The SWEEP platform must operate under several technical, legal, financial, and operational constraints.

## Regulatory Compliance

SWEEP shall comply with:

- Bangladesh Digital Security Act, 2018.
- Environmental regulations.
- Waste management policies.

User data must be securely handled according to legal requirements.

E-waste transactions shall only be allowed for authorized users and recycling companies with valid environmental licenses.

---

## Financial Regulations

All financial transactions shall comply with Bangladesh Bank regulations.

Transactions requiring verification shall follow proper KYC procedures.

Payments shall only use approved payment channels such as:

- bKash
- Nagad
- Authorized financial services

---

## E-Waste Licensing

The platform shall:

- Restrict e-waste transactions to authorized companies.
- Verify environmental handling licenses.
- Apply category-based access control.

---

## Data Residency

User information including:

- Personal documents
- Financial records
- Transaction history

shall be stored according to Bangladesh data protection requirements.

---

## Device Constraints

The mobile application shall support low-end smartphones with:

- Minimum 2 GB RAM.
- Minimum 16 GB storage.

The application should:

- Minimize battery consumption.
- Reduce data usage.
- Optimize images and resources.
- Avoid unnecessary animations.

---

## Payment Gateway Dependency

SWEEP depends on external payment services such as bKash and Nagad.

If payment services become unavailable:

- Transactions shall be temporarily suspended.
- Users shall receive notifications.
- Failed transactions shall be logged and monitored.

---

# 2.5 Assumptions

## ASMP-01: Smartphone & Internet Access

**Assumption:**  
All users have smartphones with at least 3G internet connectivity throughout the country.

### User Perspective

- **Households:** Require basic Android smartphones. No feature-phone or offline mode is planned.
- **Collectors:** Require continuous internet for maps, QR scanning, and real-time updates.
- **Recycling Companies:** Require reliable office internet for dashboards and bulk management.

**Risk if Wrong:**  
Rural households or collectors with only 2G connectivity may experience degraded or unavailable services.

---

## ASMP-02: bKash/Nagad Account Ownership

**Assumption:**  
Collectors have active bKash or Nagad accounts. Households have registered mobile numbers for SMS verification.

### User Perspective

- **Households:** Need only active phone numbers for OTP verification.
- **Collectors:** Must already have MFS accounts.

**Risk if Wrong:**  
Collectors without MFS accounts cannot receive payouts.

---

## ASMP-03: Recycling Companies Are Registered Legal Entities

**Assumption:**  
All recycling companies have valid trade licenses and legal documentation.

### User Perspective

- **Recycling Companies:** Must be legitimate organizations.
- **Admins:** Verify documents but do not perform forensic validation.

**Risk if Wrong:**  
Fake companies may manipulate the marketplace, especially for e-waste.

---

## ASMP-04: Pricing Engine Data Availability

**Assumption:**  
The dynamic pricing engine will collect enough historical data within 90 days after launch.

Until then, administrator-defined base prices will be used.

### User Perspective

- **Households:** Receive admin-based prices initially.
- **Collectors:** Use predefined rates.
- **Companies:** Require manual negotiation.
- **Admins:** Maintain waste category pricing.

**Risk if Wrong:**  
Insufficient data may produce inaccurate price recommendations.

---

## ASMP-05: Google Maps API Availability and Budget

**Assumption:**  
Google Maps APIs remain available and affordable for expected usage.

### User Perspective

- **Collectors:** Depend on routing and navigation.
- **Households:** Depend on geocoding.
- **Companies:** Depend on distance calculations.

**Risk if Wrong:**  
High API costs may require limiting map features or using alternatives.

---

## ASMP-06: bKash/Nagad API Reliability

**Assumption:**  
Payment APIs support required transaction volume and webhook reliability.

### User Perspective

- **Households:** Expect timely payments.
- **Collectors:** Depend on escrow release.
- **Companies:** Require reliable bulk transaction processing.

**Risk if Wrong:**  
Webhook failures may require manual reconciliation.

---

## ASMP-07: Admin Domain Knowledge

**Assumption:**  
Administrators have sufficient waste management knowledge for KYC verification, fraud detection, and dispute handling.

### User Perspective

- **Collectors:** Depend on fair approval.
- **Recycling Companies:** Depend on proper license verification.
- **Households:** Depend on correct dispute resolution.

**Risk if Wrong:**  
Poor decisions may reduce trust and platform reliability.
# Chapter 3: Requirements

# 3.1 Functional Requirements

Functional requirements define the capabilities and behaviors that the SWEEP platform must provide to satisfy user and business needs.

---

# 3.1.1 FR-01 — Authentication

**Description:**  
Covers user registration, login, password reset, and admin management of subscription plans.

---

# FR-1.1 User Registration (Multi-Role)

## User Story

> "As a new user, I want to register as a Household, Collector, or Recycling Company, so that I can access role-specific features of the platform."

## Details

- A single sign-up form allows users to select their role during registration.
- The registration form captures:
  - Name
  - Phone number
  - Email
  - Password
  - User role

- A verification link is sent through email or SMS after submission.

### Business Rules

- Only one account is allowed per verified phone number.
- Company accounts require a trade license number.
- Collector accounts are automatically flagged for KYC review.

### Validation Rules

- Email must follow a valid email format.
- Phone number must match Bangladesh format (+880).
- Password requirements:
  - Minimum 8 characters.
  - Must contain at least one number.
  - Must contain at least one symbol.

---

## Acceptance Criteria

- Given a new user on the sign-up screen, when valid details with a selected role are submitted, then an unverified account is created and a verification link is sent.

- Given an already registered phone number, when registration is attempted, then registration is blocked with an appropriate message.

- Given an invalid email or weak password, when submitted, then field-level validation errors appear and registration is prevented.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Duplicate phone or email | Registration is blocked with "Account already exists" message. |
| Weak password | Inline password strength guidance is displayed. |
| Network failure during submission | User is prompted to retry. |

---

# FR-1.2 Login (Email / Phone + Password)

## User Story

> "As a registered user, I want to log in with my phone or email and password, so that I can securely access my account."

---

## Details

- Users can log in using either:
  - Email address
  - Phone number

- A "Remember me" option keeps the session active.

- Repeated failed login attempts trigger account lockout.

### Business Rules

- Unverified accounts cannot log in.
- Suspended accounts are blocked and shown a support message.

### Validation Rules

- All login fields are mandatory.
- Leading and trailing whitespace is removed from identifiers.

---

## Acceptance Criteria

- Given valid credentials, when login succeeds, then the user is redirected to their role-based dashboard.

- Given five consecutive failed login attempts, when another attempt is made, then the account is temporarily locked.

- Given an unverified account, when login is attempted, then the user is requested to verify their account first.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Incorrect credentials | Display generic "Invalid credentials" message. |
| Five failed attempts | Apply a 15-minute account lockout. |

---

# FR-1.3 Password Reset

## User Story

> "As a user, I want to reset a forgotten password, so that I can regain access securely."

---

## Details

- Password reset can be requested using:
  - Phone number
  - Email address

- A secure verification link is sent to complete the reset process.

- User creates a new password after verification.

### Business Rules

- Completing password reset invalidates all active sessions.

### Validation Rules

- New password:
  - Must satisfy password strength requirements.
  - Must be different from the previous password.

---

## Acceptance Criteria

- Given a valid password reset request, when the user verifies identity and sets a new password, then:
  - The user can log in with the new password.
  - All previous sessions are revoked.

- Given an expired reset link, when opened, then the user is asked to restart the reset process.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Unknown account | Show neutral message without revealing account existence. |
| Expired reset link | User must request a new reset link. |

---

# FR-1.4 Subscription Management (Admin)

## User Story

> "As an admin, I want to manage subscription plans, so that company billing reflects current offerings."

---

## Details

Admins can:

- Create subscription plans.
- Edit subscription plans.
- Update subscription prices.
- View subscriber status.
- Extend or modify subscriber access.

### Business Rules

- Price changes apply only during the next renewal cycle.
- Existing subscribers are not affected during an active billing cycle.

### Validation Rules

- Subscription price must be greater than or equal to 0.
- Subscription plan names must be unique.

---

## Acceptance Criteria

- Given a price update, when saved, then the updated price applies to future renewals.

- Given a subscription plan currently in use, when deletion is attempted, then the plan is archived instead of permanently deleted.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Deleting active subscription plan | System archives the plan instead of deleting it. |


# 3.1.2 FR-02 — Access Management

**Description:**  
Covers administrator-side user management, fraud detection, pricing controls, and audit logging.

---

# FR-2.1 User Management

## User Story

> "As an admin, I want to manage users, so that I can keep the platform safe and compliant."

---

## Details

Administrators can:

- Search user accounts.
- View user profiles.
- Suspend user accounts.
- Ban user accounts.
- Reinstate user accounts.
- Approve pending KYC submissions.
- View user activity logs.

### Business Rules

- Every administrator action must be recorded in the audit log.
- Banned users cannot log in immediately after the action.
- Suspension and ban actions require a mandatory reason.

### Validation Rules

- A reason must be provided before performing suspend or ban actions.

---

## Acceptance Criteria

- Given a flagged user, when the administrator suspends the user with a valid reason, then:
  - The user cannot log in.
  - The action is recorded in the audit log.

- Given a pending KYC submission, when the administrator approves it, then:
  - The user receives permissions associated with their role.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Attempt to modify protected administrator account | Action is blocked by the system. |
| Suspend or ban without reason | Operation is rejected until a reason is provided. |

---

# FR-2.2 Fraud Detection

## User Story

> "As an admin, I want fraud detection signals, so that I can identify fake listings, weight fraud, and payment abuse."

---

## Details

The system provides fraud detection mechanisms including:

- Weight variance detection.
- Rapid account creation monitoring.
- Chargeback detection.
- Suspicious transaction identification.

Flagged activities are:

- Added to a fraud review queue.
- Automatically reviewed based on configured rules.
- Placed on payment hold when necessary.

### Business Rules

- Flagged transactions automatically hold funds until administrator review.
- Fraud detection thresholds must be configurable.

### Validation Rules

- Fraud detection rules must contain valid threshold values.

---

## Acceptance Criteria

- Given a transaction that violates a fraud rule, when the system detects it, then:
  - The transaction is placed on hold.
  - The transaction is added to the review queue.

- Given an administrator clears a fraud flag, when confirmation is completed, then:
  - The transaction resumes.
  - The decision is recorded in the audit log.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| False positive fraud detection | Administrator can clear the flag and restore the transaction. |
| Incorrect fraud decision | Correction action is stored in audit logs. |

---

# FR-2.3 Pricing Management

## User Story

> "As an admin, I want to manage base rate cards and commission rates, so that platform economics remain updated."

---

## Details

Administrators can:

- Set base prices for waste categories.
- Configure regional pricing.
- Define commission percentages.
- Schedule future pricing changes.

### Business Rules

- Pricing changes are version-controlled based on effective dates.
- Historical transactions maintain the pricing rules applied at transaction time.

### Validation Rules

- Pricing values must remain within allowed limits.
- Effective date conflicts must be prevented.

---

## Acceptance Criteria

- Given a new rate card with a future effective date, when the date arrives, then:
  - New waste listings use the updated pricing.

- Given overlapping effective-date ranges, when saving occurs, then:
  - The system rejects the conflicting pricing configuration.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Overlapping pricing periods | Saving is blocked until the conflict is resolved. |
| Invalid pricing value | System rejects the update. |

---

# FR-2.4 Audit Logs & Reports

## User Story

> "As an admin, I want immutable audit logs and exportable reports, so that the platform remains accountable and compliant."

---

## Details

The system records sensitive activities including:

- User bans.
- User suspensions.
- Payment releases.
- Payout processing.
- Pricing changes.
- Configuration updates.

Administrators can:

- Search logs.
- Filter logs.
- Export reports for compliance purposes.

---

## Business Rules

- Audit logs must be append-only.
- Audit records must be tamper-resistant.
- Every log entry must contain:
  - Actor
  - Action
  - Timestamp
  - Target entity

---

## Validation Rules

- Audit records cannot be modified or deleted after creation.
- Required audit fields must always be present.

---

## Acceptance Criteria

- Given a sensitive administrator action, when it is performed, then:
  - An immutable audit log entry is generated.

- Given a date range or administrator filter, when applied, then:
  - Matching audit records are displayed.
  - Records can be exported.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Audit log creation failure | The related sensitive action is blocked instead of executing without logging. |
| Missing required log information | The log entry is rejected. |

# 3.1.3 FR-03 — Household Management

**Description:**  
Covers household user profile management, waste listings, scheduling, wallet management, earnings tracking, transaction history, and review features.

---

# FR-3.1 Household Profile Management

## User Story

> "As a household user, I want to manage my profile anytime and pin my addresses, so that collectors can reach me accurately."

---

## Details

The household user can:

- Edit username.
- Update profile photo.
- Modify contact number.
- Update home address.
- Pin addresses using Google Maps.

Additional features:

- A household account can store multiple pickup locations.
- Saved locations can be reused for future waste listings.

---

## Acceptance Criteria

- Given a valid address with a map location pin is saved, then:
  - The address becomes immediately available as a selectable pickup location for future listings.

---

# FR-3.2 Create Waste Listing

## User Story

> "As a household user, I want to list recyclable waste with an exact amount and category, so that buyers can purchase it."

---

## Details

The household user can:

- Select waste category.
- Enter waste weight or quantity.
- Set expected selling price.
- Upload waste images.
- Select pickup location.
- Choose available pickup time window.

### Listing Requirements

- Maximum 5 waste images can be attached.
- Pickup location must be selected from saved addresses.

---

## Acceptance Criteria

- Given a valid waste listing with at least one uploaded image, then:
  - The waste listing becomes visible in the marketplace.

---

# FR-3.3 Waste Categorization

## User Story

> "As a household user, I want to categorize my waste correctly, so that it is visible to the appropriate buyers."

---

## Details

The platform provides default waste categories:

- Plastic
- Paper
- Metal
- Glass
- E-waste
- Organic
- Textile
- Mixed waste

Additional features:

- Relevant subcategories are available.
  - Example:
    - PET Plastic
    - HDPE Plastic

- An in-app guide provides examples to help users classify waste correctly.

---

## Acceptance Criteria

- Given that "E-waste" is selected, when the listing is submitted, then:
  - The listing is matched only with recycling companies having valid e-waste handling licenses.

---

# FR-3.4 Schedule Pickup

## User Story

> "As a household user, I want to schedule a pickup time slot, so that a collector arrives when I am available."

---

## Details

The household user can:

- View available pickup time slots.
- Select preferred collection time.
- Confirm pickup scheduling.

After booking:

- Assigned collector information is displayed.
- Collector name and contact details are visible.

### Business Rules

- Rescheduling or cancellation is free only up to 2 hours before the scheduled pickup time.

---

## Acceptance Criteria

- Given both parties confirm the transaction and pickup slot, then:
  - A collector is assigned.
  - Both household and collector receive notifications.

---

# FR-3.5 Household Wallet

## User Story

> "As a household user, I want a wallet to hold my earnings, so that I can track and withdraw money from waste sales."

---

## Details

The wallet provides:

### Balance Types

- **Pending Balance**
  - Money held in escrow until transaction completion.

- **Available Balance**
  - Cleared funds available for withdrawal.

### Wallet Features

- Complete transaction ledger.
- Credit and debit history.
- Withdrawal support through:
  - bKash
  - Nagad
  - Bank account

---

## Acceptance Criteria

- Given a completed waste sale, when delivery confirmation occurs, then:
  - Funds move from pending balance to available balance.

---

# FR-3.6 Earnings Tracking

## User Story

> "As a household user, I want to see my earnings over time, so that I understand how much I earn from recycling."

---

## Details

The system provides:

- Total earnings overview.
- Daily earnings.
- Weekly earnings.
- Monthly earnings.
- Waste category-based earnings analysis.

Export options:

- CSV report.
- PDF report.

---

## Acceptance Criteria

- Given completed transactions, when the user opens the earnings section, then:
  - Total earnings and category-based breakdown are displayed.

---

# FR-3.7 Transaction History

## User Story

> "As a household user, I want a history of all my transactions, so that I can review past sales and receipts."

---

## Details

The transaction history includes:

- Chronological transaction list.
- Transaction status:
  - Pending
  - Completed
  - Cancelled
  - Disputed

Users can:

- Filter transactions by type.
- Filter by status.
- Filter by date range.
- Open detailed receipts.

---

## Acceptance Criteria

- Given previous transactions, when the user opens transaction history, then:
  - Transactions appear in newest-first order with status information.

- Given a selected transaction, then:
  - A complete transaction receipt is displayed.

---

# FR-3.8 Rate & Review Collector/Company

## User Story

> "As a household user, I want to rate and review after completing a transaction, so that service quality is maintained across the platform."

---

## Details

After completing a transaction, the household user can:

- Provide a rating from 1 to 5 stars.
- Add an optional review comment.

### Business Rules

- Only one review is allowed per completed transaction.
- Ratings contribute to the counterparty's overall public rating score.

---

## Acceptance Criteria

- Given a completed transaction, when a rating is submitted, then:
  - The counterparty's average rating score is updated immediately.

# 3.1.4 FR-04 — Collector Management

**Description:**  
Covers collector onboarding, KYC verification, service area management, pickup handling, route optimization, collection tracking, inventory management, and earnings monitoring.

---

# FR-4.1 Collector Registration & KYC

## User Story

> "As a collector, I want to register and submit verification documents, so that I can operate legally on the platform."

---

## Details

Collectors must provide:

- Personal information.
- National ID (NID).
- Profile photo.
- Vehicle information.
- Supporting verification documents.

The registration process includes:

- Submission of application to administrators.
- Administrator review.
- Verification status tracking.

### Verification Status

Collectors can view:

- Pending
- Approved
- Rejected

The collector receives notifications whenever the verification status changes.

---

## Acceptance Criteria

- The collector shall submit all mandatory registration information and required verification documents.

- The administrator shall approve or reject the application, and the collector shall receive a status notification.

- Only approved collectors shall be able to accept pickup requests.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Missing mandatory information | Registration submission is rejected. |
| Duplicate account or National ID | Registration is blocked. |
| KYC rejection | Collector receives rejection reason and can resubmit. |

---

# FR-4.2 Area / Zone Assignment

## User Story

> "As a collector, I want to define the areas I serve, so that I only receive relevant pickup requests."

---

## Details

Collectors can:

- Select service zones.
- Update operational coverage areas.
- Define daily collection capacity.

The system uses assigned zones to match collectors with suitable household pickup requests.

---

## Acceptance Criteria

- Collectors shall be able to select one or more service zones.

- Collectors shall be able to edit service areas at any time.

- Pickup requests shall only be generated from assigned zones.

- Updated zone information shall become effective immediately.

---

# FR-4.3 Pickup Management

## User Story

> "As a collector, I want to manage pickup requests, so that I can efficiently organize my collection schedule."

---

## Details

Collectors can:

- View incoming pickup requests.
- Accept pickup requests.
- Decline pickup requests.
- Reschedule eligible pickup requests.

The system maintains:

- Daily pickup schedule.
- Accepted collection tasks.
- Pickup status information.

---

## Acceptance Criteria

- Collectors shall be able to accept or decline pickup requests.

- Accepted requests shall automatically appear in the collector's schedule.

- Households shall receive notifications after collector decisions.

---

# FR-4.4 Route Optimization

## User Story

> "As a collector, I want an optimized collection route, so that I can reduce travel time and fuel consumption."

---

## Details

The system provides:

- Optimized routes for accepted pickups.
- Automatic route updates when:
  - New pickups are added.
  - Existing pickups are cancelled.

Route optimization considers:

- Pickup locations.
- Travel distance.
- Collection sequence.

---

## Acceptance Criteria

- Optimized routes shall be generated automatically.

- Routes shall update after schedule modifications.

- The generated route should minimize travel distance where possible.

---

# FR-4.5 Collection Tracking

## User Story

> "As a collector, I want to update pickup status, so that households receive real-time progress updates."

---

## Details

Collectors can:

- Update pickup status.
- Record actual collected waste weight.
- Upload proof-of-collection photos.

The system provides real-time updates to households.

---

## Acceptance Criteria

- Collected waste weight shall be recorded.

- Proof-of-collection photos shall be uploaded.

- Households shall receive pickup status notifications.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Weight not entered | Collection cannot be marked as completed. |
| Collected weight differs significantly from listing | Pickup is automatically flagged for review. |

---

# FR-4.6 Aggregated Inventory Management

## User Story

> "As a collector, I want to combine collected waste into inventory lots, so that I can sell them in bulk."

---

## Details

Collectors can:

- Combine collected waste based on category.
- Generate inventory lots.
- Calculate total available weight.
- Publish bulk waste listings for recycling companies.

### Inventory Rules

- Waste items are grouped according to category.
- Total weight is automatically calculated.
- Bulk inventory becomes available in the marketplace after publishing.

---

## Acceptance Criteria

- Waste shall be grouped by category.

- Total inventory weight shall be calculated.

- Bulk waste listings shall be published for recycling companies.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Mixed waste categories | Different categories cannot be combined into one inventory lot. |
| Empty inventory lot | Publishing is prevented. |

---

# FR-4.7 Collector Earnings Dashboard

## User Story

> "As a collector, I want an earnings dashboard, so that I can monitor my income and payout history."

---

## Details

The earnings dashboard displays:

- Total revenue.
- Platform commissions.
- Net earnings.
- Payout history.

Collectors can filter earnings based on:

- Date range.
- Collection period.
- Operational zone.

---

## Acceptance Criteria

- Revenue and commission details shall be displayed.

- Collectors shall be able to filter earnings by selected periods.

- Net earnings shall be calculated automatically.

# 3.1.5 FR-05 — Recycling Company Management

**Description:**  
Covers subscription access, demand posting, marketplace browsing, bidding, purchase orders, recurring inventory management, and reporting features for recycling companies.

---

# FR-5.1 Subscription Management

## User Story

> "As a recycling company, I want to subscribe to a plan, so that I can access the marketplace and buy materials."

---

## Details

The platform provides subscription plans:

- Basic
- Pro
- Enterprise

Subscription features:

- Plans automatically renew.
- Invoices are generated automatically.
- Companies can manage subscription status.

### Business Rules

- Marketplace access requires an active subscription.
- Failed renewals provide a grace period before access restriction.

---

## Acceptance Criteria

- Given a company selects a subscription plan and completes successful payment, then:
  - Marketplace access is unlocked.

- Given a failed renewal after the grace period, then:
  - Marketplace access is restricted.
  - The company receives a renewal prompt.

---

# FR-5.2 Post Waste Demand

## User Story

> "As a recycling company, I want to post my material demand, so that households and collectors can fulfill it."

---

## Details

A demand post contains:

- Waste category.
- Required quantity.
- Target price.
- Location radius.
- Validity period.

### Business Rules

- Demand posts are matched with available waste listings through the matching engine.

---

## Acceptance Criteria

- Given an active demand post with matching listings, then:
  - Suppliers receive notifications.

- Given an expired demand post, then:
  - It becomes archived and inactive.

---

# FR-5.3 Marketplace Access / Browse Listings

## User Story

> "As a recycling company, I want to browse available waste listings, so that I can find and purchase suitable materials."

---

## Details

Companies can:

- Browse waste listings.
- View listings in:
  - Grid layout.
  - List layout.

Listings can be sorted by:

- Price.
- Quantity.
- Distance.
- Seller rating.

### Business Rules

- Only companies with active subscriptions can view complete listing details.
- Unlicensed companies cannot access restricted categories such as e-waste.

---

## Acceptance Criteria

- Given an active subscription, when browsing the marketplace, then:
  - Full waste listing details are displayed.

- Given a company without required licensing, when browsing e-waste listings, then:
  - Those listings remain hidden.

---

# FR-5.4 Bid Management

## User Story

> "As a recycling company, I want to place and manage bids on listings, so that I can compete to purchase materials."

---

## Details

Companies can:

- Place bids.
- Edit bids.
- Withdraw bids.

Bid status includes:

- Leading.
- Outbid.
- Won.
- Lost.

Additional feature:

- Companies can configure automatic bidding up to a maximum amount.

---

## Acceptance Criteria

- Given an active listing, when a valid bid is submitted, then:
  - The bid is registered.
  - Current bid status is displayed.

- Given another buyer places a higher bid, then:
  - The company receives an outbid notification.

---

# FR-5.5 Create Purchase Order

## User Story

> "As a recycling company, I want to issue a purchase order on a won or accepted deal, so that the transaction and logistics can begin."

---

## Details

A purchase order contains:

- Transaction terms.
- Quantity.
- Price details.

Creating a purchase order:

- Generates the order.
- Locks the waste listing.
- Initiates escrow payment hold.

### Business Rules

- Payment remains in escrow until delivery confirmation.
- Locked listings cannot be purchased by another buyer.

---

## Acceptance Criteria

- Given an accepted deal, when a purchase order is created, then:

  - Escrow holds the payment.
  - Logistics scheduling begins.

- Given insufficient escrow funds, when creating a purchase order, then:

  - Order creation is blocked.
  - User receives a top-up request.

---

# FR-5.6 Inventory Requests

## User Story

> "As a recycling company, I want to request recurring inventory, so that I maintain a steady supply of materials."

---

## Details

Companies can create recurring inventory requests based on:

- Waste category.
- Supply frequency.
- Preferred suppliers.

Recurring requests can be:

- Paused.
- Resumed.

---

## Acceptance Criteria

- Given an active recurring inventory request, when a cycle starts, then:
  - Matching supply is automatically sourced.

- Given a paused request, when the cycle begins, then:
  - No sourcing activity occurs.

---

# FR-5.7 Company Reporting Dashboard

## User Story

> "As a recycling company, I want reports on purchases and supply, so that I can plan procurement and meet targets."

---

## Details

The reporting dashboard provides:

- Purchase volume analysis.
- Spending analysis.
- Supplier distribution.
- Environmental impact reports.

Export options are available for generated reports.

---

## Acceptance Criteria

- Given purchase history, when the dashboard loads, then:

  - Purchase volume is displayed.
  - Spending information is displayed.
  - Supplier mix is visualized.

- Given a selected date range, when exporting, then:

  - A report file is generated.

# 3.1.6 FR-06 — Marketplace & Logistics

**Description:**  
Covers waste listing discovery, search, pricing, bidding, matching, scheduling, route planning, delivery tracking, and handover verification processes.

---

# FR-6.1 Waste Listings Feed

## User Story

> "As a buyer, I want a unified feed of available listings, so that I can discover materials to purchase."

---

## Details

The marketplace provides:

- Paginated waste listing feed.
- Active listing information.
- Real-time availability updates.

Each listing displays:

- Waste category.
- Quantity.
- Price.
- Availability status.

### Business Rules

- Sold listings are excluded from the default feed.
- Expired listings are automatically removed from active view.

---

## Acceptance Criteria

- The system shall display a paginated feed of active listings with required information.

- Sold or expired listings shall not appear in the default marketplace feed.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Listing becomes unavailable while viewing | Display "No longer available" message. |
| No listings available | Display an empty feed state. |

---

# FR-6.2 Search & Filtering

## User Story

> "As a buyer, I want to search and filter listings, so that I can quickly find exactly what I need."

---

## Details

Users can search listings using:

- Keywords.

Listings can be filtered by:

- Waste category.
- Quantity.
- Price range.
- Distance.
- Seller rating.

### Business Rules

- Multiple filters are combined using AND logic.
- Users can save filter presets for future searches.

---

## Acceptance Criteria

- Multiple filters shall work together using AND logic.

- Only matching listings shall be displayed.

- Buyers shall be able to save and reuse filter presets.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Minimum filter value is greater than maximum value | Display validation error. |
| No matching listings found | Show empty state with suggestions. |

---

# FR-6.3 Dynamic Pricing Engine

## User Story

> "As the platform, I want to suggest prices based on market data, so that listings are competitively and fairly priced."

---

## Details

The pricing engine generates suggested prices based on:

- Waste category.
- Region.
- Supply and demand information.

Features:

- Suggested price range for new listings.
- Seller can override suggested price.
- Admin-defined base prices are used when market data is insufficient.

---

## Acceptance Criteria

- Suggested price range shall appear after selecting category and region.

- A warning shall appear when the seller sets a significantly higher price than the recommended range.

---

# FR-6.4 Bidding & Auctions

## User Story

> "As a seller, I want to auction listings to the highest bidder, so that I can maximize value on high-demand materials."

---

## Details

Sellers can:

- Create timed auctions.
- Configure minimum bid increments.
- Set optional reserve prices.

Auction features:

- Live bid updates.
- Automatic closing at scheduled time.
- Highest valid bid selection.

---

## Acceptance Criteria

- Auction shall automatically close at the scheduled ending time.

- Highest valid bidder shall receive the listing.

- Bidders shall receive live bid updates.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Highest bid is below reserve price | Auction ends without selling. |
| Two bidders place identical bids | Earlier bid wins. |

---

# FR-6.5 Matching Engine

## User Story

> "As the platform, I want to match supply listings to company demands, so that deals form efficiently."

---

## Details

The matching engine compares:

- Waste category.
- Required quantity.
- Price compatibility.
- Location distance.

Matches are ranked using:

- Compatibility score.
- Supplier verification status.
- Seller rating.

### Business Rules

- E-waste demands can only match licensed suppliers.

---

## Acceptance Criteria

- Matches shall be ranked based on compatibility score.

- Both parties shall receive notifications after successful matching.

- E-waste matching shall only include licensed suppliers.

---

# FR-6.6 Pickup Scheduling Coordination

## User Story

> "As the platform, I want to coordinate pickup scheduling across parties, so that collections and deliveries happen on time."

---

## Details

The platform synchronizes:

- Household availability.
- Collector schedule.
- Logistics calendar.

A pickup slot includes:

- Date.
- Time.
- Assigned collector.
- Delivery information.

### Business Rules

- A pickup slot becomes final only after confirmation from all involved parties.
- Double booking is prevented.

---

## Acceptance Criteria

- Pickup slots shall be locked only after confirmation from all parties.

- The system shall prevent assigning the same driver or vehicle to multiple tasks.

---

# FR-6.7 Route Planning

## User Story

> "As a logistics coordinator, I want planned delivery routes, so that drivers complete runs efficiently."

---

## Details

The system generates multi-stop routes considering:

- Vehicle capacity.
- Delivery time windows.
- Pickup and delivery locations.

### Business Rules

- Over-capacity loads are automatically divided into multiple delivery runs.

---

## Acceptance Criteria

- Routes shall optimize stop sequences based on capacity and time constraints.

- Over-capacity deliveries shall automatically be split.

---

# FR-6.8 Driver Assignment

## User Story

> "As a logistics coordinator, I want to assign drivers to runs, so that every pickup and delivery has an owner."

---

## Details

Drivers are assigned based on:

- Availability.
- Distance from task location.
- Verification status.

The system supports automatic reassignment if a driver fails to appear.

---

## Acceptance Criteria

- Available verified drivers shall be assigned to unassigned runs.

- Runs shall automatically be reassigned when a no-show is detected.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| No available driver found | Task is escalated to logistics coordinator. |

---

# FR-6.9 Delivery Tracking

## User Story

> "As a buyer or seller, I want to track delivery status live, so that I know where my materials are."

---

## Details

The tracking system provides:

- Live delivery status.
- Estimated arrival time (ETA).
- Map-based location tracking.

### Business Rules

- Location sharing is enabled only during active delivery.

---

## Acceptance Criteria

- Current delivery status and ETA shall be displayed during active delivery.

- Complete delivery status history shall be available after completion.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| GPS unavailable | System provides status-only tracking. |

---

# FR-6.10 QR Verification at Handover

## User Story

> "As the platform, I want QR-based verification at handover, so that the right goods reach the right party and escrow releases correctly."

---

## Details

For every purchase order or pickup:

- Unique QR code is generated.
- Recipient scans QR code during handover.
- Timestamp and location are recorded.

Successful verification:

- Confirms transfer.
- Releases escrow funds.

### Business Rules

- Each QR code can be used only once.

---

## Acceptance Criteria

- A unique QR code shall be generated for every purchase order or pickup.

- Successful QR verification shall:
  - Release escrow funds.
  - Record timestamp.
  - Record location.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Invalid, expired, or already used QR code | Verification is blocked. |
| QR does not match purchase order | Transfer is blocked and dispute is created. |

# 3.1.7 FR-07 — Platform Operations

**Description:**  
Covers platform wallet management, commission calculation, refund processing, mobile banking integration, notifications, and environmental impact reporting.

---

# FR-7.1 Wallet System

## User Story

> "As a user, I want a wallet account to be automatically created after registration, so that I can receive and manage earnings and transactions."

---

## Details

The platform automatically creates a digital wallet for every successfully registered user.

Wallet features:

- Unique wallet ID generation.
- Balance management.
- Transaction tracking.
- Earnings and payment storage.

### Initial Wallet State

- Initial balance: 0.

---

## Acceptance Criteria

- The wallet shall be automatically created after successful registration.

- Each wallet shall have:
  - A unique wallet ID.
  - Zero initial balance.

- Users shall receive a wallet creation confirmation notification.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Registration fails | Wallet creation shall not occur. |
| Wallet generation failure | Error shall be logged and administrator shall be notified. |

---

# FR-7.2 Commission Calculation

## User Story

> "As an administrator, I want commissions to be automatically calculated, so that transaction processing becomes automated."

---

## Details

The platform automatically calculates commissions based on predefined business rules.

Commission system includes:

- Category-based commission rates.
- Transaction-based commission rules.
- Automatic deduction during transactions.

Commission details are displayed in:

- Transaction summaries.
- Payment records.

---

## Acceptance Criteria

- Commission shall be calculated automatically.

- Commission rates may vary depending on user category and transaction type.

- Commission deductions shall be visible in transaction summaries.

---

# FR-7.3 Refund Management

## User Story

> "As a user, I want to request a refund for disputed transactions, so that incorrect payments can be corrected."

---

## Details

Users can submit refund requests containing:

- Transaction information.
- Refund reason.
- Supporting details.

The system manages:

- Refund request submission.
- Refund review process.
- Refund status tracking.

---

## Acceptance Criteria

- Users shall provide a valid refund reason.

- Refund requests shall be stored in the system.

- Users shall receive updates regarding refund status.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Refund requested for completed and expired transaction | Request shall be rejected. |
| Duplicate refund request | Duplicate request shall not be accepted. |

---

# FR-7.4 Mobile Banking Integration

## User Story

> "As a user, I want mobile banking support, so that payments can be completed conveniently."

---

## Details

The platform integrates with digital payment services including:

- bKash.
- Nagad.
- Rocket.
- Bank transfer services.

Payment features:

- Payment initiation.
- Transaction verification.
- Payment status updates.
- Confirmation messages.

---

## Acceptance Criteria

- Users shall be able to select available payment methods.

- Payment status shall update according to transaction progress.

- Successful transactions shall generate confirmation messages.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Payment gateway timeout | Transaction status becomes pending. |
| Duplicate payment request | Duplicate transaction attempt is blocked. |

---

# FR-7.5 Push and In-App Notifications

## User Story

> "As a user, I want to receive real-time notifications, so that I get updates immediately."

---

## Details

The notification system provides:

- Push notifications.
- In-app notifications.
- Notification history.

Users receive updates for:

- Pickup status.
- Payment status.
- Order updates.
- Verification results.
- Platform announcements.

---

## Acceptance Criteria

- Notifications shall be delivered in real time.

- Notifications shall remain available in notification history.

- Users shall be able to customize notification preferences.

---

# FR-7.6 Environmental Impact Reports

## User Story

> "As a user, I want environmental impact reports, so that I understand my sustainability contribution."

---

## Details

The platform calculates environmental impact using waste transaction data.

Reports include:

- Carbon reduction estimation.
- Waste diversion statistics.
- Recycling contribution metrics.

Users can download generated reports.

---

## Acceptance Criteria

- Carbon reduction values shall be calculated automatically.

- Waste diversion metrics shall be displayed.

- Reports shall support downloading.

---

## Failure Cases & Edge Cases

| Case | Expected Behavior |
|------|------------------|
| Missing waste data | Report generation shall be prevented. |
| Empty dataset | Display "No data available" message. |

# 3.2 Non Functional Requirements

Non-functional requirements define the quality attributes, performance expectations, security standards, scalability limits, and operational constraints of the SWEEP platform.

---

# 3.2.1 Performance Requirements

## NFR-1: Response Time

The system shall respond to standard user requests within:

- **2 seconds** under normal operating conditions.
- **5 seconds** during peak usage periods.

---

## NFR-2: Concurrent Users

The system shall support:

- Minimum **5,000 concurrent active users**.

The system shall maintain acceptable performance without significant degradation.

---

## NFR-3: Database Query Performance

The system shall process:

| Query Type | Maximum Response Time |
|------------|----------------------|
| Standard database queries | 1 second |
| Complex analytical queries | 3 seconds |

---

## NFR-4: Transaction Processing Time

The system shall complete:

- Payment transactions.
- Wallet transactions.

Within:

- **3–5 seconds**.

---

## NFR-5: Notification Delivery Performance

The system shall deliver:

| Notification Type | Maximum Delivery Time |
|------------------|----------------------|
| Push Notification | 5 seconds |
| SMS / Email Notification | 30 seconds |

---

## NFR-6: Waste Image Processing Time

The system shall classify uploaded waste images and provide results within:

- **3–7 seconds**.

---

# 3.2.2 Reliability Requirements

## NFR-7: System Availability

The system shall maintain:

- Minimum **99.5% availability** during operational hours.

Scheduled maintenance periods are excluded.

---

## NFR-8: Failure Recovery

The system shall recover from unexpected failures within:

- **10 minutes**.

---

## NFR-9: Data Backup

The system shall automatically perform:

| Backup Type | Frequency |
|------------|-----------|
| Incremental Backup | Every 6 hours |
| Full Backup | Every 24 hours |

---

## NFR-10: Data Recovery

After a critical failure:

- System functionality shall be restored.
- Data shall be recovered.

Maximum recovery time:

- **30 minutes**.

---

# 3.2.3 Security Requirements

## NFR-11: Authentication Security

The system shall require user authentication before accessing protected resources.

---

## NFR-12: Password Security

Passwords shall be stored using secure hashing algorithms.

Password requirements:

- Minimum 8 characters.
- At least one uppercase letter.
- At least one lowercase letter.
- At least one numeric value.
- At least one special character.

---

## NFR-13: Payment Security

The system shall encrypt:

- Payment information.
- Financial transaction data.

Encryption standard:

- **256-bit encryption**.

---

## NFR-14: Session Management

User sessions shall automatically expire after:

- **30 minutes of inactivity**.

---

## NFR-15: Login Attempt Restriction

The system shall:

- Lock accounts after 5 consecutive failed login attempts.
- Apply a temporary lock duration of 15 minutes.

---

## NFR-16: Audit Logging

The system shall retain:

- User activity logs.
- Transaction logs.

Minimum retention period:

- **12 months**.

---

# 3.2.4 Scalability Requirements

## NFR-17: User Scalability

The system architecture shall support scaling from:

- 5,000 users

to:

- 100,000+ users

without major redesign.

---

## NFR-18: Database Scalability

The database shall support:

- At least 1 million user records.
- At least 1 million transaction records.

---

## NFR-19: Modular Expansion

The system shall support future modules including:

- Smart waste bins.
- AI-based recommendations.
- IoT integration.
- Advanced analytics.

Future expansion shall not require major architectural changes.

---

# 3.2.5 Availability Requirements

## NFR-20: Service Availability

The system shall remain accessible:

- 24 hours per day.
- 7 days per week.

---

## NFR-21: Maintenance Notification

Users shall receive scheduled maintenance notifications:

- At least 24 hours before downtime.

---

## NFR-22: Maximum Downtime

Scheduled downtime shall not exceed:

- **4 hours per month**.

---

# 3.2.6 Usability Requirements

## NFR-23: Interface Simplicity

The system shall provide:

- User-friendly interfaces.
- Easy interaction for users with basic computer knowledge.

---

## NFR-24: Navigation Efficiency

Users shall complete major operations within:

- **3–5 interactions**.

Examples:

- Creating waste listings.
- Processing payments.

---

## NFR-25: Error Message Clarity

The system shall provide:

- Understandable error messages.
- Suggested corrective actions.

---

## NFR-26: Learning Time

New users shall understand core system operations within:

- **10–15 minutes**.

---

# 3.2.7 Compatibility Requirements

## NFR-27: Browser Compatibility

The system shall support latest versions of:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.
- Safari.

---

## NFR-28: Device Compatibility

The system shall support:

- Desktop computers.
- Tablets.
- Smartphones.

---

## NFR-29: Operating System Compatibility

The system shall support:

- Windows.
- Linux.
- Android.
- iOS.

---

# 3.2.8 Maintainability Requirements

## NFR-30: Modular Design

The system shall follow:

- Modular architecture principles.

This ensures easier:

- Maintenance.
- Testing.
- Future development.

---

## NFR-31: Code Documentation

At least:

- **90% of critical modules**

shall contain:

- Proper documentation.
- Code comments.

---

## NFR-32: Error Monitoring

The system shall:

- Automatically detect errors.
- Log system failures.
- Report critical issues.

---

## NFR-33: Software Updates

System updates shall:

- Preserve existing user data.
- Maintain active user accounts.

---

# 3.2.9 Data Integrity Requirements

## NFR-34: Data Consistency

The system shall maintain consistency across:

- User information.
- Transaction records.
- Financial data.

---

## NFR-35: Data Validation

The system shall validate all input data before storage.

---

## NFR-36: Duplicate Prevention

The system shall prevent:

- Duplicate transaction records.
- Duplicate account registration.

---

# 3.2.10 Legal and Compliance Requirements

## NFR-37: Data Privacy Compliance

The system shall maintain:

- Confidentiality.
- Privacy.
- Secure handling of user information.

according to applicable regulations.

---

## NFR-38: Transaction Transparency

The system shall provide:

- Complete transaction history.
- Financial activity records.

for users and administrators.

---

## NFR-39: User Consent

The system shall obtain user consent before:

- Collecting personal information.
- Processing user data.

---

# 3.2.11 Environmental Requirements

## NFR-40: Carbon Calculation Accuracy

Environmental impact calculations shall maintain:

- Minimum estimated accuracy of **90%**.

---

## NFR-41: Report Generation Time

Environmental and carbon reports shall be generated within:

- **5 seconds**.

---

## NFR-42: Analytics Refresh Rate

Analytical dashboards shall refresh data every:

- **5 minutes**.
