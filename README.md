# Seedance 2.0 Mini API Examples for PoYo

[![Model page](https://img.shields.io/badge/Model%20page-seedance--2--mini-84cc16)](https://poyo.ai/models/seedance-2-mini)
[![API docs](https://img.shields.io/badge/API%20docs-docs.poyo.ai-22d3ee)](https://docs.poyo.ai/api-manual/video-series/seedance-2-mini)
[![License: MIT](https://img.shields.io/badge/License-MIT-111827)](LICENSE)
[![Main examples](https://img.shields.io/badge/Main%20examples-PoyoAPI%2Fpoyo--examples-0f172a?logo=github)](https://github.com/PoyoAPI/poyo-examples)

Focused server-side examples for building lower-cost Seedance 2.0 Mini video draft workflows on PoYo.

Seedance 2.0 Mini is useful when you need fast video direction tests, lower-cost batch drafts, and practical text-to-video or reference-guided workflows before choosing what to polish.

[Try on PoYo](https://poyo.ai/models/seedance-2-mini) | [Get API Key](https://poyo.ai/dashboard/api-key) | [Docs](https://docs.poyo.ai/api-manual/video-series/seedance-2-mini) | [Pricing](https://poyo.ai/pricing) | [Main Examples](https://github.com/PoyoAPI/poyo-examples)

## What This Repo Covers

- Text-to-video with `seedance-2-mini`
- Image, video, and audio reference request patterns
- 480p and 720p draft workflows
- Async task flow with polling and webhooks
- cURL and Node.js backend examples

## Quick Start

```bash
cp .env.example .env
export POYO_API_KEY="your-api-key"
```

Run the Node.js example:

```bash
cd node
npm start
```

Keep `POYO_API_KEY` on the server. Do not expose it in browser code, mobile apps, screenshots, or public logs.

## Production Pattern

- Keep `POYO_API_KEY` on the server
- Submit a generation task
- Store `data.task_id`
- Poll status while testing
- Use `callback_url` webhooks in production

## Models

This repo uses `seedance-2-mini`.

## Examples

| Path | What it covers |
| --- | --- |
| [`curl/generate.md`](curl/generate.md) | Copy-paste async submit request. |
| [`node/`](node/) | Native Node.js backend example with polling. |
| [`docs/prompt-examples.md`](docs/prompt-examples.md) | Practical prompts for product workflows and creative tests. |
| [`docs/production-notes.md`](docs/production-notes.md) | Security and reliability notes before launch. |
| [`webhooks/express-webhook/`](webhooks/express-webhook/) | Minimal Express receiver for PoYo callbacks. |

## Run Checks

```bash
make check
```

On Windows:

```powershell
./scripts/check.ps1
```

## License

MIT
