DDAS – Data Download Duplication Alert System

DDAS is an institutional system designed to prevent unnecessary duplicate dataset downloads by notifying users when a requested dataset may already exist within the institute.

CURRENT STATUS

This repository contains the React frontend prototype. It currently uses mock data and local storage and is prepared for FastAPI backend integration.

TECH STACK

React.js
JavaScript
Vite
React Router DOM
CSS
Fetch API
Local Storage

No TypeScript, Tailwind, Bootstrap, Material UI, Redux, Axios, Firebase or Next.js.

MAIN FEATURES

Authentication:
- Login and Signup
- Client-side validation
- Strong password validation
- Automatic USER role for new accounts
- Role-based navigation and protected routes

USER:
- Personal Dashboard
- Browse/search datasets
- Dataset details
- Download flow
- My Downloads
- My Alerts
- Profile

ADMIN:
- Institutional Dashboard
- Manage Datasets
- Manage Users
- Download Activity
- System Alerts
- Storage/Bandwidth statistics

DDAS FLOW

User selects dataset
→ Views dataset details
→ Requests download
→ Duplicate check is initiated
→ If a potential duplicate exists, an alert is shown
→ User can use the existing copy or continue downloading

Currently, duplicate detection is simulated using mock data. Actual file comparison, checksum generation and duplicate detection will be handled by the backend.

ARCHITECTURE

React UI
→ src/services/api.js
→ FastAPI Backend
→ Database / Storage

The API layer is kept separate so mock APIs can later be replaced with real backend APIs without major UI changes.

FRONTEND RESPONSIBILITIES

- UI and user interaction
- Client-side validation
- Routing
- Role-based interface
- API communication
- Displaying backend results
- Responsive design

BACKEND RESPONSIBILITIES

- Authentication
- Password hashing
- Authorization
- Database
- Dataset storage
- Checksum generation
- Duplicate detection
- Download records
- Alerts
- Institutional statistics

DESIGN

Background: #F7F7F3
Primary: #234E5A
Sage: #6F8F72
Gold: #C49A5A
Text: #263238
Cards: #FFFFFF
Borders: #D9D8D0

The interface is responsive and supports light/dark mode.

CURRENTLY COMPLETED

- React/Vite setup
- Authentication UI
- Role separation
- Protected routes
- User and Admin dashboards
- Dataset browsing/details
- Download flow
- Duplicate alert UI
- User downloads/alerts
- Admin management pages
- Responsive UI
- Theme system
- Mock API/data layer

PENDING

- FastAPI integration
- Real authentication and authorization
- Database integration
- Real dataset storage
- Real checksum/duplicate detection
- Real downloads and alerts
- Production deployment

RUNNING THE PROJECT

npm install
npm run dev

IMPORTANT

This is currently a frontend prototype. Mock authentication and frontend role checks are not production security. Actual authentication and authorization must be enforced by the backend.

Do not commit real passwords, API keys, database credentials, .env files or private institutional data.
