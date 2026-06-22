Interactive Gyroid Infill Explorer

**What it is:** A real-time mathematical visualizer for the gyroid — the triply periodic minimal surface used as infill in 3D printing. It lets you see, feel, and understand the geometry, topology, and physics of the gyroid through four interactive lenses, all driven by the actual implicit equation:

> `sin(x)cos(y) + sin(y)cos(z) + sin(z)cos(x) = t`

---

## Why it was built

The gyroid story is deeply mathematical. Reading about mean curvature, Euler characteristics, and associate families is one thing — *seeing* them respond to your input is another. This widget exists so that when you read the phrase "every layer is a different cross-section of the same 3D surface," you can immediately drag a slider and watch it happen. It turns abstract equations into something you can touch.

---

## Title

**GyroidViz: Triply Periodic Minimal Surface Explorer**

---

## One-line description

> Drag two sliders to explore how a single equation — `sin(x)cos(y) + sin(y)cos(z) + sin(z)cos(x) = t` — carves all of space into two interlocked labyrinths and becomes the infill inside your 3D prints.

---

## The Two Sliders

| Slider | What it controls | What changes on screen |
|---|---|---|
| **Infill density** | The offset value `t` in the gyroid equation | The solid region grows or shrinks; the surface shifts |
| **Layer height / z-phase / θ angle** | Which horizontal slice through the surface you are looking at (or, in Associate Family mode, the angle θ through the surface family) | The cross-section pattern morphs continuously |

---

## The Four Modes — What Each One Tells You

### 1. Layer cross-section
**What it shows:** A top-down 2D slice of the gyroid at a specific height `z`.

**What it tells you:** Every layer of a gyroid 3D print is a *different* sinusoidal curve — no two layers are identical. The green region is solid material. The bright teal boundary is where the gyroid equation equals `t`. Drag the z-slider and watch the pattern morph: this is exactly what happens inside your printer, layer by layer, in real time.

**The math being shown:** The zero-set of `G(x,y,z_k) = t` evaluated on a 2D grid, extracted by the marching squares algorithm.

---

### 2. 3D cutaway
**What it shows:** An isometric (angled 3D) dot-cloud of all points on the gyroid surface inside a cubic volume.

**What it tells you:** Even at 10% infill density, the gyroid surface is a single continuous sheet running through the entire object — no disconnected segments, no dead zones. This is why gyroid infill is mechanically superior to grid infill at the same density: the solid phase is always fully percolated (connected end-to-end).

**The math being shown:** 3D voxel evaluation of the implicit equation, projected with an isometric transform `(rx - ry)·cos(30°), (rx + ry)·sin(30°) - rz`.

---

### 3. Topology map
**What it shows:** A schematic diagram of the two interlocked labyrinths the gyroid creates — Labyrinth A (teal) and Labyrinth B (purple).

**What it tells you:** The gyroid surface splits all of 3D space into exactly two regions. Both regions are congruent copies of each other — same shape, same size, same connectivity — but they can never touch. Each region is an infinite network of tunnels branching at three-way Y-junctions. The Euler characteristic χ = −8 per unit cell (genus 4) means there are four independent loops per cell — four alternative load paths for mechanical stress to redistribute through.

**The math being shown:** Topological invariant of the Ia3̄d space group. The teal/purple node graph represents the skeletal graph of each labyrinth.

---

### 4. Associate family
**What it shows:** The gyroid morphing continuously between the Schwarz D surface (θ = 0°) and the Schwarz P surface (θ = 90°), with the gyroid appearing at exactly θ = 38.0147°.

**What it tells you:** The gyroid is not an isolated curiosity — it is a member of a one-parameter family of minimal surfaces, all related by the formula `X_θ = cos(θ)·X_D + sin(θ)·X_P`. At most angles, the resulting surface is not periodic — it spirals off to infinity. At exactly 38.0147°, the surface closes up and tiles all of space. That is the gyroid. Drag the slider and watch the pattern lock in at that angle — this is what Alan Schoen computed by hand in 1970.

**The math being shown:** Weierstrass–Enneper parameterization of the associate family, blended between the Schwarz D and P surface approximations.

---

## The Three Stat Cards

| Card | Value | What it means |
|---|---|---|
| **Surface/volume ratio** | `3.093 / P` (where P = period in mm) | How much surface area per unit volume the gyroid provides. Higher = better heat exchange, more load-bearing area per gram of material. |
| **Euler characteristic χ** | Always −8 | A topological invariant — fixed by the geometry of the Ia3̄d space group regardless of density. Tells you there are 4 independent cycles (handles) per unit cell. |
| **Rel. stiffness E\*/Es** | `(density)^1.1` | Estimated ratio of gyroid infill stiffness to solid material stiffness. The exponent ~1.1 (nearly linear) is what makes gyroids mechanically exceptional — compare to random foams which scale as density². |

---

## What This Widget Does NOT Show

- Actual 3D printing toolpaths (those require a full slicer)
- Stress or FEA simulation (would require finite element computation)
- The right-handed vs left-handed chirality distinction
- The full crystallographic symmetry group (48 symmetry operations of Ia3̄d)

---

## Technical implementation

The visualization computes the gyroid equation pixel-by-pixel on the canvas using JavaScript, with no external 3D library. Cross-sections are extracted in real time using a simplified marching squares algorithm. The associate family mode blends between closed-form approximations of the Schwarz D and Schwarz P surfaces. All computation runs in the browser at interactive frame rates.

---

## Who this is for

- **3D printing enthusiasts** who want to understand why gyroid infill is structurally superior
- **Students of differential geometry** learning about minimal surfaces and mean curvature
- **Engineers and designers** choosing infill patterns for mechanical parts
- **Anyone who just read the gyroid story** and wants to see the math come alive

---

*"The gyroid is the answer to the question: what is the best way to divide space into two equal, interconnected, navigable regions while minimizing the boundary between them?"*
