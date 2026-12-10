# NOVA AI APP BUILDER — Product Roadmap

NOVA is a large platform, so it ships in milestones. Each milestone is a small, self-contained piece that leaves the
product working end to end. Netlify platform primitives are the default backend (free tier first): Netlify Functions /
TanStack Start server routes, Netlify Database (Postgres), Netlify Blobs, Netlify Identity and the Netlify AI Gateway.
Supabase stays an *optional* integration that generated apps can use for their own auth/database.

## Milestone 1 — Product surface ✅ (live)

- Branded landing page (EN/AR, RTL) with a real project running live in the hero.
- Studio shell with sidebar navigation and mobile menu.
- Projects dashboard: folders, search, live-preview cards, delete, ZIP download.
- App Builder: prompt → project from a working blueprint (website, PWA, game, dashboard, API), file manager, code
  editor, debounced live preview (desktop / phone), save & restore versions, ZIP export.
- Code Editor page, AI Agent Studio (6 agent types, instructions, tools, ordered workflow), API Manager (every
  service labelled Built in / Free / Free tier / Paid key with its env var name), Settings.
- State lives in `src/lib/store.tsx`, seeded from `src/lib/fixtures.ts`, in memory for the session.

## Milestone 2 — Accounts and cloud persistence

- Enable Netlify Identity (email + Google/GitHub login), protected `/app` routes, sign-in/out UI in Settings.
- Netlify Database schema (Drizzle): `users`, `folders`, `projects`, `project_files`, `project_versions` (file
  snapshots), `agents`.
- Server functions for project/file/version/agent CRUD; swap `StudioProvider` internals to call them (keep the hook API).
- Per-user storage quota shown on the dashboard.

## Milestone 3 — Real AI generation and coding assistant

- Server route that calls the Netlify AI Gateway (Gemini / Claude / GPT) to generate a full multi-file project as
  structured JSON, streamed into the workspace.
- AI coding assistant side panel: "create / edit / debug / improve" acting on the open project, returning diffs the
  user accepts per file; each accepted change saves a version.
- Bring-your-own-key providers (Groq, OpenRouter, Hugging Face, Gemini key, OpenAI, Anthropic, local Ollama via URL)
  through a single provider adapter. Keys read server-side only.

## Milestone 4 — Agent runtime

- Run agents from the Studio with a chat test panel (streamed).
- Tool implementations: web fetch, HTTP request, knowledge base (Netlify Blobs documents), project files, database.
- Workflow executor that runs ordered steps; scheduled/background runs via Netlify scheduled & background functions.
- Embeddable agent endpoint per agent (`/api/agents/:id/chat`).

## Milestone 5 — Integrations: GitHub and Netlify deploy

- Encrypted per-user secret storage (keys encrypted with a server-side master key in env vars; never sent to the browser).
- GitHub: OAuth or fine-grained token → create repo, push all files, update on subsequent saves (Git Data API).
- Netlify: personal access token → create site and deploy files via the deploy API; show deploy URL and status.
- Connection status badges in API Manager.

## Milestone 6 — Visual drag-and-drop editor

- Block-based canvas (sections, text, image, button, form, cards) that writes back to `index.html` / `style.css`.
- Select element in preview → edit properties panel; undo/redo.

## Milestone 7 — Import, database config and polish

- Import a project from ZIP (JSZip) or from a GitHub repo.
- Database configuration screen for generated apps (Netlify Database or Supabase connection details).
- Environment variables editor per generated project (names in UI, values write-only).
- Folder management (rename, move by drag), project duplication, CodeMirror editor with syntax highlighting.
- Full Arabic translation of all remaining strings, PWA install for NOVA itself, accessibility pass.
