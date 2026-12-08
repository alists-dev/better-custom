# better-custom-auto

An enhanced fork of [`ratatulieoi/better-custom`](https://github.com/ratatulieoi/better-custom) for managing custom providers in Pi and Oh My Pi (OMP) with **automatic model metadata resolution** (`contextWindow`, `maxTokens`, `reasoning`, and `thinkingLevelMap`).

## What's Added in `better-custom-auto`

When adding a new provider or appending models, `better-custom-auto` automatically resolves accurate model specs instead of leaving `contextWindow` / `maxTokens` unset or using a generic thinking map:

1. **Local Pi Catalog Lookup (Instant / Offline)**
   - Reads `~/.pi/agent/models-store.json` and bundled `@earendil-works/pi-ai` provider catalogs (`openrouter.json`, `vercel-ai-gateway.json`, `opencode.json`, etc.).
   - Normalizes router prefixes (`eiai/`, `custom/`, `openrouter/`, `openai/`, `anthropic/`, etc.) for accurate matching.
2. **Online Fallback Fetch (Anti-N+1, 24h Disk Cache)**
   - If a model is not found locally, performs a **single batch fetch** from the public OpenRouter models directory (`https://openrouter.ai/api/v1/models`, 3s timeout).
   - Cached both in-memory and on disk at `~/.pi/agent/cache/openrouter-models-cache.json` (24-hour TTL) to avoid N+1 requests.
3. **Smart Model-Family Fallback**
   - Falls back to sensible family defaults (Claude, GPT-5/6, DeepSeek V4/R1, Qwen, GLM-5, Solar, EXAONE, SenseNova, Mercury, LongCat, ERNIE) if offline or for brand-new models.
4. **Full Thinking Level Mapping**
   - Populates complete `thinkingLevelMap` (`off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`) based on model capability, and disables `reasoning` for non-reasoning models.

## Compatibility

Supports Pi and OMP 19.x from the same entry point. The extension uses the
running host's keyboard and text-rendering helpers. Pi keeps its JSON config.
OMP uses its own agent directory and preserves the existing config format.
Neither host needs the other host's packages installed.

## Features

- Add, edit, or delete custom providers from an interactive wizard
- Automatic `contextWindow`, `maxTokens`, `reasoning`, and `thinkingLevelMap` population on model creation
- Supports:
  - OpenAI-compatible endpoints
  - Anthropic-compatible endpoints
  - Ollama-compatible endpoints
- Uses the running host's agent directory automatically
  - Pi: `models.json`
  - OMP: `models.yml` / `models.yaml`
- API key modes:
  - API key (stored verbatim in the active models config)
  - none (writes a placeholder so the provider still loads)
  - existing `$ENV` and `!command` keys are still resolved when re-probing
- Auto-probe `/models` for OpenAI-compatible endpoints
- Multi-select model picker for probed models
- Unique provider names — the wizard refuses to overwrite an existing provider
- Image input enabled by default (`input: ["text", "image"]`) so vision-capable
  models receive images instead of having them silently dropped
- Safe delete flow for whole providers or individual models

## Install

From GitHub:

```bash
pi install https://github.com/alists-dev/better-custom
```

Or clone locally and add the path to `~/.pi/agent/settings.json`.

## Usage

After installing, reload pi if needed, then run:

```text
/better-custom
```

The wizard can:

1. Add a provider
2. Edit a provider
3. Delete a provider

### Add a provider

Guides you through:

- provider style (OpenAI / Anthropic / Ollama)
- endpoint
- provider name (must be unique)
- API key method (API key or none)
- model discovery (auto-probe `/models`) or manual model entry

Newly added models are automatically enriched with `contextWindow`, `maxTokens`,
`reasoning`, and `thinkingLevelMap` (plus `input: ["text", "image"]`). Tune any
of this later via Edit provider.

### Edit a provider

Pick a provider, then choose:

- Re-probe for new models — query `/models` again and add ones not yet configured
- Set context window (all models) — apply one `contextWindow` to every model
- Edit per model — pick a model and edit a single field:
  - Reasoning ceiling (`off` → `xhigh`)
  - Vision (text+image vs text-only)
  - Context window
  - Max output tokens
  - Headers / endpoint override (per-model `baseUrl` and JSON `headers`)
  - Delete this model
- Add models manually
- Rename provider — change the provider name (key) in the active models config

Per-model edits change one field in place, so untouched fields (cost, headers,
overrides) are preserved.

### Delete a provider

Lists configured providers and removes the selected one after confirmation.

## Branch Strategy

- `main` — `better-custom-auto` fork, auto-metadata features, and rebranding (default branch)
- `master` — clean mirror synced directly from `ratatulieoi/better-custom:main`

## Configuration

The extension uses the host-provided agent directory instead of hard-coding
`~/.pi/agent`. Existing `models.yml`, `models.yaml`, or `models.json` files are
kept in their current format. A fresh OMP config is created as `models.yml`;
normal Pi continues to use `models.json`.

Saving YAML rewrites its formatting and does not preserve comments.

## Files

- `index.ts` — extension entry point & auto-metadata resolver
- `package.json` — pi package manifest

## Credits & License

Forked from [`ratatulieoi/better-custom`](https://github.com/ratatulieoi/better-custom).
Licensed under MIT.
