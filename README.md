# 24CareAI — Healthcare Support, Made Easier

**An AI-assisted healthcare support platform for symptom guidance, medical report explanations, health records, and appointment coordination.**

> Healthcare can already feel overwhelming. Finding the right information, keeping track of reports, and preparing for a doctor visit should not make it harder. 24CareAI brings these everyday healthcare tasks into one place and uses AI to help make information easier to understand.

**Live demo:** [Open 24CareAI](https://service-24careai.ai.studio/)

---

## What is 24CareAI?

24CareAI is a web application designed to help people organize parts of their healthcare journey. A patient can describe symptoms, get an AI-assisted triage summary, upload a medical report for a plain-language explanation, keep health details together, prepare a brief for a doctor, and manage appointments.

The project also includes separate patient, doctor, and administrator workspaces, a doctor and facility directory, and an emergency information page.

**A quick note about safety:** 24CareAI is an academic/demo project. It does not diagnose medical conditions, replace a qualified healthcare professional, or contact emergency services on a user's behalf. In an emergency in India, call **112** directly.

## Features

### 1. AI-assisted symptom checker

- Patients can describe symptoms in their own words.
- The form captures details such as duration, severity, onset, and related factors.
- Voice input is available in browsers that support the Web Speech API.
- The backend checks a set of predefined emergency warning patterns before requesting an AI assessment.
- Gemini can return a structured summary with possible considerations, urgency guidance, warning signs, self-care information, and a suggested specialist.
- An assessment can be saved to the user's Health Memory.

The symptom checker is intended to support informed conversations with a clinician. It is not a diagnostic tool.

### 2. Medical report upload and explanation

- Upload a medical report image or PDF, or provide report text.
- The current interface enforces a 20 MB file-size limit.
- Gemini is used to extract readable information and prepare a patient-friendly summary.
- The result can include key parameters, their values and reference ranges, and questions to discuss with a doctor.
- Reports can be saved and optionally added to Health Memory.

AI extraction can make mistakes. Always compare extracted values with the original report and ask a qualified clinician to interpret medical results.

### 3. Personal Health Memory

A place to keep useful health information together, including:

- Conditions and health notes
- Allergies
- Medications
- Previous symptom assessments
- Medical report summaries
- Other health records and instructions

Records can be added, edited, removed, and reviewed from the application.

### 4. Patient brief for a doctor visit

The application can prepare a consultation brief with information such as the reason for the visit, symptom summary, relevant health history, allergies, medications, report findings, and questions for the doctor. A brief can be shared using a generated share code.

### 5. Doctor and facility directory

- Browse doctors and healthcare facilities.
- Filter the directory by available details such as specialty and facility type.
- Use location access where supported by the browser.
- Start the appointment-booking flow from a selected doctor.

**Directory data note:** The source project includes seeded/demo directory data. It is not a live, verified registry of doctors, hospitals, or real-time availability.

### 6. Appointment management

- Request an appointment with a listed doctor.
- Choose a date, time slot, and consultation type.
- View appointment details and status.
- Cancel or reschedule an appointment.
- Synchronize appointment records with a configured Supabase project.

The video-consultation option is represented in the appointment workflow, but this source code does not implement a live video-calling service.

### 7. Emergency information and SOS demo

- Save and manage emergency contacts.
- View emergency contact and facility information.
- Use browser location permission to obtain coordinates.
- Access emergency calling links, including India's 112 helpline.
- Preview the application's SOS response flow.

**Important:** Ambulance dispatch, contact notifications, and live ambulance tracking are not connected to real emergency-service systems in this project. The displayed dispatch/tracking information is a demonstration simulation. Do not rely on this page during an actual emergency; call 112 directly.

### 8. Role-based dashboards and settings

The application includes different workspaces for:

- **Patients** — health information, assessments, reports, and appointments.
- **Doctors** — appointment and patient-related workspace features.
- **Administrators** — an overview of application activity and management information.

Users can also manage profile and appearance preferences. The source includes data export and account-deletion endpoints.

---

## How it works

At a high level, the application follows this flow:

```text
User
  │
  ▼
React + TypeScript interface
  │  Sends requests and displays results
  ▼
Node.js + Express backend
  ├── Checks application rules and validates requests
  ├── Calls the Google Gemini API for supported AI tasks
  ├── Reads and writes application records in data/db.json
  └── Synchronizes appointment data with Supabase
          │
          ▼
     PostgreSQL database
     (through Supabase)
```

### Example: what happens during report analysis?

1. The patient selects a report in the browser.
2. The frontend reads the file and sends its data to the backend.
3. Express receives the request and prepares the input for Gemini.
4. Gemini attempts to extract readable report information and create a structured explanation.
5. The backend organizes the response and saves the report record.
6. The frontend displays the summary and key parameters to the patient.

The Gemini API is an external service, so AI features depend on a valid API key, network access, model availability, and the project's current API quota. When a quota is exhausted, an AI request can fail even when the website itself is running.

## Technology stack

| Area | Technology | How it is used |
|---|---|---|
| Frontend | React | Builds the interactive pages and reusable UI components. |
| Language | TypeScript | Adds types and helps catch mistakes while developing. |
| Styling | Tailwind CSS | Handles layout, spacing, colors, and responsive styling. |
| Build tooling | Vite | Runs the development environment and builds the frontend. |
| Backend runtime | Node.js | Runs the server-side JavaScript/TypeScript code. |
| Backend framework | Express.js | Provides API routes for authentication, triage, reports, appointments, and other features. |
| AI integration | Google Gemini API (`@google/genai`) | Supports symptom assessment, report interpretation, and consultation-brief generation. |
| Database service | Supabase / PostgreSQL | Supports appointment synchronization. |
| Local/demo storage | `data/db.json` | Stores the main application records in this source implementation. |
| Icons | Lucide React | Provides the interface icons. |
| Animation | Motion | Adds interface transitions and animation. |
| Browser capability | Web Speech API and Geolocation API | Supports voice input and location access where the browser allows it. |

### A note about the database

In this repository version, most application records are read from and written to `data/db.json`. Supabase is integrated for appointment synchronization. This is a prototype arrangement, not a production healthcare data architecture. A production release should use a properly secured database as the system of record, with user-scoped access policies, backups, and appropriate privacy controls.

---

## Run the project locally

### Prerequisites

- Node.js and npm (use a Node.js release supported by the Vite version in `package.json`).
- A Google Gemini API key for AI-powered features.
- A Supabase project if you want to test appointment synchronization.

### 1. Get the source code

```bash
git clone <your-repository-url>
cd 24CareAI-Org-main
```

If you downloaded the ZIP instead, extract it and open the `24CareAI-Org-main` folder in your terminal.

### 2. Install dependencies

```bash
npm install
```

### 3. Create your environment file

Create a file named `.env` in the project root and add your own values:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000

SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_KEY=your_supabase_publishable_key

VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_key
```

Do not commit `.env` or any private API credentials. Use a Supabase **publishable/anon key** for browser-side access, never a Supabase service-role key. Configure restrictive Row Level Security (RLS) policies before exposing database access to users.

**Environment variable detail:** The client code in `src/services/supabase.ts` reads `VITE_SUPABASE_ANON_KEY`. The supplied `.env.example` uses the name `VITE_SUPABASE_KEY` instead. For local setup, use the name expected by the code (`VITE_SUPABASE_ANON_KEY`) or update the code and example so the names match.

### 4. Configure Supabase (for appointment synchronization)

The app expects an `appointments` table in the configured Supabase project. Create the table to match the appointment fields used by the application and apply secure RLS policies that restrict records to the appropriate users and roles.

Do not copy permissive public read/write policies into a public deployment. Review every policy before connecting real user data.

### 5. Start the development server

```bash
npm run dev
```

Open the local address printed in the terminal. By default, the server uses:

```text
http://localhost:3000
```

### 6. Build and type-check

```bash
npm run build
npm run lint
```

The `lint` script currently runs the TypeScript compiler in no-emit mode (`tsc --noEmit`).

---

## Project structure

```text
24CareAI-Org-main/
├── data/
│   └── db.json                 # Local/demo application records
├── src/
│   ├── components/
│   │   ├── appointments/       # Appointment booking and management
│   │   ├── auth/               # Sign-up and login interface
│   │   ├── brief/              # Patient consultation brief generator
│   │   ├── dashboard/          # Patient, doctor, and admin dashboards
│   │   ├── directory/          # Doctor and facility directory
│   │   ├── emergency/          # Emergency contacts and SOS demo
│   │   ├── memory/             # Personal Health Memory
│   │   ├── reports/            # Medical report upload and summaries
│   │   ├── settings/           # User settings
│   │   └── triage/             # AI-assisted symptom checker
│   ├── context/                # Authentication and theme context
│   ├── services/               # API and Supabase client helpers
│   ├── types/                  # Shared TypeScript types
│   ├── App.tsx                 # Main application and page selection
│   └── main.tsx                # Frontend entry point
├── server.ts                   # Express API and server startup
├── package.json                # Scripts and dependencies
├── vite.config.ts              # Vite configuration
└── .env.example                # Environment variable template
```

---

## Current scope and limitations

This project is a functional academic/demo prototype, not a certified healthcare product. Before using it with real patients or deploying it for public healthcare use, the following areas need further engineering and review:

- **Authentication security:** The current source stores passwords as plain text in its JSON database. Passwords must be securely hashed, and authentication/session handling must be hardened.
- **Data storage:** A local JSON file is not suitable as the main database for a multi-user production service. Use a durable database with backups and access controls.
- **Supabase access policies:** Review and replace any broad demo policies with restrictive, user-scoped RLS policies.
- **AI fallback behavior:** The current report-analysis code contains a sample-data fallback. A failed AI request must be shown as unavailable; sample values must never be presented as results from a patient's actual report.
- **Emergency workflow:** SOS dispatch and ambulance tracking are simulated, not connected to emergency operators or ambulance providers.
- **Provider information:** Directory records are seeded/demo data and should be verified before being used for real care decisions.
- **Clinical safety and privacy:** Medical content, data handling, and AI prompts require clinical, security, and privacy review before any real-world use.

The hosted demo is provided to explore the interface and demonstrate the project. The README describes the source archive currently included in this repository; keep the documentation aligned if the deployed version is updated independently.

---

## A few words about the project

24CareAI is built around a simple idea: technology should make healthcare information easier to navigate, not harder to understand. By bringing symptom guidance, report explanations, health notes, and appointment preparation into one application, the project explores how AI can support the small but important steps around a doctor's visit.

The goal is not to replace doctors. It is to help people arrive better informed, with their questions and health information more organized.

---

## Medical and emergency disclaimer

24CareAI provides AI-generated information for educational and demonstration purposes only. It is not a medical device, does not provide a confirmed diagnosis, and must not be used as the sole basis for treatment decisions. AI output may be incomplete or incorrect. Consult a qualified healthcare professional for medical advice. For an emergency in India, call **112** directly rather than relying on the application's simulated SOS workflow.

---

