<div align="center">

<h1 align="center">Captions AI</h1>

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://choosealicense.com/licenses/mit/)
![HTML5](https://img.shields.io/badge/html5-%231572B6.svg?style=for-the-badge&logo=html5&logoColor=white)
![SASS](https://img.shields.io/badge/sass-%237e2a3d.svg?style=for-the-badge&logo=sass&logoColor=ff577b)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)

<p align="center">
  A high-performance clone of the <a href="https://www.captions.ai">Captions AI</a> landing page,
  built with <strong>GSAP</strong> animations, <strong>Lottie</strong>, and <strong>Vite</strong>.
  <br /><br />
  <a href="#demo">View Demo</a>
  ·
  <a href="#getting-started">Getting Started</a>
  ·
  <a href="#built-with">Built With</a>
</p>

</div>

---

## About

A pixel-faithful, **performance-optimised** clone of the [Captions AI](https://www.captions.ai) landing page website.
Built with GSAP ScrollTrigger and Lottie animations, achieving superior Lighthouse scores compared to the original.

![mockup desktop](mockup-desktop.png)
![mockup mobile](mockup-mobile.png)

---

## Built With

| Technology | Purpose |
|---|---|
| [GSAP](https://greensock.com/gsap/) + ScrollTrigger | Scroll-based animations |
| [Lottie Web](https://lottiefiles.com/) | Vector animations |
| [Lenis](https://github.com/studio-freight/lenis) | Smooth scrolling |
| [RFS](https://github.com/twbs/rfs) | Responsive font sizing |
| [Gerillass](https://gerillass.com/) | SCSS mixin library |
| [PostCSS](https://postcss.org/) | postcss-preset-env, postcss-inline-svg |
| [Vite](https://vitejs.dev/) | Build tool & dev server |

---

## Getting Started

### Prerequisites

- Node.js `>= 18`
- npm `>= 9`

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/Captions-AI.git

# Navigate into the project
cd Captions-AI

# Install dependencies
npm install

# Start the dev server
npm run dev
```

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start local dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run JS + CSS linters |
| `npm run lint:fix` | Auto-fix lint errors |

---

## Deployment

This project is configured for **Vercel** deployment.

1. Push to GitHub
2. Import the repo in [Vercel](https://vercel.com/)
3. Set **Framework Preset** → `Vite`
4. Set **Build Command** → `npm run build`
5. Set **Output Directory** → `dist`
6. Deploy ✅

> **Note:** No environment variables are required for this project.

---

## Contributing

Contributions are welcome! To contribute:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

## License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for more information.
