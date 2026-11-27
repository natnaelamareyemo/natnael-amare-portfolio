# Natnael Amare — Portfolio

A modern, responsive, multi-page portfolio website for Natnael Amare, Full-Stack Developer & Technology Creator.

## Features

- Responsive multi-page layout (Home, About, Projects, Services, Contact)
- Dark and light themes with saved preference
- Animated page transitions and reveal effects
- Project category filters
- Mobile navigation
- SEO-friendly page metadata
- Editable profile, skills, projects, and services data

## Tech stack

- React + TypeScript
- Vite
- React Router
- Framer Motion
- Lucide React
- Custom CSS design system

## Getting started

Requirements: Node.js 18+

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The production website is generated in `dist/`.

## Customize your content

Edit `src/data.ts` to update:
- Name, role, email, and introduction
- Skills and technologies
- Projects, descriptions, tags, and links
- Services

Replace the placeholder GitHub and LinkedIn URLs in `src/App.tsx` with your actual profile links. Do not publish project links or credentials that are not real.

## Deploy

You can deploy the `dist/` folder to Vercel, Netlify, or another static hosting provider. For Vercel, connect this repository and use the default Vite build settings.

## License

Choose a license before making the repository public.
