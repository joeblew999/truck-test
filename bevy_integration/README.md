# Bevy + Truck Integration

> Combine Bevy's real-time engine with Truck's CAD kernel for an interactive 3D modeling environment.  
> Reference integration: [nilaysavant/bevy_pmetra](https://github.com/nilaysavant/bevy_pmetra)

---

## Overview

This integration brings together:

| Layer | Description |
| --- | --- |
| **Truck** | Rust CAD kernel for solid modeling, NURBS, booleans, STEP I/O, and tessellation. |
| **Bevy Engine** | ECS-based 3D game/render engine built on `wgpu`. |
| **Pmetra Pattern** | Plugin pattern demonstrating Truck + Bevy interaction, including parametric editing. |

Goal: **Parametric, interactive 3D CAD editing** with real-time rendering via Bevy.

---

## Core Architecture

[Bevy ECS/Renderer] <-> [Truck Kernel] <-> [Modeling/Parametric Layer]

1. **Truck Kernel** (via `truck-modeling`, `truck-meshalgo`, `truck-stepio`)
   - Builds solids and surfaces from parameters or STEP files.
   - Generates triangulated meshes.

2. **Modeling Layer** (like `bevy_pmetra`)
   - Defines editable structs (`SimpleCube`, `EnginePart`, etc.) with parameters.
   - Calls Truck builder APIs to (re)generate geometry.
   - Converts Truck meshes to Bevy meshes.

3. **Bevy Engine**
   - Displays meshes via `PbrBundle`.
   - Handles user input (sliders, mouse picking, transforms).
   - Rebuilds geometry when parameters change.

---

## Example: Parametric Cube

```rust
use bevy::prelude::*;
use truck_modeling::{builder, Vertex, Shell};
use truck_geometry::{Point3, Vector3};

fn cube_shell_builder(side: f64) -> Shell {
    let v = Vertex::new(Point3::new(-side / 2., 0., side / 2.));
    let e = builder::tsweep(&v, Vector3::unit_x() * side);
    let f = builder::tsweep(&e, -Vector3::unit_z() * side);
    let s = builder::tsweep(&f, Vector3::unit_y() * side);
    Shell::try_from_solid(&s).unwrap()
}
```

## Converting Truck Mesh -> Bevy Mesh

```rust
use bevy::render::mesh::{Mesh, Indices};
use truck_meshalgo::prelude::*;

fn convert_to_bevy_mesh(shell: &Shell) -> Mesh {
    let mut mesh = Mesh::new(bevy::render::render_resource::PrimitiveTopology::TriangleList);
    let polygon = tessellate(shell, 0.01); // Truck meshalgo
    mesh.insert_attribute(Mesh::ATTRIBUTE_POSITION, polygon.positions.clone());
    mesh.set_indices(Some(Indices::U32(polygon.indices.clone())));
    mesh
}
```

## Parametric Editing Pattern (Pmetra Style)

```rust
#[derive(Clone)]
struct SimpleCube {
    side_length: f64,
}

impl SimpleCube {
    fn rebuild(&self) -> Mesh {
        let shell = cube_shell_builder(self.side_length);
        convert_to_bevy_mesh(&shell)
    }
}

fn update_on_slider(
    mut query: Query<&mut Handle<Mesh>>,
    new_len: f64,
    mut meshes: ResMut<Assets<Mesh>>,
) {
    let cube = SimpleCube {
        side_length: new_len,
    };
    *query.single_mut() = meshes.add(cube.rebuild());
}
```

User changes -> rebuild geometry -> update mesh -> Bevy re-renders instantly.

---

## Suggested Repo Layout

```
truck-test/bevy_integration
|-- Cargo.toml
|-- src/
|   |-- main.rs           # Bevy app entry
|   |-- modeling.rs       # Truck modeling helpers
|   |-- parametric.rs     # Editable model structs
|   |-- step_loader.rs    # STEP I/O
|   `-- mesh_bridge.rs    # Truck mesh -> Bevy mesh
`-- assets/
    `-- example.step
```

## References

- [Truck CAD Kernel](https://github.com/ricosjp/truck)
- [Bevy Engine](https://bevyengine.org)
- [Pmetra Plugin Example](https://github.com/nilaysavant/bevy_pmetra)

## Next Steps

- Add Truck dependencies to `Cargo.toml`.
- Create a `TruckPlugin` in Bevy to manage tessellation and mesh updates.
- Implement `load_step()` to import CAD geometry.
- Add sliders and transforms for parametric edits.
- Integrate NATS or a WASI backend for remote kernel execution.
