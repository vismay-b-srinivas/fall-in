<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.png" />
  <img src="./assets/banner-light.png" width="100%" alt="Fall In — NCC Roll Call" />
</picture>

<br />

<p>
  <a href="https://vismay-b-srinivas.github.io/fall-in/"><strong>Live App ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://vismay-b-srinivas.github.io/fall-in/?room=demo"><strong>Interactive Demo ↗</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="./firestore.rules"><strong>Firestore Security Rules ↗</strong></a>
</p>

<p>
  <sub>Zero logins · Works inside WhatsApp's in-app browser · Live with NCC cadets · Light &amp; Dark Mode · Installable PWA</sub>
</p>

</div>

---

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./assets/shot-home.png" width="100%" alt="Fall In Home Hub and Multi-Event Unit Hubs in Light Mode" />
      <br />
      <sub><strong>1. Home &amp; Unit Hubs</strong> — Warm Ivory ledger</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./assets/shot-register.png" width="100%" alt="Live Roll Call Register with KPI counts and attendance buttons in Dark Mode" />
      <br />
      <sub><strong>2. Live Attendance Register</strong> — Real-time counts &amp; ✓/✗ marking</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./assets/shot-proof.png" width="100%" alt="Interactive Red-Box Proof Highlighter in Dark Mode" />
      <br />
      <sub><strong>3. Red-Box Proof Editor</strong> — On-canvas highlight &amp; compression</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./assets/shot-pdf.png" width="100%" alt="Generated A4 Absentees PDF with embedded proof" />
      <br />
      <sub><strong>4. A4 Absentees PDF</strong> — Print-locked white paper</sub>
    </td>
  </tr>
</table>

---

## Why It Exists

Before an NCC parade, attendance usually runs on WhatsApp polls and scattered direct messages. Non-respondents disappear in chat silence, absence proofs arrive uncropped across dozens of DMs, and coordinators spend **30–45 minutes** manually assembling an Absentees PDF.

| Stage | WhatsApp Polls & DMs | **Fall In** |
| :--- | :--- | :--- |
| **Cadet Marking** | Poll votes buried in chat; no proof attachment | **One link**, explicit `✓` / `✗` buttons, confirmation popup, pinned `You` bar |
| **Absence Proofs** | Uncropped screenshots scattered in private DMs | Built-in **Red-Box Proof Highlighter** with client-side JPEG compression |
| **Multi-Event Weekends** | 5–8 separate polls flooding the unit group | **Unit Hub** — one permanent link, shared roster, live completion tracking |
| **Seniors' Report** | Manual counting and broken formatting | **One-tap WhatsApp report** (`SD / SW`, `JD / JW`, or `Single List`) |
| **Absentees PDF** | 30–45 min manual formatting in Word or Canva | **Under 60 seconds** — A4 PDF with reasons, proofs, geotags & `No Response` list |

---

## How It Works

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>For Cadets</h3>
      <ul>
        <li><strong>No logins or app install</strong> — opens directly from WhatsApp using silent Firebase Anonymous Authentication.</li>
        <li><strong>Mistap-proof register</strong> — explicit <code>✓</code> (Attending) and <code>✗</code> (Not Attending) buttons, smart cadet-name confirmation popup, widened division dividers, and searchable <strong>Pin Your Name</strong> (<code>You</code> bar).</li>
        <li><strong>Red-Box Proof Highlighter</strong> — attach a timetable, medical slip, or ticket and drag on screen to highlight the date and event in red before submitting.</li>
        <li><strong>Day and night ready</strong> — Warm Ivory Light Mode, low-glare Dark Mode, and standalone PWA install support.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>For Coordinators</h3>
      <ul>
        <li><strong>Multi-Event Unit Hub</strong> — manage any number of concurrent parades, camps, or rehearsals under one permanent link with live <em>"X of Y answered"</em> progress.</li>
        <li><strong>Universal NCC Support</strong> — handles <strong>SD / SW</strong> (3 years), <strong>JD / JW</strong> (2 years), and <strong>Single List</strong> squads, preserves official ranks (<code>SUO</code>, <code>JUO</code>, <code>SGT</code>, <code>CPL</code>), and reuses rosters in one tap.</li>
        <li><strong>Watermark-free A4 PDF</strong> — exports numbered absentees, reasons, scaled red-boxed proofs, geotag lists, and <code>No Response</code> counts on print-locked white paper, with a native <strong>Print / Save as PDF</strong> fallback.</li>
        <li><strong>Co-Coordinator Handoff</strong> — shareable <code>XXXX-XXXX</code> secret codes with one-tap rotation, consolidated <strong>Manage</strong> menu, and hold-to-confirm protection on destructive actions.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Architecture & Security Model

The browser is treated as untrusted. Sensitive absence proofs are isolated in their own Firestore subcollection and enforced server-side in [`firestore.rules`](./firestore.rules), not just hidden in the UI.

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

In-app browsers frequently block `Blob` downloads and crash on multi-megabyte phone photos. Fall In resizes and compresses proofs client-side on an HTML5 `<canvas>` (max 900 px, baking red-box highlights directly into the JPEG) and pairs `jsPDF` with an image-decoded `@media print` fallback (`img.decode()` before `window.print()`) locked to white paper even in Dark Mode.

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
│   ├── banner-light.png  # Adaptive masthead (GitHub Light Mode)
│   ├── banner-dark.png   # Adaptive masthead (GitHub Dark Mode)
│   ├── shot-home.png     # Home Hub & Unit Hubs (Light Mode)
│   ├── shot-register.png # Live Attendance Register (Dark Mode)
│   ├── shot-proof.png    # Red-Box Proof Highlighter (Dark Mode)
│   └── shot-pdf.png      # Generated A4 Absentees PDF (sample)
├── index.html            # Minified production build (GitHub Pages)
├── firestore.rules       # Server-enforced Firestore security rules
├── manifest.json         # Standalone PWA manifest
├── sw.js                 # Network-first service worker
├── 404.html              # Theme-aware fallback page
├── icon-192.png          # App icon (standard)
├── icon-512.png          # App icon (maskable)
├── LICENSE               # All Rights Reserved
└── readme.md             # Project documentation
```

---

<div align="center">
  <sub>Copyright &copy; 2026 Vismay B Srinivas. All rights reserved. Source is public for portfolio review and security transparency; see <a href="./LICENSE"><code>LICENSE</code></a> for details.</sub>
</div>
