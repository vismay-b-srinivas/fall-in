<div align="center">

# Fall In

**Live NCC Roll Call, Absence Proof Register & Instant PDF Exporter**

[![Live App](https://img.shields.io/badge/Live_App-GitHub_Pages-1A1917?style=flat-square)](https://vismay-b-srinivas.github.io/fall-in/)
[![Backend](https://img.shields.io/badge/Backend-Firebase_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![No Build Step](https://img.shields.io/badge/Build-Single_HTML-1F5E3B?style=flat-square)](#tech-stack)
[![License](https://img.shields.io/badge/License-All_Rights_Reserved-A62626?style=flat-square)](#license)

[Open Live App](https://vismay-b-srinivas.github.io/fall-in/) · [Try Demo Mode](https://vismay-b-srinivas.github.io/fall-in/?room=demo)

</div>

---

## Why I Built This

Before every NCC parade, taking attendance in our unit was a mess:

- **WhatsApp polls didn't show who skipped voting.** We had to manually cross-check the entire roster just to find out who hadn't responded.
- **Absence proofs were scattered across DMs.** Cadets sent screenshots privately and usually forgot to mark the date and event with a red box, so we had to chase them again or edit images by hand.
- **Reporting took too long.** Compiling lists of attending, non-attending and non-responding cadets, then building the absentees PDF with every proof attached, took 30 to 45 minutes every parade.

**Fall In** replaces that routine with one shareable link.

> Status: pilot in progress with a real batch.

---

## Features

- **Zero-login live sync.** Opens straight from WhatsApp using silent Firebase Anonymous Auth and updates across devices in real time.
- **NCC roster support.** Built for **SD / SW** (3 years), **JD / JW** (2 years) and **Single List** formats. It cleans pasted WhatsApp lists, keeps official ranks (`SUO`, `JUO`, `SGT`, `CPL`, `PO`, etc.) and prefixes unranked names with `CDT`.
- **1-tap / 2-tap marking and name pinning.** Tap once for **Attending**, double-tap for **Not Attending**, and pin your own name in the **You** bar to avoid mistaps.
- **Built-in red-box proof highlighter.** Absentees upload a proof image and draw red boxes around the date and event on an HTML5 `<canvas>` before saving. Images are compressed in the browser (about 700 KB or less, JPEG).
- **One-tap exports for seniors.** Copy a ready-to-send WhatsApp report (Attending, Not Attending with reasons, No Response), or download an A4 **Absentees PDF** with the red-boxed proofs embedded and a generated-on timestamp.
- **Co-coordinator secret codes.** Each room generates a code that lets seniors share coordinator control or recover access on a new phone. The code is checked on the server by Firestore security rules.
- **Proof cleanup.** A coordinator can delete all uploaded proof images in one tap (attendance and reasons are kept). Proofs also carry a 7-day expiry, and expired proofs are hidden and deleted when a coordinator opens the room.
- **Privacy-safe usage totals.** Only aggregate counts (rooms created, responses marked) are tracked, with no names. Demo and test rooms are excluded.

---

## How It Works

### For Coordinators
1. Open [Fall In](https://vismay-b-srinivas.github.io/fall-in/) and click **+ Create New Roll Call**.
2. Choose your format, paste the cadet list, and save the **Coordinator Code**.
3. Tap **Share** to send the room link to your batch WhatsApp group.
4. Watch responses sync live, tap **Close** when done, then export with **Copy Report** or **Absentees PDF**.
5. Tap **Delete Uploaded Proofs** after saving the PDF to remove sensitive screenshots.

### For Cadets
1. Open the room link from WhatsApp (no login required).
2. Pin your name in the **You** bar at the top.
3. Tap once (or `✓`) for **Attending**, or double-tap (or `✗`) for **Not Attending** to add a reason and a red-boxed proof.

---

## Tech Stack

- **Frontend:** vanilla HTML5, CSS3 and ES modules in a single `index.html`, with no build step.
- **Backend and sync:** Firebase JS SDK v11.6.1 (Anonymous Auth and Cloud Firestore) on the free Spark plan.
- **PDF and images:** `jsPDF` 2.5.1 and HTML5 Canvas (red-box annotation and JPEG compression in the browser).
- **Hosting:** GitHub Pages.

---

## Security & Privacy

Access control is enforced on the server in [`firestore.rules`](./firestore.rules):

- **Proof isolation.** Proofs live in a separate `proofs` subcollection that only the room's coordinators can read. Cadets cannot view another cadet's proof or overwrite it.
- **Secret codes stay private.** Co-coordinator codes are stored in a protected document that cadets cannot read. They are checked during Firestore rule evaluation.
- **Server-clock auto-close.** Deadlines are checked against Google's server time, so changing a phone's clock does not bypass them.
- **No room browsing.** Rooms cannot be listed, so you need the exact link to open one.
- **API key restriction.** The Firebase browser key is restricted to `https://vismay-b-srinivas.github.io/*`.
- **The Firebase web config is public by design.** Security comes from the Firestore rules, not from hiding the config.

### Known Limitations

- **Cadets don't log in.** While a room is open, any cadet with the link can change any row, so cadets are asked to tap only their own name.
- **Names and absence reasons are visible to anyone with the link.** Reasons should be short and free of medical details. Proof images are visible only to coordinators.
- **Coordinator access follows the browser.** If you clear site data or switch phones, use the Coordinator Code to regain access.
- **Proof cleanup runs from the coordinator's app.** There is no server timer, so expired proofs are removed when a coordinator opens the room.

---

## Project Structure

```text
fall-in/
├── index.html        # Single-file web app
├── firestore.rules   # Server-enforced Firestore security rules
├── LICENSE           # Copyright notice
└── README.md         # Project documentation
```

---

## Author

Built by **CDT Vismay B Srinivas**

## License

Copyright © 2026 Vismay B Srinivas. All rights reserved.  
See [`LICENSE`](./LICENSE) for details.