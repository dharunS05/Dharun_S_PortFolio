# Dharun S — Personal Portfolio

A responsive, dark-themed personal portfolio for a Java Full Stack Developer. Built with **HTML5, CSS3 and vanilla JavaScript** — no frontend framework or build step required.

## Project structure

```text
dharun-portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    └── resume.pdf
```

## Run locally

1. Extract the project ZIP.
2. Open `index.html` in a modern browser.

For a local development server (optional):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- Responsive layout for desktop, tablet and mobile.
- Sticky navigation with accessible mobile menu and Escape-key support.
- CSS-built 3D hero artwork, animated orbit and floating technology chips.
- Scroll-reveal animations using `IntersectionObserver`.
- Subtle pointer tilt on project cards for fine-pointer devices.
- Reduced-motion preference support.
- Semantic landmarks, skip link, descriptive page metadata and accessible status text.
- Direct email, LinkedIn and GitHub links.
- Resume PDF included in `assets/resume.pdf`.

## Before publishing

- Confirm that your current city, internship dates and project status are still accurate.
- The IT Helpdesk project is intentionally described as **in development** based on the supplied resume.
- Replace `assets/resume.pdf` if you have a newer, officially formatted resume.
- If you deploy under a custom domain, update the canonical URL and add a social preview image if desired.
- The contact button opens the visitor's email application; it does not submit to a server.

## Deployment

This is a static website. It can be hosted on GitHub Pages, Netlify, Vercel static hosting or any standard web server. Upload the complete folder while preserving the `assets` directory.

## Content accuracy

Portfolio copy is based on the resume text supplied by Dharun S. No certifications or unlisted achievements have been added. The project descriptions preserve the supplied distinction between completed work and work in progress.
