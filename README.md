# RayLab - Learn. Build. Secure. Become.

Educational platform for computer science, Python, Linux systems, networks, and practical cybersecurity learning.

## For recruiters (DE/EN)

- **Role/Focus**: Full-stack web engineering, product design for learning platforms, data modeling, and security-aware feature implementation.
- **What I built**: a structured learning platform with paths, lessons, quizzes, projects, portfolio, certifications, dashboard/admin views, and career tooling.
- **Engineering highlights**: Next.js 15/React 19 App Router, Turso/libSQL + SQLite-compatible schema, server-evaluated quizzes, ATS CV builder with FR/EU/DE formats.

## Key features (from repository documentation)

| Section | Description |
|---|---|
| Home (`/`) | Presents the 4 pillars (Learn, Practice, Build, Become), projects and paths. |
| Paths (`/paths`) | Programming (Python), Cybersecurity (Blue Team SOC), Systems & Networks, Career Launchpad. |
| Curriculum (`/paths/[slug]`) | Courses/modules/lessons with prerequisites and time estimates. |
| Lesson reader (`/lessons/[id]`) | Rich markdown, navigation, completion validation, XP/confetti. |
| Exercise simulator | Integrated code editor, interactive execution/validation. |
| Quiz engine | Server-evaluated MCQ, protected answer key, score and feedback. |
| Projects (`/projects`) | Specs such as Password Strength Checker, SOC Log Analyzer, FIM. |
| Portfolio | Project submission with GitHub/docs/demo and public/private visibility. |
| ATS CV builder (`/career/cv-builder`) | Live ATS diagnostic, Google XYZ, formats compatible with France/EU/Germany (Lebenslauf), PDF export/print. |
| Career roadmaps (`/career`) | Junior SOC Analyst, Python Developer & Automation Engineer. |
| Certifications (`/certifications`) | Official certifications catalog (CompTIA Security+, CCNA, LPIC-1). |
| Dashboard (`/dashboard`) | Personal/Public mode switch, private goals, streak, badges. |
| Admin (`/admin`) | User supervision, global stats, content studio. |
| Virtual lab (WASM & Linux) | AI assistance drawer with quick prompts, Omniroute/Opencode/local engine support. |

## Tech stack

- **Framework**: Next.js 15 (App Router, Server/Client Components, React 19)
- **Database**: Turso/libSQL, SQLite (Node native)
- **Styling**: Tailwind CSS (custom RayLab palette)
- **Typography/Icons**: Inter, JetBrains Mono, Lucide React

## Local setup

```bash
pnpm install
node scripts/seed.mjs
pnpm dev
# or
pnpm build
pnpm start -p 3000
```

App: http://localhost:3000

## Notes for German recruiters

Das Projekt zeigt End-to-End-Produktentwicklung im EdTech-Kontext: strukturierte Lerninhalte, serverseitige Bewertung, datengetriebene Fortschrittsfunktionen und ein ATS-CV-Builder mit Deutschland/Lebenslauf-Format. Die Darstellung basiert auf den im Repository dokumentierten Features.
