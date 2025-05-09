# Weekly Meeting Notes

Meeting notes for each development week of the SureSight project. These notes reflect planning decisions, development progress, and team coordination throughout Sprints 1 and 2.

---

## Week 1 (March 1 – March 7)

**Meeting Dates:** March 1, March 5  
**Topics Discussed:**
- Outlined initial project scope and deliverables
- Assigned project roles: backend, frontend, documentation, and testing
- Set up version control and repository structure on GitHub
- Initialized Supabase backend and configured project-level authentication

**Action Items:**
- Resolve Supabase configuration and authentication setup issues
- Define schema for users table and session tracking
- Begin basic UI layout sketches in React

---

## Week 2 (March 8 – March 14)

**Meeting Date:** March 10  
**Topics Discussed:**
- Completed initial backend authentication configuration
- Debugged issues with Supabase JWT handling and redirect behavior
- Reviewed draft wireframes for login and dashboard screens

**Action Items:**
- Connect frontend to authentication service
- Establish reusable component structure in React
- Improve developer documentation for environment setup

---

## Week 3 (March 15 – March 21)

**Topics Discussed:**
- Developed registration and login forms with client-side validation
- Set up role-based access control within Supabase policies (RLS)
- Discussed dashboard layout and user navigation logic

**Action Items:**
- Finalize authentication flow between frontend and backend
- Create skeleton structure for dashboard pages
- Write setup scripts for database initialization

---

## Week 4 (March 22 – March 28)

**Topics Discussed:**
- Connected Supabase session data to React app state
- Began working on user reporting and visualization features
- Reviewed API strategy for internal services

**Action Items:**
- Continue frontend state management using context/provider pattern
- Test user data flow from login to dashboard rendering
- Prepare a working demo for sprint midpoint review

---

## Week 5 (March 29 – April 4)

**Topics Discussed:**
- Completed MVP for user authentication and navigation
- Connected database data to frontend dashboard
- Internal walkthrough of dashboard features

**Action Items:**
- Polish UI/UX for Sprint 1 deliverables
- Begin documenting Supabase tables, triggers, and roles
- Prepare for Sprint 1 code freeze and review

---

## Week 6 (April 5 – April 11)

**Topics Discussed:**
- Sprint 1 wrap-up and testing
- Performed internal QA on login, registration, and dashboard modules
- Team retrospection on development speed and issues

**Action Items:**
- Improve documentation for local setup and deployment
- Begin Sprint 2 planning: feature backlog refinement
- Outline image upload and Gemini API goals

---

## Week 7 (April 12 – April 18)

**Sprint 2 Kickoff**  
**Topics Discussed:**
- Defined requirements for image upload and processing
- Chose Google Gemini API for damage analysis
- Discussed backend routing and image storage via Supabase buckets

**Action Items:**
- Build image upload component and API endpoint
- Connect Supabase storage triggers to backend processing
- Define Gemini integration strategy (input/output format)

---

## Week 8 (April 19 – May 1)

**Topics Discussed:**
- Completed backend logic for file uploads and Gemini request routing
- Implemented unit tests for backend functions
- Finalized user dashboard with editable fields and live data update

**Action Items:**
- Achieve 75%+ backend test coverage
- Validate Gemini response integration with frontend
- Final code review and deployment of Sprint 2 deliverables

---

_Highlights:_
- Significant improvements in test coverage and documentation
- Full integration of user dashboard, uploads, and machine learning analysis
- Increased team efficiency and clearer task delegation between sprints
