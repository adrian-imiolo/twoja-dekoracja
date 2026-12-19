# Twoja Dekoracja

> **Paused since 2026-12-19.** The site is offline and costs nothing. To bring
> it back, follow [docs/REACTIVATE.md](docs/REACTIVATE.md).

Portfolio and enquiry site for a Szczecin event-decoration business: weddings,
birthdays and christenings. A statically generated Next.js site with the local
SEO setup that brings in enquiries; its sole purpose is generating them.

## Commands

| Command             | What it does                                              |
| ------------------- | --------------------------------------------------------- |
| `npm run dev`       | Development server on http://localhost:3000               |
| `npm run build`     | Production build                                          |
| `npm run start`     | Serve the production build                                |
| `npm run typecheck` | `tsc --noEmit`                                            |
| `npm run lint`      | ESLint                                                    |
| `npm test`          | Vitest: content and validation rules that need no browser |
| `npm run test:e2e`  | Playwright: real browser against a real production build  |

`npm run test:e2e` builds the site itself; run `npx playwright install chromium`
once before the first run.

## Environment

The site is static apart from one route handler, `POST /api/kontakt`, which
sends the inquiry form's contents to the owner through Resend.

| Variable               | Required       | What it is                                                                                     |
| ---------------------- | -------------- | ---------------------------------------------------------------------------------------------- |
| `RESEND_API_KEY`       | In deployments | Resend API key used to send inquiries                                                          |
| `CONTACT_TO_EMAIL`     | In deployments | Where inquiries are delivered                                                                  |
| `CONTACT_FROM_EMAIL`   | No             | Sender address; defaults to Resend's shared `onboarding@resend.dev` until a domain is verified |
| `NEXT_PUBLIC_SITE_URL` | In deployments | Origin used for canonicals and link previews                                                   |

Without `RESEND_API_KEY` and `CONTACT_TO_EMAIL`, the contact form works
locally and in CI but writes the inquiry to the server log instead of sending
it. That lets the end-to-end suite drive the real route handler with no key and
no network.

A form that confirms a send nobody received is the failure the portfolio spec
ranks worst ("Contact submission"), so a missing key is caught twice:

- **A production build refuses to start** without both variables
  (`next.config.ts`). This check costs nothing to fix at deploy time.
- **Any Vercel deployment** that reaches a submission it cannot deliver fails
  it and shows the visitor the phone number. Previews stay buildable without a
  live sending key, so this is the check they get.

## Deployment

Hosted on Vercel. While the project is active, a push to `main` deploys to
production and every pull request gets a preview deployment. While it is
paused, the Git integration is disconnected and nothing deploys.

## Docs

- `docs/superpowers/specs/`: design and implementation specs
- `docs/adr/`: architectural decisions
- `docs/agents/`: conventions for agent-run workflows
- `CLAUDE.md`: repo instructions for Claude Code
