# Khayrah — Heart Soothe (AI)
AI Assist + static front-end.

## Deploy to Vercel
- Root contains `api/feel.js`; front-end in `web`. Vercel will serve `/api/feel` automatically.
- Add env var `OPENAI_API_KEY` in Project Settings.
- Set the project root to the repo root; build is static.

## Deploy to Netlify
- Deploy the `web` folder as the site.
- Functions dir: `netlify/functions`.
- Add env var `OPENAI_API_KEY`.

## Hooking your custom GPT “Despair Not”
We pass a `profile` field (`despair-not`) to the function. If you want to enforce that profile,
you can tailor the `system` prompt in `api/feel.js` or `netlify/functions/feel.js` accordingly.
