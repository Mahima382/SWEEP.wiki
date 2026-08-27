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
# Chapter 3: Requirements

## 3.1 Functional Requirements

---

# 3.1.1: FR-01 — Registration

**Covers:** Multi-role account creation for Household users, Local Collectors, Global Collectors, and Recycling Companies.

---

## FR-1.1 Household Registration

### User Story

> As a new household user, I want to register an account with my personal and address details, so that I can request waste pickups and sell recyclable materials.

### Details

- Required fields:
  - Full name
  - Phone number
  - Email address
  - NID number
  - Home address with map pin for pickup location
  - Password
- A verification link is sent to the registered email upon successful submission.
- **Business rule:** One account per verified NID number and per verified phone number.
- **Business rule:** If an NID or email belongs to a previously suspended or banned account, registration is permanently blocked for that NID and email.
- **Validation:**
  - Email must be in a valid format.
  - Phone must match Bangladesh format (`+880`).
  - Password must contain at least 8 characters, 1 number, and 1 symbol.
  - NID must contain 10 or 17 digits.
- The pickup address is pinned on a map and saved as the default pickup location.

### Acceptance Criteria

- Given a new user submits valid details, then an unverified account is created and a verification link is sent.
- Given a phone or NID is already registered, then registration is blocked with a clear message.
- Given a suspended NID or email, then registration is permanently blocked.
- Given an invalid email or weak password, then field-level errors are shown and submission is prevented.

### Failure Cases & Edge Cases

- Duplicate NID or phone: blocked with **"Account already exists"** message.
- Suspended NID or email: blocked with **"This identity is not eligible for registration"** message.
- Network failure during submission: user is prompted to retry.
- Map pin outside service coverage area: a warning is shown that no collectors are currently available in that area.

---

## FR-1.2 Local Collector Registration

### User Story

> As a new local collector, I want to register with my identity and vehicle documents, so that I can accept household waste pickup requests in my area.

### Details

- Required fields:
  - Full name
  - Phone number
  - Email
  - NID number
  - Service area/zone selection
  - Password
- Optional but recommended: profile photo.
- Local collectors collect waste directly from households, categorize it, and hold it until a global collector picks it up.
- Account status is set to **Pending KYC** after submission.
- The collector cannot accept pickups until admin approval.
- **Business rule:** NID and email must not belong to any previously suspended or banned account.
- **Validation:** Same rules as household registration.

### Acceptance Criteria

- Given valid details are submitted, then a Pending KYC account is created and the collector is notified to await approval.
- Given a duplicate NID or suspended identity, then registration is blocked.
- Given admin approves the KYC, then the collector gains access to the pickup request system.
- Given admin rejects the KYC, then the collector is notified with a reason and may resubmit.

### Failure Cases & Edge Cases

- Blurry or unreadable document: admin rejects with reason; resubmission is allowed.
- Collector tries to accept pickups before KYC approval: action is blocked with a **"Pending Approval"** message.

---

## FR-1.3 Global Collector Registration

### User Story

> As a new global collector (truck driver), I want to register with my driving licence and vehicle details, so that I can collect bulk waste from local collectors and deliver it to recycling companies.

### Details

- Required fields:
  - Full name
  - Phone number
  - Email
  - NID number
  - Driving licence number
  - Vehicle registration number
  - Vehicle type
  - Vehicle capacity (kg)
  - Service regions
  - Password
- Global collectors pick up large, aggregated bulk lots from local collectors and transport them to recycling companies.
- Account status is **Pending KYC** until admin approval.
- **Business rule:** NID, driving licence, and email must not belong to any previously suspended or banned account.
- **Validation:**
  - Driving licence format is validated.
  - Vehicle capacity must be a positive number.

### Acceptance Criteria

- Given valid details, then a Pending KYC account is created.
- Given admin approves, then the global collector can view and accept bulk lot pickup requests from local collectors.
- Given admin rejects, then the global collector is notified with a reason and may resubmit corrected documents.

### Failure Cases & Edge Cases

- Duplicate driving licence: registration is blocked.
- Vehicle capacity entered as zero or negative: validation error is shown.

---

## FR-1.4 Recycling Company Registration

### User Story

> As a recycling company representative, I want to register a company account, so that I can subscribe to a plan, browse waste lots, and place purchase orders.

### Details

- Required fields:
  - Company name
  - Trade licence number
  - Contact person name
  - Phone number
  - Email
  - Company address
  - Waste categories handled (e.g., Plastic, Metal, E-waste)
  - Password
- Company account is **Pending KYC** until admin verifies the trade licence.
- After KYC approval, the company must purchase a subscription plan before accessing the marketplace newsfeed and placing orders.
- **Business rule:** Trade licence number and email must be unique and must not belong to a suspended entity.

### Acceptance Criteria

- Given valid registration details, then a Pending KYC account is created.
- Given admin approves the trade licence, then the company is prompted to select a subscription plan.
- Given the subscription is purchased, then the company gains access to the newsfeed and dashboard.
- Given a duplicate trade licence, then registration is blocked.

### Failure Cases & Edge Cases

- Company tries to access the marketplace before subscribing: redirected to the subscription selection screen.
- Trade licence expired: admin may flag for follow-up but registration proceeds; access is reviewed periodically.

---

# 3.1.2: FR-02 — Login

**Covers:** Secure authentication for all user roles.

### User Story

> As a registered user, I want to log in with my phone number or email and password, so that I can securely access my role-specific dashboard.

### Details

- Login identifier: phone number or email address.
- Upon successful login, the system routes the user to their role-specific dashboard:
  - Household
  - Local Collector
  - Global Collector
  - Company
- **Remember me** option keeps the session active for 30 days.
- **Business rule:** Unverified accounts cannot log in; a prompt to verify is shown.
- **Business rule:** Suspended or banned accounts are blocked at login with a support contact message.
- **Security rule:** After 5 consecutive failed login attempts, the account is temporarily locked for 15 minutes.
- All sessions are invalidated on password reset or account suspension.

### Acceptance Criteria

- Given valid credentials, then the user is routed to their role-based dashboard.
- Given 5 consecutive failed attempts, then the account is temporarily locked for 15 minutes.
- Given an unverified account, then the user is prompted to complete email verification.
- Given a suspended account, then login is blocked and a support message is shown.

### Failure Cases & Edge Cases

- Wrong credentials: a generic **"Invalid credentials"** message is shown.
- Account locked: countdown timer is shown; user may request an unlock email.
- Pending KYC collector tries to log in: login succeeds but access to pickup functions is restricted until KYC is approved.

---

# 3.1.3: FR-03 — Household Waste Listing

**Covers:** Waste categorization, listing creation, photo upload, and pickup scheduling by household users.

### User Story

> As a household user, I want to create a waste listing with category, weight, photos, and a preferred pickup time, so that a local collector can come and collect it.

### Details

- Waste categories:
  - Plastic
  - Paper
  - Metal
  - Glass
  - E-waste
  - Organic
  - Textile
  - Mixed
- Sub-categories are available where relevant (e.g., PET vs. HDPE for plastic).
- Household enters estimated weight or quantity and expected price per kg.
- The system displays a suggested price range based on the selected category and region.
- Up to 5 photos can be attached.
- Maximum photo size: 5 MB each.
- Supported formats:
  - JPEG
  - PNG
  - WebP
- Pickup location defaults to the saved home address.
- Household may select an alternate saved address.
- Household selects an available pickup date and time window.
- Once submitted, the listing enters the system and a nearby local collector receives a notification.
- Listing status:
  - Pending
  - Accepted
  - Collected
  - Cancelled
- Cancellation is free up to 2 hours before the scheduled pickup time.
- Late cancellations are flagged.
- **Business rule:** At least one photo and one category are required.
- **Business rule:** Price set far above the suggested range triggers a soft warning but does not block submission.

### Acceptance Criteria

- Given valid listing details and at least one photo, then the listing is created and a nearby local collector is notified.
- Given a missing photo or category, then submission is blocked with field-level errors.
- Given a household cancels within the free window, then the listing is cancelled without penalty.
- Given a household cancels after the free window, then a late-cancel flag is recorded on the account.
- Given a collector accepts the listing, then the household receives a confirmation notification with the collector's details.

### Failure Cases & Edge Cases

- Oversized photo: the system attempts compression; if still too large, the file is rejected with guidance.
- No local collector available in the area: the household is notified and the listing remains open for 24 hours before auto-expiry.
- Household submits duplicate listing for the same address and same day: a confirmation prompt is shown before submission.
- E-waste category selected: listing is routed only to collectors certified for e-waste handling.

---

# 3.1.4: FR-04 — Household Wallet

**Covers:** The household user's digital wallet, earnings tracking, transaction history, and withdrawal to mobile banking.

### User Story

> As a household user, I want a digital wallet that shows my earnings from waste sales, so that I can track my income and withdraw money to my mobile banking account.

### Details

- Every household account has an automatically created digital wallet with an initial balance of zero.
- Wallet balance is shown in two states:
  - Pending — funds awaiting confirmation
  - Available — cleared funds ready for withdrawal
- Funds move from Pending to Available once the collector confirms pickup completion.
- A full ledger view shows every credit and debit with:
  - Date
  - Transaction ID
  - Counterparty
- Earnings are shown by:
  - Day
  - Week
  - Month
  - Waste category
- Earnings reports can be exported as CSV or PDF.
- Withdrawals are supported to:
  - bKash
  - Nagad
  - Registered bank accounts
- A minimum withdrawal threshold applies.
- Withdrawals below the threshold are blocked.
- A verified payout account must be linked before withdrawal.
- The household can rate and review the local collector after each completed transaction:
  - 1–5 stars
  - Optional comment
- One review is permitted per completed transaction.

### Acceptance Criteria

- Given a completed pickup, then funds move from Pending to Available in the wallet.
- Given an available balance above the minimum threshold, then a withdrawal is initiated successfully.
- Given no payout account is linked, then withdrawal is blocked and the user is prompted to add one.
- Given a completed transaction, then the household can submit a rating and it updates the collector's average score.

### Failure Cases & Edge Cases

- Withdrawal below minimum threshold: blocked with threshold amount shown.
- Gateway failure during withdrawal: funds are not deducted; user is notified and prompted to retry.
- Duplicate withdrawal request: second request is blocked; idempotency is enforced.
- Household tries to review the same transaction twice: second review is blocked.

---

# 3.1.5: FR-05 — Collector's Pickup Management

**Covers:** Local collector zone assignment, pickup request handling, collection verification, and bulk lot aggregation for global collector handover.

### User Story

> As a local collector, I want to manage incoming pickup requests from households in my area, record collected waste, and prepare aggregated bulk lots for global collectors to pick up.

### Details

- After KYC approval, the local collector defines service zones/wards on a map and sets a daily pickup capacity.
- The local collector receives real-time notifications when a household in their zone submits a pickup request.
- The collector can:
  - Accept
  - Decline
- Declined requests require a reason.
- Accepted requests appear in the collector's daily schedule.
- During or after pickup, the collector:
  - Records actual collected weight.
  - Uploads proof photos.
  - Updates pickup status.
- Pickup status flow:

  `En Route → Arrived → Collected → Completed`

- **Business rule:** Actual weight must be entered before a pickup can be marked Completed.
- **Business rule:** Significant weight differences are flagged for review.
- The local collector aggregates completed pickups by waste category into bulk lots.
- A bulk lot shows total weight per category.
- A bulk lot can be marked **Ready for Global Collector**.
- Collector dashboard shows:
  - Category
  - Weight
  - Status
- Waste status:
  - Held
  - Ready for pickup by global collector
- The local collector cannot accept new requests beyond their daily capacity.

### Acceptance Criteria

- Given an incoming request, then the collector receives a notification and can accept or decline.
- Given the collector accepts, then the household is notified and the slot is confirmed.
- Given the collector marks a pickup Completed with weight and photo, then the household's payment moves to Available.
- Given a weight variance beyond tolerance, then the pickup is flagged for admin review.
- Given pickups are aggregated into a bulk lot, then the lot appears in the collector's waste dashboard as Ready for Global Collector.

### Failure Cases & Edge Cases

- Collector tries to accept beyond daily capacity: blocked with a capacity-full message.
- Collector goes offline mid-route: pickup status remains unchanged until the collector reconnects and updates it.
- Pickup request expires with no response after 24 hours: request is auto-cancelled and the household is notified.
- Mixed-category bulk lot attempted: system enforces one category per lot.

---

# 3.1.6: FR-06 — Waste Dashboard for Collector

**Covers:** The local collector's dashboard showing held waste inventory, earnings summary, and payout status.

### User Story

> As a local collector, I want a dashboard that shows all the waste I currently hold, my total earnings, and any pending payments, so that I can track my inventory and finances.

### Details

- Dashboard displays all waste currently held by the collector.
- Waste is broken down by:
  - Category
  - Total weight
- Each lot entry shows:
  - Waste category
  - Total weight (kg)
  - Date collected
  - Current status
- Lot statuses:
  - Held
  - Ready for Global Collector
  - Handed Over
- Earnings section shows:
  - Total revenue earned
  - Platform commission deducted
  - Net payout
- Earnings can be filtered by:
  - Day
  - Week
  - Month
  - Waste category
- Dashboard shows payments as:
  - Pending — awaiting global collector confirmation
  - Available — cleared
- Collector can initiate withdrawals from available balance to:
  - bKash
  - Nagad
  - Bank account
- Transaction history ledger shows all past credits and debits.
- Earnings reports can be exported as CSV or PDF.

### Acceptance Criteria

- Given the collector opens the dashboard, then held waste by category and weight is displayed accurately.
- Given a global collector completes a handover, then the relevant lot's status updates to Handed Over and payment moves to Available.
- Given the collector applies a period filter, then earnings figures update accordingly.
- Given available balance is above the minimum threshold, then withdrawal is initiated successfully.

### Failure Cases & Edge Cases

- Dashboard loads with no data: a friendly empty state is shown.
- Withdrawal below minimum threshold: blocked with guidance.
- Global collector handover not yet confirmed: payment remains in Pending state; dashboard reflects this clearly.

## 3.1.7 FR-07 — Subscription Management of Companies

**Covers:** recycling company subscription plan selection, renewal, and access control.

### User Story

> As a recycling company, I want to subscribe to a plan after KYC approval, so that I can access the waste marketplace newsfeed and place purchase orders.

### Details

- After KYC approval, the company is presented with available subscription plans (e.g., Basic, Pro, Enterprise) with features and pricing.
- Payment is made via bKash, Nagad, or bank transfer.
- The subscription is time-bound (monthly or annual); an invoice is generated on each renewal.
- **Business Rule:** Marketplace access (newsfeed and order placement) is gated behind an active subscription.
- **Business Rule:** If a renewal payment fails, a grace period of 3 days is granted; after that, marketplace access is restricted.
- The company can upgrade or downgrade the plan; changes take effect at the next renewal cycle.
- Admins can create, edit, archive, and comp (grant free access to) subscription plans.
- Archiving a plan that currently has active subscribers is blocked; the plan is marked as no-longer-available for new signups instead.

### Acceptance Criteria

- Given KYC approval, then the company is prompted to select a subscription plan before accessing the marketplace.
- Given a successful payment, then marketplace access is unlocked and an invoice is generated.
- Given a failed renewal past the grace period, then marketplace access is restricted and a renew prompt is shown on login.
- Given an admin archives an in-use plan, then it is marked unavailable for new signups but existing subscribers are unaffected.

### Failure Cases & Edge Cases

- Payment gateway timeout: transaction is shown as pending; balance is not deducted; user is prompted to retry.
- Company tries to access marketplace before subscribing: redirected to subscription selection screen.
- Duplicate payment request: second request is blocked; idempotency enforced.


---

## 3.1.8 FR-08 — Company Dashboard

**Covers:** the two primary screens available to subscribed recycling companies: the waste lot newsfeed and the procurement dashboard.

### FR-8.1 Waste Lot Newsfeed

#### User Story

> As a subscribed recycling company, I want to browse a region-based newsfeed of available waste lots held by local collectors, so that I can add lots to my list and place purchase orders.

#### Details

- The newsfeed displays available waste lots from local collectors, filtered by the company's registered service regions.
- Each lot card shows:
  - Waste category
  - Total weight (kg)
  - Collector name and rating
  - Region
  - Asking price per kg
- The company can filter lots by:
  - Category
  - Weight range
  - Price range
  - Region
  - Collector rating
- The company can add a lot to their Order List for later, or place an order immediately.
- Placed orders are sent to the local collector for confirmation; a global collector is then assigned for transport.
- **Business Rule:** Only active-subscription companies can view lot details and place orders.
- **Business Rule:** E-waste lots are visible only to companies licensed for e-waste handling.

#### Acceptance Criteria

- Given an active subscription, then available lots in the company's regions are displayed.
- Given the company adds a lot to the Order List, then it is saved and accessible from the dashboard.
- Given the company places an order, then the local collector is notified and a global collector is assigned.
- Given an expired subscription, then lot details are hidden and a renew prompt is shown.

#### Failure Cases & Edge Cases

- Lot becomes unavailable while being viewed: a **"No longer available"** message is shown on order attempt.
- No lots available in the company's region: a friendly empty state with suggestions to expand the region filter is shown.
- E-waste lot viewed by an unlicensed company: the lot is hidden from their feed.


### FR-8.2 Company Procurement Dashboard

#### User Story

> As a subscribed recycling company, I want a dashboard showing my total orders, pending and ongoing orders, and waste type breakdown with financial summary, so that I can track my procurement activity.

#### Details

- The dashboard displays:
  - Total orders placed
  - Pending orders (awaiting collector confirmation)
  - Ongoing orders (in transit)
  - Completed orders
- A waste type breakdown chart shows how much of each category (kg) has been ordered in the current period.
- A financial summary shows:
  - Total spend
  - Pending payments
  - Transaction history
- The company can filter the dashboard by date range and waste category.
- Orders can be exported as a CSV or PDF report.
- Environmental impact summary shows estimated CO2 savings from recycled materials.

#### Acceptance Criteria

- Given order history exists, then total, pending, ongoing, and completed orders are displayed accurately.
- Given the company applies a category filter, then figures update to show only that category's data.
- Given a completed delivery, then the order moves to **Completed** and the financial summary updates.

#### Failure Cases & Edge Cases

- No order history: a friendly empty state is shown.
- Export with an empty date range: blocked with a prompt to select a valid range.


---

## 3.1.9 FR-09 — Notification System

**Covers:** real-time, push, and in-app notifications for all platform users, including households, local collectors, global collectors, recycling companies, and administrators.

### User Story

> As a platform user, I want to receive real-time notifications about activities relevant to me, so that I can stay informed and take required actions promptly.

### Details

#### Household Notifications

Households receive notifications for:

- Pickup request updates
- Collector assignment
- Pickup acceptance
- Collector arrival
- Pickup completion
- Payment availability
- Withdrawal status
- Review reminders
- Account status changes
- Admin messages

#### Local Collector Notifications

- Local collectors receive a push notification and an in-app alert when a household in their registered service zone submits a pickup request.
- The notification includes:
  - Household name
  - Waste category
  - Estimated weight
  - Pickup address (zone-level)
  - Preferred pickup time
- The local collector can **Accept** or **Decline** directly from the notification.
- If no response is given within 30 minutes, the pickup request is automatically forwarded to the next available local collector in the zone.
- Local collectors also receive notifications for:
  - Upcoming pickups
  - Pickup cancellations
  - Weight variance flags
  - Bulk lot status changes
  - Global collector assignments
  - Payments
  - Account status changes
  - Admin messages

#### Global Collector Notifications

- Global collectors receive a notification when a local collector marks a bulk lot as **Ready for Pickup** or when a new bulk lot is assigned to them.
- The notification includes:
  - Local collector name
  - Lot categories
  - Total weight
  - Pickup location
  - Destination company
  - Scheduled pickup information
- Global collectors also receive notifications for:
  - Pickup schedule changes
  - Handover updates
  - Delivery reminders
  - Payment updates
  - Account status changes
  - Admin messages

#### Recycling Company Notifications

Recycling companies receive notifications for:

- New relevant waste lots
- Order confirmation
- Global collector assignment
- Order transit and delivery updates
- Payment status
- Subscription activation
- Upcoming renewal
- Failed renewal
- Grace-period status
- KYC or licence status changes
- Admin messages

#### Administrator Notifications

Administrators receive notifications for:

- New KYC submissions
- Fraud flags
- Significant weight variance
- Suspicious account activity
- Payment or payout failures
- Subscription issues
- Pickup or delivery delays
- Security events
- Audit logging failures
- Other operational issues requiring attention

### Notification Categories

Notifications are categorized based on their type:

- Pickup
- Order
- Payment
- Wallet
- Subscription
- KYC
- Security
- Fraud
- Account
- System

### Notification Priority

Notifications may have the following priority levels:

- **Normal**
- **Important**
- **Urgent**
- **Critical**

### Notification Preferences

- Notification preferences can be configured per category and available delivery channel.
- Users may mute non-urgent updates.
- Mandatory security and critical account notifications cannot be disabled.
- All notifications are stored in an in-app inbox with:
  - Timestamp
  - Read/unread status
- The application displays an unread notification count.
- Users can mark individual notifications or all notifications as read.
- Where applicable, notifications provide contextual actions such as:
  - View Pickup
  - Accept
  - Decline
  - Track Pickup
  - View Order
  - View Wallet
  - Retry Payment
  - Review KYC
  - Renew Subscription

### Acceptance Criteria

- Given a household submits a request in a local collector's zone, then the eligible collector receives a push and in-app notification within 30 seconds.
- Given the local collector accepts from the notification, then the household is notified of acceptance.
- Given no local collector responds within 30 minutes, then the request is forwarded to the next available collector.
- Given a pickup status changes, then the household receives the relevant pickup status notification.
- Given a completed pickup causes the household's payment to become available, then the household receives a payment notification.
- Given a bulk lot is marked Ready, then the assigned global collector receives a pickup notification.
- Given a global collector is assigned to an order, then the relevant local collector and recycling company receive the appropriate assignment notification.
- Given an order moves to In Transit or Delivered, then the recycling company receives the corresponding order status notification.
- Given a recycling company's subscription is approaching renewal or its renewal payment fails, then the company receives the appropriate subscription notification.
- Given a new KYC submission or high-risk fraud flag is created, then the appropriate administrator receives a notification.
- Given a notification is generated, then it appears in the recipient's in-app inbox with unread status.
- Given a user opens or marks a notification as read, then its read/unread status is updated.
- Given a notification contains a contextual action, then selecting the action opens the corresponding record or workflow.

### Failure Cases & Edge Cases

- Push notification token invalid (user reinstalled app): token is refreshed silently where possible; the notification remains available in the in-app inbox.
- User is offline when a notification is sent: the notification is queued and delivered when the user comes online.
- Push or email delivery fails: the in-app notification remains available and failed delivery is retried where applicable.
- Duplicate notification event is received: duplicate notifications for the same event are prevented.
- All local collectors in a zone decline or fail to respond: the household is notified and the request remains open for 24 hours before auto-expiry.
- A referenced pickup, order, bulk lot, or transaction is cancelled or no longer available: the notification remains in history, but opening it shows the current status or an appropriate unavailable message.
- User disables an optional notification category: the preference is respected, while mandatory security and critical account notifications continue to be delivered.
- Notification service is temporarily unavailable: the originating business operation is not duplicated or rolled back; the notification is queued for retry.
- User is logged in on multiple devices: notification read/unread status remains synchronized across active sessions.


---

## 3.1.10 FR-10 — Payment

**Covers:** wallet top-up, payment processing, payout to mobile banking, and commission deduction for all user roles.

### User Story

> As a user, I want to make and receive payments through bKash or Nagad, so that all financial transactions on the platform are fast, secure, and traceable.

### Details

- Supported payment channels:
  - bKash
  - Nagad
  - Registered bank accounts
- Payment flows:
  1. Company pays for a waste lot order.
  2. Platform pays local collector after global collector confirms handover.
  3. Platform pays household after local collector confirms pickup.
- Platform commission is automatically calculated and deducted from each transaction before payout.
- Commission rates are configurable by the admin per transaction type and category.
- Every transaction generates an immutable ledger entry containing:
  - Amount
  - Commission deducted
  - Net payout
  - Timestamp
  - Transaction ID
- Payment status transitions:

  `Initiated → Processing → Completed / Failed`

- On payment failure, funds are not deducted and the user is notified with a retry option.
- Duplicate payment requests are detected and blocked using an idempotency key.
- Payout requires a verified mobile banking number or bank account linked to the user's profile.
- A minimum payout threshold applies; payouts below the threshold are blocked.
- All webhook callbacks from payment gateways are signature-verified before processing.

### Acceptance Criteria

- Given a successful payment, then the wallet is credited exactly once and a ledger entry is created.
- Given a duplicate webhook, then no double-credit occurs.
- Given a payment failure, then no balance change occurs and the user is notified.
- Given commission rates are updated by admin, then new transactions use the updated rate; past transactions retain the rate applied at the time.
- Given a payout request above the minimum threshold, then the payout is initiated and status is trackable.

### Failure Cases & Edge Cases

- Gateway timeout: transaction shown as Pending; auto-retry after 5 minutes; user notified.
- Payout below minimum threshold: blocked with the threshold amount displayed.
- Unverified payout account: payout blocked; user prompted to link and verify a payout method.
- Concurrent debit requests: locking mechanism prevents overdraft; only one request processes at a time.


---

## 3.1.11 FR-11 — Admin Portal

**Covers:** the platform administrator's tools for user management, KYC review, pricing configuration, audit logging, and operational reporting.

### User Story

> As a platform administrator, I want a comprehensive admin portal, so that I can manage users, review KYC submissions, configure pricing, monitor platform health, and maintain compliance.

### Details

#### User Management

- Admin can:
  - Search users
  - View users
  - Approve users
  - Suspend users
  - Ban users
  - Reinstate users
- A reason is required for every suspend or ban action.
- Bans block login immediately.

#### KYC Review

- A dedicated queue shows pending KYC submissions from collectors and companies.
- Document previews are available.
- Admin can approve or reject KYC submissions with a written reason.

#### Pricing & Commission Configuration

- Admin sets base price ranges per waste category and region.
- Admin sets commission percentages per transaction type.
- Changes are versioned with an effective date.
- Past transactions retain the rate applied at the time.
- Overlapping effective dates are blocked.

#### Subscription Management

- Admin can:
  - Create subscription plans
  - Edit subscription plans
  - Price subscription plans
  - Archive subscription plans
- Archiving an in-use plan marks it unavailable for new signups without affecting existing subscribers.

#### Fraud Detection Queue

- Rule-based flags, such as weight variance and rapid account creation, surface suspicious activity.
- Admin can clear or escalate flags.
- All decisions are logged.

#### Audit Logs

- Every sensitive admin action is recorded as an immutable, tamper-evident log entry.
- Examples include:
  - Ban
  - Payout override
  - Rate change
  - KYC decision
- Each log contains:
  - Actor
  - Action
  - Timestamp
  - Target
- Logs can be filtered, searched, and exported for compliance.

#### Operational Reports

Platform-wide analytics include:

- Collection volume by category and region
- Revenue by stream:
  - Commission
  - Subscription
- Environmental impact:
  - CO2 savings
- Reports can be exported.

### Acceptance Criteria

- Given a flagged user, when admin suspends them with a reason, then they cannot log in and the action is recorded in the audit log.
- Given a pending KYC submission, when admin approves, then the user gains their role's permissions.
- Given a pricing update with a future effective date, when that date arrives, then new transactions use the updated rate.
- Given a sensitive admin action, when performed, then an immutable audit log entry is created.
- Given an admin attempts to delete an in-use subscription plan, then it is archived rather than deleted.

### Failure Cases & Edge Cases

- Admin attempts to act on a protected super-admin account: action is blocked.
- Audit log write failure: the action it would have recorded is blocked rather than performed unlogged.
- Overlapping effective dates for pricing: conflict is rejected at save time with a clear error.
- Admin bans a user with an active ongoing order: the order is flagged and placed on hold pending resolution.


---

## 3.1.12 FR-12 — Account Security

**Covers:** account suspension enforcement, NID/email blacklisting, password reset, and session security for all user roles.

### User Story

> As a household or collector user I want the platform to enforce strict access controls so that suspended or banned identities cannot re-register, and all users can securely reset their passwords and manage their sessions.

### Details

#### Suspension Enforcement

- When an account is suspended or banned, the associated NID number and email address are blacklisted.
- Any future registration attempt using a blacklisted NID or email is permanently blocked regardless of the phone number used.

#### Password Reset

- A user can request a password reset via their registered email.
- A secure, time-limited reset link valid for 15 minutes is sent.
- Using the link invalidates all active sessions for that account.
- The new password must:
  - Differ from the previous password.
  - Meet the strength policy.

#### Session Management

- Sessions expire after 30 minutes of inactivity.
- The **Remember me** session has a maximum lifetime of 30 days.
- Admins can force-expire all sessions for any account.

#### Role-Based Access Control (RBAC)

Each user role has a defined set of permissions:

- Household
- Local Collector
- Global Collector
- Company
- Admin

- Access to any protected endpoint checks role and ownership.
- Unauthorized access returns a `403 Forbidden` response and is logged.

#### Account Reinstatement

- A suspended account can be reinstated by an admin.
- On reinstatement:
  - NID is removed from the blacklist.
  - Email is removed from the blacklist.
  - User can log in again.

#### KYC Blocking

- If a collector or company's KYC is rejected and they do not resubmit within 30 days, the account is automatically deactivated.

### Acceptance Criteria

- Given a banned account's NID is used in a new registration, then registration is permanently blocked.
- Given a valid password reset link is clicked within 15 minutes, then all active sessions are invalidated and the user sets a new password.
- Given an expired reset link is opened, then the user is prompted to request a new one.
- Given a household user attempts to access a collector-only endpoint, then access is denied (`403`) and the attempt is logged.
- Given an admin reinstates a suspended account, then the NID and email are removed from the blacklist and login is restored.

### Failure Cases & Edge Cases

- Reset link used after expiry: blocked; user must request a new link.
- Reset link used twice: second use is blocked; link is single-use.
- User changes email after requesting a reset: the reset link sent to the old email is invalidated.
- Collector KYC not resubmitted in 30 days: account is auto-deactivated and the user is notified by email.
- Admin force-expires sessions for an account with an active session: the next API call from that session returns a `401 Unauthorized` response and the user is redirected to login.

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
