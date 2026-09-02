# Architectural Decision: MVC vs MVVM
 
**Prepared by:** Lamia Tabassum Disha
 
---
 
## 1. What is MVVM?
 
**Model–View–ViewModel (MVVM)** is an architectural pattern where:
 
| Layer | Role |
|-------|------|
| **Model** | Manages data and business logic |
| **View** | Displays UI to the user |
| **ViewModel** | Acts as a bridge — exposes data from Model to View using data binding |
 
The key feature of MVVM is **two-way data binding** — when the ViewModel changes, the View updates automatically, and when the user changes something in the View, the ViewModel updates automatically.
 
---
 
## 2. MVVM File Structure (If We Had Chosen It)
 
If SWEEP had used MVVM, the project structure would look like this:
 
```
SWEEP/
├── frontend/
│   └── src/
│       ├── models/                        ← MODEL
│       │   ├── UserModel.js               (raw data structures)
│       │   ├── ListingModel.js
│       │   ├── PickupModel.js
│       │   └── WalletModel.js
│       │
│       ├── viewmodels/                    ← VIEWMODEL (extra layer)
│       │   ├── UserViewModel.js           (transforms model data for view)
│       │   ├── ListingViewModel.js        (handles UI state + logic)
│       │   ├── PickupViewModel.js
│       │   ├── WalletViewModel.js
│       │   ├── AuthViewModel.js
│       │   └── AdminViewModel.js
│       │
│       ├── views/                         ← VIEW
│       │   ├── Household/
│       │   │   ├── CreateListingView.jsx
│       │   │   ├── SchedulePickupView.jsx
│       │   │   └── WalletView.jsx
│       │   ├── Collector/
│       │   │   ├── PickupQueueView.jsx
│       │   │   └── RouteMapView.jsx
│       │   ├── Company/
│       │   │   ├── MarketplaceView.jsx
│       │   │   └── PurchaseOrderView.jsx
│       │   └── Admin/
│       │       └── UserManagementView.jsx
│       │
│       ├── services/
│       ├── context/
│       ├── App.jsx
│       └── main.jsx
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── services/
│   ├── database/
│   ├── utils/
│   ├── app.js
│   └── server.js
│
├── package.json
├── README.md
└── .gitignore
```
 
### Key difference from MVC structure:
 
| | MVC | MVVM |
|-|-----|------|
| Extra layer |  None |  `viewmodels/` folder added |
| Frontend folders | `components/`, `pages/` | `models/`, `viewmodels/`, `views/` |
| Data binding | Manual (useState, props) | Two-way automatic |
 
---
 
## 3. How MVVM Would Work in SWEEP
 
**Example: Household creates a waste listing**
 
```
User types in form
      ↓
View (CreateListingView.jsx)
      ↓  two-way binding
ViewModel (ListingViewModel.js)
   - holds form state
   - validates input
   - calls Model
      ↓
Model (ListingModel.js)
   - sends API request to backend
      ↓
Express Backend → MySQL
```
 
In MVVM, the **ViewModel** holds all the UI state and business logic that would otherwise live in React hooks or the Controller. The View becomes very "dumb" — it only displays what the ViewModel tells it.
 
---
 
## 4. Problems MVVM Would Cause for SWEEP
 
### 4.1 React Does Not Support Two-Way Binding Naturally
 
MVVM's biggest strength is **two-way data binding**. Frameworks like Angular and WPF have this built in. React uses **one-way data flow** by design.
 
To force two-way binding in React, we would need extra libraries or complex `useState` + callback patterns — making the code harder, not simpler.
 
```
MVVM natural fit:   Angular  |  WPF   |  Vue 
MVVM forced fit:    React  (requires workarounds)
```
 
---
 
### 4.2 ViewModel Layer is Redundant
 
In SWEEP, React Hooks already handle UI state perfectly:
 
| What MVVM ViewModel does | What React already has |
|--------------------------|------------------------|
| Holds form state | `useState()` |
| Observes data changes | `useEffect()` |
| Exposes data to View | Props / Context API |
| Handles UI logic | Custom hooks |
 
Adding a ViewModel layer on top of React Hooks would be **duplicating work** — the same logic written twice in different places.
 
---
 
### 4.3 Extra Layer = Extra Complexity
 
MVVM adds a `viewmodels/` folder with a ViewModel file for **every single feature**. For SWEEP with 7 functional requirement groups and 4 user roles, this means:
 
| | MVC | MVVM |
|-|-----|------|
| Frontend folders | `components/`, `pages/`, `hooks/` | `models/`, `viewmodels/`, `views/` |
| Files per feature | ~2 files | ~3 files (extra ViewModel) |
| Total extra files | 0 | ~20+ ViewModel files |
| Learning curve | Low | Higher |
 
More files means more places where bugs can hide and more time spent navigating the project.
 
---
 
### 4.4 Backend Has No ViewModel Concept
 
SWEEP's backend uses **Express.js**. Express naturally follows Controller → Model pattern. There is no equivalent of ViewModel in Express.
 
With MVVM selected:
- **Frontend** would use Model → ViewModel → View
- **Backend** would still use Controller → Model (MVC pattern)
This means the team would be using **two different patterns** in the same project — one for frontend, one for backend — which creates confusion and inconsistency.
 
With MVC:
- **Frontend** React = View
- **Backend** Express = Controller + Model
- **One consistent pattern** across the entire project ✅
---
 
### 4.5 Team Familiarity
 
All six team members are studying MVC as part of the Software Engineering course. MVC is:
- Covered in textbooks and course materials
- Used in all lab tasks (Task 7.1 etc.)
- Well-documented with examples
MVVM would require additional self-study time that is better spent building SWEEP features.
 
---
 
## 5. Conclusion
 
MVVM is a powerful pattern but it is designed for frameworks with **built-in two-way data binding** like Angular or WPF. For SWEEP, which uses **React + Express + MySQL**:
 
- React already handles UI state through Hooks — no ViewModel needed
- Express naturally follows MVC — no ViewModel concept exists
- Using MVVM would mean two different patterns in one project
- MVC gives one clean, consistent structure across frontend and backend
- MVC matches the team's knowledge and the course requirements
> **MVC was selected because it is the most natural, consistent, and practical architecture for the SWEEP technology stack.**
 
---
 
## 7. References
 
1. https://developer.mozilla.org/en-US/docs/Glossary/MVC
2. https://react.dev/learn/thinking-in-react
3. https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm
4. https://expressjs.com/en/guide/routing.html