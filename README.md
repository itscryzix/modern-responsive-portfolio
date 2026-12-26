<div align="center">

<img src="src/assets/brand-logo.svg" alt="Stark Coder" width="120" />

# Stark Coder Portfolio

**A modern, responsive portfolio for a developer who builds for the web and beyond.**

Explore selected projects, services, skills, and the story behind the work.

[Live portfolio](https://portfolio.starkcoder.bond) · [Report an issue](https://github.com/itscryzix/modern-responsive-portfolio/issues)

<br />

![React](https://img.shields.io/badge/React-18-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-3A7D5D?style=flat-square)

</div>

---

## About

Stark Coder Portfolio is a single-page developer portfolio built with React, TypeScript, and Vite. Its sections introduce the developer, showcase projects and services, outline the technology stack and journey, and provide ways to get in touch.

The interface includes light and dark themes, motion-enhanced sections, Discord-style profile badges, and an optional Lo-Fi audio player.

## Highlights

| | |
| --- | --- |
| **Responsive layout** | Designed to work across mobile, tablet, and desktop screens |
| **Theme switching** | Light and dark appearances |
| **Motion** | Section and interaction animations powered by Framer Motion |
| **Portfolio sections** | Journey, stack, services, projects, updates, FAQ, and contact |
| **Lo-Fi player** | Play/pause and playback progress controls |
| **Reusable UI** | Radix UI primitives styled with Tailwind CSS |
| **Developer workflow** | ESLint, Vitest, and production build scripts |

## Built with

- **Frontend:** React 18, TypeScript, React Router
- **Build tooling:** Vite 5
- **Styling:** Tailwind CSS, shadcn/ui, Radix UI
- **Animation:** Framer Motion
- **Testing:** Vitest, Testing Library, jsdom
- **Icons:** Lucide React

## Quick start

### Prerequisites

- Node.js LTS
- npm (or Yarn/Bun)

### Run locally

```bash
git clone https://github.com/itscryzix/modern-responsive-portfolio.git
cd modern-responsive-portfolio
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

### Other package managers

```bash
# Yarn
yarn install
yarn dev

# Bun
bun install
bun run dev
```

## Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Starts the local Vite development server |
| `npm run build` | Creates the production bundle in `dist/` |
| `npm run build:dev` | Builds with Vite's development mode |
| `npm run preview` | Serves the production bundle locally |
| `npm run lint` | Runs ESLint |
| `npm test` | Runs the Vitest suite once |
| `npm run test:watch` | Runs Vitest in watch mode |

## Project layout

```text
public/                  Public static files
src/
├── assets/              Logo, badges, and media
├── components/
│   ├── ui/              Reusable UI primitives
│   └── ...              Portfolio sections and shared components
├── hooks/               Custom React hooks
├── lib/                 Shared helpers
├── pages/               Route-level pages
├── test/                Test setup and examples
├── App.tsx              App providers and routing
└── main.tsx             Browser entry point
```

## Customization

1. Update portfolio content in the relevant components under `src/components/` (for example, `ProjectsSection.tsx`, `ServicesSection.tsx`, and `StackSection.tsx`).
2. Replace or add images and brand assets in `src/assets/`.
3. Adjust global styles and theme tokens in `src/index.css` and Tailwind configuration.
4. Update page metadata and links to match your deployment and profiles.
5. Run `npm run lint`, `npm test`, and `npm run build` before publishing.

## Contributing

Contributions and fixes are welcome:

1. Fork the repository and create a focused branch.
2. Make your changes and run the relevant checks.
3. Commit with a clear message.
4. Open a pull request describing the change.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

<div align="center">

Made with care by [Stark Coder](https://www.starkcoder.bond).

</div>
