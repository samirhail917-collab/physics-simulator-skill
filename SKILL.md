---
name: physics-simulator-skill
description: Build interactive physics simulations. Use for mechanics, projectile motion, pendulums, waves, circuits, graphs and canvas/JS or Python sims.
license: MIT
---

# Physics Simulator Skill

## Workflow
1. Define system, variables with SI units, assumptions (friction, air resistance, point mass) and what the user can control.
2. Write equations first; choose integrator (semi-implicit Euler for games, RK4 for accuracy) and fixed timestep with substeps.
3. Build UI: canvas, sliders with units/ranges, play/pause/reset, trails, vectors, live readouts and graphs (position/velocity/energy vs time).
4. Scale world-to-screen explicitly; handle collisions/boundaries; keep frame-rate independence.
5. Validate: energy conservation where expected, known cases (range formula, pendulum period), extreme slider values.
6. Explain the physics briefly beside the sim and suggest experiments to try.

## Output format
Model and equations, then runnable code (single-file HTML/JS by default), controls list and validation checks.

## Rules
State simplifications honestly; never present a cartoon as exact; label axes and units on every graph.
