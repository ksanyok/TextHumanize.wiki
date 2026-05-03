# Integrations & Pipelines

This page covers how to plug **TextHumanize** into real-world workflows. The library is production-first, unique in focus, and already used in SaaS pipelines (e.g., PromoPilot.link).

## Common integration patterns

### WordPress / CMS
- Stage content (draft)
- Humanize with TextHumanize
- Run checks (length/ban lists/tone constraints)
- Human review
- Publish

### SaaS publishing
- Queue jobs + retries
- Add caching for repeated fragments
- Log input/output for debugging (no sensitive data)

## Safety & quality
- Always keep a review step for critical copy
- Avoid leaking personal data
- Measure output quality over time

## Performance tips
- Batch only when safe
- Use caching
- Add rate limiting
