# Reactivating Twoja Dekoracja

The project was paused on 2026-12-19 to bring recurring costs to zero. This is
the runbook to bring it back.

## What state it was left in

| Service                                                | State                                                                                                                                                                                                                                   |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vercel project `twoja-dekoracja` (`adrian-projects95`) | **Kept, empty.** No deployments, GitHub disconnected, no domains. Settings and the three env vars below are still stored.                                                                                                               |
| Resend                                                 | Account kept. Whether the API key survived depends on the pause checklist; check before step 3.                                                                                                                                         |
| `twoja-dekoracja.pl`                                   | Registered at cyber_Folks, paid through 2027-09-11, renewal cancelled: it lapses after that date and anyone can register it. Removed from Vercel. It never resolved: the nameservers point at cyber_Folks, which serves no zone for it. |
| GitHub                                                 | Repo, issues and CI unchanged.                                                                                                                                                                                                          |

There is no database, auth, payment provider, file storage or monitoring, so
there is no data to restore and no webhook to re-register.

## Steps, in order

### 1. Vercel project

If the project still exists (`vercel project ls`), relink and reconnect Git:

```sh
vercel link --project twoja-dekoracja
vercel git connect
```

If it was deleted, import the repo at vercel.com/new (preset: Next.js,
everything else default), then `vercel link`.

Reconnecting Git restores the old behaviour: a push to `main` deploys
production, every PR gets a preview.

### 2. Env vars (Production only)

Check what survived with `vercel env ls`. Add anything missing with
`vercel env add <NAME> production`.

| Name                   | Required | Where the value comes from                                                                                                          |
| ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `RESEND_API_KEY`       | Yes      | resend.com → API Keys → create, "Sending access". Store as a secret.                                                                |
| `CONTACT_TO_EMAIL`     | Yes      | The owner's inbox where inquiries should land. Store as a secret.                                                                   |
| `NEXT_PUBLIC_SITE_URL` | Yes      | The public origin, no trailing slash: `https://twoja-dekoracja.pl` with the domain, otherwise `https://twoja-dekoracja.vercel.app`. |
| `CONTACT_FROM_EMAIL`   | No       | Only once a domain is verified in Resend, e.g. `Twoja Dekoracja <kontakt@twoja-dekoracja.pl>`. Unset = `onboarding@resend.dev`.     |

A production build refuses to start without `RESEND_API_KEY` and
`CONTACT_TO_EMAIL` (`next.config.ts`). A deploy that fails right after this
step is that guard.

### 3. Deploy

```sh
vercel --prod
```

Or push to `main`. The site is live at `https://twoja-dekoracja.vercel.app`.

### 4. Domain (optional)

Skip if the site stays on `*.vercel.app`. If `twoja-dekoracja.pl` lapsed,
register it again first (check availability at dns.pl).

```sh
vercel domains add twoja-dekoracja.pl twoja-dekoracja
vercel domains add www.twoja-dekoracja.pl twoja-dekoracja
```

At the registrar's DNS panel (cyber_Folks), create a zone with:

| Type  | Host  | Value                  |
| ----- | ----- | ---------------------- |
| A     | `@`   | `76.76.21.21`          |
| CNAME | `www` | `cname.vercel-dns.com` |

Alternative: switch the nameservers to `ns1.vercel-dns.com` and
`ns2.vercel-dns.com` and let Vercel manage DNS. Then set
`NEXT_PUBLIC_SITE_URL` to the domain and redeploy.

Optional, for a branded sender: verify the domain in Resend (it gives you its
own SPF, DKIM and MX records to add), then set `CONTACT_FROM_EMAIL`.

### 5. Smoke test

- [ ] `https://twoja-dekoracja.vercel.app` (and the domain, if set) returns 200
      and shows the home page.
- [ ] `/realizacje` and one realizacja page load with images.
- [ ] Send the `/kontakt` form with real data. The inquiry reaches
      `CONTACT_TO_EMAIL` (check spam too), and replying goes to the sender.
      `{"status":"wyslane"}` alone is not proof: the anti-bot guard returns it
      for dropped submissions too. `vercel logs` shows a real send as nothing,
      a drop as `Zgłoszenie odrzucone jako maszynowe`.
- [ ] A page's canonical and `og:image` URLs point at `NEXT_PUBLIC_SITE_URL`,
      not localhost.
- [ ] `/robots.txt` and `/sitemap.xml` use the same origin.
- [ ] Remove the "paused" notice from `README.md`.
