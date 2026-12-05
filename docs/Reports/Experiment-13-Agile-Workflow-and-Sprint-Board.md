# EXPERIMENT 13
## Agile Workflow and Project Management (Sprint Board)

---

## 1. Aim
To plan and document an **Agile (Scrum/Kanban) workflow**, Product Backlog, Sprint Plan, and Sprint Board for the **CampusCareer – Student Placement & Internship Management System**.

---

## 2. Project Team & Scrum Roles

| Team Member | Roll Number | Assigned Role | Primary Responsibilities |
| :--- | :---: | :--- | :--- |
| **Raj Chauhan** | 2400290130135 | Scrum Master & GitHub Maintainer | Repository management, sprint tracking, frontend prototype & backend coordination |
| **Ram Kumar Verma** | 2400290130138 | Product Owner & Documentation Lead | SRS alignment, requirement prioritization, UML & testing documentation |
| **Harsh Deep** | 2400290130084 | Developer & QA Lead | Frontend/backend implementation support, test case verification & API testing |

---

## 3. Product Backlog (User Stories)

| Story ID | Role | User Story | Priority | Story Points | Status |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **US-01** | Team | As a team, we want Git/GitHub and SRS ready so everyone follows the same scope. | High | 3 | Done |
| **US-02** | Team | As a team, we want UML diagrams (Use Case, Class, Sequence, Activity, Architecture) to guide development. | High | 5 | Done |
| **US-03** | Student | As a student, I want to view placement and internship opportunities on a centralized portal so I don't miss drives. | High | 5 | Done (Prototype) |
| **US-04** | Student | As a student, I want to search, filter, and sort opportunities so I can quickly find relevant roles. | Medium | 3 | Done (Prototype) |
| **US-05** | Student | As a student, I want to apply for an opportunity and be prevented from applying twice. | High | 5 | Done (Prototype) |
| **US-06** | Student | As a student, I want to track my submitted applications (`Pending`, `Selected`, `Rejected`) and update my profile. | High | 5 | Done (Prototype) |
| **US-07** | Student | As a student, I want real registration and login backed by a database so my data persists across devices. | High | 5 | To Do (Backend) |
| **US-08** | Admin | As an admin, I want to log in and add or delete placement/internship opportunities. | High | 5 | To Do (Backend) |
| **US-09** | Admin | As an admin, I want to view student applications and update their status (`Pending` / `Selected` / `Rejected`). | High | 5 | To Do (Backend) |
| **US-10** | Team | As a team, we want to test all APIs via Postman and complete final documentation for viva/demo. | High | 3 | In Progress |

---

## 4. Sprint Breakdown (4 Sprints)

* **Sprint 1 (Planning & Requirements):** Repo setup, Problem Statement, Requirement Elicitation, SRS (`FR-01` to `FR-23`). — **Completed**
* **Sprint 2 (System Design & Frontend Prototype):** UML Diagrams (Use Case, Class, Sequence, Activity, Architecture), Design Analysis, Metrics/CFG, and Frontend Prototype (`src/frontend/` with `localStorage`). — **Completed**
* **Sprint 3 (Testing & Agile Tracking):** Unit & Integration Test Cases, Functional & Performance Test Plan, Agile Sprint Board. — **Completed / In Progress**
* **Sprint 4 (Backend Integration & Final Review):** Node.js/Express REST APIs, MongoDB connection, frontend-backend integration, final design review, and live demo. — **Planned**

---

## 5. Current Sprint Board (Kanban View)

| To Do | In Progress | Review / Testing | Done |
| :--- | :--- | :--- | :--- |
| Setup Node.js + Express in `src/backend/` | Finalize Session 13–15 lab deliverables | Manual UI check of `src/frontend/` prototype | GitHub repo & folder structure setup |
| Connect MongoDB database | Prepare final project demo checklist | Review Unit, Integration & Functional test cases | Problem Statement, Elicitation & SRS |
| Implement Student & Admin Auth APIs | | | UML Diagrams (Use Case, Class, Sequence, Activity, Architecture, CFG) |
| Implement Opportunity CRUD APIs (Admin) | | | Design Analysis & Software Metrics Reports |
| Implement Apply & Status Update APIs | | | Frontend Prototype (`index.html`, `style.css`, `app.js`) |
| Connect Frontend to Backend REST APIs | | | Unit, Integration & Functional Test Reports |

---

## 6. Agile Ceremonies Followed
* **Sprint Planning:** Define sprint goals and assign backlog items to team members.
* **Daily Stand-up (Lab Sync):** Brief check on completed work, current tasks, and blockers (e.g., Git path issues, backend setup).
* **Sprint Review:** Verify deliverables in VS Code and GitHub after each lab session.
* **Sprint Retrospective:** Identify improvements (e.g., keeping consistent filenames and verifying Git commits before moving to the next session).

---

## 7. Result
The Agile workflow, Scrum roles, Product Backlog (**US-01 to US-10**), Sprint Breakdown, and Kanban Sprint Board were successfully documented for the CampusCareer project.