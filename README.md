# Physics portfolio

[Live demo](https://gmehdevi.github.io/Physics-portfolio/)

Interactive physics experiments with a Svelte interface and WebGL rendering. The current simulation is a 3D elastic pendulum chain: change the model parameters, switch numerical integrators and inspect the resulting motion and energy.

The repository also includes a browser model viewer and C++ simulation code intended for a WebAssembly backend.

![Illustrative elastic pendulum and integration methods](docs/images/overview.svg)

*Illustrative placeholder showing the model and integration choices.*

## What is included

- An elastic pendulum chain with adjustable particle count, initial angles, stiffness, damping, gravity and rest length.
- Velocity Verlet, symplectic Euler and fourth-order Runge–Kutta integration.
- Fixed or variable timesteps, live diagnostics, restart controls and orbit/fly cameras.
- An OBJ viewer with texture loading, adjustable lighting and unlit, Lambert and Phong shading.
- Separate interfaces for simulation state, integration, camera control and rendering.

## Run the browser interface

Use Node.js 20.19+ or 22.12+ and npm, following the [Vite requirements](https://vite.dev/guide/). A browser with WebGL2 support is required.

```bash
git clone https://github.com/gmehdevi/Physics-portfolio.git
cd Physics-portfolio
npm install
npm run dev -- --port 5173
```

Open [localhost:5173](http://localhost:5173). The pendulum is at `/sim/pendulum`; the model viewer is at `/viewer`.

In the pendulum view, change the integration method and timestep to compare the motion and diagnostics. Press **C** to switch camera mode, **F** for fullscreen and **R** to reset. Fly controls use WASD and Q/E or Space/Shift after clicking the viewport.

## Simulation backend

The browser loader attempts to initialise an Emscripten module and falls back to the JavaScript simulation when that module is unavailable. The checked-in `static/wasm/physics.js` is a stub, so a fresh checkout currently uses the fallback.

The C++ code implements the pendulum model, integrators and simulation API. Its current CMake target builds a static library; it does not yet produce the browser-ready JavaScript/WASM bundle.

To build that native library, use a C++17 compiler and CMake 3.20 or newer:

```bash
cmake -S . -B build/native -DCMAKE_BUILD_TYPE=Release
cmake --build build/native
```

## Code layout

| Location | Purpose |
| --- | --- |
| `cpp/core/` | Simulation handles, shared state and C API |
| `cpp/sims/` | C++ model implementations |
| `cpp/integrators/` | Integration methods and reusable work buffers |
| `src/lib/simulation/` | Browser simulation registry and controls |
| `src/lib/wasm/loader.ts` | WASM integration and JavaScript fallback |
| `src/lib/renderer/` | WebGL renderer, shaders and OBJ support |
| `src/routes/` | Gallery, simulation and viewer pages |

## Further development

The current gallery registers the elastic pendulum. Other simulation families described in the design notes are future work for this repository.

See [ARCHITECTURE.md](ARCHITECTURE.md) and [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) for the broader design. The production base path in `svelte.config.js` is `/Physics-portfolio`, matching the [portfolio URL](https://gmehdevi.github.io/Physics-portfolio/).
