# EXPERIMENT 12
## Functional and Performance Testing Report

---

## 1. Aim
To design and document **Functional Testing** (Black-Box Testing) and **Performance Testing** plans and test cases for the **CampusCareer – Student Placement & Internship Management System** based on the SRS requirements.

---

## 2. Testing Scope & Current Implementation Status
* **System Under Test:** CampusCareer Web Application (`src/frontend/` prototype and planned Node.js/Express + MongoDB backend).
* **Current Status Note:**
  * **Frontend Prototype (`src/frontend/`):** Functional UI workflows (navigation, opportunity listing, search/filter/sort, save/apply, My Applications tracking, My Profile) run locally in the browser using sample data and `localStorage`.
  * **Backend & Database (`src/backend/`, MongoDB):** Not yet connected. API-level functional tests and server-side performance benchmarks (via Postman / JMeter) are defined below as planned execution criteria once backend integration is completed.

---

## 3. Functional Testing (Black-Box Test Cases)

| Test ID | Feature / SRS Area | Test Scenario | Input / Action | Expected Behavior | Environment |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FT-01** | Dashboard / Overview | Load application dashboard | Open `index.html` in browser | Overview dashboard loads with summary cards and navigation links. | Frontend Prototype |
| **FT-02** | Opportunity Listing | View available opportunities | Navigate to Opportunities page | All active placement and internship cards display company, role, and details. | Frontend Prototype |
| **FT-03** | Search & Filtering | Filter opportunities by keyword/type | Enter search query or select filter/sort option | List updates dynamically to show only matching opportunities. | Frontend Prototype |
| **FT-04** | Apply Workflow | Student applies for an opportunity | Click "Apply" on an unapplied opportunity | Opportunity is marked as applied and added to "My Applications" with status `Pending`. | Frontend Prototype |
| **FT-05** | Duplicate Prevention | Attempt to apply twice | Click "Apply" again on an already-applied opportunity | Duplicate application is blocked; "Already Applied" state is maintained. | Frontend Prototype |
| **FT-06** | Application Tracking | View submitted applications | Open "My Applications" page | Displays all submitted applications along with their current status (`Pending` / `Selected` / `Rejected`). | Frontend Prototype |
| **FT-07** | Profile Management | Update student profile details | Edit profile fields and save | Updated profile details persist correctly. | Frontend Prototype |
| **FT-08** | Admin – Add Opportunity | Admin posts a new role | Submit valid Company, Role, Eligibility, Deadline via Admin API/UI | Opportunity is saved in MongoDB and appears on the Student Opportunities page. | Planned (Backend + DB) |
| **FT-09** | Admin – Delete Opportunity | Admin removes an opportunity | Delete an existing opportunity record | Opportunity is removed from MongoDB and hidden from Student view. | Planned (Backend + DB) |
| **FT-10** | Admin – Status Update | Admin updates student status | Change application status from `Pending` to `Selected` or `Rejected` | Status updates in MongoDB and reflects on the Student's "My Applications" page. | Planned (Backend + DB) |
| **FT-11** | Access Control | Student attempts admin operation | Student sends request to add/delete opportunity or change status | Request rejected with HTTP `403 Forbidden` / unauthorized error. | Planned (Backend + DB) |

---

## 4. Performance Testing Plan & Target Benchmarks

Since CampusCareer is a college-level placement portal (not a public job board), performance testing targets realistic campus placement-drive traffic using **Browser DevTools** (frontend) and **Postman / Apache JMeter** (planned backend REST APIs).

| Perf ID | Test Type | Scenario | Target Metric / Threshold | Tool | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PT-01** | Page Load Time | Initial load of CampusCareer frontend UI | Page interactive in `< 2 seconds` on local/college network | Chrome DevTools | Executable on Prototype |
| **PT-02** | UI Responsiveness | Search, filter, and sort on Opportunities list | UI updates in `< 200 ms` without lag | Chrome DevTools | Executable on Prototype |
| **PT-03** | API Response Time | `GET /api/opportunities` (fetch active drives) | Average response time `< 500 ms` | Postman / JMeter | Planned (Post-Backend) |
| **PT-04** | Load Testing | 100 concurrent students viewing and applying during a placement drive | `< 1%` error rate; response time `< 1.5 seconds` | Apache JMeter | Planned (Post-Backend) |
| **PT-05** | Stress Testing | Gradual ramp-up to 300 concurrent users | System degrades gracefully without crashing or corrupting duplicate-check rules | Apache JMeter | Planned (Post-Backend) |
| **PT-06** | Database Integrity Under Load | Simultaneous apply clicks by same student | Only 1 application record created in MongoDB (no duplicates) | JMeter + MongoDB | Planned (Post-Backend) |

---

## 5. Defect Tracking Format (Template)
Any defects found during execution will be logged using the following format:
* **Defect ID:** e.g., `BUG-01`
* **Related Test ID:** e.g., `FT-05`
* **Severity:** Low / Medium / High / Critical
* **Steps to Reproduce:** Step-by-step actions
* **Expected vs. Actual Result:** Clear comparison
* **Status:** Open / In Progress / Fixed / Verified

---

## 6. Result
Functional test cases (**FT-01 to FT-11**) and performance testing criteria (**PT-01 to PT-06**) were documented for CampusCareer, covering frontend prototype verification as well as planned backend API and load testing benchmarks.