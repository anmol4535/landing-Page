# Teachly – Channel Partner Program (React + Tailwind CSS)

A React + Vite rebuild of the Teachly Channel Partner landing page, styled entirely with Tailwind CSS v4 (via `@tailwindcss/vite`).

## Getting started

```bash
npm install
npm run dev      # start local dev server
npm run build    # production build -> dist/
npm run preview  # preview the production build
```

## Project structure

```
src/
  components/
    Icon.jsx                 - shared feather-style icon set
    Modal.jsx                - modal shell, success state, shared form field/input styles
    NetworkPanel.jsx          - "Teachly Live Learning Network" diagram section
    BecomePartnerModal.jsx    - "Become a Partner" form
    ScheduleDemoModal.jsx     - "Book a Demo" form
    StartTodayModal.jsx       - "Start Today" form
  constants.js                - BLOCKING_AMOUNT and student-strength options
  App.jsx                     - page layout (header, hero, stats, benefits, footer)
  index.css                   - Tailwind import + custom theme tokens (colors/fonts/keyframes)
```

## Notes

- All custom design tokens (colors, fonts, gradients) from the original CSS are defined in
  `src/index.css` under `@theme`, so you can use classes like `bg-gold`, `text-ink-2`,
  `font-sora`, etc. anywhere in the app.
- The 3 footer buttons ("Become a Partner", "Book a Demo", "Start Today") open modal forms.
  Submissions currently only show an on-screen confirmation - no backend/email/CRM is wired up.
- Blocking Amount is hard-coded in `src/constants.js` (`BLOCKING_AMOUNT`) - update it there to
  change it everywhere.
- Fonts (Manrope, Sora, Fredoka) are loaded from Google Fonts in `src/index.css`.
