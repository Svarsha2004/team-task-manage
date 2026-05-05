================================================================
TASKFLOW — TEAM TASK MANAGER
Full-Stack Web Application
================================================================

LIVE URL
--------
[Replace this with your Netlify/Railway URL after deployment]
Example: https://your-app-name.netlify.app


GITHUB REPOSITORY
-----------------
[Replace this with your GitHub repository link]
Example: https://github.com/yourusername/team-task-manager


================================================================
PROJECT OVERVIEW
================================================================

TaskFlow is a full-stack Team Task Manager web application that
allows users to create projects, assign tasks to team members,
and track progress in real time. The application includes
role-based access control (Admin and Member roles), a live
dashboard, and complete task lifecycle management.

Built as a single-file web application using HTML, CSS, and
Vanilla JavaScript with localStorage as the data persistence
layer — making it fully functional with zero dependencies and
deployable on any static hosting platform.


================================================================
KEY FEATURES
================================================================

1. AUTHENTICATION
   - User Signup with name, email, password, and role selection
   - User Login with email and password validation
   - Session-based access (role persists during session)
   - Demo accounts for quick testing:
     Admin  → admin@demo.com  / admin123
     Member → member@demo.com / member123

2. ROLE-BASED ACCESS CONTROL
   - Admin role:
     * Create, edit, and delete projects
     * Create, edit, and delete tasks
     * Assign tasks to any team member
     * Full access to all pages
   - Member role:
     * View all projects and tasks
     * Update status of tasks assigned to them
     * Cannot create or delete projects/tasks

3. PROJECT MANAGEMENT
   - Create projects with name and description
   - View all projects in a card grid layout
   - Progress bar showing percentage of completed tasks
   - Member avatars showing who is working on each project
   - Edit and delete projects (Admin only)

4. TASK MANAGEMENT
   - Create tasks with name, description, project, assignee,
     status, and due date
   - Task statuses: To Do, In Progress, Done
   - Automatic Overdue detection based on due date
   - Filter tasks by status (All / To Do / In Progress / Done / Overdue)
   - Filter tasks by project
   - Cycle through task statuses with one click
   - Edit and delete tasks (Admin only)

5. DASHBOARD
   - Live stats: Total Projects, Total Tasks, Completed, Overdue
   - Recent tasks list with project and assignee info
   - Status breakdown chart with visual progress bars

6. TEAM PAGE
   - View all registered team members
   - Shows each member's role, email, and task statistics


================================================================
TECH STACK
================================================================

Frontend         : HTML5, CSS3, Vanilla JavaScript (ES6+)
Styling          : Custom CSS with CSS Variables (dark theme)
Data Storage     : localStorage (browser-based persistence)
Authentication   : Custom auth logic with role validation
Fonts            : Google Fonts (Syne + DM Sans)
Deployment       : Netlify / Railway (static hosting)
Dependencies     : None (zero external libraries)


================================================================
PROJECT STRUCTURE
================================================================

team-task-manager.html   (entire application — single file)
README.txt               (this file)


================================================================
HOW TO RUN LOCALLY
================================================================

Option 1 (simplest):
  1. Download team-task-manager.html
  2. Double-click the file to open it in any browser
  3. The app runs immediately — no setup needed

Option 2 (using a local server):
  1. Install VS Code + Live Server extension
  2. Open the folder in VS Code
  3. Right-click the HTML file → "Open with Live Server"
  4. App opens at http://localhost:5500


================================================================
HOW TO DEPLOY
================================================================

On Netlify (recommended for static apps):
  1. Go to netlify.com and sign up (free)
  2. Click "Add new site" → "Deploy manually"
  3. Drag and drop the HTML file onto the Netlify dashboard
  4. Your live URL is generated instantly

On Railway:
  1. Go to railway.app and sign up (free tier available)
  2. Create a new project → "Deploy from GitHub repo"
  3. Connect your GitHub repository
  4. Railway auto-detects and deploys the static file
  5. Copy the generated live URL from the Railway dashboard


================================================================
HOW TO USE THE APP
================================================================

Step 1 — Sign up or log in
  Use the demo credentials above or create a new account.

Step 2 — Create a project (Admin)
  Go to Projects → click "+ New Project" → fill in name and
  description → click Save.

Step 3 — Create tasks (Admin)
  Go to Tasks → click "+ New Task" → fill in task name,
  select a project, assign to a team member, set a due date
  → click Save.

Step 4 — Track progress
  View the Dashboard for live stats and recent activity.
  Filter tasks by status or project on the Tasks page.

Step 5 — Update task status
  Any user assigned a task can click "Update" on that task
  to cycle its status: To Do → In Progress → Done.


================================================================
VALIDATIONS & RELATIONSHIPS
================================================================

- Email must be unique — duplicate registrations are rejected
- Password minimum length: 6 characters
- Task requires a project and assignee (cannot be blank)
- Project name is required
- Tasks are linked to projects — deleting a project removes
  all its associated tasks automatically
- Overdue tasks are auto-detected: any task past its due date
  that is not marked Done is flagged as Overdue
- Members can only update tasks assigned to them


================================================================
DEMO CREDENTIALS
================================================================

Role    | Email              | Password
--------|--------------------|---------
Admin   | admin@demo.com     | admin123
Member  | member@demo.com    | member123

Additional demo members (pre-seeded in app):
  raj@demo.com    / raj123
  priya@demo.com  / priya123


================================================================
AUTHOR & SUBMISSION
================================================================

Submitted for  : Candidate Nomination — Full Stack Assignment
Assignment     : Team Task Manager (Full-Stack)
Timeline       : Completed within 1–2 days as specified


================================================================
