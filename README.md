# Arockiadass Devanesan (`AROCKIADASS-D`)

**Principal Technical Artist | 3D Systems Architect, 
CAD-to-Real-Time Pipelines | XR & Digital Twins | 3D Tools & Automation**  
Chennai, India · Open to Global Remote & Principal Leadership Roles (US / UK / EU)

<p>
  <a href="https://www.arockiadass.in"><img src="https://img.shields.io/badge/Portfolio-arockiadass.in-0F172A?style=flat-square" alt="Portfolio"></a>
  <a href="https://orcid.org/0009-0005-0422-9026"><img src="https://img.shields.io/badge/ORCID-0009--0005--0422--9026-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://www.linkedin.com/in/arockiadass"><img src="https://img.shields.io/badge/LinkedIn-arockiadass-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:arockiadass@arockiadass.in"><img src="https://img.shields.io/badge/Email-arockiadass%40arockiadass.in-1E293B?style=flat-square" alt="Email"></a>
</p>

---

### Executive Overview

15 years in 3D production, real-time graphics pipelines, and XR/VR simulation (**2011–2026**), spanning in-house studio leadership and independent technical architecture for enterprise clients. I design and ship **local-first, conformance-verified 3D compilers, industrial digital twin platforms, cross-pipeline Unity shader migration suites, and air-gapped Maya/engine automation systems** across **Autodesk Maya, Unity 6 (URP/HDRP), Unreal Engine 5, OpenUSD, glTF 2.0, and OpenCASCADE**.

---

### Flagship Production Systems

| Platform | Stack & Scale | Verified Engineering Capabilities & Telemetry | Demo |
| :--- | :--- | :--- | :--- |
| **OPTIVERA 3D Studio** `v1.1.9` *(Private)* | Node.js 24, JS/TS (`1,094` files), OpenCASCADE, Three.js, `@gltf-transform`, Meshopt, Draco, KTX2, Xatlas | Local-first B-rep CAD-to-Quad studio (STEP/IGES → all-quad FBX/OBJ/GLB/USDZ preserving assembly trees & UVs), Khronos **ACG 2.0** pre-flight linter with Auto-Heal, Apple Vision Pro / AR Quick Look USDZ export, kinematics, and live **MQTT/WebSocket** digital twins. Verified across **1,614/1,614** CAD parts at **0.36 mm** median deviation, **-97.9%** Maya non-manifold edges, and **-63.9%** web GLB reduction (**14.87 MB → 5.37 MB**). | [Live Showcase](https://www.arockiadass.in) |
| **Qyntara Nexus** (`qyntara-nexus-studio`) *(Private)* | Python, Autodesk Maya (`OpenMaya 2.0`, `PySide6`), Local GPU TRELLIS.2, Qdrant/Redis (`HF_HUB_OFFLINE=1`), Windows DPAPI | Local GPU in-Maya asset pipeline turning reference images into clean, part-based all-quad assets (**141K → 1,360 quads** across 16 textured parts), paired with a **38-Check Scene Validator** (topology, UVs, non-manifold, light-leakage HTML diagnostic reports + reversible Auto-Fix) and verified multi-engine export (GLB, USDZ, Unity URP/HDRP, Unreal). | [Live Showcase](https://www.arockiadass.in) |
| **MaterialBridge AI** `v3.2.0-rc.1` *(Private)* | Unity 2022.3 LTS & Unity 6, C# (`275` scripts, `9` assemblies, UI Toolkit UXML/USS) | Enterprise Unity Material Compatibility Platform automating **Built-in ↔ URP ↔ HDRP ↔ Shader Graph** migrations with **92% migration effort reduction**, **SHA-256 atomic rollback** snapshots, **Quality Grades (`A+`–`F`)**, visual fidelity checks via **RAMS**, and `<10 ms` search across 10,000+ cataloged assets. | [Live Showcase](https://www.arockiadass.in) |

---
### Published Technical Whitepapers (Zenodo & OpenAIRE)

| System | Technical Whitepaper | Permanent DOI |
| :--- | :--- | :--- |
| **OPTIVERA 3D Studio** (`v1.1.9`) | Deterministic CAD-to-Real-Time 3D Pipeline & Quad-Meshing Architecture | <a href="https://doi.org/10.5281/zenodo.25111553"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25111553.svg" alt="DOI 10.5281/zenodo.25111553"></a> |
| **Qyntara Nexus** (`v1.0.0`) | Air-Gapped Local-AI 3D Authoring, Quad-Topology & Multi-Engine QA Platform for Autodesk Maya | <a href="https://doi.org/10.5281/zenodo.25113771"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25113771.svg" alt="DOI 10.5281/zenodo.25113771"></a> |
| **MaterialBridge AI** (`v3.2.0-rc.1`) | Enterprise Cross-Pipeline Material Migration & RAMS Validation Architecture for Unity | <a href="https://doi.org/10.5281/zenodo.25113885"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25113885.svg" alt="DOI 10.5281/zenodo.25113885"></a> |


### Additional Enterprise & R&D Systems

| Platform | Stack & Scope | Summary |
| :--- | :--- | :--- |
| **AXAN 4D Atlas Studio** *(Private)* | TypeScript, React 19, Three.js, Fastify 5, OpenCASCADE, PostgreSQL, AWS S3, OpenID Connect (`139` files) | Browser-based industrial **4D parts atlas** with interactive assembly trees, BOM-to-3D placement mapping, timeline dismantle/assemble authoring, STEP/GLB ingestion, and full RBAC publication governance (`Author → Reviewer → Publish → Reader → Admin Revoke`). |
| **AI Asset Factory Enterprise** *(Private)* | Python 3.12 (`727` modules), PySide6, SQLAlchemy 2, Alembic, Pydantic 2, pytest-qt | Clean-architecture desktop application (**Milestones 1–15 & Desktop Phases 0–7**) turning reference imagery into engine-ready 3D assets via a node-based **AI Workflow Studio**, plugin/DI engine, Validation Center, and native **ComfyUI / TripoSR / Maya / Blender / Unity / Unreal** bridges. |
| **[Portfolio (`arockiadass.in`)](https://github.com/AROCKIADASS-D/Portfolio)** *(Public)* | Next.js, TypeScript, Tailwind CSS, WebGL | Source code for [arockiadass.in](https://www.arockiadass.in) featuring interactive case studies and technical reels. |

---

### Core Technical Stack

- **3D Standards & Compilers:** OpenUSD (`USDZ`, `USDC`, `USDA`), glTF 2.0 (`EXT_meshopt_compression`, Draco, KTX2/Basis, `KHR_interactivity`), Khronos 3D Commerce ACG 2.0, OpenCASCADE (STEP / IGES B-Rep), FBX, OBJ
- **DCC & Real-Time Engines:** Autodesk Maya (`OpenMaya 2.0`, `PySide6`), Unity 6 / 2022.3 LTS (`URP`, `HDRP`, `Shader Graph`, Editor Tooling), Unreal Engine 5, Blender, 3ds Max, Houdini, ZBrush, Substance Painter & Designer, V-Ray, Arnold
- **XR, Simulation & Digital Twins:** Meta Quest 3 (6DoF Clinical & Vestibular VR), Meta Interaction SDK, Apple Vision Pro / AR Quick Look / Reality Composer Pro, ARKit, ARCore, WebGPU / Three.js / Babylon.js, MQTT / WebSocket IIoT Telemetry, Kinematic Clash Analysis
- **Engineering, AI & Verification:** Python 3.12, TypeScript, C#, Node.js 24, HLSL / GLSL / ShaderLab, Fastify, React 19, PostgreSQL, Qdrant, Redis, Air-Gapped Local AI (`HF_HUB_OFFLINE=1`), Windows DPAPI, Docker, CI/CD (GitHub Actions, Playwright, Vitest, Pytest, `gltf-validator`)

---

### Connect & Verify

- **Portfolio & Video Demos:** [arockiadass.in](https://www.arockiadass.in)
- **ORCID Researcher & Architect ID:** [0009-0005-0422-9026](https://orcid.org/0009-0005-0422-9026)
- **LinkedIn:** [linkedin.com/in/arockiadass](https://www.linkedin.com/in/arockiadass)
- **Direct Contact:** [arockiadass@arockiadass.in](mailto:arockiadass@arockiadass.in)
