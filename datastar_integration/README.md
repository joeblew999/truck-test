# Datastar Integration

Bridge the Truck CAD kernel into a Go/Wazero runtime and stream edits to a Datastar (WebGPU) front end.

---

## Overview

`truck-test` models a split architecture:

- Truck crates (`truck-stepio`, `truck-modeling`, `truck-meshalgo`) compile to WASI.
- A Go host loads the Truck module with [Wazero](https://wazero.io) and exposes it as a service.
- Datastar renders the mesh with WebGPU and provides the interactive UI.

The goal is to load, view, and edit STEP geometry with round-trip updates between the viewer and the kernel.

---

## Architecture

```mermaid
flowchart TD
    A[STEP File] -->|load_step| B[Truck Kernel (WASI)]
    subgraph Truck Kernel
        B1[truck-stepio<br/>Parse STEP -> Shape]
        B2[truck-modeling<br/>Topology + edits]
        B3[truck-meshalgo<br/>Tessellate -> Mesh]
        B1 --> B2 --> B3
    end
    B -->|mesh + metadata JSON| C[Go Host (Wazero)]
    C -->|SSE / NATS / WebSocket| D[Datastar UI]
    D -->|user edit| C
    C -->|invoke WASI fn| B
    B -->|updated mesh| C
    C -->|stream update| D
```

---

## Go / Wazero Responsibilities

1. Load the Truck WASI module and expose entry points (`load_step`, `tessellate`, parametric edit fns).
2. Convert Truck's binary mesh buffers into JSON or a compact binary payload for Datastar.
3. Manage long-lived sessions per viewport, keeping track of selections and pending edits.
4. Relay UI commands (move face, toggle visibility, boolean) back into Truck and stream the refreshed mesh.

Consider wrapping these concerns in a `kernel.Service` interface to simplify tests and hot reloading.

---

## Datastar (WebGPU) Responsibilities

- Maintain a WebGPU scene graph, camera, and lighting.
- Upload meshes and normals streamed from the Go host.
- Provide pickers and sliders bound to metadata describing each face/edge.
- Optimistically apply local transforms while waiting for Truck to confirm the regenerated mesh.
- Surface errors or long-running operations via Datastar's reactive UI components.

---

## Data Contract

| Payload | Producer | Consumer | Notes |
| --- | --- | --- | --- |
| `mesh.json` (positions, normals, indices) | Truck via Go host | Datastar | Keep arrays flat and typed; compress with `gzip` if needed. |
| `meta.json` (face ids, type, parameters) | Truck meta layer | Datastar UI | Drives generic editors and selection. |
| `edit.json` (id, param, value) | Datastar | Go host -> Truck | Can batch edits; include timestamps for reconciliation. |

---

## Next Steps

1. Package the Truck kernel as a WASI module exposing `load_step`, `tessellate`, and `apply_edit`.
2. Implement a Go adapter that translates between Truck meshes and Datastar-friendly buffers.
3. Prototype Datastar components for selection, parameter sliders, and live mesh updates.
4. Add telemetry (timings, error codes) to trace each edit round trip.
5. Harden the transport layer (retry, debounce) for multi-client scenarios.
