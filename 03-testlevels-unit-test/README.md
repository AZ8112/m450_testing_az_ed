# Testing – Summary

## Task 1: Testing in our company

- **Test levels:** We have worked with unit tests and end-to-end tests (Playwright). We also test by hand in the browser.
- **When:** We test while coding. Tests also run automatically when we push code (CI pipeline).
- **QA team:** No. We test our own code. Our trainer reviews the code before it is merged.
- **Life cycle:** Write code → test locally → pull request → tests run automatically → review → merge

---

## Task 2: The terms

| Term                 | Question                     | Example                                   |
| -------------------- | ---------------------------- | ----------------------------------------- |
| **Testing approach** | What is our plan?            | Test early, automate tests                |
| **Testing levels**   | How big is the part we test? | Unit, Integration, System, Acceptance     |
| **Testing types**    | What do we test?             | Function, speed, security                 |
| **Techniques**       | How do we find test cases?   | Test the edge values (e.g. age 0 and 120) |
| **Tactics**          | What do we do right now?     | Run tests on every pull request           |

### How they connect

```
Approach → Levels → Types → Techniques → Tactics
(plan)     (where)  (what)  (how)        (do it)
```

The approach is the big plan. It decides the levels and types. Techniques help write the tests. Tactics are the concrete steps.
