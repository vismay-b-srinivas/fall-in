<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.png" />
  <img src="./assets/wordmark-light.png" width="240" alt="Fall In — NCC Roll Call" />
</picture>

<p>One link for the squad. Private red-box proofs for coordinators. A print-ready A4 Absentees PDF in under 60 seconds.</p>

<p>
  <a href="https://vismay-b-srinivas.github.io/fall-in/"><strong>Live App</strong></a>
    ·  
  <a href="https://vismay-b-srinivas.github.io/fall-in/?room=demo"><strong>Demo Room</strong></a>
    ·  
  <a href="https://vismay-b-srinivas.github.io/fall-in/?unit=demo"><strong>Demo Unit Hub</strong></a>
    ·  
  <a href="./firestore.rules"><strong>Firestore Security Rules</strong></a>
</p>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase-hero-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase-hero-light.png" />
  <img src="./assets/showcase-hero-light.png" width="100%" alt="Fall In — Home Hub, Multi-Event Unit Hubs, and Live Attendance Register" />
</picture>

</div>

---

## Saturday Night Before Parade

Every NCC cadet knows how parade roll call actually goes.

A WhatsApp poll drops into the batch group on Saturday evening. Twenty minutes later, it is buried under replies. Half the squad votes; the rest disappear into chat silence. Anyone who cannot make parade starts messaging seniors privately—uncropped medical slips, exam timetables, and bus tickets scattered across a dozen DMs without dates highlighted.

Then comes the real tax: **30 to 45 minutes** of cross-checking who stayed silent, manually counting SDs and SWs, opening screenshots one by one to draw red boxes around dates, and stitching everything into an Absentees PDF before inspection.

**Fall In** was built to end that routine without asking a single cadet to install an app or create an account.

| Moment | WhatsApp Polls & DMs | **Fall In** |
| :--- | :--- | :--- |
| **Cadet Marking** | Poll votes buried in chat; accidental taps; no proof flow | **One link**, button-only `✓` / `✗` marking, cadet-name confirmation, searchable `You` Pin Bar |
| **Absence Proofs** | Uncropped slips scattered across private DMs | Built-in **Red-Box Proof Highlighter** with client-side JPEG compression |
| **Busy Weekends** | 5–8 separate polls flooding the unit group | **Multi-Event Unit Hub** — one permanent link, shared roster, live *"X of Y answered"* tracking |
| **Seniors' Report** | Manual counting and broken WhatsApp formatting | **One-tap WhatsApp report** (`SD / SW`, `JD / JW`, or `Single List`) |
| **Absentees PDF** | 30–45 minutes stitching screenshots in Word or Canva | **Under 60 seconds** — watermark-free A4 PDF with reasons, proofs, geotags & `No Response` list |

---

## How a Roll Call Unfolds

### 1. The Link Drops in WhatsApp
Cadets tap one link straight from the group chat. Silent Firebase Anonymous Authentication signs the session in the background—no passwords, no OTPs, no onboarding screens.

To keep fast thumb-scrolling from marking the wrong squadmate, rows ignore accidental row taps and respond only to explicit **`✓` (Attending)** and **`✗` (Not Attending)** buttons, backed by widened division dividers, a searchable **`You` Pin Bar** (which ignores rank prefixes while typing, jumps straight to the row, and supports unpinning), and a cadet-name confirmation popup on unpinned marks. Each room runs in either **Formal Parade** mode (requiring a reason and proof status on `✗`) or **Quick Sign-Up** mode (fast `✓` / `✗` responses).

### 2. The Red-Box Moment
In Formal Parade mode, tapping **`✗`** opens the absence dialog displaying the cadet's name directly—asking for a reason and letting them select **Upload Proof**, **Geotag to be sent**, or **To be sent**. When uploading a timetable, medical slip, or travel ticket, the cadet drags directly on the image to draw a **red highlight box** around the exact date and event before saving.

The browser downscales the photo, bakes the red box into a compressed JPEG on an HTML5 `<canvas>`, and writes it to a coordinator-only subcollection—never into the group chat.

### 3. The 60-Second Finish Line
When the deadline hits—either automatically via a **server-enforced auto-close timestamp** or manually via **Close Roll Call**—the coordinator copies the formatted **WhatsApp Seniors' Report** in one tap and downloads a clean, watermark-free **A4 Absentees PDF** containing numbered absentees, reasons, scaled red-boxed proofs, geotag lists, and every non-respondent. On restricted in-app browsers that block file downloads, a built-in **Print / Save as PDF** fallback takes over automatically.

One final confirmed tap on **Delete Uploaded Proofs** wipes every sensitive image off Firestore while keeping the text attendance record intact. Destructive room resets are further guarded by a **hold-to-confirm** press.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase-workflow-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase-workflow-light.png" />
  <img src="./assets/showcase-workflow-light.png" width="100%" alt="Fall In — Red-Box Proof Editor to Generated A4 Absentees PDF" />
</picture>

</div>

### Built for Any Unit, Not Just One Batch
- **Multi-Event Unit Hub (`?unit=...`):** When a single weekend packs multiple parades, orientations, and rehearsals, coordinators share one permanent unit link backed by a single master roster, a one-time session identity check, and live *"X of Y answered"* progress across every open event.
- **Universal NCC Formats:** Supports **SD / SW** (3 years), **JD / JW** (2 years), and **Single List** squads. Paste any raw WhatsApp list once—numbering and bullets strip out automatically, official Army/Navy/Air Wing ranks (`SUO`, `JUO`, `SGT`, `CPL`, `PO`, etc.) stay intact, coordinators can choose **pasted seniority order** or **A–Z** sorting (with an optional `CDT` prefix toggle), and **New Event (Same Roster)** reuses any batch in seconds.
- **Co-Coordinator Handoff:** Rooms and Unit Hubs generate 8-character secret **Coordinator Codes** (`XXXX-XXXX`, excluding lookalike characters `0/O/1/I/L`) with one-tap rotation, letting backup seniors unlock full controls or recover access on another device without sharing accounts.
- **Daylight Ledger & Late-Night Dark Mode:** Styled as a flat Warm Ivory paper register (`#F4F3EF`) for parade-ground sunlight, paired with a low-glare **Dark Mode** toggle (`fallin_theme`) for late-night roll calls—while strictly locking exported PDFs and `@media print` layouts to clean white paper with zero watermarks or author branding.

---

## Engineered for Parade-Ground Reality

Building a tool that runs inside WhatsApp's restricted in-app browser on spotty 4G—while guarding real cadets' medical slips and hall tickets on Firebase's free Spark tier—meant treating the browser as untrusted from day one.

Sensitive proofs live in their own subcollection and are governed server-side in [`firestore.rules`](./firestore.rules), not merely hidden in the interface.

```mermaid
flowchart LR
    A["Cadet / Coordinator<br/>WhatsApp WebView or Browser"] -->|Silent Anonymous Auth| B["Firebase Auth<br/>Session UID"]
    B --> C["Firestore Security Rules<br/>Schema, Role & Clock Checks"]

    subgraph Firestore ["Cloud Firestore — Server-Enforced Boundaries"]
        direction TB
        U["units/{unitId}<br/>Master Roster, Linked Events & Unit Access"]
        R["rooms/{roomId}<br/>Event Roster, Metadata & Auto-Close"]
        E["rooms/{roomId}/entries/{cadetId}<br/>✓ / ✗ Status, Reason & Proof Flag"]
        P["rooms/{roomId}/proofs/{cadetId}<br/>Coordinator-Only Read · Self/Coord Delete"]
        K["private/access & coordinators/{uid}<br/>Server-Matched XXXX-XXXX Codes"]
        M["analytics/summary<br/>Anonymous +1 Totals Only"]
    end

    C --> U
    C --> R
    C --> E
    C -->|Write: Open Room · Read: Coordinator| P
    C -->|Server Code Match| K
    C -->|Excludes Demo & Test Rooms| M
```

| Safeguard | How It Is Enforced |
| :--- | :--- |
| **Proof Isolation** | Cadets upload compressed JPEG data URLs (`<= 700,000` Base64 chars, `~510 KB` binary) to `proofs/{cadetId}` while the room is open. **Only verified coordinators can read** proofs; only coordinators or the original uploading session (`uploadedBy == request.auth.uid`, while open) can update or delete them—enforced on Firebase's servers in [`firestore.rules`](./firestore.rules). |
| **Server-Clock Deadlines & Schema Locks** | Room closures enforce `request.time.toMillis() < autoCloseAtMs` against Google's server clock, directory listing (`allow list`) is disabled on rooms and access docs, and strict `hasAll` / `hasOnly` schema checks cap roster size (`<= 300`) and field lengths. |
| **Post-PDF Wipe & 7-Day Expiry** | **Delete Uploaded Proofs** wipes all proof images right after PDF export while preserving attendance and reasons, backed by a **7-day expiry** timestamp (`expiresAt`). |
| **API Key Lock** | Google Cloud browser key is HTTP-referrer restricted (`vismay-b-srinivas.github.io/*`) and scoped strictly to **Cloud Firestore**, **Identity Toolkit**, and **Token Service** APIs. |
| **Privacy-Safe Metrics** | Tracks only anonymous `+1` aggregate totals (`roomsCreated`, `responsesMarked`) with zero cookies, zero Google Analytics, zero cadet PII, and automatic Demo/Test room exclusion. |

---

## Under the Hood

<details>
<summary><strong>Why a zero-build, single-file architecture?</strong></summary>

<br />

Parade roll calls happen on budget Android phones over congested 4G inside WhatsApp's built-in WebView. Shipping a single zero-build `index.html` over GitHub Pages CDN (native ES modules, Firebase JS SDK `v11.6.1`, and `jsPDF` `2.5.1`) eliminates bundler complexity, cold starts, and backend hosting costs while keeping the full source transparent and auditable in one file.

</details>

<details>
<summary><strong>Surviving WhatsApp's in-app WebView</strong></summary>

<br />

In-app browsers routinely block `Blob` downloads and stall on multi-megabyte phone camera photos. Fall In downscales and compresses every proof client-side on an HTML5 `<canvas>` (max 900 px, baking red-box annotations straight into the JPEG) and pairs `jsPDF` with an image-decoded `@media print` fallback (`img.decode()` before `window.print()`) locked to white paper regardless of theme.

</details>

<details>
<summary><strong>Atomic writes & Spark-tier storage discipline</strong></summary>

<br />

Rather than writing an entire batch into one contended document, each cadet writes atomically to `rooms/{roomId}/entries/{cadetId}`, preventing write collisions when dozens of cadets tap simultaneously. Base64 proof images stay isolated under `proofs/{cadetId}` and are subscribed to exclusively by coordinators—keeping cadet bandwidth tiny and enabling instant storage cleanup after every parade.

</details>

---

## Honest Trade-Offs & Roadmap

No real-world app is magic. These are the deliberate trade-offs in the current release:

- **Browser-bound anonymous identity:** Clearing browser storage or switching phones generates a new anonymous UID. Coordinators recover full control on any device using their saved `XXXX-XXXX` Coordinator Code.
- **Client-triggered 7-day proof expiry:** Expired proofs purge automatically when a coordinator opens the room (or immediately via **Delete Uploaded Proofs**). An unattended nightly cleanup job via GitHub Actions is queued next so proofs expire even if a room is never reopened.
- **Open-link cadet trust model:** Cadets mark without accounts to keep adoption friction near zero. Confirmation popups and the Unit Hub identity check prevent *accidental* mistaps, while **Anti-Prankster Name Claiming** (`claimedByUid` device binding with coordinator release) is planned to block deliberate tampering.
- **Hub-created vs. standalone linked rooms:** Events created directly inside a Unit Hub inherit coordinator access from the hub's `unitId` link, whereas externally created standalone rooms manually linked into a hub retain their own individual `Access` code for proof visibility and PDF export.
- **Client-incremented aggregate counters:** `analytics/summary` enforces strict `+1` counter rules without storing PII, but because it relies on Anonymous Auth without App Check, a scripted client could theoretically inflate aggregate counts (without ever accessing roll-call data or proofs).

### Roadmap
- [x] Real-time `SD / SW`, `JD / JW`, and `Single List` roll calls with NCC rank preservation
- [x] Formal Parade & Quick Sign-Up modes with button-only marking and cadet-name confirmation
- [x] Interactive Red-Box Proof Highlighter & white-paper-locked A4 Absentees PDF / Print fallback
- [x] Co-coordinator `XXXX-XXXX` access codes with rotation, server-enforced deadlines & hold-to-confirm Reset
- [x] One-tap post-PDF proof wipe, 7-day expiry & privacy-safe `+1` counters
- [x] Searchable `You` Pin Bar, Dark Mode & Multi-Event Unit Hub
- [ ] Anti-Prankster Name Claiming (`claimedByUid`)
- [ ] Automated nightly 7-day proof cleanup via GitHub Actions

---

## Repository Layout

```text
fall-in/
├── assets/
│   ├── wordmark-light.png          # Transparent serif wordmark (Light Mode)
│   ├── wordmark-dark.png           # Transparent serif wordmark (Dark Mode)
│   ├── showcase-hero-light.png     # Studio Hero Showcase (Light Mode)
│   ├── showcase-hero-dark.png      # Studio Hero Showcase (Dark Mode)
│   ├── showcase-workflow-light.png # Proof-to-PDF Showcase (Light Mode)
│   └── showcase-workflow-dark.png  # Proof-to-PDF Showcase (Dark Mode)
├── index.html                      # Zero-build, single-file production app (GitHub Pages)
├── firestore.rules                 # Server-enforced Firestore security rules
├── LICENSE                         # All Rights Reserved
└── readme.md                       # Project documentation
```

---

<div align="center">
  <sub>Copyright © 2026 Vismay B Srinivas. All rights reserved. Source is public for portfolio review and security transparency; see <a href="./LICENSE"><code>LICENSE</code></a> for details.</sub>
</div>
