# Tiyuu's Teddy Bear Kingdom 🧸

An interactive birthday wonderland: 8 chapters, 6 original characters, 3 mini-games, a cake ceremony, a grand celebration and a final letter.

## Run it locally

```bash
npm install
npm run dev
```

## Build for production

```bash
npm run build     # output in dist/
npm run preview   # test the production build
```

## Change the words

All text (greetings, gift messages, compliments, birthday message, the final letter) lives in
`src/data/birthdayConfig.ts`. Character names and reactions are in `src/data/characterConfig.ts`,
game settings in `src/data/gameConfig.ts`.

## Music

Two original loops are in `public/assets/music/` (composed and synthesised by `scripts/generate-music.mjs`,
so there are no licence issues). To use your own tracks, drop files into that folder and update the
`music` paths in `birthdayConfig.ts`.

## Deploy on Vercel

Import this repository at vercel.com/new. `vercel.json` already sets the build command,
output folder (`dist`) and SPA fallback. No environment variables are needed.
