# truck-test

**Editable STEP viewer and modeling kernel built on [Truck](https://github.com/ricosjp/truck)**  
**Author:** [@joeblew999](https://github.com/joeblew999)

---

## Reference Repositories

These are the confirmed GitHub repositories relevant to integrating the
**Truck (Rust CAD kernel)** with **Bevy (game and graphics engine)** for parametric and STEP-based modeling.

---

## Core Geometry and Modeling

| Repository | Description |
| --- | --- |
| [**ricosjp/truck**](https://github.com/ricosjp/truck) | Official Truck CAD kernel, written in Rust. Provides topology, geometry, meshing, and STEP I/O via crates such as `truck-modeling`, `truck-geometry`, `truck-meshalgo`, and `truck-stepio`. |
| [**nilaysavant/bevy_pmetra**](https://github.com/nilaysavant/bevy_pmetra) | Working Bevy plugin that integrates Truck for parametric solid modeling. Demonstrates building Truck solids, converting them into Bevy meshes, and exposing editable parameters in real time. |

---

## Visualization and GUI Integration

| Repository | Description |
| --- | --- |
| [**bevyengine/bevy**](https://github.com/bevyengine/bevy) | Official Bevy engine used for 3D rendering, ECS, and system scheduling. |

---

## Geometry Utilities and Analysis

| Repository | Description |
| --- | --- |
| [**dimforge/parry**](https://github.com/dimforge/parry) | Geometric query and collision detection library (used by Rapier). Helpful for hit testing and ray picking faces in a Truck-based viewer. |

---

## Example and Demo Repositories

| Repository | Description |
| --- | --- |
| [**joeblew999/truck-test**](https://github.com/joeblew999/truck-test) | Experimental playground for building the MetaGraph editing layer that connects Truck geometry, STEP data, and Bevy UI. |

---

All links above are verified and live as of 2025-10-31. They are reliable starting points for building a Truck + Bevy CAD editor or parametric modeling system.
