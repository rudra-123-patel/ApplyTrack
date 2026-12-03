# ApplyTrack

A job application tracking dashboard built to help keep your job search organised. Add applications, follow their progress through a Kanban board, and review your application activity in one place.

**Live Demo:** https://applytrack-phi.vercel.app/

## Features

- **Dashboard Overview** – View application totals, interviews, offers, rejections, charts, and recent applications.
- **Application Management** – Create, view, edit, and delete job application records.
- **Kanban Board** – Organise applications by stage and drag cards between stages to update their status.
- **Search & Filtering** – Find applications by company or role and filter by application status.
- **Analytics** – Review status distribution, monthly activity, application trends, and conversion metrics.
- **Authentication** – Sign up and sign in using email and password or Google OAuth.
- **Password Recovery** – Request a password reset link and set a new password.
- **Cloud Database** – Store application records in Supabase PostgreSQL.
- **User Data Isolation** – Application records are associated with the authenticated user's ID, with database access controlled through Row Level Security (RLS).
- **Local Data Import** – Import saved applications from browser LocalStorage with duplicate protection.
- **Theme Switching** – Switch between dark and light themes.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript, Tailwind CSS 4 |
| Build Tool | Vite |
| Routing | React Router |
| Backend Services | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth, Google OAuth |
| Charts | Recharts |
| Drag & Drop | dnd-kit |
| Icons | Lucide React |
| Deployment | Vercel |

## Application Statuses

Applications can be tracked through these stages:

- Applied
- Screening
- Interview
- Offer
- Rejected

## Getting Started

### Prerequisites

- Node.js
- npm
- A Supabase account and project

### 1. Clone the Repository

```bash
git clone https://github.com/rudra-123-patel/ApplyTrack.git
cd ApplyTrack
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the project root:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
```

The application also supports `VITE_SUPABASE_ANON_KEY` as a fallback.

Use your Supabase project URL and publishable key. Never expose your Supabase secret or service-role key in frontend environment variables.

### 4. Configure Supabase

ApplyTrack uses Supabase Authentication and a PostgreSQL table named `applications`.

The application expects the following fields:

| Field | Description |
|---|---|
| `id` | Application record identifier |
| `user_id` | ID of the user who owns the record |
| `legacy_id` | Optional identifier for imported records |
| `company` | Company name |
| `role` | Job title |
| `location` | Job location |
| `job_type` | Employment type |
| `salary` | Salary information |
| `applied_date` | Application date |
| `job_url` | Job listing URL |
| `status` | Current application status |
| `notes` | Additional notes |
| `created_at` | Record creation timestamp |
| `updated_at` | Last update timestamp |

Configure your Supabase table and constraints to match the application fields. The import and demo-data upsert logic uses `(user_id, legacy_id)` as its conflict target.

### Row Level Security (RLS)

Enable Row Level Security on the `applications` table.

Configure policies so authenticated users can only access their own records using:

```sql
auth.uid() = user_id
```

Apply appropriate policies for SELECT, INSERT, UPDATE, and DELETE operations. For inserts and updates, ensure the new or updated `user_id` matches the authenticated user.

The application also filters database queries by the signed-in user's ID. This does not replace database-level RLS policies.

### Authentication Setup

In your Supabase Authentication settings:

1. Enable Email authentication.
2. Enable Google as an OAuth provider if you want Google sign-in.
3. Add your local development URL and deployed application URL to the allowed redirect URLs.
4. Configure Google OAuth credentials in Supabase.

The application uses `/` as the Google OAuth redirect destination and `/reset-password` for password recovery.

### 5. Run the Development Server

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

## Data & Privacy

- Application records are stored in Supabase PostgreSQL.
- Each application is associated with the authenticated user's ID.
- Database-level access control depends on correctly configured RLS policies.
- The application supports importing older records from LocalStorage using the `applytrack_applications_v1` key.
- Theme preferences are stored in LocalStorage under `applytrack_theme`.
- Never commit `.env.local`, API secrets, or service-role keys.

## Project Structure

```text
applytracker/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── context/
│   ├── data/
│   ├── hooks/
│   ├── lib/
│   ├── pages/
│   └── utils/
├── .env.example
├── package.json
└── vite.config.js
```


## Deployment

ApplyTrack is configured for deployment on Vercel.

Add the following environment variables in your Vercel project settings:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`

The project includes a Vercel rewrite configuration to support client-side routing.

## License

No license file is currently included in this repository.
