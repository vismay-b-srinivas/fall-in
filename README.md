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
  <a href="https://vismay-b-srinivas.github.io/fall-in/?room=demo"><strong>Try 30-Second Demo</strong></a>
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

A WhatsApp poll drops into the batch group on Saturday evening. Twenty minutes later, it is buried under replies. Half the squad votes; the rest disappear into chat silence. Anyone who cannot make parade starts messaging seniors privately—uncropped medical slips, exam timetables, and bus tickets scattered across a dozen DMs.

Then comes the real tax: **30 to 45 minutes** of cross-checking who stayed silent, manually counting SDs and SWs, opening screenshots one by one to mark dates, and stitching everything into an Absentees PDF before inspection.

**Fall In** was built to end that routine without asking a single cadet to install an app or create an account.

| Moment | WhatsApp Polls & DMs | **Fall In** |
| :--- | :--- | :--- |
| **Cadet Marking** | Poll votes buried in chat; accidental taps; no proof flow | **One link**, explicit `✓` / `✗` buttons, confirmation popup, pinned `You` bar |
| **Absence Proofs** | Uncropped slips scattered across private DMs | Built-in **Red-Box Proof Highlighter** with client-side JPEG compression |
| **Busy Weekends** | 5–8 separate polls flooding the unit group | **Multi-Event Unit Hub** — one permanent link, shared roster, live progress |
| **Seniors' Report** | Manual counting and broken WhatsApp formatting | **One-tap report** (`SD / SW`, `JD / JW`, or `Single List`) |
| **Absentees PDF** | 30–45 minutes stitching screenshots in Word or Canva | **Under 60 seconds** — A4 PDF with reasons, proofs, geotags & `No Response` list |

---

## How a Roll Call Unfolds

### 1. The Link Drops in WhatsApp
Cadets tap one link straight from the group chat. Silent Firebase Anonymous Authentication signs the session in the background—no passwords, no OTPs, no onboarding screens.

To keep fast thumb-scrolling from marking the wrong squadmate, rows respond only to explicit **`✓` (Attending)** and **`✗` (Not Attending)** buttons, backed by a cadet-name confirmation popup, widened division dividers, and a searchable **`You` Pin Bar** that keeps a cadet's own row one tap away.

### 2. The Red-Box Moment
When a cadet marks **`✗`**, Fall In asks for their reason and lets them choose **Upload Proof**, **Geotag to be sent**, or **To be sent**. If they upload a timetable, medical slip, or ticket, they drag directly on the image to draw a **red highlight box** around the exact date and event before saving.

The browser resizes the photo, bakes the red box straight into a compressed JPEG on an HTML5 `<canvas>`, and sends it into a coordinator-only vault—never into the group chat.

### 3. The 60-Second Finish Line
When the deadline hits, the coordinator locks the room with a hold-to-confirm press, copies the formatted **WhatsApp Seniors' Report** in one tap, and downloads a clean, watermark-free **A4 Absentees PDF** containing numbered absentees, reasons, scaled red-boxed proofs, geotag lists, and every non-respondent.

One final tap on **Delete Uploaded Proofs** wipes every sensitive image off the server while keeping the text attendance record intact.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase-workflow-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase-workflow-light.png" />
  <img src="./assets/showcase-workflow-light.png" width="100%" alt="Fall In — Red-Box Proof Editor to Generated A4 Absentees PDF" />
</picture>

</div>

### Built for Any Unit, Not Just One Batch
* **Multi-Event Unit Hub:** When one weekend packs six parades, drone orientations, and rehearsals, coordinators share a single permanent unit link backed by one roster and live *"X of Y answered"* tracking.
* **Universal NCC Formats:** Supports **SD / SW**, **JD / JW**, and **Single List** squads. Paste any raw WhatsApp list once—numbering and bullets strip out automatically, official ranks (`SUO`, `JUO`, `SGT`, `CPL`, `PO`) stay intact, and **New Event (Same Roster)** reuses it in seconds.
* **Co-Coordinator Handoff:** Every room generates an 8-character secret **Coordinator Code** (`XXXX-XXXX`) with one-tap rotation, letting backup seniors unlock full controls or recover access on another phone without sharing logins.
* **Daylight Ledger & Late-Night Dark Mode:** Styled as a flat Warm Ivory paper register (`#F4F3EF`) for parade-ground sunlight, paired with a low-glare **Dark Mode** toggle (`fallin_theme`) for late-night roll calls—while strictly locking exported PDFs and `@media print` layouts to clean white paper.

---

## Engineered for Parade-Ground Reality

Building a tool that runs inside WhatsApp's restricted in-app browser on spotty 4G—while guarding real cadets' medical slips and hall tickets on Firebase's free Spark tier—meant treating the browser as untrusted from day one.

Sensitive proofs live in their own subcollection and are enforced server-side in [`firestore.rules`](./firestore.rules), not merely hidden in the interface.

```mermaid
flowchart LR
    A["Cadet / Coordinator<br/>WhatsApp WebView or Mobile Browser"] -->|Silent Anonymous Auth| B["Firebase Auth<br/>Session UID"]
    B --> C["Firestore Security Rules"]

    subgraph Firestore ["Cloud Firestore — Server-Enforced Boundaries"]
        direction TB
        D["units/{unitId}<br/>Shared Unit Roster & Linked Events"]
        E["rooms/{roomId}<br/>Event Roster, Metadata & Lock State"]
        F["rooms/{roomId}/entries/{cadetId}<br/>✓ / ✗ Status, Reason & Proof State"]
        G["rooms/{roomId}/proofs/{cadetId}<br/>Coordinator-Only Read & Wipe"]
        H["rooms/{roomId}/private/access<br/>8-Char Secret Coordinator Code"]
        I["rooms/{roomId}/coordinators/{uid}<br/>Verified Co-Coordinator Registry"]
        J["analytics/summary<br/>+1 Aggregate Counters Only"]
    end

    C --> D
    C --> E
    C --> F
    C -->|Write: Cadet · Read/Wipe: Coordinator| G
    C -->|Server Code-Match Verification| H
    C --> I
    C -->|Excludes Demo & Test Rooms| J
```

| Safeguard | How It Is Enforced |
| :--- | :--- |
| **Proof Isolation** | Cadets write compressed JPEGs (`<= 700 KB`) to `proofs/{cadetId}`, while **only verified room coordinators** can read or delete images—enforced on Firebase's servers in [`firestore.rules`](./firestore.rules). |
| **Post-PDF Wipe & Expiry** | One-tap **Delete Uploaded Proofs** removes all proof images immediately after PDF export while preserving attendance and reasons, backed by a **7-day expiry** timestamp. |
| **API Key Lock** | Google Cloud browser key is HTTP-referrer restricted (`vismay-b-srinivas.github.io/*`) and scoped strictly to **Cloud Firestore**, **Identity Toolkit**, and **Token Service** APIs. |
| **Privacy-Safe Metrics** | Tracks only anonymous `+1` aggregate totals (`roomsCreated`, `responsesMarked`) with zero cookies, zero Google Analytics, zero cadet PII, and automatic Demo/Test room exclusion. |

---

## Under the Hood

<details>
<summary><strong>Why a zero-build, single-file production bundle?</strong></summary>

<br />

Parade roll calls happen on budget Android phones over congested 4G inside WhatsApp's built-in WebView. Shipping a single minified `index.html` over GitHub Pages CDN (native ES modules, Firebase JS SDK v11.6.1, and `jsPDF` 2.5.1) eliminates framework overhead, cold starts, and backend hosting bills while keeping load times near-instant.

</details>

<details>
<summary><strong>Surviving WhatsApp's in-app WebView</strong></summary>

<br />

In-app browsers routinely block `Blob` downloads and choke on multi-megabyte phone camera photos. Fall In downscales and compresses every proof client-side on an HTML5 `<canvas>` (max 900 px, baking red-box annotations into the JPEG) and pairs `jsPDF` with an image-decoded `@media print` fallback (`img.decode()` before `window.print()`) locked to white paper regardless of theme.

</details>

<details>
<summary><strong>Atomic writes & Spark-tier storage discipline</strong></summary>

<br />

Rather than writing an entire batch into one contended document, each cadet writes atomically to `rooms/{roomId}/entries/{cadetId}`, preventing write collisions when dozens of cadets tap at once. Base64 proof images stay isolated under `proofs/{cadetId}` and are subscribed to exclusively by coordinators—keeping cadet bandwidth tiny and enabling instant storage cleanup after every parade.

</details>

---

## Honest Trade-Offs & What's Next

No real-world app is magic. These are the deliberate trade-offs in the current release:

* **Browser-bound anonymous identity:** Clearing browser storage or switching phones generates a new anonymous UID. Coordinators recover full control on any device using their saved `XXXX-XXXX` Coordinator Code.
* **Client-triggered 7-day proof expiry:** Expired proofs purge automatically when a coordinator opens the room (or immediately via **Delete Uploaded Proofs**). An unattended nightly cleanup job via GitHub Actions is queued next.
* **Open-link cadet trust model:** Cadets mark without accounts to keep adoption friction near zero. **Anti-prankster Name Claiming** (`claimedByUid` binding inside the Unit Hub) is planned to lock rows to each cadet's device.
* **Unit Hub vs. Event Room codes:** Unlocking a Unit Hub lets a co-coordinator manage the shared roster and linked events, while individual event rooms keep their own `Access` code for proof visibility and PDF export.

### Roadmap
- [x] Real-time `SD / SW`, `JD / JW`, and `Single List` roll calls with NCC rank preservation
- [x] Interactive Red-Box Proof Highlighter & print-safe A4 Absentees PDF export
- [x] Co-coordinator `XXXX-XXXX` access codes with rotation & hold-to-confirm destructive controls
- [x] One-tap post-PDF proof wipe, 7-day expiry & tamper-resistant `+1` counters
- [x] Button-only marking, confirmation popup, searchable Pin picker, Dark Mode & Unit Hub
- [ ] Anti-prankster Name Claiming (`claimedByUid`)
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
├── index.html                      # Minified production build (GitHub Pages)
├── firestore.rules                 # Server-enforced Firestore security rules
├── LICENSE                         # All Rights Reserved
└── readme.md                       # Project documentation
```

---

<div align="center">
  <sub>Copyright © 2026 Vismay B Srinivas. All rights reserved. Source is public for portfolio review and security transparency; see <a href="./LICENSE"><code>LICENSE</code></a> for details.</sub>
</div>
