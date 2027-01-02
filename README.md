<h1 align="center">🕰️ Simple Pendulum Simulator</h1>

<p align="center">
  <strong>Interactive browser physics simulation of pendulum motion, forces, and differential equations</strong><br />
  Includes MathJax equation rendering and vector force diagrams
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Classical%20Mechanics-6366f1?style=for-the-badge" alt="Classical Mechanics" />
  <img src="https://img.shields.io/badge/Stack-HTML%20%C2%B7%20JS%20%C2%B7%20MathJax-0ea5e9?style=for-the-badge" alt="HTML JS MathJax" />
</p>

---

<!-- tour:start (made from the release notes and the tour on alimul-avro.github.io, so edit it there) -->
## Try it live

Drag a pendulum and watch the graphs. **[Open Pendulum Simulator](https://alimul-avro.github.io/pendulum-simulator/)**. It is free and runs in your browser.

<a href="https://alimul-avro.github.io/pendulum-simulator/"><img src="https://alimul-avro.github.io/home/img/tool-pendulum-simulator.webp" width="560" alt="Pendulum Simulator" /></a>
<!-- tour:end -->

## Features

- Interactive pendulum dynamics simulation (`js/PendulumApp-en.js`) with live parameter tuning.
- Vector and force diagrams (`images/pendulum_forces.gif`, `images/i_j_vectors.gif`) with MathJax equation rendering.

## Credits

- The simulation engine in `js/PendulumApp-en.js` is [myPhysicsLab](https://github.com/myphysicslab/myphysicslab) by Erik Neumann, used under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
- Equations are rendered with [MathJax](https://www.mathjax.org/), also under the Apache License 2.0.

## Quick Start

Open `index.html` in any modern web browser (or serve locally with `python -m http.server 8000`).

## Project Structure

```text
index.html            Simulation page and physics explanation
js/PendulumApp-en.js  Pendulum simulation engine
js/MathJax.js         Mathematical notation renderer
css/stylesheet1.css   Page styling
images/               Force diagrams and visual assets
```

---

<p align="center">Built by <a href="https://github.com/alimul-avro">Alimul Avro</a></p>
