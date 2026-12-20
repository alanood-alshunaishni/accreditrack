# AccrediTrack

**A bilingual (Arabic/English) web platform that helps hospital teams prepare for CBAHI accreditation.**

Built during my six-month co-op training (June–December 2026) at Prince Sultan Armed Forces Hospital, Al-Madinah, Saudi Arabia.

> **Note:** The source code belongs to the training organization and is kept private. This repository presents the project's purpose, design and features. All screenshots use demonstration data, not real hospital data. AccrediTrack supports internal preparation and is not an official CBAHI tool.

---

## The problem

Preparing for CBAHI accreditation means collecting and reviewing evidence for every standard. When that evidence lives in shared folders and spreadsheets, teams lose track of which file is the latest, which documents have been approved, and how ready each department really is.

AccrediTrack focuses on the **Management of Information (MOI)** chapter: **12 standards and 34 sub-standards**.

## Screenshots

| Executive dashboard | Evidence review and approval |
|---|---|
| ![Dashboard](dashboard.png.png) | ![Evidence review](evidence-review.png.png) |

| Arabic (right-to-left) view | Light mode |
|---|---|
| ![Arabic view](arabic-view.png.png) | ![Light mode](white-mode.png.png) |

| More screens | |
|---|---|
| ![Dashboard view 2](dashboard2.png.png) | ![Dashboard view 3](dashboard3.png.png) |

## Features

- **Readiness dashboard:** an overall readiness score, evidence status and the latest reviews at a glance.
- **Standards matrix:** every requirement with its policy and how it is verified.
- **Evidence workflow:** document upload with SHA-256 duplicate detection, version history and reviewer approval.
- **Task tracking:** tasks linked to evidence close automatically when the evidence is approved.
- **Audit log:** every action is recorded with who did it and when.
- **Role-based access control:** each user sees and does only what their role allows.
- **Staff interview practice:** helps staff prepare for surveyor interviews.
- **Reports:** export to PDF, Excel and CSV.
- **Bilingual interface:** full Arabic and English support, with a right-to-left layout for Arabic and dark mode.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router), React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database | SQLite with Prisma ORM |
| Authentication | NextAuth |

## My role

- **Requirements:** reviewed and organized the hospital's paper policy documents and mapped them to the CBAHI standards, defining the data the platform needed.
- **Front end:** built the user interface across all nine modules, including the full right-to-left Arabic layout and dark mode.
- **Database:** worked on the Prisma/SQLite data model for standards, sub-standards, policies and evidence.

## How I worked

- **Agile Scrum:** features were delivered in short iterations. The staff interview module was added after feedback from my supervisor.
- **End-to-end verification:** a feature counted as finished only when everything it touches stayed consistent. For example, approving a document had to update the task, the audit record, the dashboard and the exported reports correctly, for every user role.

## What I learned

- Designing a workflow where one action (an approval) updates several parts of the system reliably.
- Building a truly bilingual interface: right-to-left layout changes the whole page, while codes such as "MOI 5.2" must stay readable.
- Defining every dashboard metric clearly, so the screen and the exported files always show the same numbers.

---

**Alanood Alshunaishni** · [LinkedIn](https://www.linkedin.com/in/alanood-alshunaishni) · [GitHub](https://github.com/alanood-alshunaishni)
