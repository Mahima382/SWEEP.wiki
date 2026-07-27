### Prepared by: Zakia Sultana Mahima (382)
# MVC Architecture for SWEEP (Smart Waste Exchange & Eco Partnership Platform)

# 1. Introduction

The **Model–View–Controller (MVC)** architectural pattern has been selected for the **SWEEP (Smart Waste Exchange & Eco Partnership Platform)**. MVC separates the application into independent components, making the system easier to develop, maintain, test, and extend.

SWEEP is developed using:

| Technology | Purpose |
|------------|---------|
| React | Frontend (View) |
| Node.js + Express.js | Backend (Controller) |
| MySQL | Database (Model) |

---

# 2. Overview of MVC

## 2.1 Model

The **Model** manages application data and communicates with the MySQL database.

### Responsibilities

- Manage application data
- CRUD operations
- Validate data
- Communicate with database
- Return data to Controller

### Examples

- User Model
- Waste Listing Model
- Transaction Model
- Wallet Model
- Notification Model
- Review Model

---

## 2.2 View

The **View** represents the user interface built using **React**.

### Responsibilities

- Display web pages
- Collect user input
- Send API requests
- Show notifications and errors
- Update UI

### Examples

- Login Page
- Registration Page
- Household Dashboard
- Marketplace
- Wallet Page
- Admin Dashboard

---

## 2.3 Controller

The **Controller** connects the View and Model.

### Responsibilities

- Receive HTTP requests
- Validate input
- Execute business logic
- Call Model functions
- Return JSON
- Handle exceptions

### Examples

- Authentication Controller
- User Controller
- Waste Controller
- Wallet Controller
- Payment Controller
- Admin Controller

---
# 4. MVC architecture: 
<img width="975" height="470" alt="image" src="https://github.com/user-attachments/assets/218aaad8-8ab1-499c-a3e4-adb744ce4451" />

# 5. How MVC works 👍 
## 5.1. General MVC Request Flow

```mermaid
flowchart LR
    User --> View["React View"]
    View --> Route["Express Route"]
    Route --> Controller
    Controller --> Model
    Model --> DB[(MySQL Database)]
    DB --> Model
    Model --> Controller
    Controller --> View
    View --> User
```
<img width="975" height="450" alt="image" src="https://github.com/user-attachments/assets/7f3d3a02-fa2a-481a-9297-90f6b79663d8" />

---
## 5.2.Example: Waste Listing Request Flow in SWEEP

```mermaid
flowchart LR
    A[Household User] --> B[Fill Waste Listing Form]
    B --> C[Click Publish]
    C --> D["POST /api/listings"]
    D --> E[Waste Controller]
    E --> F{Validation}
    F -->|Valid| G[Waste Model]
    G --> H[(MySQL Database)]
    H --> I[Success]
    I --> J[Controller]
    J --> K[React Frontend]
    K --> L["Waste Listing Published Successfully"]
```

<img width="975" height="680" alt="image" src="https://github.com/user-attachments/assets/1f902991-7773-4a7b-9d3b-eed206eeeee4" />

# 6. MVC interaction diagram 

<img width="298" height="772" alt="image" src="https://github.com/user-attachments/assets/649e0cea-7af5-4a11-8dfc-86d6a4bf09bb" />
--- 

# 7. Setting up Project Structure

```text
SWEEP/
├── assets/
├── docs/
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── hooks/
│       ├── context/
│       ├── routes/
│       ├── utils/
│       ├── styles/
│       ├── App.jsx
│       └── main.jsx
├── backend/
│   ├── config/
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── wasteController.js
│   │   ├── walletController.js
│   │   ├── paymentController.js
│   │   ├── notificationController.js
│   │   ├── reviewController.js
│   │   └── adminController.js
│   │
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── services/
│   ├── database/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── package.json
├── README.md
└── .gitignore
```

---

# 8. Folder Responsibilities

| Folder | Responsibility |
|--------|----------------|
| frontend/src/pages | Complete pages |
| frontend/src/components | Reusable UI |
| frontend/src/services | API communication |
| frontend/src/context | Global state |
| backend/controllers | Business logic |
| backend/models | Database operations |
| backend/routes | API endpoints |
| backend/middleware | Authentication & validation |
| backend/services | Shared services |
| backend/database | Database configuration |
| backend/utils | Utility functions |

---

# 9. Advantages of MVC for SWEEP

- Clear separation of responsibilities
- Supports parallel team development
- Easier maintenance
- Better code reuse
- Easier debugging
- High scalability

---

# 10. Why MVC is the Most Suitable Architecture

| Reason | Description |
|--------|-------------|
| Separation of Concerns | Independent Model, View and Controller |
| Technology Stack | React + Express + MySQL naturally fits MVC |
| Modular Development | Each feature follows same structure |
| Team Collaboration | Parallel frontend(pages) 
|                    |          backend(controllers --> business logic) 
|                    |          database work(models --> db op) 
|                    |          Security(Middleware --> authentication and authorization)|
| Easy Maintenance | Changes remain isolated |
| Reusability | Shared components and services |
| Debugging | Easier issue identification |
| Scalability | Easy to add future modules |


## Comparison with Other Architectural Patterns

During the architectural design phase, several software architecture patterns were evaluated before selecting **Model–View–Controller (MVC)**. The following table summarizes why the alternative architectures were not chosen for the SWEEP project.

| Architecture | Reason for Not Selecting |
|--------------|--------------------------|
| **MVVM (Model–View–ViewModel)** | Primarily designed for frameworks with built-in two-way data binding. Since React manages UI state using Hooks, Props, and the Context API, introducing a separate ViewModel layer would add unnecessary complexity. |
| **CQRS (Command Query Responsibility Segregation)** | Best suited for large-scale enterprise applications with highly complex read and write operations. The additional complexity and maintenance overhead are unnecessary for SWEEP's current scope. |
| **Microservices** | Requires multiple independently deployed services, increasing infrastructure, deployment, monitoring, and maintenance costs. For a university-scale project like SWEEP, a modular MVC architecture is more practical and manageable. |
| **Layered Architecture** | Although effective for many applications, it provides less explicit separation between the user interface, business logic, and data access compared to MVC. MVC offers a clearer structure for a React–Express–MySQL web application. |

---

# 11. Conclusion

MVC provides a structured, maintainable, and scalable architecture for SWEEP. It separates data, business logic, and user interface, enabling clean code organization, easier debugging, efficient collaboration, and future expansion. Considering the selected technology stack and project requirements, MVC is the most appropriate architectural pattern for SWEEP.
