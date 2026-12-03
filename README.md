
# The Fog: QA
### The Quality Assurance Hub

A centralized quality assurance platform for video game development. Create, track, update, and organize bug reports across games and gaming platforms.

---

## Overview

The Fog: QA is a web application designed to simplify the management of bug reports during video game development.

Game development involves constant testing, debugging, and iteration. As games grow in complexity, QA teams can encounter hundreds or even thousands of bugs across different platforms, game versions, and development stages.

The Fog: QA aims to provide developers and testers with a centralized location to document defects, communicate about reported issues, monitor resolution progress, and visualize quality assurance data.

## The Problem: Quality Assurance in Game Development

Quality assurance is an essential part of the game development lifecycle. However, managing feedback and tracking defects can become increasingly difficult as projects grow.

Without an organized reporting system, several problems can arise:

- Bug reports may be difficult to locate, organize, or track.
- Important information, such as reproduction steps, may be missing.
- Developers may struggle to prioritize critical issues.
- Testing teams may have difficulty communicating about individual reports.
- Project leads may lack an overview of testing progress.
- Platform-specific bugs may be difficult to identify and investigate.

### Industry Research

Research highlights the importance of effective quality assurance and feedback management within game development.

According to Sauce Labs' *2023 Gaming Experience Report*, which surveyed 150 game developers and 500 gamers:

| Statistic | Finding |
|---|---|
| **61%** | Of developers experienced pressure to release games before they were fully debugged or ready. |
| **55%** | Of developers reported receiving feedback without sufficient details or context. |
| **44%** | Of developers struggled with organizing and prioritizing beta-testing feedback. |
| **36%** | Of developers struggled to receive feedback in a timely manner. |
| **74%** | Of gamers avoid purchasing games from developers who have previously released buggy games. |

*Source: [Sauce Labs (2023), Gaming Experience Report](https://info.saucelabs.com/rs/468-XBT-687/images/Sauce_Labs_2023_Gaming_Experience_Report.pdf?).*

These findings demonstrate the importance of having an organized approach to bug reporting, communication, and defect management.

### The Proposed Solution

The Fog: QA addresses these challenges by providing a centralized reporting system with structured bug submissions, centralized data storage, communication tools, and visual analytics.

The goal is to make quality assurance information more accessible, organized, and actionable throughout game development.

---

## Features

### Analytics Dashboard

The Fog: QA provides a dashboard displaying quality assurance statistics from the past 30 days.

Available analytics include:

- Bug severity distribution.
- Bug status distribution.
- Reports grouped by game.
- Reports grouped by platform.
- Resolved reports.
- Reporting activity over time.
- Tester activity and report engagement.

The dashboard helps users identify trends, monitor outstanding issues, and gain an overview of QA progress.

![The Fog: QA Analytics Dashboard](./Frontend/Screenshots/DashboardScSt.png)

### Bug Report Discussion Board

Each bug report has an associated discussion board where users can read existing comments and contribute updates.

- View report details and existing comments.
- Post updates and additional information.
- Associate comments with the logged-in user.
- Prevent new comments on reports marked as resolved or closed.

This provides a centralized location for communication about individual defects.

![The Fog: QA Comment Board](./Frontend/Screenshots/CommentScSt.png)

### Bug Report Submission

Users can create their own bug reports through a structured submission form.

Reports include information such as:

- Bug title.
- Description.
- Steps to reproduce.
- Severity.
- Game.
- Gaming platform.
- Reporting user.

Reports are automatically associated with the authenticated user's account using their session information, ensuring that reports are attributed to the correct tester.

![The Fog: QA Bug Report Form](./Frontend/Screenshots/ReportFormScSt.png)

### Bug Tracking and Management

Bug reports are organized using severity and status classifications.

**Severity:**
- Low
- Medium
- High
- Critical

**Status:**
- Open
- In Progress
- Resolved
- Closed

These classifications help users distinguish between outstanding issues, work currently being investigated, and defects that have been addressed.

---

## Technology Stack

The application uses a separate frontend and backend architecture.

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| Vite | Frontend development environment |
| Node.js | Backend runtime |
| Express.js | Backend API |
| MySQL | Relational database |
| Chart.js | Analytics visualizations |
| React Chart.js 2 | React integration for Chart.js |
| Express Session | User session management |
| Bcrypt | Password hashing |
| CSS | Application styling |

---

## Database Design

The application uses a MySQL relational database to organize users, games, bug reports, and comments.

The primary database entities include:

- **Users:** Stores account information, roles, and authentication details.
- **Games:** Stores information about games being tested.
- **Bug Reports:** Stores defect descriptions, reproduction steps, severity, status, platform, and associated game and user.
- **Comments:** Stores discussion updates associated with individual bug reports and users.

Relationships between these entities allow reports and comments to be attributed to their respective users and games.

---

## How to Run It

### Prerequisites

Before running the application, ensure you have installed:

- Node.js and npm.
- MySQL Server.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/JacobSearles-Code/The-Fog-QA.git
cd The-Fog-QA
```

### 2. Install Dependencies

Open two separate terminals.

In the first terminal, navigate to the frontend directory:

```bash
cd Frontend
npm install
```

In the second terminal, navigate to the backend directory:

```bash
cd Backend
npm install
```

### 3. Configure the Database

Create the MySQL database and configure the backend environment variables.

Create a `.env` file in the backend directory with the required database credentials and session configuration.

Example:

```env
SQL_HOST=localhost
SQL_USER=your_username
SQL_PASSWORD=your_password
SQL_DATABASE=Fog_QA
SESSION_SECRET=your_session_secret
```

Ensure the database schema has been imported or created before starting the backend.

### 4. Start the Application

In the frontend terminal:

```bash
npm run dev
```

In the backend terminal:

```bash
npm run dev
```

Once both servers are running, open the local frontend URL provided by Vite, typically:

```text
http://localhost:5173
```

---

## Future Development

Given additional development time, I would like to expand The Fog: QA with the following features:

- **Hosted Deployment:** Host the application on my custom domain so development teams can access it without cloning the repository or installing dependencies.
- **Image and Video Attachments:** Allow testers to attach screenshots and recordings to bug reports to provide additional context.
- **Advanced Filtering:** Filter reports by game, platform, severity, status, and reporting user.
- **User Role Management:** Expand tester and administrator permissions to provide more control over report management.
- **Game Version Tracking:** Associate bug reports with specific game builds and versions.
- **Improved Analytics:** Introduce additional reporting metrics, including average resolution time and recurring defects.

---

## Project Goals

The primary goal of The Fog: QA is to demonstrate how a centralized quality assurance platform can improve the organization and management of bug reports within game development.

By combining structured reporting, user authentication, communication, relational database management, and visual analytics, the project demonstrates how full-stack web development can be applied to a real-world problem within the video game industry.
