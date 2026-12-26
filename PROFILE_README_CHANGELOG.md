# Profile README Changelog

**Updated:** 25 December 2026  
**Target file:** [`README.md`](./README.md)

---

## 1. Visual Preservation Summary

All existing visual components, layout order, animations, dark/light `<picture>` theme switching, and GitSkins **Red Squares** widgets were preserved intact:

- Kept `sq-hero`, `sq-about`, `sq-stack`, `sq-stats`, `sq-streak`, `sq-title`, `sq-push`, the GitSkins footer, and the `<!-- gitskins:architecture -->` (`AQUADOCV2`) architecture diagram untouched in their original order.
- Preserved all 4 original `sq-repo` cards (`AQUADOCV2`, `FLYDemand`, `jobconnect`, `SkillDrift`) at `width="49%"` and added 1 matching top row (`SpatialSense` and `CoralSpotter`) using the exact same GitSkins `sq-repo` light/dark `<picture>` component (`i=4`, `i=5`).
- Preserved the GitSkins `sq-link` GitHub button (`width="24%"`) and expanded the same row horizontally to 4 balanced `sq-link` tiles (`GitHub`, `LinkedIn`, `Portfolio`, `Email`).
- Kept all newly added sections in clean GitHub-native Markdown (headings, tables, bullet lists, inline code tags) so both GitHub Light Mode and Dark Mode render seamlessly alongside the Red Squares color palette without adding competing styles or templates.

---

## 2. Professional Identity, About Me & Experience Updates

- **Positioning & Identity:** Added the multidisciplinary positioning banner beneath `sq-hero` (*"Building intelligent systems from perception to deployment — combining AI/ML, full-stack engineering, distributed infrastructure, computer vision, and robotics"*) plus B.Tech CSE '27 / SRMIST / Spritle Software status line.
- **About Me:** Expanded beneath `sq-about` with a grounded, human narrative covering the full engineering loop and target roles (Forward Deployed Engineering, Applied AI, ML, SWE, Computer Vision, Physical AI).
- **Forward Deployed Engineer Capabilities:** Added a compact *End-to-End Engineering Capabilities* matrix mapping 8 disciplines (AI/ML, CV/Physical AI, LLMs/RAG/Agents, Backend/API, Full-Stack, Data/Geospatial, Cloud/DevSecOps, Hardware Integration) directly to built systems as evidence.
- **Spritle Software (SDE Intern):** Added full coverage of Grounding DINO, SAM, Depth Anything V2, RGB-D 3D spatial localization, depth benchmarking/diagnostics, OpenCV hand-eye calibration, inverse kinematics, SO-101 / SO-ARM101 & OpenArm, teleoperation, LeRobot dataset recording/validation, ACT, SmolVLA, Hugging Face Steer-a-Robot, VLM/VLA workflows, and Deptrum Aurora930 RGB-D integration — with an explicit note separating independent SpatialSense Studio features from employer deliverables.
- **NIOT (Engineering Intern):** Added both **Underwater Computer Vision** (39-class Coralscapes segmentation, 2,075 images / 35 sites, 24.0% val mIoU, 33.8% one-time official test mIoU, 44.2 MB ONNX, ~1.1 s CPU inference) and **Autonomous Surface Vehicle & Ocean Electronics** (Quectel/Arduino GPS serial communication via `pyserial`, NMEA parsing, real-time offline map-based mission control built with `Python`, `PyQt5`, `PyQtWebEngine`, and HTML map waypoints from `NR0498/waveglider-mission-control`).

---

## 3. Projects Added & Expanded

### Featured Projects (1–3)
1. **SpatialSense Studio** (`NR0498/SpatialSense` · `https://spatialsense-studio.vercel.app/`) — Added visual `sq-repo` card and full breakdown: Grounding DINO, SAM, RGB-D, Depth Anything V2, hand-eye calibration, PyBullet 5-DOF IK, 4-robot sim, Qwen2.5-VL & Gemini 2.5 Flash, `1.44 cm` 3D error, `96.4%` pick-and-place (`27/28`), `97.89%` grasp prediction accuracy.
2. **CoralSpotter** (`NR0498/CoralSpotter` · `https://coralspotter.vercel.app/#home`) — Added visual `sq-repo` card and full breakdown: 39-class DeepLabV3-MobileNetV3, 2,075 images / 35 sites, `24.0%` val / `33.8%` test mIoU, `44.2 MB` ONNX, `100%` same-resolution agreement, 7-stage visualizer, human-in-the-loop annotation workflow.
3. **AquaDoc** (`NR0498/AQUADOCV2` · `https://aquadoc-ivory.vercel.app/`) — Preserved `sq-repo` card and `gitskins:architecture` block; expanded with 10-band Sentinel-2 processing, 45 curated lakes, NumPy 10-MLP ensemble on 5,761 GLORIA spectra, 506 match-ups across 107 unseen sites, chlorophyll-a / TSS / turbidity / Secchi depth, FastAPI, GDAL, rasterio, PostgreSQL, Next.js, MapLibre GL.

### Additional AI & Software Systems (4–9)
4. **Offline Document Intelligence** (`NR0498/offline-doc-poc` · added verified live web app `https://offline-doc-intelligence.vercel.app/`) — Dual-mode offline Windows desktop & cloud web app, Docling, PaddleOCR, TrOCR-large, bilingual EN/Devanagari, hybrid retrieval (`multilingual-e5-small` + FTS5 + BGE reranking + NLI verification), local Ollama `qwen3:4b-instruct`, BYOK (Claude, OpenAI, Groq, Gemini, OpenRouter), handwriting WER `28.2% → 14.0%`, `110` pytest tests + `38` subtests.
5. **AgentPulse** (`NR0498/AgentPulse` · `https://agentpulse-blush.vercel.app/`) — LLM-powered worker failure classification, bounded 5-action recovery (retry, retry-with-fix, reassignment, escalation, dead-letter), Celery, Redis, FastAPI, monitoring dashboard.
6. **SentinelCI** (`NR0498/sentinelci` · updated live demo URL to verified `https://sentinelci-control-plane.vercel.app/dashboard`) — FastAPI, PostgreSQL, DAG scheduling, Semgrep/Trivy/Gitleaks, Docker/gVisor sandboxing, AWS S3/SNS/SQS, CycloneDX SBOM & ECDSA attestation, Kubernetes Helm, Terraform, `83` passing tests, `88.3%` coverage.
7. **SkillDrift** (`NR0498/SkillDrift` · `https://skilldrift.vercel.app/`) — Preserved `sq-repo` card; expanded with 5 live job APIs, PySpark & PyArrow, PostgreSQL & Apache Solr, AWS S3 Parquet archival, `10,364+` snapshot records, `3,671` distinct jobs, `71%` p95 latency improvement.
8. **FLYDemand** (`NR0498/FLYDemand` · `https://flydemand.vercel.app/` · API docs `https://flydemand.vercel.app/api/docs`) — Preserved `sq-repo` card (updated `alt` text to match current platform); expanded with Python ETL, DuckDB, `4,007` airports, `35,233` routes, `3.05M` simulated fares, HistGradientBoosting (`R² = 0.983`), IsolationForest, sandboxed SQL AI Copilot, FastAPI, React, TypeScript, MapLibre GL, Vercel.
9. **JobConnect** (`NR0498/jobconnect` · `https://jobconnect-olive.vercel.app/`) — Preserved `sq-repo` card (fixed `alt` typo); expanded with React, TypeScript, Node.js, Express, PostgreSQL, Drizzle ORM, 8 external job/ATS adapters, `4,700+` India-focused opportunities, candidate/recruiter RBAC, scheduled sync, optional Ollama query expansion.

### Research & Academic / Hardware Work
10. **Hybrid Spatio-Temporal Anomaly Detection in IoT Sensor Networks Using Edge Intelligence** (`NR0498/minor-project-` · direct paper PDF · live `https://minor-project-eight-eta.vercel.app/`) — Verified directly against `paper/Hybrid_Spatio_Temporal_Anomaly_Detection_in_IoT_Sensor_Networks_Using_Edge_Intelligence.pdf` and `docs/REPO_AUDIT.md`. Included 844K+ sensor readings (800K+), temporal deviation + Haversine k-NN spatial correlation + rate-of-change, and baselines (Isolation Forest, LOF, One-Class SVM). **Important accuracy correction:** the verified Paper Table 2 and `metrics_all_models.csv` report **0.61 F1** (`0.6067`) vs **0.40** for Isolation Forest (`p < 0.001`) — NOT `0.79 F1` (which `REPO_AUDIT.md` traces to an unperturbed robustness bug). No formal publication venue is claimed because none appears in the paper PDF.
- **Academic Studies & Hardware Systems (separate table):** Retained and clearly distinguished **WaveGlyder Mission Control** (`NR0498/waveglider-mission-control`, NIOT embedded GUI), **Satellite-Image Waste Detection (NDWI)** (academic exploration), **CubeSat Onboard Computing — SRMSAT** (avionics design study), and **Smart Classroom Occupancy & HVAC Control** (Wokwi simulation prototype, hardware pending).

---

## 4. Technology Stack Categories Updated

Added a structured 9-category **Technology Stack** table beneath `sq-stack`:
- Programming
- AI / ML / Deep Learning
- Computer Vision / Robotics
- LLMs / NLP
- Backend / Full Stack
- Databases / Data Engineering
- Cloud / Infrastructure
- Security / Testing
- Embedded / Hardware

**Unsupported-claim check:** Omitted `Flask` because none of the public repositories or project inventory files use Flask (Python services use FastAPI). Clearly marked `ESP-family (exploring)` as ongoing exploration rather than production experience.

---

## 5. Certifications Retained / Added

- No pre-existing certification badges or URLs existed in `README.md` or its git history, and `Portfolio/src/app/portfolioData.ts` had `certificates: []`.
- Listed **GitHub Foundations**, **OpenCV University — VLM Bootcamp**, and **OpenCV University — OpenCV Bootcamp** cleanly without fabricating badges or credential URLs.
- Placed **MongoDB Associate Developer** *(planned)* and **Anthropic / Claude Developer Learning** *(in progress — Claude API, Claude Code, MCP Servers & Evaluation Workflows)* under **Currently Learning & Planned** because no verifiable completed credential URLs were available yet.

---

## 6. Hardware, Technical Explorations & Personal Activities Included

Added a compact **Highlights & Workbench (Beyond the Screen)** section containing:
- **Selected Measured Outcomes** (4 compact context-preserving metric bullets).
- **Hardware Workbench & Build Queue** with explicit status labels: **Custom E-Reader** *(Planned)*, **ESP-Based Butterfly Electronics Build** *(Planned)*, and **Raspberry Pi Pico / MicroPython / Sensor Prototyping** *(Ongoing)*.
- **Current Technical Explorations** (Physical AI & manipulation, VLM/VLA evaluation, local LLM inference, robotics simulation, distributed cloud infra, AI apps).
- **Beyond the Screen** (learning electric guitar, reading, drawing, music, cinema, and independent cross-disciplinary building).

---

## 7. Profile Links Restored & Verified

- **GitHub:** `https://github.com/NR0498` (verified HTTP 200).
- **LinkedIn:** `https://www.linkedin.com/in/nayan-raj-627098308` (recovered from `README.md` git history commit `07b4e49`).
- **Portfolio:** Linked `https://portfolio-beta-sepia-pgcy6krge8.vercel.app` (verified HTTP 200 public deployment from `NR0498/Portfolio`). See Section 8 below regarding the Vercel dashboard URL.
- **Email & Secondary Profiles:** Restored `nayanraj083@gmail.com`, CodeChef (`nr0498`), HackerRank (`nr0498`), and Instagram (`_nynraj`) from previous README history.

---

## 8. Missing Links, Broken URLs & Items Requiring Verification

| Item | Finding | Recommended Action |
| --- | --- | --- |
| **SentinelCI live demo URL** | `https://sentinelci-dashboard.vercel.app/` returned **HTTP 404 Not Found**. | Updated `README.md` to the verified live URL from `NR0498/sentinelci`: `https://sentinelci-control-plane.vercel.app/dashboard` (HTTP 200). Re-point or remove the old Vercel alias if unused. |
| **Portfolio URL** | `https://vercel.com/nayanraj083-2851s-projects/nayanraj` is a private Vercel project dashboard link (requires login). Meanwhile, `https://nayanraj.vercel.app/` belongs to an unrelated person. | Linked the verified live deployment from `NR0498/Portfolio` (`https://portfolio-beta-sepia-pgcy6krge8.vercel.app`). Assign a clean public `.vercel.app` or custom domain and update the link when ready. |
| **Certifications verification links** | No credential URLs or badges existed in the repo, git history, or `Nayan_Portfolio_Profile_Updated.md` (which also flagged GitHub Foundations and OpenCV Academy credential titles/status as pending confirmation). | Add official Credly / OpenCV University / Anthropic Academy verification links once verified, and move Anthropic credentials out of *Currently Learning & Planned* once completed. |
| **NIOT internship dates** | Marked `"Add exact dates from original resume/records"` in `Nayan_Portfolio_Profile_Updated.md`. | Add exact start/end month and year under the NIOT heading once confirmed. |
| **Spatio-Temporal research paper venue & F1** | Paper PDF and `metrics_all_models.csv` confirm **0.61 F1** vs **0.40** Isolation Forest (not `0.79 F1`), and no conference/journal acceptance notice appears in the PDF. | If the paper is formally accepted or published at a venue/DOI, add the venue name and DOI link alongside the repository PDF. |
| **SkillDrift & JobConnect live counts** | `10,364+` snapshot records / `3,671` distinct jobs / `71%` p95 latency improvement (*SkillDrift*) and `4,700+` opportunities (*JobConnect*) were included as requested, though they are not currently printed in those repositories' READMEs. | Confirm these numbers reflect your latest production DB metrics and consider syncing them into each repo's README. |
| **GitHub repository "About" descriptions** | `SpatialSense`, `CoralSpotter`, `AQUADOCV2`, `offline-doc-poc`, `AgentPulse`, `sentinelci`, and `SkillDrift` currently have blank descriptions on GitHub, so GitSkins `sq-repo` SVG cards display `"No description yet."`, and `FLYDemand` still shows its legacy Streamlit description. | Update each repository's short GitHub "About" description so the live GitSkins `sq-repo` cards automatically show crisp summaries. |
| **LinkedIn URL confirmation** | Recovered `https://www.linkedin.com/in/nayan-raj-627098308` from git history (`commit 07b4e49`). | Verify this LinkedIn slug is still your active profile URL. |
