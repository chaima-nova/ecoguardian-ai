
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:052E22,45:087F5B,100:69FF93&height=210&section=header&text=EcoGuardian%20AI&fontSize=52&fontColor=F4FFF8&fontAlignY=38&desc=City%20Intelligence%20%26%20Early-Warning%20System&descAlignY=61&descSize=17" width="100%"/>

### Watch the city. Discover what is changing. Understand emerging risks.

<img src="https://img.shields.io/badge/STATUS-RESEARCH%20PROTOTYPE-0B6B4B?style=for-the-badge"/>
<img src="https://img.shields.io/badge/FOCUS-CLIMATE%20INTELLIGENCE-164E63?style=for-the-badge"/>
<img src="https://img.shields.io/badge/DATA-HONEST%20BY%20DESIGN-365314?style=for-the-badge"/>

**One city. Its own data. Continuous discovery.**

</div>

---

## 🏆 Recognition & Awards

<div align="center">

<img src="https://img.shields.io/badge/2025-WINNING%20PROJECT-FACC15?style=for-the-badge&logo=star&logoColor=black"/>
<img src="https://img.shields.io/badge/HACK%20FOR%20EARTH-SPECIAL%20RECOGNITION-16A34A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TECH%20TO%20THE%20RESCUE-SPECIAL%20RECOGNITION-2563EB?style=for-the-badge"/>

### AI × City Climate Action Hackathon 2025

**EcoGuardian AI was selected as a winning project**, receiving special recognition from **Hack for Earth** and **Tech To The Rescue**.

</div>

---

## 🌿 What is EcoGuardian AI?

EcoGuardian AI is an experimental **city intelligence and early-warning system** exploring how heterogeneous urban data can be organized into a historical *City Memory*, examined for unusual changes and relationships, and used to surface evidence-based signals that may deserve human attention.

The central idea is to move beyond isolated dashboards: connect observations across space and time, preserve their provenance, and investigate what changed, where, and what evidence supports that interpretation.

> **Current stage:** This repository contains a desktop-first React UI/UX prototype. A production backend and live city-data connection are not configured here.

## ✦ The intelligence workflow

<div align="center">

**CITY DATA** → **CITY MEMORY** → **DISCOVERY** → **EVIDENCE** → **EARLY WARNING**

<sub>Conceptual product workflow, not a claim that live processing is running.</sub>

</div>

| Capability | Purpose |
|---|---|
| 🟢 **01 · Watch** | Organize and monitor heterogeneous city observations. |
| 🌍 **02 · Remember** | Build historical context about how places change. |
| 🔎 **03 · Discover** | Explore unusual changes and possible relationships. |
| 📊 **04 · Investigate** | Trace findings back to supporting evidence. |
| ⚡ **05 · Warn** | Surface emerging signals when data and detection logic support them. |

## 🧭 Product workspace

| Area | Purpose |
|---|---|
| Overview | The end-to-end intelligence workflow. |
| City Watch | Spatial observations and emerging signals. |
| City Memory | Historical observations and temporal context. |
| Discoveries | Candidate changes and relationships. |
| Early Warnings | Evidence, uncertainty, and human review. |
| Evidence | Traceability of supporting observations. |
| Data | Data-source and dataset management. |

## 🧪 Trust by design

EcoGuardian is not designed to behave like an AI oracle.

- **OBSERVED** — Directly present in a connected source.
- **DISCOVERED** — A pattern surfaced for investigation.
- **INFERRED** — An interpretation derived from evidence.
- **HYPOTHESIZED** — A possibility that needs testing.
- **VALIDATED** — Reviewed under the project's validation process.

An observation is not automatically a discovery. A discovered relationship is not a prediction. A prediction is not a confirmed event.

**No fabricated evidence.** The interface must not invent measurements, coordinates, timestamps, confidence scores, historical events, alerts, or model-performance claims.

## 🏗️ Frontend architecture

```text
src/
├── types/
│   └── models.ts          # Typed domain models
├── api/
│   └── dataClient.ts      # Backend/data access boundary
├── state/
│   └── useCityData.ts     # Data-state hooks
├── components/
│   ├── ui/                # Reusable interface primitives
│   ├── layout/            # Sidebar, top bar, page shell
│   └── visualization/     # Maps, diagrams, timelines
└── pages/                 # Product workspace screens
```

The data client uses a consistent `Result<T>` contract with state, data, message, and an `isLive` indicator.

Without a configured backend, the prototype resolves to honest empty states.

## 🛠️ Technology

<p>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white"/>
</p>

- React + TypeScript + Vite
- React Router
- Tailwind CSS
- Typed domain models
- Reusable UI and visualization components

## 🚀 Run locally

**Requirements:** Node.js and npm.

```bash
git clone https://github.com/chaima-nova/ecoguardian-ai.git
cd ecoguardian-ai
npm install
npm run dev
```

Open the local URL printed by Vite.

## 🔌 Future backend integration

The frontend is structured to connect through `src/api/dataClient.ts`.

The documented API contract anticipates:

```text
/observations
/discoveries
/evidence
/warnings
/city-memory/events
/city-memory/periods
/data-sources
/city-areas
```

These are integration targets, not currently deployed endpoints.

When a compatible backend is available, configure `VITE_ECOGUARDIAN_API_URL` in `.env.local`, following `.env.example`.

## 🎨 Design philosophy

**Deep Aurora Glass**

- Midnight navy and charcoal foundations.
- Emerald green primary accent.
- Subtle blue secondary accents.
- Restrained glass surfaces.
- Precise typography and clear information hierarchy.
- Geospatial visualizations designed for readability.

A calm research and city-intelligence workspace, not another generic dashboard.

## 🧩 Road ahead

- Connect real city and environmental datasets.
- Implement and validate backend contracts.
- Develop geospatial processing pipelines.
- Experiment with discovery and relationship detection.
- Evaluate findings against traceable evidence.

The project remains an experimental prototype until these components are implemented and validated.

---

<div align="center">

### 🌍 Watch carefully. Discover responsibly. Act on evidence.

**Created by [Chaima Hafsi](https://github.com/chaima-nova)**

[Portfolio](https://chaima-hafsi-portfolio.lovable.app) · [LinkedIn](https://www.linkedin.com/in/chaima-hafsi-401968293)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:052E22,45:087F5B,100:69FF93&height=100&section=footer" width="100%"/>

</div>
