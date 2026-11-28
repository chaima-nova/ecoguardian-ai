
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071B2C,40:075985,75:059669,100:34D399&height=260&section=header&text=EcoGuardian%20AI&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=INTELLIGENT%20CITIES%20%7C%20CLIMATE%20RESILIENCE&descAlignY=60&descSize=16" width="100%" alt="EcoGuardian AI — City Intelligence and Climate Resilience"/>

### Turning city data into continuous intelligence.

<p>
  <img src="https://img.shields.io/badge/PROJECT-RESEARCH%20PROTOTYPE-08916B?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/DOMAIN-GEOSPATIAL%20AI-0284C7?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/FOCUS-CLIMATE%20RESILIENCE-0E7490?style=for-the-badge"/>
</p>

**One city. Its own data. Continuous discovery.**

[GitHub](https://github.com/chaima-nova) · [Portfolio](https://chaima-hafsi-portfolio.lovable.app) · [LinkedIn](https://www.linkedin.com/in/chaima-hafsi-401968293)

</div>

---

## 01 — 🌍 THE VISION

**What if a city could understand its own changes?**

EcoGuardian AI is an experimental **city intelligence and early-warning system** exploring how heterogeneous urban data can be organized into a historical *City Memory*, examined for unusual changes and relationships, and used to surface evidence-based signals that may deserve human attention.

Rather than treating city data as isolated dashboards, EcoGuardian explores a continuous intelligence approach:

- Connect observations across space and time.
- Preserve historical context.
- Discover unusual changes and potential relationships.
- Investigate findings through traceable evidence.
- Surface emerging signals for human review.

> **Current development stage:** This repository contains a desktop-first React UI/UX prototype. A production backend and live city-data connection are not configured here.

---

## 02 — 🏆 RECOGNITION

<div align="center">

<img src="https://img.shields.io/badge/2025-WINNING%20PROJECT-FACC15?style=for-the-badge&logo=star&logoColor=black"/>

### AI × City Climate Action Hackathon 2025

**EcoGuardian AI was selected as a winning project**, receiving special recognition from:

<br/>

<img src="https://img.shields.io/badge/HACK%20FOR%20EARTH-SPECIAL%20RECOGNITION-16A34A?style=for-the-badge"/>

<img src="https://img.shields.io/badge/TECH%20TO%20THE%20RESCUE-SPECIAL%20RECOGNITION-2563EB?style=for-the-badge"/>

</div>

---

## 03 — 🧠 THE INTELLIGENCE ENGINE

The central concept is to move beyond static monitoring toward continuous city-scale discovery.

<div align="center">

| INTELLIGENCE LAYER | PURPOSE |
|:---:|---|
| 🛰️ **CITY DATA** | Connect heterogeneous urban observations |
| 🧠 **CITY MEMORY** | Preserve historical and spatial context |
| 🔎 **CHANGE DISCOVERY** | Identify unusual changes |
| 🔗 **RELATIONSHIP DISCOVERY** | Explore connections between observations |
| 📊 **EVIDENCE INVESTIGATION** | Trace findings back to supporting data |
| ⚡ **EARLY WARNING** | Surface emerging signals for review |

</div>

### Conceptual workflow

```mermaid
flowchart TD
    A["City Data"] --> B["City Memory"]
    B --> C["Change Discovery"]
    B --> D["Relationship Discovery"]
    C --> E["Evidence Investigation"]
    D --> E
    E --> F["Human Review"]
    F --> G["Potential Early Warning"]

    classDef source fill:#075985,color:#fff,stroke:#38BDF8
    classDef memory fill:#065F46,color:#fff,stroke:#34D399
    classDef discovery fill:#0E7490,color:#fff,stroke:#67E8F9
    classDef evidence fill:#1D4ED8,color:#fff,stroke:#60A5FA

    class A source
    class B memory
    class C,D discovery
    class E,F,G evidence
```

<sub>Conceptual product architecture, not a representation of a currently running production pipeline.</sub>

---

## 04 — 🗺️ THE PRODUCT WORKSPACE

EcoGuardian's interface is organized into seven interconnected product areas.

| MODULE | FUNCTION |
|---|---|
| **Overview** | Explore the overall intelligence workflow |
| **City Watch** | Spatial observations and emerging signals |
| **City Memory** | Historical observations and temporal context |
| **Discoveries** | Candidate changes and relationships |
| **Early Warnings** | Evidence, uncertainty, and human review |
| **Evidence** | Traceability of supporting observations |
| **Data** | Data-source and dataset management |

---

## 05 — 🔬 EVIDENCE & TRUST

EcoGuardian is not designed to behave like an AI oracle.

The system distinguishes between different evidence states:

| STATE | MEANING |
|---|---|
| 🟢 **OBSERVED** | Directly present in a connected source |
| 🔵 **DISCOVERED** | A pattern surfaced for investigation |
| 🟣 **INFERRED** | An interpretation derived from evidence |
| 🟡 **HYPOTHESIZED** | A possibility requiring further testing |
| ✅ **VALIDATED** | Reviewed under the project's validation process |

An observation is not automatically a discovery. A discovered relationship is not a prediction. A prediction is not a confirmed event.

**No fabricated evidence.**

The interface must not invent measurements, coordinates, timestamps, confidence scores, historical events, alerts, or model-performance claims.

---

## 06 — 🏗️ TECHNICAL ARCHITECTURE

### Frontend structure

```text
src/
├── types/
│   └── models.ts
├── api/
│   └── dataClient.ts
├── state/
│   └── useCityData.ts
├── components/
│   ├── ui/
│   ├── layout/
│   └── visualization/
└── pages/
```

The codebase separates presentation, domain types, data access, and visualization.

The data client uses a consistent `Result<T>` contract containing:

- State
- Data
- Message
- `isLive` indicator

Without a configured backend, the prototype resolves to honest empty states.

### Technology stack

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white"/>
</p>

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Typed domain models
- Reusable UI and visualization components

---

## 07 — 🚀 RUN LOCALLY

**Requirements:** Node.js and npm.

```bash
git clone https://github.com/chaima-nova/ecoguardian-ai.git

cd ecoguardian-ai

npm install

npm run dev
```

Open the local URL printed by Vite.

---

## 08 — 🔌 FUTURE BACKEND INTEGRATION

The frontend is structured to connect through:

`src/api/dataClient.ts`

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

When a compatible backend is available, configure:

`VITE_ECOGUARDIAN_API_URL`

in `.env.local`, following `.env.example`.

---

## 09 — 🌱 ROADMAP

| STAGE | DIRECTION |
|---|---|
| 01 | Connect real city and environmental datasets |
| 02 | Implement and validate backend contracts |
| 03 | Develop geospatial processing pipelines |
| 04 | Experiment with change and relationship discovery |
| 05 | Evaluate findings against traceable evidence |

The project remains an experimental prototype until these components are implemented and validated.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:071B2C,50:075985,100:059669&height=3&section=header" width="100%"/>

### 🌍 WATCH CAREFULLY. DISCOVER RESPONSIBLY. ACT ON EVIDENCE.

**EcoGuardian AI**

*One city. Its own data. Continuous discovery.*

<br/>

Created by **[Chaima Hafsi](https://github.com/chaima-nova)**

[Portfolio](https://chaima-hafsi-portfolio.lovable.app) · [LinkedIn](https://www.linkedin.com/in/chaima-hafsi-401968293)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071B2C,40:075985,75:059669,100:34D399&height=110&section=footer" width="100%"/>

</div>
