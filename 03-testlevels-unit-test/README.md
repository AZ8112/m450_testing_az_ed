# Testing – Group Summary

**Group:** Keki + _(partner name)_
**Date:** 08.12.2026

---

## Task 1: Testing in our companies

### Keki – Noser Young

Projects: **NOA** (React/TypeScript frontend + Spring Boot backend) and **Mesol** (WordPress/WooCommerce shop).

| Question                       | Answer                                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| **Test levels we worked with** | Unit tests, end-to-end (E2E) tests with Playwright (moved from Cypress), manual testing in the browser        |
| **When are tests run**         | Locally while coding, and automatically in the CI pipeline (Bitbucket Pipelines) on every push / pull request |
| **Other checks in CI**         | Type check (`tsc --noEmit`), dead-code check (`knip`)                                                         |
| **Dedicated QA team?**         | No. Developers test their own code. The trainer reviews pull requests.                                        |
| **Testing life cycle**         | Write code → test locally → open pull request → pipeline runs tests → code review → merge to `develop`        |

**Mesol:** mostly manual testing on the local Docker setup, then auto-deploy from the `dev` branch and check it again there.

### _(Partner) – (company)_

| Question                       | Answer |
| ------------------------------ | ------ |
| **Test levels we worked with** |        |
| **When are tests run**         |        |
| **Dedicated QA team?**         |        |
| **Testing life cycle**         |        |

### What we noticed

- Small teams usually have **no separate QA team** – developers test themselves.
- Automated tests mostly run in the **CI pipeline**.
- Code review is also a kind of testing (static testing).

---

## Task 2: Sorting the terms

### Short definitions

| Term                   | What it means                                             | Examples                                                                                                            |
| ---------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Testing approach**   | The overall plan / strategy. _How do we test in general?_ | Risk-based testing, shift-left (test early), manual vs. automated, agile testing                                    |
| **Testing levels**     | _Where / at what size_ do we test? From small to big.     | Unit → Integration → System → Acceptance                                                                            |
| **Testing types**      | _What_ do we test?                                        | Functional, non-functional (performance, security, usability), regression, smoke test                               |
| **Testing techniques** | _How_ do we find good test cases?                         | Black box (equivalence classes, boundary values), white box (code coverage), experience-based (exploratory testing) |
| **Testing tactics**    | _Concrete actions_ for a specific situation               | Automate regression tests in CI, run smoke test after every deploy, exploratory session before release              |

### Testing levels in detail

| Level       | Tests what                          | Who                      |
| ----------- | ----------------------------------- | ------------------------ |
| Unit        | One function / component            | Developer                |
| Integration | Several parts working together      | Developer                |
| System      | The whole application               | Developer / QA           |
| Acceptance  | Does it do what the customer wants? | Customer / product owner |

### How they depend on each other

```
Testing approach   (the big plan)
      │
      ▼
Testing levels     (where do we test?)
      │
      ▼
Testing types      (what do we test on each level?)
      │
      ▼
Techniques         (how do we design the test cases?)
      │
      ▼
Tactics            (what exactly do we do right now?)
```

- The **approach** decides which **levels** and **types** are important.
  Example: risk-based approach → test the payment part very carefully.
- On every **level** you can test different **types**.
  Example: performance test on system level, functional test on unit level.
- **Techniques** are used to write the test cases for a level and type.
  Example: boundary values for a unit test of an age input.
- **Tactics** are the practical steps that put the approach into action.

### Example from our work (NOA)

| Term       | NOA                                                                |
| ---------- | ------------------------------------------------------------------ |
| Approach   | Automated tests in CI, developers test their own code              |
| Levels     | Unit + E2E (system)                                                |
| Types      | Functional, regression                                             |
| Techniques | Black box (Playwright clicks through the UI like a user)           |
| Tactics    | Pipeline runs on every pull request; PR must be green before merge |
