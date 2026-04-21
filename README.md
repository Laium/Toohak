# Toohak — 

---

## What is Toohak?

Toohak is a Kahoot-inspired quiz platform built as a university software engineering project. Students develop the **backend JavaScript/TypeScript server**, while a separately provided frontend consumes it via a defined HTTP API.

---

## Language & Technologies

- **JavaScript (ES6+)** transitioning to **TypeScript** from Iteration 2 onward
- **Node.js** with the **Express** framework for the HTTP server
- **Jest** for unit and integration testing
- **ESLint** for code style enforcement
- **JSON** for data persistence
- **GitLab CI/CD** for continuous integration pipelines

---

## Key Techniques

### Data Modelling
A shared in-memory `dataStore` object (later persisted to JSON) holds all application state — users, quizzes, and sessions. Students must design this structure themselves based on the functional interface.

### Function-Based Architecture
Core logic is split across three files by domain:
- `auth.js/ts` — authentication and user management
- `quiz.js/ts` — quiz CRUD operations
- `other.js/ts` — utilities like `clear`

### REST API Design
From Iteration 2, all functionality is exposed as HTTP endpoints following REST conventions (GET, POST, PUT, DELETE), versioned with `/v1` and `/v2` prefixes.

### Test-Driven Development (TDD)
The project enforces a strict TDD workflow — test commits must appear in git history **before** implementation commits. Tests are black-box and written against the interface, not internal implementation details.

### User Session Management
Iteration 2 introduces token-based sessions to replace raw user IDs, allowing multi-session support and meaningful logout. By Iteration 3, tokens move to HTTP headers, session IDs are hashed/randomised, and passwords are stored as hashes.

### Error Handling with Exceptions
Iteration 3 refactors error handling so that application logic throws exceptions rather than returning error objects — keeping HTTP status codes (`400`, `401`, `403`) confined to `server.ts`.

### State Machines
A quiz session progresses through a defined set of states: `LOBBY → QUESTION_COUNTDOWN → QUESTION_OPEN → QUESTION_CLOSE → ANSWER_SHOW → FINAL_RESULTS → END`, driven by admin actions.


## Learning Outcomes

1. **Full-stack backend development** — designing and building a RESTful server from scratch in JavaScript/TypeScript.
2. **Software testing** — writing black-box unit tests and HTTP integration tests using Jest, following TDD practices.
3. **Version control & CI/CD** — using Git branches, merge requests, commit discipline, and GitLab pipelines with linting automation.
4. **Collaborative software engineering** — working in teams using issue boards, standups, meeting minutes, and code review via merge requests.
5. **Software design principles** — separation of concerns (HTTP layer vs. application logic), abstraction, exception-based error handling, and iterative refactoring.
6. **Security fundamentals** — hashed password storage, session token obfuscation, and secure HTTP header token handling.
7. **Requirements engineering** — eliciting user requirements, writing user stories, creating use cases and state diagrams for future feature planning.
8. **Deployment** — deploying a live backend to a public web server (Vercel) and managing environment-specific concerns.
