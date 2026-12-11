# CakeBell — Dimensional Local-First Birthday Tracker PWA

> An installable, offline-ready 3D birthday tracking web app turning dates and celebrations into a warm, effortless ritual.  
> **Author:** Sthavir Kiran Kulkarni · **Source Access:** Private (View-Only on Request) · **License:** All Rights Reserved

---

## 1. Problem Statement
Birthdays buried in plain calendar entries or spreadsheets feel sterile and are easy to miss — while bloated reminder apps demand accounts, subscriptions, and cloud tracking just to remember the people who matter.

---

## 2. Proposed Solution
Craft a tactile, art-directed 3D Progressive Web App combining multi-stop radial lighting, subtle WebGL dimensionality, high-contrast countdown KPIs, and a clean Google Sheets / Apps Script bridge for effortless personal data portability.

---

## 3. What Was Created
- **Dimensional Atmosphere & 3D Centerpiece:** Multi-stop fixed radial depth gradients, subtle film grain & vignette, floating glass pill navigation, and a throttled Three.js + GSAP visual stage.
- **Zero-Friction Countdown & KPI Cards:** Semantic high-contrast cards surfacing upcoming birthdays, days remaining, and celebration status in a clean 3-zone responsive hero layout.
- **Offline-Ready PWA + Sheets Integration:** Runs smoothly as an installable web app while supporting structured Google Sheets / Apps Script synchronization.

### Interface Preview

![CakeBell — Dimensional 3D Birthday Tracker PWA Preview](./screenshots/preview-1.png)

---

## 4. Tools & Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend & Motion** | `HTML5` · `CSS3` · `JavaScript (ES6+)` · `Three.js` · `GSAP` |
| **App & Data** | `Progressive Web App (PWA)` · `Google Apps Script` · `Google Sheets` |

---

## 5. Top-Level Architecture Overview
CakeBell demonstrates product-level visual polish paired with lightweight, zero-server engineering — proving that everyday utility apps can feel warm, memorable, and instantaneous on both desktop and mobile.

```mermaid
flowchart LR
    SHEETS["Google Sheets + Apps Script Bridge"] <--> PWA["CakeBell Offline PWA"]
    PWA --> STAGE["3-Layer Atmosphere + Three.js / GSAP Stage"]
    PWA --> KPI["Live Countdown & Upcoming Celebration Cards"]
```

---

## 🔒 Protected Project Vault — Request Read-Only Access

To protect intellectual property and prevent unauthorized copying, full source repositories are kept **private**.  
Recruiters, hiring managers, and collaborators reviewing my resume can request **read-only, view-only access** (downloads and copying disabled) to curated files directly:

> **👉 [Request Read-Only Access to Curated Files & Previews](https://drive.google.com/drive/folders/1oizUBlCscyw5HSUZkI3L2R8Ek9yVivnz?usp=sharing)**  
> *Included upon approval:* Curated visual showcase captures, design-token overview, and selected read-only UI/Apps Script excerpts.  
> *How it works:* Click the link → click **Request Access** → I review your request and click **Approve** → you receive view-only access directly.  
> *Prefer email or a live codebase walkthrough?* Reach me at [sthavirkk@gmail.com](mailto:sthavirkk@gmail.com) or [LinkedIn](https://www.linkedin.com/in/sthavir/).

---

<sub>Copyright © 2026 Sthavir Kiran Kulkarni. All Rights Reserved. See <a href="./LICENSE">LICENSE</a>.</sub>
