# PigeonForge CV

A full-stack desktop resume builder packaged with Electron. It lets you keep a database of your career history, create tailored resumes by selecting only the entries relevant to a specific role, improve bullet points with Google Gemini, and export PDFs.

## Features

- **Local Database:** Store and manage jobs, responsibilities, skills, certifications, and awards in a local 5-table SQLite database that is automatically initialized on first launch.
- **Role-Specific Resume Assembly:** Use checkboxes to generate a tailored resume preview without manually editing a master document.
- **AI Bullet-Point Improvement:** Send drafted job responsibilities to the backend Google Gemini endpoint (`/api/review`) and choose to apply the suggested rewrite or keep your original text.
- **Print-to-PDF Styling:** Custom `@media print` and `@page` rules strip UI chrome and format the generated resume cleanly to be exported to PDF.
- **Desktop App:** Launches the local Express server and frontend inside an Electron window.

## Tech Stack

- **Desktop:** Electron
- **Backend:** Node.js, Express , SQLite, `dotenv`
- **AI Integration:** Google Gemini API (`@google/genai`, `gemini-3-flash-preview`)
- **Frontend:** Vanilla JavaScript, HTML, CSS, Bootstrap , SweetAlert

## Project Structure

```text
├── main.js              # Electron entry point (loads local Express app on port 8000)
├── server/
│   └── server.js        # Express API, SQLite setup, & Gemini review route
├── public/
│   ├── index.html       # UI & print-to-PDF styles
│   ├── js/app.js        # Client-side state caching, CRUD handlers, & resume generator
│   ├── css/             # Bootstrap & SweetAlert styling
│   └── images/          # Logo/favicon
├── .env.example         # Environment variable template
└── package.json

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/)
- A [Google Gemini API key](https://aistudio.google.com/apikey) *(only required for the AI Review feature)*

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git](https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git)
   cd YOUR-REPO-NAME
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the project root (or copy `.env.example`) and add your Gemini API key:
   ```text
   GEMINI_API_KEY=your_api_key_here
   ```

4. **Launch the desktop app:**
   ```bash
   npm start
   ```
   This starts the Express server on `http://localhost:8000`, creates `resume.db` automatically on first run, and opens the Electron window.

## API Endpoints

| Resource | Methods | Endpoints |
| :--- | :--- | :--- |
| Jobs | `GET`, `POST`, `DELETE` | `/api/jobs`, `/api/jobs/:id` |
| Responsibilities | `GET`, `POST`, `DELETE` | `/api/responsibilities`, `/api/responsibilities/:id` |
| Skills | `GET`, `POST`, `DELETE` | `/api/skills`, `/api/skills/:id` |
| Certifications | `GET`, `POST`, `DELETE` | `/api/certifications`, `/api/certifications/:id` |
| Awards | `GET`, `POST`, `DELETE` | `/api/awards`, `/api/awards/:id` |
| AI Bullet Review | `POST` | `/api/review` |