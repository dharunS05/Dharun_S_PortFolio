# Dharun S portfolio

Next.js 16 + Tailwind CSS 4, built on the ixartz/SaaS-Boilerplate foundation (MIT, see LICENSE).
Auth, billing, database, i18n and Sentry were removed since a portfolio does not need them.

## Run
    npm install
    npm run dev        # http://localhost:3000
    npm run build && npm start

## Edit
All text lives in `src/lib/content.ts`. Replace `public/Dharun_S_Resume.pdf` to update the CV.

## Deploy
Push to GitHub and import the repo in Vercel (zero config).
