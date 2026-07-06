# Production Notes

Use these examples from a backend service, not from browser code.

## Required Pattern

1. Keep `POYO_API_KEY` on the server.
2. Submit the generation task.
3. Store `data.task_id` in your database.
4. Poll status while testing.
5. Use `callback_url` webhooks in production.
6. Treat `finished` and `failed` as terminal states.

## Model-Specific Notes

- Use 480p or 720p depending on cost and review needs.
- Generate several short drafts before spending time on editing or higher-cost models.
- Keep generated references free of unauthorized brands, people, or protected characters.

## Reliability

- Retry only when the failure reason is transient.
- Avoid duplicate user charges by storing idempotency state in your own system.
- Copy final files to your own storage when your product needs long-term access.
