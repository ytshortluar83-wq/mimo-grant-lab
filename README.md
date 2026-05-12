# MiMo Grant Lab

A small, polished browser app for builders applying to the **Xiaomi MiMo Orbit 100T Token Grant**. It helps developers test OpenAI-compatible MiMo API endpoints, compare prompt variants, estimate token usage, and export reproducible benchmark notes for grant/application evidence.

## Why this exists

Xiaomi MiMo provides OpenAI-compatible inference APIs that can be plugged into tools like Claude Code, Cursor, OpenClaw, and custom developer workflows. Grant recipients need a quick way to validate keys, compare models, and document how they will use token plans responsibly.

**MiMo Grant Lab** is designed as a lightweight builder utility:

- no backend required
- API keys stay in the browser session only
- works with OpenAI-compatible `/v1/chat/completions` endpoints
- exports Markdown/JSON reports for sharing with teams or attaching to grant reviews

## Features

- **Endpoint playground** — configure base URL, API key, model, system prompt, and user prompt.
- **Prompt comparison** — draft three prompt variants and compare outputs side-by-side.
- **Grant planner** — convert project goals into a concise token usage plan.
- **Evidence exporter** — export a Markdown report containing project summary, model settings, prompts, and results.
- **Privacy-first** — no server, no analytics, no persistence unless the user exports manually.

## Target MiMo use case

The project is aimed at builders who want to use MiMo tokens for coding-agent experiments, prompt regression testing, lightweight model evaluation, documentation automation, and multilingual developer tooling.

## Quick start

Open `index.html` in a browser. No install step is required.

For local static serving, run Python's built-in static file server and open the printed localhost URL.

## API compatibility

The app expects an OpenAI-compatible chat completion endpoint:

```text
POST <base-url>/v1/chat/completions
Authorization: Bearer <api-key>
Content-Type: application/json
```

## Roadmap

- Add `/v1/responses` support.
- Add regression-test batch runner.
- Add local storage profiles with explicit opt-in.
- Add CSV import/export for prompt datasets.
- Add model latency and cost dashboard.

## Grant application summary

This repo demonstrates a practical builder workflow for Xiaomi MiMo API adoption: test, compare, document, and share model usage evidence. It is intentionally small, transparent, and easy to audit.

## License

MIT

