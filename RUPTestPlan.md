# ✅ RUP Test Plan – Gamified-Programming

## 1. Introduction

This test plan outlines the strategy and scope of testing for the **Gamified-Programming** application. The system integrates a backend built with **Flask** and a frontend using **Vue.js** (tested via **Playwright**). The application aims to provide an interactive, gamified experience for learning programming through quizzes and tasks.

---

## 2. Objectives and Tasks

**Objectives:**

- Validate correctness and stability of backend API routes.
- Ensure the logic in game content, loader, and quiz modules functions as intended.
- Confirm frontend user flows (registration, login, interaction) work seamlessly.

**Tasks:**

- Backend unit testing using `unittest`.
- Frontend end-to-end testing using `Playwright`.
- Mock external dependencies to isolate logic.
- Confirm input-output integrity for user interaction routes (e.g., `/check_answer`, `/load_data/...`).

---

## 3. Test Items

| Component          | Files Tested                                                                          |
|--------------------|----------------------------------------------------------------------------------------|
| Flask Application  | `test_app.py`                                                                          |
| Game Logic Modules | `test_game-logic.py`, `test_content_work.py`, `test_loader.py`, `test_quiz_logic.py`  |
| Frontend UI Flows  | `RegistrationTest.spec.ts` (Playwright)                                               |

---

## 4. Features to be Tested

| Feature                      | Tested By                  | Method             |
|------------------------------|----------------------------|--------------------|
| Homepage API response        | `test_home_route()`        | Unit test (Flask)  |
| Load JSON data via API       | `test_load_data()`         | Unit test + Mock   |
| Answer checking logic        | `test_check_answer()`      | Unit test + Mock   |
| Quiz evaluation              | `TestQuizLogic` class      | Logic validation   |
| Content rendering logic      | `TestContentWork` class    | Mocked print calls |
| Loader and JSON parsing      | `TestLoader` class         | File mocking       |
| Registration flow (Frontend) | `RegistrationTest.spec.ts` | Playwright test    |

---

## 5. Features Not to be Tested

- Full security and authentication validation.
- Performance/load testing of the backend.
- Full UI responsiveness across all device types.
- End-to-end test coverage of every frontend route (only main flow tested).

---

## 6. Approach

### Backend

- Used Python `unittest` framework.
- Mocked file and function dependencies using `unittest.mock`.
- Focused on:
  - API routes.
  - Data flow integrity.
  - Internal logic correctness.

### Frontend

- Used Playwright for browser-based testing.
- Simulated user actions: navigating to the homepage, clicking register, entering email and password.
- Intention: confirm user can register through the UI.

---

## 7. Pass/Fail Criteria

| Criterion | Description                                               |
|-----------|-----------------------------------------------------------|
| Pass      | All test assertions run successfully with no exceptions. |
| Fail      | Any assertion fails, unexpected status code, or error.   |

---

## 8. Test Deliverables

- Test files:
  - `test_app.py`
  - `test_game-logic.py`
  - `test_content_work.py`
  - `test_loader.py`
  - `test_quiz_logic.py`
  - `RegistrationTest.spec.ts`
- Test results (run logs)
- RUP Test Plan document (this file)
- Screenshots from Playwright (if configured)

---

## 9. Testing Tools

| Tool              | Purpose                   |
|-------------------|---------------------------|
| Python `unittest` | Backend testing framework |
| `unittest.mock`   | Mocking functions and I/O |
| Playwright        | Frontend E2E testing      |

---

## 10. Environment Needs

| Component | Environment                               |
|-----------|-------------------------------------------|
| Backend   | Python 3.10+, Flask App, Localhost 5000   |
| Frontend  | Vue.js app running on Localhost 5173      |
| Tools     | Playwright CLI, Node.js, Browser (Chrome) |

---

## 11. Responsibilities

| Team Member                | Role                            |
|----------------------------|----------------------------------|
| Ehsan Goodarzi             | Backend & Frontend Testing      |
| Gamified-Programming Team | Testing oversight, code reviews |

---

## 12. Schedule

| Phase               | Date Range      |
|---------------------|-----------------|
| Test Implementation | May 18–21, 2025 |
| Execution & Debug   | May 21–22, 2025 |
| Submission          | May 22, 2025    |

---

## 13. Risks and Contingencies

| Risk                              | Contingency Plan                              |
|-----------------------------------|-----------------------------------------------|
| Incomplete frontend test coverage | Add more Playwright scenarios if time permits |
| Backend logic change              | Re-run unit tests and update mocks            |
| File dependencies for Loader      | Mock all file I/O to maintain independence    |

---

## 14. Approvals

| Name                      | Role               | Signature |
|---------------------------|--------------------|-----------|
| Ehsan Goodarzi            | Developer / Tester | ✅         |
| Gamified-Programming Team | Supervisor         |           |

---
