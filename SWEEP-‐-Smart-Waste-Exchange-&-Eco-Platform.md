Welcome to the SWEEP wiki!


## 1. Team and Title Details

**Team Members:**
| Name | Roll |
|------|------|
| Lamia Tabassum Disha (LT) | 383 |
| Zakia Sultana Mahima (ZS) | 382 |
| Abid Hasan Plabon (AH) | 369 |
| Md. Safiur Khan Siam (MS)| 356 |
| Yeaseen Arafat Hridit (YA) | 361 |
| Anabil Chakma (AC) | 378 |

## 2. Project Overview
Sweep is a web and mobile marketplace that connects three groups: households who want to sell their recyclable waste, collectors who pick up and aggregate that waste, and recycling companies who buy it in bulk. A household lists waste by category and photo, a collector accepts the pickup and aggregates it with other collections, and a recycling company browses or bids on the listed material and pays through the platform.

Target Platform: Android and iOS mobile app (primary), responsive web app (secondary, mainly for recycling companies)

Visual Style: Clean, friendly, eco-conscious — green and blue palette, simple icons for waste categories (plastic, paper, metal, glass, e-waste, organic, textile, mixed), card-based layouts for listings

Audio Style: Minimal — short confirmation chimes for actions like "pickup confirmed" or "payment received," gentle notification tones, no background music

## 3. Project Flow Screens and Flow
<img width="411" height="281" alt="Login drawio" src="https://github.com/user-attachments/assets/5ca75330-8e45-403d-894d-419c43061a90" />


## 4. User Interface
## 5. Usage

This section explains the system workflow, user actions, system responses, and required resources.

### User Registration Flow

**Steps:**

1. User opens Signup page
2. User enters:
   - Full name
   - Email
   - Password
   - Phone number
3. User clicks Register
4. System validates input fields

**Rules:**

- Email must be unique
- Password should satisfy security requirements
- Required fields cannot remain empty

**System Events:**

- Store user information in database
- Generate user account
- Redirect user to dashboard

**Visual Requirements:**

- Registration form
- Success popup message
- Error message display

**Audio Requirements:**

- Success notification sound
- Error alert sound

---

### User Login Flow

**Steps:**

1. User opens Login page
2. User enters email and password
3. User clicks Login

**Rules:**

- Credentials must match database records
- Empty fields are not accepted

**System Events:**

- Verify credentials
- Load user profile
- Open dashboard

**Visual Requirements:**

- Loading animation
- Login success message
- Error popup

**Audio Requirements:**

- Login success sound
- Error notification sound

---

### Waste Reporting Flow

**Steps:**

1. User selects Report Waste
2. User enters:
   - Waste category
   - Location
   - Description
   - Upload image
3. User clicks Submit

**Rules:**

- Required fields must be completed
- Uploaded file must be an image

**System Events:**

- Store report information
- Notify administrator
- Generate request ID

**Visual Requirements:**

- Upload button
- Location selection interface
- Confirmation popup

**Audio Requirements:**

- Submission confirmation sound

---

### Request Tracking Flow

**Steps:**

1. User selects Track Request
2. System retrieves request details
3. Displays current status:
   - Pending
   - Processing
   - Completed

**Visual Requirements:**

- Progress bar
- Status icons

---

### Logout Flow

**Steps:**

1. User clicks Logout
2. System ends session
3. User returns to homepage

---

## 6. Assets

### Images

- Project logo
- Homepage banner
- Dashboard background image
- User profile icon
- Waste category icons
- Notification icons
- Admin dashboard icons

### Sounds

- Button click sound
- Login success sound
- Registration success sound
- Error alert sound
- Notification sound
- Submission sound

### UI Assets

- Navigation bar
- Dashboard layout
- Buttons
- Forms
- Progress indicators

### Other Resources

- Charts and graphs
- Maps integration assets
- Fonts
- Color palettes

## 6. Assets
