<div align="center">

<br />

<img src="./icon-192.png" width="54" height="54" alt="Fall In icon" />

<br />
<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.png" />
  <img src="./assets/wordmark-light.png" width="230" alt="Fall In — NCC Roll Call" />
</picture>

<p>Real-time NCC parade attendance, private red-box absence proofs, and print-ready A4 absentee reports.</p>

<p>
  <a href="https://vismay-b-srinivas.github.io/fall-in/"><strong>Live App</strong></a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://vismay-b-srinivas.github.io/fall-in/?room=demo"><strong>Interactive Demo</strong></a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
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

## Why It Exists

Before an NCC parade, attendance usually runs on WhatsApp polls and scattered direct messages. Non-respondents disappear in chat silence, absence proofs arrive uncropped across dozens of DMs, and coordinators spend **30–45 minutes** manually stitching an Absentees PDF.

| Stage | WhatsApp Polls & DMs | **Fall In** |
| :--- | :--- | :--- |
| **Cadet Marking** | Poll votes buried in chat; no proof attachment | **One link**, explicit `✓` / `✗` buttons, confirmation popup, pinned `You` bar |
| **Absence Proofs** | Uncropped screenshots scattered in private DMs | Built-in **Red-Box Proof Highlighter** with client-side JPEG compression |
| **Multi-Event Weekends** | 5–8 separate polls flooding the unit group | **Unit Hub** — one permanent link, shared roster, live completion tracking |
| **Seniors' Report** | Manual counting and broken formatting | **One-tap WhatsApp report** (`SD / SW`, `JD / JW`, or `Single List`) |
| **Absentees PDF** | 30–45 min manual formatting in Word or Canva | **Under 60 seconds** — A4 PDF with reasons, proofs, geotags & `No Response` list |

---

## From Red-Box Proof to A4 PDF

When a cadet marks `✗`, they attach a timetable, medical slip, or ticket and drag directly on screen to highlight the date and event in red. Coordinators export the entire batch's watermark-free A4 Absentees PDF—complete with counts, reasons, scaled proofs, geotag lists, and non-respondents—in a single tap.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/showcase-workflow-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/showcase-workflow-light.png" />
  <img src="./assets/showcase-workflow-light.png" width="100%" alt="Fall In — Red-Box Proof Editor to Generated A4 Absentees PDF" />
</picture>

</div>

---

## How It Works

### For Cadets
* **Zero logins or app install:** Opens directly from WhatsApp using silent Firebase Anonymous Authentication.
* **Mistap-proof register:** Explicit `✓` (Attending) and `✗` (Not Attending) buttons, a smart cadet-name confirmation popup, widened division dividers, and a searchable **Pin Your Name** (`You`) bar.
* **Red-Box Proof Highlighter:** Upload a screenshot and drag on the canvas to frame the date and event in red before saving.
* **Built for day and night:** Warm Ivory paper register for sunlight legibility, low-glare Dark Mode for late-night roll calls, and standalone PWA install support.

### For Coordinators
* **Multi-Event Unit Hub:** Run any number of concurrent parades, camps, or rehearsals under one permanent link with a shared roster and live *"X of Y answered"* progress.
* **Universal NCC support:** Works for **SD / SW** (3 years), **JD / JW** (2 years), and **Single List** squads, preserves official ranks (`SUO`, `JUO`, `SGT`, `CPL`), and reuses rosters in one tap.
* **Print-locked A4 PDF:** Exports clean white-paper reports even when Dark Mode is active, paired with a native **Print / Save as PDF** fallback for restricted in-app browsers.
* **Co-Coordinator handoff & safe controls:** Shareable `XXXX-XXXX` secret codes with one-tap rotation, consolidated **Manage** menu, and hold-to-confirm protection on destructive actions.

---

## Architecture & Security Model

The browser is treated as untrusted. Sensitive absence proofs are isolated in their own Firestore subcollection and enforced server-side in [`firestore.rules`](./firestore.rules), rather than merely hidden in the interface.

```mermaid
flowchart LR
    A["Cadet / Coordinator<br/>WhatsApp WebView or Mobile Browser"] -->|Silent Anonymous Auth| B["Firebase Auth<br/>Session UID"]
    B --> C["Firestore Security Rules"]

    subgraph Firestore ["Cloud Firestore — Server-Enforced Boundaries"]
        direction TB
        D["units/{unitId}<br/>Shared Unit Roster & Linked Events"]
        E["rooms/{roomId}<br/>Event Roster, Metadata & Lock State"]
        F["rooms/{roomId}/entries/{cadetId}<br/>Status, Reason & Proof State"]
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

| Safeguard | Enforcement |
| :--- | :--- |
| **Proof Isolation** | Cadets write compressed JPEGs (`<= 700 KB`) to `proofs/{cadetId}`, while **only verified coordinators** can read or delete images—enforced on Firebase's servers in [`firestore.rules`](./firestore.rules). |
| **Post-PDF Wipe & Expiry** | One-tap **Delete Uploaded Proofs** removes all proof images right after PDF export while keeping attendance and reasons intact, backed by a **7-day expiry** timestamp. |
| **API Key Lock** | Google Cloud browser key is HTTP-referrer restricted (`vismay-b-srinivas.github.io/*`) and scoped strictly to **Cloud Firestore**, **Identity Toolkit**, and **Token Service** APIs. |
| **Privacy-Safe Metrics** | Tracks only anonymous `+1` totals (`roomsCreated`, `responsesMarked`) with zero cookies, zero Google Analytics, and automatic Demo/Test exclusion. |

---

## Engineering Decisions

<details>
<summary><strong>Zero-build, single-file production bundle</strong></summary>

<br />

Parade roll calls run on congested 4G inside WhatsApp's built-in WebView. Serving a single minified `index.html` over GitHub Pages CDN (ES modules, Firebase JS SDK v11.6.1, and `jsPDF` 2.5.1) avoids framework overhead, cold starts, and backend hosting costs while staying fast on budget Android phones.

</details>

<details>
<summary><strong>Designing around WhatsApp's in-app browser</strong></summary>

<br />

In-app browsers frequently block `Blob` downloads and stall on multi-megabyte phone photos. Fall In resizes and compresses proofs client-side on an HTML5 `<canvas>` (max 900 px, baking red-box highlights directly into the JPEG) and pairs `jsPDF` with an image-decoded `@media print` fallback (`img.decode()` before `window.print()`) locked to white paper even in Dark Mode.

</details>

<details>
<summary><strong>Atomic writes & Spark-tier storage discipline</strong></summary>

<br />

Each cadet writes atomically to `rooms/{roomId}/entries/{cadetId}` rather than updating a single shared roster document, preventing write collisions when dozens of cadets respond at once. Base64 proof images stay isolated under `proofs/{cadetId}` and are subscribed to only by coordinators—keeping cadet data usage minimal and allowing one-tap storage cleanup after every parade.

</details>

---

## Known Limitations & Roadmap

* **Browser-bound anonymous identity:** Clearing browser storage or switching devices generates a new anonymous UID. Coordinators restore full control on any device using their saved `XXXX-XXXX` Coordinator Code.
* **Client-triggered 7-day proof expiry:** Expired proofs are automatically purged when a coordinator opens the room (or manually via **Delete Uploaded Proofs**). An unattended nightly cleanup job via GitHub Actions is planned.
* **Open-link cadet trust model:** Cadets mark without accounts to keep adoption effortless. **Anti-prankster Name Claiming** (`claimedByUid`) inside the Unit Hub is queued on the roadmap.
* **Unit Hub vs. Event Room codes:** Unlocking a Unit Hub lets a co-coordinator manage the shared roster and linked events, while individual event rooms keep their own `Access` code for proof visibility and PDF export.

### Roadmap
- [x] Real-time `SD / SW`, `JD / JW`, and `Single List` roll calls with NCC rank preservation
- [x] Interactive Red-Box Proof Highlighter & print-safe A4 Absentees PDF export
- [x] Co-coordinator `XXXX-XXXX` access codes with rotation & hold-to-confirm destructive controls
- [x] One-tap post-PDF proof wipe, 7-day expiry & tamper-resistant `+1` counters
- [x] Button-only marking, confirmation popup, searchable Pin picker, Dark Mode, PWA & Unit Hub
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
├── manifest.json                   # Standalone PWA manifest
├── sw.js                           # Network-first service worker
├── 404.html                        # Theme-aware fallback page
├── icon-192.png                    # App icon (standard)
├── icon-512.png                    # App icon (maskable)
├── LICENSE                         # All Rights Reserved
└── readme.md                       # Project documentation
```

---

<div align="center">
  <sub>Copyright &copy; 2026 Vismay B Srinivas. All rights reserved. Source is public for portfolio review and security transparency; see <a href="./LICENSE"><code>LICENSE</code></a> for details.</sub>
</div>
