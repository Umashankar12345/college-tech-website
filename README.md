# College Online Examination System

A full-stack web application designed to help colleges conduct online examinations, manage students and questions, evaluate submissions, and publish results.

> **Project status:** Planning / initial development  
> Update this README as features are implemented and verified.

---

## Table of Contents

- [Overview](#overview)
- [Goals](#goals)
- [Features](#features)
- [User Roles](#user-roles)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [How the Examination Works](#how-the-examination-works)
- [API Design](#api-design)
- [Database Design](#database-design)
- [Git and GitHub Workflow](#git-and-github-workflow)
- [Asana Project Management](#asana-project-management)
- [Testing](#testing)
- [Security Considerations](#security-considerations)
- [Deployment](#deployment)
- [Screenshots](#screenshots)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Team](#team)
- [License](#license)
- [Contact](#contact)

---

## Overview

The College Online Examination System provides a central place for students to take assessments and for administrators or faculty members to manage examinations. Students can sign in, view available tests, answer questions within a time limit, submit their work, and review published results. Authorized staff can create tests, manage questions, schedule examinations, and review performance.

The exact features and workflows should be adapted to the requirements of the college.

## Goals

- Make online examinations easier to organize and conduct.
- Give students a clear and accessible test-taking experience.
- Reduce manual work involved in objective-question evaluation.
- Help faculty manage tests, questions, and results.
- Keep examination and student data protected.
- Provide a maintainable codebase that a development team can extend.

## Features

### Student

- Student registration and login.
- Student profile and dashboard.
- View available and scheduled examinations.
- Read examination instructions before starting.
- Attempt objective questions (MCQs).
- Navigate between questions.
- View remaining time during an examination.
- Submit answers before the deadline.
- View results when they are published.

### Faculty / Examiner

- Secure faculty login.
- Create, edit, and manage examinations.
- Add, update, and remove questions.
- Configure test duration, marks, and availability.
- Review submissions and student performance.
- Publish results.

### Administrator

- Manage student and faculty accounts.
- Assign roles and permissions.
- Manage examinations and platform settings.
- View system-level activity and reports.

### Examination

- Timed examinations.
- Single-answer MCQ support in the initial version.
- Automatic evaluation for supported objective questions.
- Submission when the student finishes or time expires.
- Result and score generation.
- Validation to prevent unauthorized access to tests.

> Features such as negative marking, random question order, coding questions, proctoring, certificates, and advanced analytics are optional extensions. Add them only after they are implemented and tested.

## User Roles

| Role | Main permissions |
|---|---|
| Student | View eligible tests, attempt tests, view published results |
| Faculty / Examiner | Create and manage assigned tests and questions, review results |
| Administrator | Manage users, roles, platform settings, and overall activity |

Access should be enforced by the backend, not only by hiding frontend buttons.

## Technology Stack

The proposed stack is:

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React.js | User interface |
| Styling | Tailwind CSS | Responsive design |
| Backend | Node.js | Server-side JavaScript runtime |
| API framework | Express.js | REST API and routing |
| Database | MongoDB | Store users, tests, questions, and submissions |
| Authentication | JWT and password hashing | Login and protected access |
| Version control | Git and GitHub | Source code and collaboration |
| Project management | Asana | Tasks, owners, and milestones |
| Frontend hosting | Vercel (planned) | Host the frontend |
| Backend hosting | Render (planned) | Host the API |

These are planned choices. Update this section if the implementation uses different technologies.

## System Architecture

```text
Student / Faculty / Admin
          |
          v
   React Frontend
          |
       HTTP API
          |
          v
   Node.js + Express
          |
   Authentication
   Authorization
   Exam Services
   Result Services
          |
          v
       MongoDB
```

The frontend displays pages and sends requests to the backend. The backend validates requests, checks permissions, applies examination rules, and reads or writes data in MongoDB.

## Project Structure

A possible repository structure is:

```text
college-online-examination-system/
|
|-- client/                       # React frontend
|   |-- public/
|   |-- src/
|       |-- assets/
|       |-- components/
|       |-- pages/
|       |-- hooks/
|       |-- services/              # API client functions
|       |-- context/
|       |-- App.jsx
|       |-- main.jsx
|   |-- package.json
|
|-- server/                       # Node.js + Express backend
|   |-- config/
|   |-- controllers/
|   |-- middleware/
|   |-- models/
|   |-- routes/
|   |-- services/
|   |-- utils/
|   |-- app.js
|   |-- server.js
|   |-- package.json
|
|-- docs/                         # Project documentation
|-- .gitignore
|-- README.md
```

This is a suggested structure, not a claim about files that already exist. Adjust it to match the actual repository.

## Getting Started

### Prerequisites

Install the following before running the project:

- Node.js (use a current supported LTS release).
- npm (included with Node.js).
- MongoDB local server or a MongoDB Atlas database.
- Git.
- Visual Studio Code or another code editor.

Check your installations:

```bash
node --version
npm --version
git --version
```

### Clone the repository

Replace `YOUR_GITHUB_USERNAME` with the GitHub account or organization that owns the repository.

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/college-online-examination-system.git
cd college-online-examination-system
```

### Install dependencies

If the project has separate frontend and backend packages:

```bash
cd client
npm install

cd ../server
npm install
```

If your repository uses a different structure, follow the package setup in its folders.

## Environment Variables

Create a `.env` file inside the backend folder. Use the variable names expected by your application.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Important:

- Replace example values with your own local configuration.
- Never commit `.env` files, database credentials, or secret keys.
- Add `.env` to `.gitignore`.
- Provide a safe `.env.example` file with placeholder values for teammates.

Example `.gitignore` entries:

```gitignore
node_modules/
.env
.env.*
!.env.example
dist/
build/
coverage/
```

## Running the Application

The exact scripts depend on the `package.json` files in the project.

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in a second terminal:

```bash
cd client
npm run dev
```

Open the local frontend URL printed by the frontend development server (commonly `http://localhost:5173`). The backend API may run at `http://localhost:5000` if configured that way.

If `npm run dev` is not defined, inspect the folder's `package.json` and use the script that is actually available.

## How the Examination Works

A typical student workflow:

1. The student signs in.
2. The dashboard displays examinations available to that student.
3. The student opens a test and reads its instructions.
4. The student starts the test; the server records the attempt and start time.
5. The student selects answers and moves between questions.
6. The application saves answers according to the chosen save strategy.
7. The student submits the test, or the server closes the attempt when time expires.
8. The backend evaluates supported objective questions.
9. The result is made available according to the examination's result-publication settings.

The server should be the authority for examination timing, eligibility, answer validation, and final scoring. Do not rely only on a browser timer.

## API Design

The following is a proposed REST API outline. Actual routes may differ as development progresses.

| Method | Example endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register an account |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Get the signed-in user's profile |
| GET | `/api/exams` | List exams the user may access |
| GET | `/api/exams/:id` | Get exam details and permitted questions |
| POST | `/api/exams/:id/start` | Start an examination attempt |
| PUT | `/api/attempts/:id/answers` | Save an answer |
| POST | `/api/attempts/:id/submit` | Submit an attempt |
| GET | `/api/results` | List results available to the user |
| POST | `/api/admin/exams` | Create an examination (authorized staff) |
| POST | `/api/admin/exams/:id/questions` | Add a question (authorized staff) |

Protect private endpoints with authentication and role/ownership checks. Never expose correct answers to students before the examination's permitted release time.

## Database Design

A possible MongoDB data model:

### User

- `_id`
- `name`
- `email`
- `passwordHash`
- `role` (student, faculty, admin)
- `createdAt`

### Exam

- `_id`
- `title`
- `description`
- `durationMinutes`
- `totalMarks`
- `startAt`
- `endAt`
- `status`
- `createdBy`

### Question

- `_id`
- `examId`
- `questionText`
- `options`
- `correctAnswer` (kept private from student-facing responses)
- `marks`

### Attempt

- `_id`
- `examId`
- `studentId`
- `startedAt`
- `submittedAt`
- `answers`
- `status`
- `score`

The final schema should include appropriate validation, indexes, and references. Store password hashes rather than plain-text passwords. Consider whether questions should be embedded in an exam or stored in a separate collection based on the application's requirements.

## Git and GitHub Workflow

Use GitHub to maintain source code and collaborate safely.

### Suggested branches

```text
main
develop
feature/authentication
feature/student-dashboard
feature/exam-management
feature/exam-attempt
feature/result-management
```

Protect `main` and merge changes through reviewed Pull Requests where possible.

### Common Git commands

Check repository status:

```bash
git status
```

Create and switch to a feature branch:

```bash
git switch -c feature/student-dashboard
```

Stage and commit changes:

```bash
git add .
git commit -m "Add student dashboard"
```

Push the branch:

```bash
git push -u origin feature/student-dashboard
```

Then open a Pull Request on GitHub, describe the change, request a review, resolve feedback, and merge when approved.

### Commit message examples

- `feat: add student registration`
- `feat: create exam management API`
- `fix: validate exam submission`
- `docs: update project setup instructions`
- `test: add authentication tests`

Do not commit passwords, API keys, database dumps, `node_modules`, or personal student data.

## Asana Project Management

Use Asana to plan work, assign responsibilities, set deadlines, and track progress.

### Suggested project sections

1. Project Planning
2. UI/UX Design
3. Frontend Development
4. Backend Development
5. Database and API Integration
6. Testing and Bug Fixes
7. Deployment
8. Documentation

### Suggested tasks

| Task | Suggested owner |
|---|---|
| Gather college requirements | Project team |
| Design wireframes and UI | UI/UX or frontend developer |
| Set up repository and project structure | Team lead |
| Build registration and login | Backend + frontend developers |
| Build student dashboard | Frontend developer |
| Create exam and question APIs | Backend developer |
| Build examination interface and timer | Frontend + backend developers |
| Implement scoring and results | Backend developer |
| Test roles, exam flow, and edge cases | QA / project team |
| Deploy and write final documentation | Assigned team members |

For each task, add a clear description, one owner, a due date, priority, and acceptance criteria. Keep task statuses up to date and link relevant GitHub Pull Requests.

## Testing

Test the application at multiple levels.

### Important test cases

- Valid and invalid registration/login.
- Duplicate email registration.
- Access to protected pages without signing in.
- Students cannot access admin-only operations.
- Only eligible students can start an examination.
- Examination cannot be submitted twice.
- Time expiry is enforced by the server.
- Invalid question IDs and answers are rejected.
- Scores are calculated correctly.
- Students can view only their own permitted results.
- Empty, slow, or interrupted network requests are handled clearly.

Add automated unit, integration, and end-to-end tests as the project develops. Document the commands used to run tests in the relevant `package.json` files.

## Security Considerations

Because this application handles student accounts and examination records:

- Hash passwords with a suitable password-hashing library.
- Keep secrets in environment variables.
- Validate and sanitize incoming data.
- Enforce role-based authorization on the backend.
- Check that users own the exam attempts and results they access.
- Keep answer keys private until results may be released.
- Enforce exam deadlines and submission rules on the server.
- Use HTTPS in production.
- Apply rate limiting to sensitive endpoints such as login.
- Avoid logging passwords, tokens, or sensitive student information.
- Back up the database and restrict access to backups.

## Deployment

Planned deployment approach:

- **Frontend:** Vercel.
- **Backend:** Render or another Node.js hosting provider.
- **Database:** MongoDB Atlas.

Before deployment:

1. Configure production environment variables.
2. Set the production frontend URL in backend CORS settings.
3. Set the production API URL in the frontend.
4. Restrict database network access and database user permissions.
5. Verify authentication, authorization, and exam timing in production.
6. Test the complete student and administrator workflows.
7. Confirm that secrets and `.env` files are not in the GitHub repository.

Deployment providers and configuration may change depending on college requirements.

## Screenshots

Add screenshots as the UI is completed. Store them in a folder such as `docs/screenshots/` and link them here.

Suggested screenshots:

- Student login and registration.
- Student dashboard.
- Available examinations.
- Examination question page with timer.
- Result page.
- Faculty examination-management page.
- Administrator dashboard.

Example Markdown image syntax:

```md
![Student Dashboard](docs/screenshots/student-dashboard.png)
```

## Roadmap

Track progress honestly. Mark an item complete only after it has been implemented and tested.

- [ ] Confirm requirements with the college.
- [ ] Create GitHub repository and branch strategy.
- [ ] Create Asana project and assign tasks.
- [ ] Design UI wireframes.
- [ ] Set up frontend and backend.
- [ ] Configure MongoDB.
- [ ] Implement authentication and roles.
- [ ] Build student dashboard.
- [ ] Build exam and question management.
- [ ] Build timed examination workflow.
- [ ] Implement automatic evaluation for MCQs.
- [ ] Build result and reporting pages.
- [ ] Add automated tests.
- [ ] Review security and accessibility.
- [ ] Deploy the application.
- [ ] Add screenshots and final documentation.

## Contributing

Contributions from project team members are welcome.

1. Check the Asana board for an assigned task.
2. Discuss major changes with the team before starting.
3. Create a feature branch from the agreed development branch.
4. Make focused changes and test them locally.
5. Commit with a clear message.
6. Push your branch and open a Pull Request.
7. Explain what changed and how it was tested.
8. Request a review and address feedback before merging.

Please do not push directly to `main` unless the team has explicitly agreed to do so.

## Team

Add the actual project members and responsibilities here.

| Name | Role | GitHub |
|---|---|---|
| Add team member name | Project lead / developer | Add GitHub profile link |
| Add team member name | Frontend developer | Add GitHub profile link |
| Add team member name | Backend developer | Add GitHub profile link |
| Add team member name | QA / documentation | Add GitHub profile link |

## License

Choose and add a license after confirming the college or team's requirements. If the project is intended to be open source, an MIT License is one possible option. Do not claim a license has been applied until a `LICENSE` file is added to the repository.

## Contact

For questions or project-related feedback, contact the project team:

- **Project:** College Online Examination System
- **Email:** Add an official project/team email
- **GitHub:** Add the repository URL

---

**Note:** This README is a comprehensive starter document. Replace placeholders, remove features that are out of scope, and update setup commands, API routes, screenshots, team details, and project status so that this documentation always matches the actual code.
