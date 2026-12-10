# NOVA AI APP BUILDER

A free-first AI application builder. Describe an idea and NOVA creates a working project — website, Android-ready PWA,
game, dashboard or API — that you can edit in a built-in code editor, watch in a live preview, version, and download as a
complete ZIP. An AI Agent Studio lets you design specialised agents (support, research, marketing, coding, automation,
personal assistant) with instructions, tools and workflows. English and Arabic (RTL) interfaces are included.

## What works today

- Landing page with a real project running live
- Projects dashboard with folders, search, live-preview cards and ZIP download
- App Builder: idea → project from a working blueprint, file manager, code editor, live preview (desktop/phone),
  version save/restore, ZIP export (JSZip)
- Code Editor, AI Agent Studio, API Manager (cost and key requirements for every service), Settings (language)

Projects currently live in the browser session. Accounts, cloud storage, AI generation, agent runs, GitHub push and
Netlify deploy are next — see [PLAN.md](PLAN.md).

## Tech stack

React 19 · Vite 8 · TanStack Start/Router · Tailwind CSS 4 · shadcn/ui (Radix) · JSZip · lucide-react · Netlify.

## Run locally

Requires Node 22.13+ (or 24).

```bash
npm install        # or pnpm install
npm run dev        # http://localhost:3000
```

With the Netlify CLI (emulates Netlify features):

```bash
npx netlify dev
```

### On Android (SPCK Editor)

Import the repository from GitHub into SPCK Editor to browse and edit the source. SPCK can't run a Vite dev server, so
push your changes to GitHub and let Netlify build a deploy preview to see them.

## Deploy to Netlify

1. Push this repository to GitHub.
2. In Netlify: **Add new project → Import from Git**, pick the repo.
3. Build settings come from `netlify.toml` (`vite build`, publish `dist/client`). Deploy.

## External services

| Service | Cost | Key needed |
| --- | --- | --- |
| Netlify hosting, Functions, Database, AI Gateway | Free tier (AI Gateway uses Netlify AI credits) | No |
| Google Gemini, Groq, OpenRouter, Hugging Face | Free tier | Yes |
| Ollama | Free (local) | No |
| OpenAI, Anthropic (own key) | Paid | Yes |
| GitHub | Free | Yes (token) |
| Supabase (optional) | Free tier | Yes |

Keys are always stored as secret Netlify environment variables and read only on the server — never committed or sent
to the browser.

## Roadmap

See [PLAN.md](PLAN.md): accounts & cloud persistence → AI generation and coding assistant → agent runtime → GitHub &
Netlify deploy → visual drag-and-drop editor → import and polish.
