<div align="center">

# IRoC-U 2026 Ascend Nav — GPS-Denied Autonomous UAV Simulation Stack

**Simulation-first GPS-denied autonomy stack with 3D occupancy mapping, 3D A* planning, Mars terrain, and 30/30 arena validation.**

<p>
  <img src="https://img.shields.io/badge/Status-ISRO_IRoC--U_2026_Finalist_%C2%B7_30%2F30_Validated-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `iroc-ascend-nav`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `iroc-ascend-nav-core`.

## Overview

iroc-ascend-nav: GPS-denied autonomous drone navigation & Gazebo Harmonic simulation stack for ISRO Robotics Challenge (IRoC-U 2026) — 657 tests, 30/30 validation runs. Public docs & releases.

## Key Capabilities

- **30/30 Arena Validation Campaign**: Reproducible headless N=30 validation harness achieving 30/30 autonomy runs.
- **Pure-Python 3D Navigation**: 3D occupancy voxel mapping + 3D A* path planning over Mars heightmap terrain.
- **Single-Script Fresh-Machine Rebuild**: Rebuilds the complete simulation stack on a clean Linux machine with 657 passing unit tests.

## High-Level Architecture

```mermaid
flowchart LR
  World["Gazebo Harmonic Mars Arena"] --> Sensors["LiDAR / Optical Flow / Depth"]
  Sensors --> Map["3D Occupancy Mapper & EKF2"]
  Map --> Plan["3D A* Planner + Companion Node"]
  Plan --> Sim["PX4 / ArduPilot SITL + Three.js Telemetry"]
```

## Technology Stack

| Component / Technology |
|---|
| `Python` |
| `ROS 2` |
| `Gazebo Harmonic` |
| `PX4 / ArduPilot` |
| `NumPy` |
| `Three.js` |
| `657 Unit Tests` |

## Latest Updates

### One-Script Rebuild & 30/30 Campaign (2026-10-03)
- Added one-script fresh-machine simulation rebuild and documented 30/30 N-run validation campaign.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
