ApplyTrack
A job application tracking dashboard built to help keep your job search organised. Add applications, follow their progress through a Kanban board, and review your application activity in one place.

Live Demo: https://applytrack-phi.vercel.app/
Features
- Dashboard overview – View application totals, interviews, offers, rejections, charts, and recent applications.
- Application management – Create, view, edit, and delete job application records.
- Kanban board – Organise applications by stage and drag cards between stages to update their status.
- Search and filtering – Find applications by company or role and filter by application status.
- Analytics – Review status distribution, monthly activity, application trends, role and company breakdowns, and calculated conversion metrics.
- Authentication – Sign up and sign in with email and password, or continue with Google.
- Password recovery – Request a password reset link and set a new password.
- Cloud database – Store application records in Supabase PostgreSQL.
- User data isolation – Application records are associated with the authenticated user's ID. Supabase Row Level Security (RLS) should enforce access at the database level.
- Local data import – Import saved applications from the browser's LocalStorage backup, with duplicate checks.
- Theme switching – Switch between dark and light themes; the selected theme is saved in the browser.
Tech Stack
Area	Technologies
Frontend	React 19, JavaScript, Tailwind CSS 4
Build tool	Vite
Routing	React Router
Backend services	Supabase
Database	PostgreSQL (through Supabase)
Authentication	Supabase Auth, Google OAuth
Charts	Recharts
Drag and drop	dnd-kit
Icons	Lucide React
Deployment	Vercel


Application Statuses
Applications can be tracked through these stages:
- Applied
- Screening
- Interview
- Offer
- Rejected
Getting Started
Prerequisites
- Node.js and npm
- A Supabase project
1. Clone the repository
git clone https://github.com/rudra-123-patel/ApplyTrack.git
cd ApplyTrack
2. Install dependencies
npm install
3. Configure environment variables
Create a .env.local file in the project root and add your Supabase project details:
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
The application also supports the legacy VITE_SUPABASE_ANON_KEY variable as a fallback.

Use the Supabase project URL and publishable key from your project settings. Never put a Supabase secret or service-role key in a frontend environment variable.
4. Configure Supabase
ApplyTrack uses Supabase Auth and a PostgreSQL table named applications.

The application code expects each application record to contain these fields:
Field	Purpose
id	Application record identifier
user_id	ID of the user who owns the record
legacy_id	Optional identifier used when importing older local records
company	Company name
role	Job title or role
location	Job location
job_type	Employment type
salary	Salary information
applied_date	Date the application was submitted
job_url	Link to the job listing
status	Current application stage
notes	Additional notes
created_at	Record creation timestamp
updated_at	Last update timestamp


Configure the table and its constraints in your Supabase project to match the fields used by the application. The import and demo-data upsert logic uses the (user_id, legacy_id) conflict target.
Row Level Security
Enable Row Level Security on the applications table and configure policies so an authenticated user can only select, insert, update, and delete rows where:
auth.uid() = user_id
For inserts, ensure the policy checks that the new row's user_id matches the authenticated user. For updates, enforce the same condition for both the existing row and the updated row.

The frontend also filters application queries by the signed-in user's ID. This is an additional application-level filter; it does not replace database RLS policies.
Authentication setup
In Supabase Authentication settings:
1. Enable Email authentication.
2. Enable Google as an OAuth provider if you want Google sign-in.
3. Add your local development URL and deployed app URL to the allowed redirect URLs.
4. Configure the Google OAuth client credentials in Supabase if using Google sign-in.
The app uses / as the Google OAuth redirect destination and /reset-password for password recovery.
5. Run the development server
npm run dev
Open the local URL printed by Vite in your terminal.
Available Scripts
Command	Description
npm run dev	Start the local development server
npm run build	Create a production build
npm run preview	Preview the production build locally
npm run lint	Run ESLint


Data and Privacy Notes
- Application records are written to the Supabase applications table and include the signed-in user's ID.
- The app loads records for the active user and filters database operations by that user ID.
- Database-level access control depends on correctly configured Supabase RLS policies. Keep those policies enabled in production.
- The browser LocalStorage key applytrack_applications_v1 is used as a legacy backup source for the import feature.
- The theme preference is stored separately in LocalStorage under applytrack_theme.
- Never commit .env.local, API secrets, or service-role keys.
Project Structure
applytracker/
├── public/
├── src/
│   ├── assets/
│   ├── components/       # Dashboard, forms, tables, Kanban, charts and modals
│   ├── context/          # Authentication, application and theme state
│   ├── data/             # Starter/demo application data
│   ├── hooks/            # Context hooks
│   ├── lib/              # Supabase client setup
│   ├── pages/            # Login, signup and password recovery pages
│   └── utils/            # Analytics, data adapters and status helpers
├── .env.example
├── package.json
└── vite.config.js
Screenshots
Add screenshots of the dashboard, applications view, Kanban board, and analytics page to a docs/screenshots/ folder, then embed them here. The source archive provided for this README did not contain product screenshots.
Deployment
The project is configured for Vercel deployment. Add the following environment variables to the Vercel project settings before deploying:
- VITE_SUPABASE_URL
- VITE_SUPABASE_PUBLISHABLE_KEY
The repository includes a Vercel rewrite configuration so client-side routes resolve to the app entry point.
License
No license file was included in the project archive. Add a LICENSE file if you want to specify how others may use, modify, or distribute this project.
