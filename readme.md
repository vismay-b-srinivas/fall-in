<div align="center">

<h1>FALL IN</h1>

<p><strong>Real-Time NCC Parade Attendance & Proof Register</strong></p>

<p>
  Zero logins · Works inside WhatsApp's in-app browser · Compiles an A4 Absentees PDF with red-boxed proofs in under 60 seconds
</p>

<p>
  <a href="https://vismay-b-srinivas.github.io/fall-in/"><strong>Launch Live App ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://vismay-b-srinivas.github.io/fall-in/?room=demo"><strong>Try 30-Second Demo ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="./firestore.rules"><strong>Inspect Security Rules ↗</strong></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Live%20with%20NCC%20Cadets-1F5E3B?style=for-the-badge" alt="Status: Live" />
  <img src="https://img.shields.io/badge/Stack-Zero--Build%20HTML%20%2F%20JS-1A1917?style=for-the-badge" alt="Zero-Build Vanilla JS" />
  <img src="https://img.shields.io/badge/Backend-Firebase%20Firestore-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase Firestore" />
  <img src="https://img.shields.io/badge/PWA-Installable%20%2B%20Dark%20Mode-374151?style=for-the-badge" alt="PWA Ready" />
</p>

</div>

---

## Why Fall In Exists

Before every NCC parade, seniors run attendance through WhatsApp polls and scattered direct messages—then spend **30–45 minutes** chasing non-respondents, hunting down medical slips or exam timetables across DMs, cropping screenshots, and manually stitching an Absentees PDF.

| Workflow | Traditional WhatsApp Polls | With **Fall In** |
| :--- | :--- | :--- |
| **Cadet Marking** | Poll votes buried under chat spam; zero proof attachment | **1 link**, explicit `✓` / `✗` buttons, confirmation popup, pinned name |
| **Absence Proofs** | Uncropped screenshots scattered across private DMs | Built-in **Red-Box Proof Highlighter** with client-side compression |
| **Weekend Events** | 5–8 separate polls flooding the unit group | **Multi-Event Unit Hub**—one permanent link, shared roster |
| **Seniors Report** | Manual copy-paste & head-counting | **1-tap formatted WhatsApp report** (SD/SW, JD/JW, or Single List) |
| **Absentees PDF** | 30–45 min manual formatting in Word/Canva | **Under 60 seconds**—A4 PDF with reasons, proofs, geotags & no-response list |

---

## Core Capabilities

### For Cadets (Zero Friction)
* **No accounts, no passwords:** Opens straight from WhatsApp via silent Firebase Anonymous Auth.
* **Mistap-proof register:** Explicit `✓` (Attending) and `✗` (Not Attending) row buttons with a smart cadet-name confirmation popup, widened division dividers, and **Pin Your Name** (`You` bar) for one-tap access.
* **Interactive Red-Box Proof Editor:** Cadets marking `✗` upload an exam timetable, medical slip, or bus ticket and draw red highlight boxes directly over the date and event before submitting.
* **Works anywhere:** Light & Dark Mode toggle, installable PWA (`Add to Home Screen`), and tuned for narrow screens and weak parade-ground mobile data.

### For Coordinators & Seniors
* **Multi-Event Unit Hub:** Manage an entire unit's roster under one permanent link across concurrent weekend parades, camps, and rehearsals with live *"X of Y answered"* tracking.
* **Universal NCC Support:** Supports college wings (**SD / SW**), school wings (**JD / JW**), and **Single List** squads, plus **New Event (Same Roster)** reuse.
* **Print-Safe A4 Absentees PDF:** Exports numbered absentees, reasons, scaled proof images, geotag lists, and non-respondents—strictly locked to white paper even in Dark Mode—with a native **Print / Save as PDF** fallback for restricted in-app browsers.
* **Co-Coordinator Handoff:** Share an 8-character secret **Coordinator Code** (`XXXX-XXXX`) privately to grant backup coordinators access or recover control on another phone, with one-tap code rotation.
* **Safe Destructive Controls:** Consolidated **Manage** menu with hold-to-confirm protection on **Close Room**, **Reset**, and **Delete Uploaded Proofs**.

---

## Architecture & Server-Enforced Security

Fall In treats the browser as untrusted. Sensitive absence proofs (medical slips, hall tickets, travel tickets) are isolated in a separate subcollection and enforced server-side in [`firestore.rules`](./firestore.rules)—not just hidden in the UI.

```mermaid
flowchart LR
    A["Cadet / Coordinator<br/>(WhatsApp WebView / Mobile Browser)"] -->|Silent Anonymous Auth| B["Firebase Auth<br/>(Session UID)"]
    B --> C["Firestore Security Rules"]

    subgraph Firestore ["Cloud Firestore (Server-Enforced Boundaries)"]
        direction TB
        D["rooms/{roomId}<br/>Roster, Metadata, Lock State"]
        E["rooms/{roomId}/entries/{cadetId}<br/>✓ / ✗ Status, Reason, Proof Flag"]
        F["rooms/{roomId}/proofs/{cadetId}<br/>🔒 Coordinator-Only Read & Delete"]
        G["rooms/{roomId}/private/access<br/>🔒 8-Char Coordinator Code"]
        H["rooms/{roomId}/coordinators/{uid}<br/>Verified Co-Coordinator Registry"]
        I["analytics/summary<br/>Aggregate +1 Counters Only"]
    end

    C --> D
    C --> E
    C -->|Cadets: Write Only<br/>Coordinators: Read & Wipe| F
    C -->|Code Match Verification| G
    C --> H
    C -->|Excludes Demo & Test Rooms| I
```

### Security & Privacy Safeguards

| Layer | Enforcement Mechanism |
| :--- | :--- |
| **Proof Privacy** | Cadets can upload their proof to `proofs/{cadetId}`, but **only verified room coordinators** can read or delete images—enforced directly in `firestore.rules`. |
| **Post-PDF Proof Wipe** | One-tap **Delete Uploaded Proofs** wipes every sensitive image after PDF download while keeping the attendance list and reasons intact, backed by **7-day expiry**. |
| **API Key Lock** | Google Cloud browser key is HTTP-referrer restricted (`vismay-b-srinivas.github.io/*`) and locked exclusively to **Cloud Firestore**, **Identity Toolkit**, and **Token Service** APIs. |
| **Privacy-Safe Metrics** | Tracks only anonymous `+1` aggregate totals (`roomsCreated`, `responsesMarked`). Zero cookies, zero Google Analytics, zero PII; Demo and Test rooms are excluded. |

---

## Engineering Decisions

<details>
<summary><strong>1. Why a zero-build single-file architecture?</strong></summary>

<br>

NCC coordinators run roll calls on spotty 4G inside WhatsApp's in-app browser. Shipping a single minified `index.html` over GitHub Pages CDN eliminates bundler overhead, cold starts, and backend server bills while keeping total load fast on budget Android devices.

</details>

<details>
<summary><strong>2. Surviving WhatsApp's in-app WebView</strong></summary>

<br>

In-app browsers frequently block `Blob` downloads and crash on large multi-megabyte phone photos. Fall In compresses proof images client-side on an HTML5 `<canvas>` (with interactive red-box annotations baked directly into the JPEG) and pairs `jsPDF` with an image-decoded `@media print` **Print / Save as PDF** fallback so coordinators are never stuck on parade morning.

</details>

<details>
<summary><strong>3. Running real-time sync & proofs on Firebase's free Spark tier</strong></summary>

<br>

Instead of storing entire rosters in one contended document, each cadet writes atomically to `rooms/{roomId}/entries/{cadetId}`, preventing write collisions when 30+ cadets tap simultaneously. Heavy base64 proof images live in `rooms/{roomId}/proofs/{cadetId}` and are only subscribed to by coordinators—keeping cadet bandwidth tiny and enabling one-tap storage cleanup after every parade.

</details>

---

## Honest Limitations & Roadmap

No production app is magic—these are the deliberate trade-offs in the current release:

* **Browser-bound anonymous identity:** Clearing browser storage or switching phones generates a new anonymous UID. Coordinators recover full access instantly using their saved `XXXX-XXXX` Coordinator Code.
* **Client-triggered 7-day proof expiry:** Expired proofs are automatically purged whenever a coordinator opens a room (or manually via **Delete Uploaded Proofs**). A scheduled GitHub Actions cleanup job is planned for unattended cleanup.
* **Shared-link trust model:** Cadets mark attendance without accounts to keep adoption effortless. **Anti-prankster Name Claiming** (`claimedByUid` binding inside the Unit Hub) is queued on the roadmap.

### Roadmap
- [x] Real-time SD/SW, JD/JW, and Single List roll calls
- [x] Interactive Red-Box Proof Highlighter & A4 Absentees PDF export
- [x] Co-coordinator `XXXX-XXXX` access codes with rotation
- [x] One-tap post-PDF proof deletion & privacy-safe aggregate counters
- [x] Button-only marking, confirmation popup, Dark Mode, PWA, & Multi-Event Unit Hub
- [ ] Anti-prankster Name Claiming (`claimedByUid`)
- [ ] Automated nightly 7-day proof cleanup via GitHub Actions
- [ ] Live Demo Mode screenshots & verified batch adoption metrics

---

## Repository Structure

```text
fall-in/
├── index.html          # Production minified app (served via GitHub Pages)
├── firestore.rules     # Server-enforced Firestore security rules
├── manifest.json       # PWA install manifest (standalone mode)
├── sw.js               # Network-first parade-safe service worker
├── 404.html            # Theme-aware fallback routing broken links to Home/Demo
├── icon-192.png        # App icon (standard)
├── icon-512.png        # App icon (maskable)
└── README.md           # Project documentation
```

---

## License

Copyright © 2026 **Vismay B Srinivas**. All rights reserved.  
Source is visible for portfolio review and security transparency; unauthorized copying, redistribution, or commercial reuse is prohibited without written permission.
