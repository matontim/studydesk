# StudyDesk

**A full-stack academic planner designed to help students organize coursework, manage assignments, and keep track of deadlines.**

StudyDesk was inspired by my experience as a university student managing coursework across multiple platforms. The goal is to create a centralized workspace that combines assignment management, subject organization, and calendar planning in one application.

**[View Deployed Application](https://matontim.github.io/studydesk/)** · **[Portfolio Project](https://portfolio-henna-gamma-37.vercel.app/projects/study-desk)** · **[GitHub Repository](https://github.com/matontim/studydesk)**

*The deployed application is an early version and is still under development.*

## Features

- **Assignment Management:** Create, organize, and track coursework and deadlines
- **Subject Organization:** Group assignments by academic subject
- **Due Soon Board:** Keep upcoming deadlines visible
- **Calendar:** View assignments in weekly and monthly layouts
- **Custom Interface:** A skeuomorphic design inspired by physical planners

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express |
| Current Data Storage | JSON files, localStorage |
| Version Control | Git, GitHub |

## Engineering Design & Development

StudyDesk is being developed with an emphasis on maintainability, data integrity, security, and practical software engineering principles.

The planned architecture separates the frontend, backend API, and data layer to make the application easier to maintain and extend. The backend will be organized into modular routes, controllers, services, and database-access components.

Key engineering improvements include:

- **Relational Data Modeling:** Migrating to PostgreSQL to support structured relationships between users, subjects, and assignments
- **REST API Design:** Establishing consistent API endpoints and separating application logic from data access
- **Authentication & Security:** Implementing password hashing, secure session management, and resource-level authorization
- **Code Quality & Testing:** Introducing TypeScript, automated testing, and consistent linting and formatting
- **Deployment & Infrastructure:** Using Docker for containerization and GitHub Actions for continuous integration and deployment

## Project Status

StudyDesk is an active development project. The current focus is reviewing the existing architecture, documenting application behavior, and designing the PostgreSQL database structure before beginning the backend improvements.
