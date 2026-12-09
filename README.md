<div align="center">

# IRoC-U 2026 Ascend Nav — GPS-Denied Autonomous UAV Simulation Stack

**Simulation-first GPS-denied autonomy stack with 3D occupancy mapping, 3D A* planning, Mars terrain, and 30/30 arena validation.**

<p>
  <img src="https://img.shields.io/badge/Domain-ISRO_Robotics_Challenge_%28IRoC--U_2026%29-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-ISRO_IRoC--U_2026_Finalist_%C2%B7_30%2F30_Validated-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `iroc-ascend-nav`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `iroc-ascend-nav-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Planetary and subterranean UAV missions operate without GPS, requiring onboard 3D occupancy mapping, real-time collision-free path planning, robust state estimation under rotor vibration, and reproducible simulation campaigns before risking physical airframes.

### The Solution
**iroc-ascend-nav** is the simulation-first autonomous navigation stack developed for **ISRO IRoC-U 2026** (Team ID 10144 — Finalist, top 20 of 74 at URSC Bengaluru), combining pure-Python 3D voxel occupancy mapping, 3D A* planning over Mars heightmap terrain, a Three.js dashboard, and a one-script fresh-machine rebuild.

### Key Capabilities
- **30/30 Arena Validation Campaign**: Reproducible headless N=30 validation harness achieving 30/30 autonomy runs.
- **Pure-Python 3D Navigation**: 3D occupancy voxel mapping + 3D A* path planning over Mars heightmap terrain.
- **Single-Script Fresh-Machine Rebuild**: Rebuilds the complete simulation stack on a clean Linux machine with 657 passing unit tests.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **ISRO Standing** | `Finalist (Top 20 of 74)` | Final Field Round at URSC Bengaluru (Team ID 10144) |
| **Simulation Reliability** | `30/30 (100% campaign)` | Headless N=30 validation harness passing 30/30 autonomy runs |
| **Automated Unit Tests** | `657 passing tests` | Covers mapping, planning, telemetry, and companion nodes |
| **Reproducibility** | `One-script rebuild` | Fresh-machine setup rebuilds worlds, ArduPilot/PX4 SITL, and ROS 2 stack |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  World["Gazebo Harmonic Mars Arena"] --> Sensors["LiDAR / Optical Flow / Depth"]
  Sensors --> Map["3D Occupancy Mapper & EKF2"]
  Map --> Plan["3D A* Planner + Companion Node"]
  Plan --> Sim["PX4 / ArduPilot SITL + Three.js Telemetry"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant World as Gazebo Harmonic (Mars Arena)
  participant Est as EKF2 / Fast-LIO SLAM
  participant Nav as 3D Occupancy Map + 3D A*
  participant FCU as ArduPilot / PX4 SITL
  World->>Est: Depth, LiDAR & Optical Flow
  Est->>Nav: Pose + obstacle point cloud
  Nav->>FCU: Safe collision-free 3D waypoints
  FCU-->>World: Execute autonomous search & landing
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> SimInit: One-Script Arena Launch
  SimInit --> Armed: EKF2 Converged
  Armed --> Exploring: 3D Occupancy + A* Active
  Exploring --> TargetAcquired: Thermal/RGB Payload Detection
  TargetAcquired --> Landed: Precision Descent & Mission Complete
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **3D Mapping & Planning** | Pure-Python Voxel + 3D A* | Real-time 3D occupancy grid and obstacle-avoiding trajectory synthesis. |
| **Mars Arena & SITL** | Gazebo Harmonic + ArduPilot | All 15 rulebook arena features over Mars heightmap terrain. |
| **Validation Harness** | N=30 Headless Campaign | Automated batch runner measuring mission completion and failure modes. |
| **Telemetry Dashboard** | Three.js Web Console | Live 3D voxel, pose, and mission state visualization. |

### Technology Stack
`Python` `ROS 2` `Gazebo Harmonic` `PX4 / ArduPilot` `NumPy` `Three.js` `657 Unit Tests`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **N=30 Validation (30/30) & One-Script Rebuild** | `Completed` | Full Phase D/E reproducible evidence package and 657 unit tests. |
| **Hardware Estimator Hardening** | `Completed` | Traced and fixed vibration-to-estimator failure from 120 real flight logs. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Published competition architecture, validation scorecard, and build documentation while keeping competition flight code private.

### One-Script Rebuild & 30/30 Campaign (2026-10-03)
- Added one-script fresh-machine simulation rebuild and documented 30/30 N-run validation campaign.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Is this repo for the simulation stack or flight logs?</strong></summary>

It covers the complete simulation, mapping, planning, and validation architecture while competition flight artifacts stay private in `iroc-ascend-nav-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

