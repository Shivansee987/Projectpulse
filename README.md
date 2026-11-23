# ProjectPulse

### Intelligent Project Management & Scheduling Platform

**Plan Smarter. Manage Dependencies. Predict Project Timelines. Deliver with Confidence.**

ProjectPulse is a project management and scheduling platform designed to simplify project planning, task coordination, dependency management, and schedule tracking.

The platform aims to provide project managers and teams with better visibility into project progress through centralized dashboards, dependency visualization, Critical Path analysis, what-if simulations, risk assessment, and AI-powered insights.

**Project Status:** In Development
**Category:** Project Management & Scheduling
**Repository:** [Shivansee987/Projectpulse](https://github.com/Shivansee987/Projectpulse)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Objectives](#project-objectives)
3. [Key Features](#key-features)
4. [Technology Stack](#technology-stack)
5. [System Architecture](#system-architecture)
6. [Project Structure](#project-structure)
7. [Database Design](#database-design)
8. [Core Scheduling Concepts](#core-scheduling-concepts)
9. [Getting Started](#getting-started)
10. [Environment Configuration](#environment-configuration)
11. [Development Roadmap](#development-roadmap)
12. [Security Considerations](#security-considerations)
13. [Future Scope](#future-scope)
14. [Contributing](#contributing)
15. [License](#license)

---

## Project Overview

Managing complex projects requires coordinating multiple tasks, tracking dependencies, monitoring deadlines, and identifying potential delays.

Traditional project management approaches can make it difficult to understand task relationships and predict how changes in one task may affect the overall project timeline.

ProjectPulse aims to address these challenges through a centralized project management platform.

It is designed to help teams:

- Organize projects and tasks.
- Visualize task dependencies.
- Monitor project progress.
- Understand project schedules.
- Identify critical activities.
- Evaluate potential schedule changes.
- Make informed project management decisions.

The long-term vision is to evolve ProjectPulse into an intelligent scheduling and decision-support platform.

## Project Objectives

The primary objectives of ProjectPulse are:

- **Centralized Management:** Provide a single platform for organizing project-related information.
- **Task Coordination:** Improve task organization and coordination among team members.
- **Dependency Management:** Represent relationships between tasks visually.
- **Schedule Optimization:** Support project scheduling through established techniques such as the Critical Path Method.
- **Progress Monitoring:** Improve visibility into project status and deadlines.
- **Decision Support:** Help project managers evaluate schedule changes and potential risks.

---

## Key Features

### Current Implementation

The following interfaces and foundational components are part of the current implementation:

| Feature                      | Description                                                               |
| ---------------------------- | ------------------------------------------------------------------------- |
| Interactive Dashboard        | Centralized project overview with dashboard cards and widgets.            |
| Analytics Interface          | Dedicated interface for displaying project-related information.           |
| Project Management Interface | Structured project overview and navigation.                               |
| Task Management Interface    | Dedicated interface for task-related operations.                          |
| Dependency Visualization     | Graph-based interface for understanding task relationships.               |
| Navigation System            | Organized sidebar and application routing.                                |
| Backend Foundation           | Express.js application architecture with authentication module structure. |
| Database Integration         | PostgreSQL database integration through Neon and Prisma ORM.              |

### Planned Capabilities

The following capabilities are part of the development roadmap:

- Complete user registration and login functionality.
- Password hashing and JWT-based authentication.
- Protected backend API routes.
- Complete Project and Task CRUD operations.
- Automated project scheduling using the Critical Path Method (CPM).
- Forward Pass and Backward Pass calculations.
- Earliest Start (ES), Earliest Finish (EF), Latest Start (LS), and Latest Finish (LF) calculations.
- Slack calculation and Critical Path identification.
- Interactive Critical Path visualization.
- What-if simulation for task duration changes.
- Project delay and risk analysis.
- AI-powered project insights and recommendations.
- Complete frontend-backend integration.
- Application testing and production deployment.

---

## Technology Stack

ProjectPulse uses modern web development technologies to build a modular and scalable application.

| Technology   | Purpose                                       |
| ------------ | --------------------------------------------- |
| JavaScript   | Application development                       |
| React.js     | Component-based frontend development          |
| Vite         | Frontend development server and build tooling |
| Tailwind CSS | Utility-first styling                         |
| React Flow   | Interactive dependency graph visualization    |
| Node.js      | Backend JavaScript runtime                    |
| Express.js   | Backend framework and API routing             |
| PostgreSQL   | Relational database                           |
| Neon         | Cloud PostgreSQL hosting                      |
| Prisma ORM 6 | Database schema and client management         |
| Git          | Version control                               |
| GitHub       | Source code hosting and collaboration         |

---

## System Architecture

ProjectPulse follows a frontend-backend architecture that separates the user interface from server-side application logic and database operations.

### Architecture Overview

```text
                     PROJECTPULSE
                          |
             +------------+------------+
             |                         |
          FRONTEND                  BACKEND
             |                         |
       React.js + Vite             Node.js
             |                         |
       User Interfaces             Express.js
             |                         |
       +-----+------+              API Routes
       |     |      |                  |
    Dashboard Projects Tasks       Controllers
       |     |      |                  |
    Analytics Dependency Graph     Prisma ORM
                                      |
                                  PostgreSQL
                                      |
                                     Neon
```

### Frontend Layer

The frontend provides the user interface through which users interact with ProjectPulse.

Its major components include:

- Dashboard
- Analytics
- Projects
- Tasks
- Dependency Visualization
- Navigation and Routing

### Backend Layer

The backend is built using Node.js and Express.js.

It provides the application foundation for:

- API routing
- Controller organization
- Request processing
- Authentication module structure
- Database communication

### Database Layer

PostgreSQL stores structured application data. Prisma ORM provides the interface between backend application logic and the database.

Neon provides managed cloud PostgreSQL hosting.

The architecture is designed to support future scheduling, simulation, analytics, and AI services.

---

## Project Structure

```text
ProjectPulse/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   │
│   ├── package.json
│   └── ...
│
├── server/
│   ├── prisma/
│   │   └── schema.prisma
│   │
│   ├── src/
│   │   ├── controllers/
│   │   │   └── auth.controller.js
│   │   │
│   │   ├── routes/
│   │   │   └── auth.routes.js
│   │   │
│   │   └── app.js
│   │
│   ├── .env
│   ├── package.json
│   └── ...
│
├── README.md
└── .gitignore
```

*Note: The directory structure above highlights the main application areas. Additional files and modules may exist in the repository.*

---

## Database Design

ProjectPulse currently defines five primary Prisma models.

| Model      | Responsibility                                            |
| ---------- | --------------------------------------------------------- |
| User       | Stores user account information.                          |
| Project    | Stores project details, ownership, and deadlines.         |
| Task       | Stores task details, duration, and scheduling attributes. |
| Dependency | Represents relationships between dependent tasks.         |
| Simulation | Stores task duration simulation records.                  |

### Database Configuration

- **Database:** PostgreSQL
- **Hosting:** Neon
- **ORM:** Prisma 6

The relational database structure is designed to support project ownership, task organization, dependency relationships, and future scheduling functionality.

---

## Core Scheduling Concepts

ProjectPulse is designed to incorporate the Critical Path Method (CPM), a widely used project scheduling technique.

### Critical Path Method (CPM)

CPM identifies the longest sequence of dependent activities in a project. This sequence determines the minimum project completion time under the given task durations and dependency constraints.

### Scheduling Calculations

The planned scheduling engine will support:

| Concept              | Description                                                                |
| -------------------- | -------------------------------------------------------------------------- |
| Forward Pass         | Calculates earliest possible task timings.                                 |
| Backward Pass        | Calculates latest allowable task timings.                                  |
| Earliest Start (ES)  | Earliest time a task can begin.                                            |
| Earliest Finish (EF) | Earliest time a task can finish.                                           |
| Latest Start (LS)    | Latest time a task can begin without delaying the project.                 |
| Latest Finish (LF)   | Latest time a task can finish without delaying the project.                |
| Slack                | Amount of time a task can be delayed without affecting project completion. |
| Critical Path        | Sequence of critical activities that determines project duration.          |

### Future Scheduling Capabilities

The scheduling engine is planned to support:

- Automatic project schedule calculations.
- Critical task identification.
- Dependency-based timeline analysis.
- Schedule impact evaluation.
- What-if simulations.

*These scheduling calculations are planned capabilities and should not be considered fully implemented unless verified in the application.*

---

## Getting Started

Follow the instructions below to set up ProjectPulse locally.

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- Git
- A Neon PostgreSQL account or another PostgreSQL database

### 1. Clone the Repository

```bash
git clone https://github.com/Shivansee987/Projectpulse.git
```

Navigate to the project directory:

```bash
cd Projectpulse
```

### 2. Install Backend Dependencies

```bash
cd server
npm install
```

### 3. Install Frontend Dependencies

Open a terminal in the project root and run:

```bash
npm --prefix client install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `server` directory.

Configure the required backend environment variables:

```env
DATABASE_URL="YOUR_POSTGRESQL_CONNECTION_STRING"
JWT_SECRET="YOUR_LONG_RANDOM_SECRET"

# Optional configuration
JWT_EXPIRES_IN="1d"
PORT=5000
```

Create `client/.env.local` using `client/.env.example` as a reference.

For local development:

```env
VITE_API_URL=http://localhost:5000/api
```

For deployment, configure `VITE_API_URL` to point to the deployed backend API URL ending in `/api`.

### 5. Generate Prisma Client

From the server directory:

```bash
npx prisma generate
```

### 6. Synchronize the Database

```bash
npx prisma db push
```

This synchronizes the Prisma schema with the configured database.

### 7. Run the Application

Run the backend from the repository root:

```bash
npm --prefix server run dev
```

Open another terminal and run the frontend:

```bash
npm --prefix client run dev
```

The frontend and backend will run as separate development processes.

---

## Development Roadmap

ProjectPulse is actively under development.

### Completed Foundation

- [x] Initial frontend project setup
- [x] Dashboard interface
- [x] Navigation and routing structure
- [x] Analytics interface
- [x] Projects interface
- [x] Tasks interface
- [x] Dependency graph interface
- [x] Express.js backend foundation
- [x] Authentication module structure
- [x] Prisma schema implementation
- [x] Neon PostgreSQL integration
- [x] Database schema synchronization

### Upcoming Development

- [x] Complete registration and login functionality
- [x] Password hashing and JWT authentication
- [x] Protected API routes
- [x] Project CRUD APIs
- [x] Task CRUD APIs
- [x] CPM scheduling engine
- [x] Forward Pass and Backward Pass calculations
- [x] Critical Path calculation
- [x] What-if simulation engine
- [x] Risk analysis engine
- [x] AI-powered project insights
- [x] Complete frontend-backend integration
- [x] Application testing
- [x] Production deployment

---

## Security Considerations

Security is an important part of the ProjectPulse development process.

The planned security measures include:

- **Password Hashing:** Use bcrypt to hash user passwords before storing them.
- **JWT Authentication:** Use signed tokens for user authentication.
- **Protected Routes:** Restrict access to authorized API endpoints.
- **Environment Variables:** Store sensitive configuration outside source code.
- **Database Security:** Keep database credentials private.
- **Input Validation:** Validate incoming user data.
- **Error Handling:** Handle application errors consistently.

### Important Configuration Note

Never commit the following information to a public repository:

- Database connection strings
- JWT secrets
- Private API credentials
- Environment files containing sensitive values

`VITE_API_URL` is public frontend configuration because Vite embeds `VITE_*` variables into browser assets. Never store secrets in frontend environment variables.

---

## Future Scope

ProjectPulse aims to evolve into an intelligent project planning and decision-support platform.

Future development will focus on:

### 1. Intelligent Scheduling

Automate project timeline calculations using task durations and dependency relationships.

### 2. Critical Path Analysis

Identify activities that directly influence project completion time.

### 3. What-if Simulation

Evaluate how changes in task duration affect project deadlines.

### 4. Risk Assessment

Identify tasks and dependencies that may create scheduling risks.

### 5. AI-Powered Insights

Generate intelligent project observations and recommendations to support project managers.

These capabilities aim to improve project visibility, planning accuracy, and decision-making.

---

## Contributing

Contributions and suggestions are welcome as ProjectPulse continues to evolve.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request with a clear description.

---

## Repository Information

| Detail             | Information                                                       |
| ------------------ | ----------------------------------------------------------------- |
| Project Name       | ProjectPulse                                                      |
| Category           | Project Management / Scheduling                                   |
| Development Status | In Progress                                                       |
| Database           | PostgreSQL                                                        |
| Backend            | Node.js / Express.js                                              |
| ORM                | Prisma                                                            |
| Source Code        | [GitHub Repository](https://github.com/Shivansee987/Projectpulse) |

---

## License

A license has not yet been specified for this repository.

---

\<div align="center">

### ProjectPulse

**Plan Smarter. Track Better. Deliver Faster.**

*Built to make project planning more intelligent.*

\</div>


