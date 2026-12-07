# ModVoice Onboarding Demo

Clickable prototype of the onboarding workflow a practice uses to set up its AI voice agent. The demo customer is Shafer Vision Institute.

## Run it

Open `index.html` in a browser. It's a single file with no build step and no dependencies apart from the DM Sans font from Google Fonts.

## Flow

The workflow opens on a **welcome page** that congratulates the practice, shows how ModVoice changed front-desk call volume at other ophthalmology practices, gives two example practice results and six product differentiators (built for ophthalmology, books straight into the EHR, clinical red-flag triage, ModRepo data ownership, live language detection, and safe launch with full call recordings), explains the three parts of setup and lists what to have ready.

1. **Specialty**: all 12 specialties are listed. Only Ophthalmology can be selected in this prototype.
2. **Practice profile**: practice details and how to route calls the agent can't finish.
3. **Voice & greeting**: 5 voices with samples, pace, agent name and greeting script with a Play greeting button. Advanced Language Detection is always on.
4. **Call types**: 9 eye care call types, 7 preselected.
5. **Scheduling rules**: per visit type, whether the agent books directly or staff review first, plus waitlist, reminders and booking window.
6. **Urgent triage**: red-flag symptoms that trigger an immediate human transfer, after-hours routing and a 911 safeguard.
7. **Integrations**: EHR read/write, optical order status, eligibility, texting, phone connection.
8. **ModRepo** ("We build it, you keep it."): the practice's own data repo, which it keeps and can reuse with any other platform or product to house its practice story and operations. A **Bring files from your cloud storage** card offers demo connectors for Google Drive, Microsoft OneDrive, SharePoint, Dropbox, Box and Egnyte: a mock consent screen, a file picker with AI-recommended files and suggested labels, a keep-in-sync toggle, and import into the repo (marked *From <service>*). These connectors are simulated for the demo; no account is accessed. Upload, label, search, filter and remove training assets (call recordings, scripts, policies, SOPs, FAQs, scheduling templates). Each asset shows its upload date and an AI summary of what it teaches the agent. A training readiness bar shows progress toward the 90% deploy threshold, and each enabled use case shows whether it is trained or needs more assets, with what to add.
9. **Go-live plan**: soft launch (recommended) or full launch, start date and time, a daily call limit (25 to 400, with presets), which calls go to the agent first, a week-by-week ramp-up plan and monitoring alerts.
10. **Review & launch**: summary with edit links, test line and launch confirmation. Launch stays locked until training readiness reaches 90%.

Each setup step has a recommendation note ("73% of ophthalmologists in our network...") and a "Reset to recommended" button. A side panel projects the share of calls resolved without staff and updates as settings change.

## Layout and navigation

- On desktop the middle section scrolls on its own while a fixed, non-scrolling panel on the right stays in view: practice results and "Why ModVoice" differentiators on the welcome page, and training readiness plus projected impact on every setup step.
- Any step can be opened at any time from the sidebar. A step gets its checkmark only when the user presses **Confirm**, and a pinned *Setup progress* widget at the top of the right panel shows overall progress, with one segment per step.
- **Review & launch** includes a playable sample call (glasses order, booking an exam, urgent symptom) that follows the user's settings.

## Soft Launch Dashboard

Confirming the ModRepo step while training readiness is below 90% opens a dialog: *Are you sure you want to proceed? Your agent needs more foundational training before it is taking live calls with patients.* **Cancel** stays on the step; **Override** confirms it and lets you finish setup, including the soft launch. Confirming Review & launch schedules the launch and lands you on the dashboard.


The **Soft Launch Dashboard** link at the bottom of the left sidebar (also the **Dashboard** button in the header) opens a dashboard for the soft launch: calls handled, share resolved, transfers, urgent escalations, bookings and average call length; calls per day against the daily limit (click a day to filter); a breakdown of call outcomes; and a searchable list of calls. **Listen** opens any call with an AI summary, the full transcript with timestamps and playback of the whole call (with speed control and click-to-seek), plus *Mark reviewed* and *Add to ModRepo as a training example*. The right panel shows launch status, quality against the 95% ramp-up bar and calls that need review. The data is a simulated first week generated from the current settings.

## Test chat

A **Demo your Voice Agent** button in the bottom-left corner of every page opens a text chat with the agent. Its replies follow the user's current settings: call types on or off, how each visit type is booked, red-flag symptoms and transfer target, the 911 safeguard, ModRepo training gaps and Advanced Language Detection (try writing in Spanish). Suggested messages sit above the input.

## Sample data

Network statistics, projections, practice details and 555 phone numbers are placeholders for the demo.
