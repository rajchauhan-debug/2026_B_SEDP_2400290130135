# EXPERIMENT 11
## Unit and Integration Testing (Test Case Document)

---

## 1. Aim
To design and document **Unit Test Cases** and **Integration Test Cases** for the **CampusCareer – Student Placement & Internship Management System** in accordance with the Software Requirements Specification (SRS) and business rules.

---

## 2. Theory & Concepts

### 2.1 Unit Testing
Unit Testing verifies individual software components, functions, or modules in isolation to ensure each unit performs its intended logic correctly. In CampusCareer, unit testing focuses on individual validations such as login input checks, duplicate application prevention, opportunity form validation, and application status validation.

### 2.2 Integration Testing
Integration Testing verifies the interaction and data flow between connected modules. In CampusCareer, integration testing focuses on end-to-end workflows across modules such as Authentication $\rightarrow$ Opportunity Listing $\rightarrow$ Application Submission $\rightarrow$ Admin Status Update $\rightarrow$ Student Status Tracking.

---

## 3. Testing Scope & Current Implementation Note
* **Modules Covered:** Student Authentication, Opportunity Management, Application Submission, Duplicate Application Prevention, and Admin Status Management.
* **Application Status Values:** `Pending`, `Selected`, `Rejected`.
* **Current Status Note:** The frontend prototype (`src/frontend/`) currently runs with sample data and browser `localStorage`. Frontend UI/workflow test cases can be executed manually in the browser, while Backend/Database API integration test cases are designed as per the SRS and System Architecture and will be executed once the Node.js/Express and MongoDB backend is integrated.

---

## 4. Unit Test Cases

| Test Case ID | Module | Test Scenario | Input / Precondition | Expected Output |
| :--- | :--- | :--- | :--- | :--- |
| **UT-01** | Student Registration | Valid student registration | Valid Name, College Email, Roll No, Password | Account created successfully; confirmation shown. |
| **UT-02** | Student Registration | Missing required fields | Empty Email or Password field | Validation error displayed; registration blocked. |
| **UT-03** | Authentication | Valid login credentials | Registered Email + Correct Password | User authenticated and redirected to dashboard. |
| **UT-04** | Authentication | Invalid password | Registered Email + Wrong Password | Error message ("Invalid credentials"); access denied. |
| **UT-05** | Application (`canApply`) | First-time application by logged-in student | `isLoggedIn = true`, `alreadyApplied = false`, Opportunity is open | Function returns `true`; application allowed. |
| **UT-06** | Application (`canApply`) | Duplicate application attempt | `isLoggedIn = true`, `alreadyApplied = true` | Function returns `false`; duplicate application prevented. |
| **UT-07** | Application (`canApply`) | Unauthenticated student attempts to apply | `isLoggedIn = false` | Function returns `false`; user prompted to log in. |
| **UT-08** | Admin – Opportunities | Add opportunity with valid data | Company Name, Role, Eligibility, Deadline | Opportunity validated and ready to be saved. |
| **UT-09** | Admin – Opportunities | Add opportunity with missing title/deadline | Empty Role or Deadline field | Validation error; opportunity not created. |
| **UT-10** | Admin – Status Update | Update status with valid value | Application ID + Status = `Selected` | Status value accepted as valid. |
| **UT-11** | Admin – Status Update | Update status with invalid value | Application ID + Status = `Approved` (not in allowed list) | Validation error; only `Pending`, `Selected`, `Rejected` allowed. |

---

## 5. Integration Test Cases

| Test Case ID | Integrated Modules | Test Scenario | Steps to Execute | Expected Result |
| :--- | :--- | :--- | :--- | :--- |
| **IT-01** | Auth + Opportunity + Application | Student applies for an opportunity and tracks it | 1. Log in as Student.<br>2. Open Opportunities page.<br>3. Click Apply on an opportunity.<br>4. Open My Applications page. | Application is submitted with default status `Pending` and appears in My Applications. |
| **IT-02** | Opportunity + Application | Prevent duplicate application across UI & Data layer | 1. Log in as Student.<br>2. Apply to Opportunity A.<br>3. Try applying to Opportunity A again. | System blocks second submission and displays "Already Applied" status/message. |
| **IT-03** | Admin Opportunity + Student View | Admin adds a new opportunity and Student views it | 1. Log in as Admin.<br>2. Add a new internship opportunity.<br>3. Log in as Student and open Opportunities list. | Newly added opportunity is visible to the student with correct details. |
| **IT-04** | Admin Opportunity + Student View | Admin deletes an opportunity | 1. Log in as Admin.<br>2. Delete an existing opportunity.<br>3. Check Student Opportunities list. | Deleted opportunity is no longer visible for new applications. |
| **IT-05** | Admin Status Update + Student Tracking | Admin updates application status and Student checks status | 1. Student applies for Opportunity B (`Pending`).<br>2. Admin views applications and changes status to `Selected`.<br>3. Student checks My Applications page. | Updated status `Selected` is reflected accurately on the Student's My Applications page. |
| **IT-06** | Role-Based Access Control (Auth + Admin) | Student tries to access Admin actions | 1. Log in as Student.<br>2. Attempt to add/delete an opportunity or update status. | Action is blocked / unauthorized error returned; only Admin has permission. |

---

## 6. Result
Unit Test Cases (**UT-01 to UT-11**) and Integration Test Cases (**IT-01 to IT-06**) were successfully designed for the CampusCareer system, covering core functional requirements, role-based access rules, duplicate application prevention, and application status tracking.