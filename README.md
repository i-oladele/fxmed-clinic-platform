# FXMed Clinic Platform

**The software that runs a functional medicine clinic in Nigeria, end to end: website and patient intake, an electronic medical record (EMR), labs, prescribing, insurance, billing, telemedicine, a patient portal, and the clinic's staff operations, with clinical AI built in.**

Clinic website: [www.fxmed.ng](https://www.fxmed.ng)

> **This is a showcase, not the source.** The platform holds real patient records, so its code stays private. This page describes what it does and how it is built. I'm happy to walk through the code and design in an interview.

**My role:** lead developer and clinical product lead at WITS Healthcare/WITS Functional Medicine Limited (2026–present). As a medical doctor, I also designed the clinical workflows and the guardrails on every AI feature.

| | |
| --- | --- |
| API routes | 102 |
| Pages | 59 |
| Database migrations | 57 |
| Merged pull requests | 103 |

## Architecture

```mermaid
flowchart LR
    subgraph Users
        P[Patients and the public]
        S[Clinicians and staff]
        L[Learners and ambassadors]
    end
    subgraph App["Next.js App Router on Vercel"]
        W[Website, intake forms and Zara assistant]
        PP[Patient portal]
        E[EMR and clinical workspace]
        O[Operations: CRM, HR, training, content]
        API[API routes with server-side role checks]
    end
    subgraph Data["Supabase"]
        DB[(Postgres with row-level security)]
        AU[Auth]
        ST[Private file storage]
    end
    subgraph AI["AI providers with fallback"]
        C[Claude]
        G[Gemini]
        OA[OpenAI]
    end
    PS[Paystack payments]
    EM[Transactional email]

    P --> W & PP
    S --> E & O
    L --> W
    W & PP & E & O --> API
    API --> DB & AU & ST
    API --> C & G & OA
    API --> PS & EM
```

Clinical data is reached only through API routes that check the user's role on the server, and chart views and document downloads are written to an audit log.

## Clinical system (EMR)

- **Patient records:** registration, charts, encounter notes with signed amendments, uploaded documents, and care plans shared with the patient.
- **Investigations:** orders tracked through to their results, with earlier orders and results shown together on the chart.
- **Prescribing safety:** live warnings for allergies, drug interactions and duplicate therapy, tuned to medicines common in Nigerian practice. A serious warning blocks the prescription unless the prescriber records a reason.
- **Insurance and referrals:** NHIA, state-scheme and private HMO cover with eligibility verification, and referrals carrying HMO authorisation codes and counter-referral feedback.
- **Appointments and telemedicine:** booking rules (telemedicine 9am–5pm, all bookings 24 hours ahead), staff-controlled closures, and booking payments shown on the patient's chart.
- **Billing:** invoices with PDF output, and staff can record other payments with their own type and amount.
- **Follow-up and outreach:** automatic review reminders for patients not seen in 11 months, and outreach events where vitals are recorded and attendees become patients.

## Clinical AI

Each feature drafts and the clinician decides. The prompts and checks are written so a model fills only what the source supports.

| Feature | What it does | Guardrails |
| --- | --- | --- |
| Encounter notes from transcripts | Turns a consultation transcript (pasted, TXT, Word or PDF) into a structured draft note across 11 sections, from presenting complaint and history to examination, assessment, treatment and follow-up plan | Uses only facts stated in the transcript; unsupported fields stay empty; the clinician edits and signs |
| Lab report reading | Extracts results from uploaded lab reports, PDF or photo, into structured values | If a report can't be read, it says so and falls back to manual entry |
| Functional health analysis | Interprets results, including GI-MAP stool tests, against reference and functional ranges, and produces a PDF report filed to the patient's record | A draft the clinician reviews before it is issued to the patient's record |
| Patient record assistant | Answers a clinician's questions about one patient from that patient's record, streaming the answer as it is written | Scoped to a single record; runs on the server only |
| Zara, the website assistant | Answers public enquiries, books appointments and submits enquiries through tool calls | Conversations are saved for staff to review in the admin inbox |

**Provider fallback:** features try Claude, Gemini and OpenAI in a set order, so one provider's outage doesn't stop the clinic. PDFs and images go straight to models that accept them, and Word files are converted to text locally first.

## For patients

- **Website:** treatment programmes (gut repair, thyroid recovery, hormone balance, adrenal reset, immune support, autism support, maternal wellness), services, a lab-test library, a health assessment quiz and a blog.
- **Functional health analysis intake:** forms and investigations leading to a results report.
- **Patient portal:** care plans, uploads, messages, invoices and appointments, with email notifications.
- **Courses:** online courses with lessons, Paystack payments and certificates.

## For the clinic team

- **Growth:** CRM with prospect follow-ups and bookings, a form builder, an SEO workspace with first-party website analytics, and an ambassador referral programme with its own portal.
- **People:** careers page and recruiting pipeline, onboarding, performance reviews, leave and pay records, and staff training with progress tracking.
- **Tools:** letterhead, document stamps and meal plans generated as print-ready PDFs.

## Engineering practice

- **Change control:** all work lands on `dev` through pull requests, and a repository rule only lets `main` (production) take changes from `dev`.
- **Database:** 57 versioned migrations, with Postgres row-level security.
- **Performance:** each admin tab's code loads only when the tab opens, page images are resized for the web, and embedded videos load only when played.
- **Clear failures:** when a database migration hasn't been applied, the app names the missing table or column instead of failing silently.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js (App Router), React, TypeScript |
| Styling | Tailwind CSS |
| Data | Supabase: Postgres, Auth, Storage, row-level security |
| AI | Anthropic Claude, Google Gemini, OpenAI |
| Documents | pdf-lib, pdf.js, jsPDF, rich-text editing (Quill) |
| Payments | Paystack |
| Hosting | Vercel |

## Contact

Isaac Oladele, MBChB · [github.com/i-oladele](https://github.com/i-oladele) · [linkedin.com/in/isaac-o-546a6ba6](https://www.linkedin.com/in/isaac-o-546a6ba6/)
