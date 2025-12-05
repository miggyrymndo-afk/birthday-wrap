        # Birthday Wrap — Animated (Vite + React + Tailwind + Framer Motion)

        ## What this is
        A small demo project that shows a Spotify Wrapped–style scroll story using full-screen slides and Framer Motion animations.

        ## How to use (locally)
        1. Install Node.js (v18+ recommended).
        2. In project folder, run:

```bash
npm install
npm run dev
```

3. Open the shown localhost link.

## How to deploy
- Build: `npm run build` → will create `dist/` folder
- Upload the `dist` folder to GitHub Pages or Netlify (or deploy via Vercel).

## If you want custom slides / images
- Edit `src/components/BirthdayWrapSlides.jsx` to change slides, add images and messages.
- Put images into `public/images/` and reference them like `/images/photo1.jpg` in your slide component.
