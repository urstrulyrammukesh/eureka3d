# Eureka3D

**Snap a question. See it solved in 3D.**

**Live demo:** https://urstrulyrammukesh.github.io/eureka3d/

Eureka3D is a study tool for college students. Upload a photo of a maths or physics question (or type it), and you get a step-by-step solution with an interactive 3D model, a graph and a live simulation of that exact question.

![Eureka3D black hole scene](screenshots/black-hole.jpg)

## What it does

- **Photo or typed question**: drop, paste or pick a photo from a textbook, your notes or an exam paper.
- **Step-by-step solution**: the working, the key formulas and the final answer with units.
- **A 3D model of the question itself**: for maths it builds the actual objects: solids (cone, cylinder, sphere, cuboid, pyramid), surfaces z = f(x, y), solids of revolution, curves, vectors, lines and planes, with sliders for the values.
- **Click anything to learn about it**: click a curve, a solid, a planet or the black hole to see its name and its numbers (radius, volume, period, distance...).
- **Physics simulations**: black hole with a lensed accretion disk, Kepler orbits, projectile motion, pendulum (RK4), wave interference, Bohr atom, electric field lines.
- **A moving universe**: around the black hole you can zoom out to galaxies (Andromeda, Triangulum, Whirlpool, Sombrero), the Orion Nebula, the Milky Way band and the Solar System (Sun, Earth and Moon, Mars, Jupiter, Saturn, asteroid belt).
- **Graphs**: every question can come with a 2D graph; click a curve to read its value.
- **Save 4K image**: export the 3D view as a 3840 × 2160 PNG (inside Claude).

![Sine, cosine and tangent with the unit circle](screenshots/trig-graphs.jpg)

## How it works

- One HTML file. 3D with [three.js](https://threejs.org) (WebGL); graphs drawn on a canvas.
- Asking questions uses Claude through the Claude artifact runtime, on each student's own Claude account, so it is free to run. Opened outside Claude (for example on GitHub Pages) every 3D topic still works; only "Explain in 3D" needs Claude.
- Maths from Claude is never run as code: expressions go through a small safe parser that only knows numbers, x/y/t, + − × ÷ ^ and functions like sin, cos, sqrt.
- Sizes and distances in the space scene are not to scale.

## Run it

Open `index.html` in a modern browser, or visit the live demo: https://urstrulyrammukesh.github.io/eureka3d/

Made by [Ram Mukesh Yadav](https://urstrulyrammukesh.github.io).
