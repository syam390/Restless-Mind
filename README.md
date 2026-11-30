# Restless Mind

**Accessible, privacy-conscious education about OCD and anxiety.**

Live prototype: https://restless-mind.onrender.com/

> **Important:** Restless Mind is an educational resource. It is not a diagnostic tool, a replacement for therapy, a medical service or an emergency service, and it has not been clinically validated. If you or someone you know is in crisis, contact local emergency services or a qualified helpline.

## Why this project exists

People living with OCD and anxiety, and the families who support them, often face fragmented information, persistent myths and stigma. Restless Mind aims to explain these conditions in plain language, offer simple self-guided tools, and point people towards qualified professional support.

## Status

Early MVP and live web prototype. Content and safeguards still need clinical review, accessibility review and a security review before any real-world pilot.

## Features

- **Learn:** plain-language guide to OCD and anxiety, including CBT, ERP and ACT, with references to published guidance.
- **Practise:** interactive tools for breathing, grounding, journaling, daily check-ins and an ERP simulator.
- **Find help:** region-based directory of professional and crisis support.
- **Community stories:** users can submit stories, which are reviewed by a moderator before they are published.
- **AI educational guide:** optional guide using the Google Gemini API, with deterministic safety checks and curated fallback content.
- **Guest-first:** no accounts or login are needed.
- **Privacy controls:** journal and check-in data stay in the browser, with export and erase options on the Privacy page.

## How the safety checks work

1. A deterministic crisis-language check runs on AI guide questions, contact messages and story submissions. A match shows region-specific helplines instead of calling the AI or storing the text.
2. A reassurance-seeking pattern check returns an ERP-informed educational reply instead of calling the AI.
3. The Gemini call is made from the server only, with instructions that bar diagnosis, medication advice and reassurance.
4. If no API key is set, or the API call fails, the guide returns curated educational content.

These checks are limited technical safeguards. They are not clinical risk assessment.

## Architecture

```mermaid
flowchart LR
  U[Guest user / browser] --> F[React + Vite SPA]
  F --> B[Express / Node.js API]
  B --> C[Education content and tools]
  B --> S[Safety checks]
  S -->|safe| G[Gemini API]
  S -->|crisis or reassurance| R[Helplines / ERP reply]
  G -. unavailable .-> K[Curated fallback]
  B --> Q[(JSON file store)]
  M[Moderator] -->|token| B
```

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4, Motion, lucide-react |
| Backend | Node.js, Express 4, TypeScript (run with tsx) |
| AI | Google Gemini API via `@google/genai` (server-side) |
| Storage | JSON file store in `data/` (prototype) |
| Tests | Node test runner via tsx (`src/lib/wellbeingLogic.test.ts`) |
| Hosting | Render |

## Getting started

**Prerequisites:** Node.js 22 or later.

```bash
git clone https://github.com/syam390/Restless-Mind.git
cd Restless-Mind
npm install
cp .env.example .env   # then edit the values
npm run dev
```

The app runs at http://localhost:3000.

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | No | Enables the live Gemini guide. Without it, curated fallback content is used. |
| `RESTLESS_MIND_MODERATION_TOKEN` | For moderation | Secret of at least 32 characters for the moderator API. Moderation is disabled if unset or shorter. |
| `PORT` | No | Server port (default 3000). |
| `NODE_ENV` | No | Set to `production` to serve the built frontend. |

Never commit `.env` or share these values. Generate the moderation token with a password manager or `openssl rand -hex 32`.

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the server with Vite middleware for development |
| `npm run build` | Build the frontend into `dist/` |
| `npm start` | Start the server (serves `dist/` when `NODE_ENV=production`) |
| `npm test` | Run the unit tests |
| `npm run lint` | Type-check with TypeScript |

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Status, whether Gemini is configured, and the current mode |
| GET | `/api/stories` | Published community stories |
| POST | `/api/stories` | Submit a story (enters `pending_moderation`) |
| DELETE | `/api/stories/:id` | Delete your own story using its deletion token |
| POST | `/api/contact` | Contact form; stores a masked receipt only |
| POST | `/api/ai/guide` | AI educational guide (`task`, `userInput`, `region`) |
| GET | `/api/admin/stories` | Pending stories (moderator token required) |
| POST | `/api/admin/stories/:id/moderation` | Body `{ "action": "approve" \| "reject" }` (moderator token required) |

Moderator requests send the secret in the `x-moderation-token` header:

```bash
curl -H "x-moderation-token: $RESTLESS_MIND_MODERATION_TOKEN" https://your-host/api/admin/stories
```

`GET /api/health` reports `live_gemini_server` when the Gemini key is active and `deterministic_evidence_fallback` otherwise.

## Deployment (Render)

- **Build command:** `npm install && npm run build`
- **Start command:** `npm start`
- **Environment:** set `NODE_ENV=production`, `RESTLESS_MIND_MODERATION_TOKEN` and, optionally, `GEMINI_API_KEY`.

The prototype stores stories and contact receipts in a JSON file. Without a persistent disk, this data can be lost when the service restarts or redeploys.

## Privacy and data handling

- Stories are limited to 50 to 2,000 characters. Emails and phone numbers are redacted from story text. Names are not redacted.
- Deletion tokens are stored hashed.
- The contact form keeps only a masked receipt (subject, masked email, message length). It does not store the message or send email.
- AI guide questions are sent to the Gemini API when a key is configured. The app does not log them.
- Journal and check-in entries stay in the browser's local storage.
- Requests are rate limited per IP.

No legal compliance (for example under India's DPDP Act or UAE rules) is claimed. A legal and privacy review is needed before any pilot.

## Known limitations

- Prototype JSON file storage, not a managed database.
- In-memory rate limiting, which resets when the server restarts.
- No moderator dashboard; moderation uses API calls.
- Redaction covers emails and phone numbers only.
- The interface is English only.
- AI responses are instruction-guided, not grounded in a retrieval system.
- No clinical, accessibility or security review has been done yet.

## Roadmap

- Clinical review of educational content
- Managed database with backups and retention rules
- Moderator dashboard
- Accessibility audit
- Telugu and Hindi support
- Source-grounded AI responses
- Carefully designed pilots with community partners

## Feedback and contributions

Feedback is welcome from clinicians, people with lived experience, educators and developers. Please open an issue to report a bug or suggest an improvement. Do not post personal or sensitive information in issues.

## References

- NICE guideline CG31: Obsessive-compulsive disorder and body dysmorphic disorder: treatment
- International OCD Foundation: OCD treatment guide
- WHO fact sheets on anxiety disorders and mental disorders

## License

No open-source licence has been added yet. Until one is added, all rights are reserved by the author.

## Author

Built by Syam ([@syam390](https://github.com/syam390)).
