# ParkVolt

Reserve parking and EV charging in one booking. ParkVolt is a hackathon demo of a reservation and trust layer for parking and charging in India, built around a Pune pilot with sample hotels, office parks, malls and parking decks.

> **This is a front-end demo.** Login, OTP, roles, payments, QR tokens, OCPP sessions and the audit chain are all simulated in the browser. See [Demo boundaries](#demo-boundaries) before treating anything here as production-ready.

## Why this exists

Public EV chargers in India are often underused, yet drivers still struggle to find one they can trust and reserve. Parking is scarce in dense cities, and much of it sits idle at hotels and offices outside peak hours. ParkVolt explores a single booking that guarantees a bay and a charger, with access and billing that can be checked afterwards.

The supporting market research, risks and judge Q&A are in [`docs/Parking_EV_Charging_Idea_Research.pdf`](docs/Parking_EV_Charging_Idea_Research.pdf).

## What the demo shows

- **Find parking and find charging** at pilot properties, with an Indian EV catalog and connector compatibility.
- **Pricing signals:** solar-window savings and surge-aware pricing on listings.
- **Trust signals:** ratings, reviews and a per-property charge-confidence score.
- **Access:** a QR pass and a live session screen after checkout.
- **Roles:** customer dashboard, host portal, and an admin console for approving properties.
- **Society verification** flow with data-protection consent.
- **Audit log** of key actions, and upload checks (size, extension, file-name cleanup).

The login dialog has quick demo buttons for the Host Portal and Admin roles.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS 3, lucide-react icons. Fonts: DM Serif Display and Manrope from Google Fonts.

## Getting started

Requires Node.js 20 or newer.

```bash
git clone https://github.com/<your-username>/parkvolt.git
cd parkvolt
npm install
npm run dev
```

Then open the local address printed in the terminal (usually http://localhost:5173).

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run typecheck` | Run the TypeScript compiler without emitting files |

`npm run build` does not type-check. Run `npm run typecheck` separately and fix anything it reports before relying on strict types.

## Project structure

```
parkvolt/
├── docs/                 Research and planning documents
├── src/
│   ├── App.tsx           The whole demo app (single file)
│   ├── main.tsx          Entry point
│   └── index.css         Tailwind directives
├── index.html            Page shell and font links
├── .env.example          Placeholders for future real integrations
└── .github/workflows/    CI: install and build on every push
```

`src/App.tsx` is intentionally one large file for easy sharing and sandbox use. Splitting it into `components/`, `data/` and `lib/` is a sensible next refactor.

## Demo boundaries

These limits are also stated at the top of `src/App.tsx`:

- Auth, OTP, role elevation and access control run **client-side only**. A real version needs server-issued sessions or JWTs and server-side authorization on every change.
- The audit chain uses a demo checksum, **not** cryptographic SHA-256. A real version should use Web Crypto or a server-side HMAC-SHA256.
- QR tokens are simulated random hex, not real signed tokens.
- File validation runs in the browser. The same checks must be repeated on the upload API.
- No payment gateway, charger network or database is connected.
- All properties, reviews and prices are sample data.

## Roadmap

1. Replace local state with a database and real login (for example Supabase with row-level security).
2. Issue real signed, short-lived access tokens for QR entry.
3. Connect a charger simulator over OCPP, then real chargers.
4. Add payments in test mode, then live mode after business verification.
5. Expose Beckn-style discover, select, init, confirm, status, start and stop endpoints as a "UBC-compatible" design. Do not claim integration with Unified Bharat e-Charge until onboarded.
6. Add AI checks where they do real work: listing-photo verification and demand-based pricing.

## Deploying

The easiest option is Vercel: import the GitHub repository, choose the **Vite** framework preset, build command `npm run build`, output directory `dist`. Note that Vercel's free Hobby plan is for non-commercial use.

## Contributing

Issues and pull requests are welcome. Please do not commit secrets: keep keys in `.env.local`, which is git-ignored.

## License

MIT. See [LICENSE](LICENSE). Replace `YOUR NAME` in the license file with your name before publishing.

