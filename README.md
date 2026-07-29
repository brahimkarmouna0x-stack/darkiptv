# Dark IPTV

Premium IPTV-abonnement in Nederland — 31.000+ zenders, films en series in 4K.

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Fonts:** Inter (next/font)
- **Analytics:** GA4 / GTM (env-gated)

## Environment Variables

Create `.env.local` with:

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_GA_ID` | No | Google Analytics 4 measurement ID |
| `NEXT_PUBLIC_GTM_ID` | No | Google Tag Manager container ID |
| `TMDB_API_KEY` | No | TMDB API key (for popular content) |

## Getting Started

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

## Deployment

Deploy on Vercel — zero configuration required. The `vercel.json` is included for custom settings.

## License

Private — all rights reserved.
