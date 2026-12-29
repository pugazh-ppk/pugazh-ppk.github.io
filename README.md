# Pugazhenthi R | Portfolio

My personal portfolio website: a single page that plays like a short film as you scroll. It shows my projects, skills, education, internships and certificates.

**Live site: https://pugazh-ppk.github.io**

![Home page with my portrait in front of a turning ring of project screens](screenshots/home.png)

## Screenshots

| The door opens as you scroll | About me |
|---|---|
| ![Arched blue door with four counters](screenshots/door.png) | ![About section](screenshots/about.png) |

| Selected work on a film reel | Core projects |
|---|---|
| ![Project film reel](screenshots/work.png) | ![Project story with a browser mock-up](screenshots/projects.png) |

| Skill balls you can throw | Education and internships |
|---|---|
| ![Pile of skill balls](screenshots/skills.png) | ![Journey dial](screenshots/journey.png) |

| Certificates | Contact |
|---|---|
| ![Certificate list](screenshots/certificates.png) | ![Contact section](screenshots/contact.png) |

**On a phone**

![Four sections of the site on a phone](screenshots/mobile.png)

## Tech stack

| Tool | Used for |
|---|---|
| HTML5, CSS3 | Page structure, layout and responsive design |
| JavaScript (ES modules) | All interaction, no UI framework |
| Three.js | 3D ring of project screens on the home page |
| GSAP and ScrollTrigger | Animations that follow the scroll |
| Lenis | Smooth scrolling |
| Vite | Development server and production build |
| Fontsource | Self-hosted fonts: Newsreader, Inter Tight, Space Mono, Mrs Saint Delafield |
| FFmpeg, WebP | Compressed project clips and images |
| Git, GitHub Pages | Version control and hosting |
| Claude (AI assistant) | Helped write the code and this README |

## Features

- 3D ring of moving project screens behind the portrait
- Arched door that opens into the About section
- Curved film reel with all eight projects, links and a full screen player
- Three core projects told as problem, build and result
- Skill balls with real physics: push, drag and throw them
- Dial that turns through my education and internships
- One-click email copy
- Works on phones, and shows a still version when reduced motion is on

## Projects shown

| Project | Type | Links |
|---|---|---|
| WorldForge | 3D web project | [Code](https://github.com/pugazh-ppk/WorldForge-Action-Conditioned-Generate-World-Model-Simulator) |
| Krikbuzz Live | Realtime web app | [Code](https://github.com/pugazh-ppk/krikbuzz-live) · [Live](https://krikbuzz-live-n0l8.onrender.com) |
| Modern Calculator | Android app | [Code](https://github.com/pugazh-ppk/ModernCalculator) |
| Interactive Quiz | Android app | [Code](https://github.com/pugazh-ppk/Interactive_Quiz) |
| SmartContact Manager | Android app | [Code](https://github.com/pugazh-ppk/Smartcontact_Manager) |
| Memo-Flow | Android app | [Code](https://github.com/pugazh-ppk/Memo-Flow) |
| Weather App | Web app | [Code](https://github.com/pugazh-ppk/weather-_app) · [Live](https://pugazh-ppk.github.io/weather-_app/) |
| SkyCast Weather | Android app, in progress | [Code](https://github.com/pugazh-ppk/SkyCastWeather) |

## Folder structure

```text
pugazh-ppk.github.io/
├── index.html      the page
├── assets/         built JavaScript, CSS and fonts
├── media/          portrait, project clips and images
├── screenshots/    pictures used in this README
└── README.md
```

This repository holds the built site that GitHub Pages serves.

## Run it on your computer

```bash
git clone https://github.com/pugazh-ppk/pugazh-ppk.github.io.git
cd pugazh-ppk.github.io
python -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` by double-clicking will not work, because the page loads its scripts as modules.

## Author

**Pugazhenthi R**
B.E. Electronics and Communication Engineering, second year
Sathyabama Institute of Science and Technology, Chennai

[GitHub](https://github.com/pugazh-ppk) · pugazhppk@gmail.com
