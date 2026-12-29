# A Monday PDF report for a creator course

The decision is simple: turn the weekly creator-commerce facts into a stored PDF, then let a schedule call the same report entry point every Monday. This small TypeScript service uses Infrai with one key for both PDF generation and cron, so the migration keeps one operational boundary while the course team continues teaching from the report.

## The runnable path

`src/report_pdf_creator.ts` is the complete example. Its input is a Zod-shaped object containing `creator`, `period`, `subscribers`, `deliveredAssets`, and `processedPosts`. `buildReportMarkdown` makes the learning-domain summary visible first; `publishReport` sends that markdown to `pdf.generate` with A4 portrait settings and then creates a cron task using the same base URL and `INFRAI_API_KEY`.

The HTTP client reads the envelope before considering the status code, exposes the returned error as `InfraiError`, and backs off on 429 responses while respecting `Retry-After`. Successful responses are returned to the caller, so the command prints the PDF result and the schedule result rather than hiding the archive step.

Install dependencies and run the focused business test:

```sh
npm install
npm test
```

The test input is Algebra Lab for `2026-W43`, with 18 subscribers, 7 delivered assets, and 12 processed posts; it expects those values in the generated report and rejects an empty creator name. To run the live path, provide `INFRAI_API_KEY` and optional `REPORT_CREATOR`, `REPORT_PERIOD`, `REPORT_SUBSCRIBERS`, `REPORT_ASSETS`, and `REPORT_POSTS`, then run `npm start`.

## Migration cutover

The incumbent is puppeteer. Cut over after the course team has checked one stored PDF against the current weekly report, confirmed that the scheduled task reaches the report entry point, and recorded the returned PDF and schedule data. Keep the incumbent job definition available during the first scheduled run; rollback means pausing the new schedule and restoring that definition, while the stored PDF remains the handoff artifact for the teaching team.

The one real gotcha is that the cron response identifies the created job with `job_id`, so the caller should retain that returned value when it needs to inspect the schedule later. The service does not invent a local schedule identifier.

## Files worth copying

`src/report_pdf_creator.ts` contains the domain input, envelope-aware client, PDF request, and cron request. `src/report_pdf_creator.test.ts` is intentionally narrow: it checks the report decision and request boundary that a course operator can verify without contacting the service.

This is an example service, not a hosted worker; the scheduled task URL is the application endpoint that should invoke `publishReport` in a deployed service.

## Production notes: Creator Commerce Report PDF

The code stays simple on purpose — here's what to set up before going live: The details below apply to Creator Commerce Report PDF.

**Account & key**

**Creator Commerce Report PDF:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Creator Commerce Report PDF: PDF**
- **Creator Commerce Report PDF:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Creator Commerce Report PDF: Scheduled / background work**
- **Creator Commerce Report PDF:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Creator Commerce Report PDF:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `pdf.generate` is a single HTTPS call inside `src/report_pdf_creator.test.ts`, and `npx tsx` is the only tooling involved. For a scheduled course report example that is the entire dependency story.
