# The "Meta Layer" Concept

## Problem

STEP files only store geometry (faces, edges, surfaces), not how they were created.
There is no record like "this cylinder was extruded from a circle by 10 mm".

So when you load a STEP file, you get a dumb solid -- great for display, bad for editing.

## Solution

Add a metadata layer on top of the Truck shape that tells the GUI:

- what each entity is (Plane, Cylinder, Cone, NURBS)
- what parameters control it (radius, axis, normal, etc.)
- what constraints or groupings exist (for example, hole belongs to body A)

This metadata lets the Bevy / Pmetra GUI expose generic editors for any shape -- sliders, handles, rotations -- without custom code.

---

## How It Works

1. **Load STEP -> Build Meta Graph**

   When you import the STEP file:

   ```rust
   let shape: Shape = truck_stepio::r#in("engine.step").unwrap();
   let meta = MetaGraph::from_shape(&shape);
   ```

   Each face or edge gets analyzed:

   ```rust
   struct MetaFace {
       id: u64,
       surf_type: String,   // "Plane", "Cylinder", ...
       params: HashMap<String, f64>, // e.g. {"radius": 5.0}
       transform: Transform,
   }
   ```

   This `MetaGraph` is the bridge between Truck's pure geometry and Bevy's editor.

2. **GUI Queries Meta**

   Bevy / Pmetra can now ask:

   ```rust
   meta.get_faces_of_type("Cylinder")  // for example, show all holes
   meta.get_params(id)                 // show editable fields
   ```

   The editor dynamically builds sliders and input fields:

   - "Radius"
   - "Length"
   - "Rotation"
   - "Position"

   No hard-coded geometry logic -- it is purely data-driven.

3. **Edits Feed Back to Truck**

   When the user tweaks a parameter:

   ```json
   { "id": 17, "param": "radius", "new_value": 7.5 }
   ```

   Truck re-applies the change:

   ```rust
   if face.surf_type == "Cylinder" {
       let new_surface = Surface::cylinder(face.axis, new_value);
       face.replace_surface(new_surface);
   }
   ```

   Then retessellate and refresh the Bevy mesh.

4. **Optional: Persist Meta**

   You can store the metadata next to the STEP file:

   ```
   engine.step
   engine.meta.json
   ```

   So next time you load it, your editor immediately knows:

   - which faces are editable
   - what sliders to show
   - which surfaces belong together (assemblies)

---

## Example Meta Schema

```json
{
  "faces": [
    { "id": 12, "type": "Plane", "normal": [0, 0, 1], "editable": true },
    { "id": 13, "type": "Cylinder", "radius": 5.0, "axis": [0, 1, 0], "editable": true }
  ],
  "groups": [
    { "name": "hole_cluster", "members": [13, 14, 15] }
  ]
}
```

## Integration with Bevy / Pmetra

| Layer        | Role                                                                 |
| ------------ | -------------------------------------------------------------------- |
| Truck        | Parses STEP, provides topology and surface evaluation                |
| Meta Layer   | Adds semantic tags (plane, cylinder, etc.) and parameter definitions |
| Bevy/Pmetra  | Renders the mesh, reads metadata to generate sliders and handles     |
| Editor Logic | Generic handlers (translate, scale, rotate, adjust param) -- works on any face |

## Benefits

- Works on any imported model (STEP, procedural, hybrid)
- Zero custom geometry logic per shape
- Editor UI builds itself dynamically
- Fully inside Rust + Bevy -- no Go or WASM layer needed
- Metadata can persist or regenerate on load
