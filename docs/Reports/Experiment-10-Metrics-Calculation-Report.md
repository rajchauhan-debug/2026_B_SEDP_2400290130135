# EXPERIMENT 10
## Software Metrics and Complexity Analysis

---

## 1. Aim
To compute software size, Halstead, Function Point, and Cyclomatic Complexity metrics for the **CampusCareer – Student Placement & Internship Management System**, and to construct a Control Flow Graph (CFG) for the core application-eligibility routine.

---

## 2. Scope & Accuracy Note
* **LOC, Halstead Metrics, and Cyclomatic Complexity** are calculated for a clearly defined sample routine (`canApply()`) that enforces CampusCareer's core business rules (student login check, open opportunity check, and duplicate application prevention). These are **not** whole-project measurements.
* **Function Point Analysis (FPA)** is a preliminary estimate based on the CampusCareer SRS (`docs/SRS/CampusCareer-SRS.md`).

---

## 3. Sample Routine Analyzed: `canApply()`

```javascript
function canApply(isLoggedIn, isOpportunityOpen, alreadyApplied) {
    if (!isLoggedIn) {
        return false;
    }
    if (!isOpportunityOpen) {
        return false;
    }
    if (alreadyApplied) {
        return false;
    }
    return true;
}