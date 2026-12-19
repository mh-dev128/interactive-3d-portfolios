# Interactive 3D Portfolios

Three interactive 3D portfolio websites by **Mohammadhossein Eshtiyaghi**, a Computer Engineering student working in Python, web development and ethical hacking.

Each site has four pages (Home, About, Projects, Contact). The pages share one continuous 3D scene, and the camera moves to a new angle on every page change.

| Site | Idea | Live demo |
|------|------|-----------|
| [Orbit](orbit/) | Skills orbit a glowing core | https://hosseinue.github.io/interactive-3d-portfolios/orbit/ |
| [Cyber](cyber/) | A rotating globe with live network traffic | https://hosseinue.github.io/interactive-3d-portfolios/cyber/ |
| [Neural](neural/) | A neural network with signals and a light theme | https://hosseinue.github.io/interactive-3d-portfolios/neural/ |

## Tech

- [Three.js](https://threejs.org/) (r128) for the 3D scenes
- [GSAP](https://gsap.com/) for camera moves, page transitions and text animation
- Plain HTML, CSS and JavaScript, with no build step

## Quality notes

- Responsive layout down to mobile
- Keyboard navigation and visible focus states
- `prefers-reduced-motion` is respected
- Hash-based routing, so every page has its own link (for example `#projects`)

## Run locally

Open any `index.html` in a browser. No install is needed.

## Deploy

In **Settings, Pages**, choose the `main` branch and the root folder. The links above then go live.

## License

MIT
