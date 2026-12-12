---
id: BL-0076
title: Serve the web app from Railway Websites instead of a Caddy container
status: in-progress
area: infra
effort: M
related_specs: []
created: 2026-12-11
---

## Context

The `web` service is a container: `apps/web/Dockerfile` builds the Vite bundle
and serves it with Caddy (`apps/web/Caddyfile`), behind Railway's edge cache
(`cdn: { enabled: true }` in `.railway/railway.ts`). The container does nothing
a static host can't do. It sets cache headers, falls back to `index.html` for
client routes, and logs requests.

On 2026-12-10 Railway released **Railway Websites**. When a build produces
static output, Railway serves it from Railway CDN without starting a container.
Static sites are free on every plan, with unmetered bandwidth and requests
([launch post](https://blog.railway.com/p/railway-websites),
[docs](https://docs.railway.com/websites)). The defaults already match our
Caddyfile: fingerprinted files under `assets/` get
`public, max-age=31536000, immutable`, and HTML is revalidated
(`max-age=0, must-revalidate`) with the content hash as its ETag.

Moving gets rid of one container per environment, the Caddyfile, the web
Dockerfile and `scripts/smoke-web-image.sh`. It is not a latency win, because
the hashed bundles are already served from the edge.

## Open questions

The docs say "initial release" and don't answer the things this deployment
depends on. Answer each one against a real Website service in **dev** before
changing production.

1. **Workspace build.** Static sites are detected by Railpack, which lets you
   set an output directory. We need `pnpm build --filter=@pantry/web...`, which
   builds `@pantry/core`, `types`, `design-tokens` and `convex` to `dist/`
   first. Can a Website take a build command and a monorepo root? Or does it
   build static output from our Dockerfile? The docs mention that but give no
   details.
2. **`VITE_CONVEX_URL` at build time.** Vite inlines it into the bundle. Find
   out whether service variables reach the Website build.
3. **Missing assets must 404.** The fallback file is global. The smoke script
   asserts that a missing `/assets/*` returns 404 rather than `index.html`. The
   alternative is a `_redirects` rule for each top-level route, which is
   fragile. Decide whether to keep the 404 or drop it, and say why.
4. **The domain changes.** A Website is a different service type, so it gets a
   new `*.up.railway.app` domain. Convex auth checks request origins against
   `SITE_URL` (`vars.SITE_URL_PROD` in `promote.yml`), so the cutover has to
   move that too. Should we add a custom domain first, so the origin stops
   depending on which service type serves it?
5. **Config-as-code.** Can `.railway/railway.ts` (`railway/iac`) declare a
   Website service? `promote.yml` fails if the production topology has drifted
   from the file, so an undeclared service breaks promotion.
6. **Pinned promotion.** `promote.yml` deploys `web` at an exact commit
   (`.github/scripts/railway-deploy.sh`: `deploy_service web` and
   `wait_for_service web`). Confirm that works for a Website service, or replace
   it. Production must still ship a known commit, never "whatever main is".
7. **Request logs.** Caddy's `log` was added to debug the SPA fallback. Check
   whether a Website's requests appear in Railway's logs or HTTP request view.

## Proposal

1. Create a Website service alongside `web` in dev and answer the open
   questions. Write the answers into this item.
2. Switch dev over: declare the Website service in `.railway/railway.ts`, point
   dev's `SITE_URL` at it, and update `docs/railway-deploy.md`.
3. Switch production over through `promote.yml`, including the `SITE_URL`
   change. Smoke-test with the checklist in `docs/railway-deploy.md`. The SPA
   deep-link check is the one most likely to break.
4. Only after production has run on it: delete the `web` service,
   `apps/web/Dockerfile`, `apps/web/Caddyfile` and `scripts/smoke-web-image.sh`,
   and remove `web`'s `cdn` setting from `.railway/railway.ts`.

If question 1, 2, 5 or 6 has no workable answer, stop and record why. In that
case the current container stays.

## Alternatives considered

- **Keep the container.** It works, and the edge cache already serves the
  bundles. The cost is one small always-on container in production plus a
  Dockerfile and a Caddyfile to maintain.
- **Build in CI and upload the output with `railway up --website`.** Questions
  1 and 2 would disappear, because GitHub Actions builds the bundle and the
  environment's `VITE_CONVEX_URL` comes from workflow vars. Dev would then
  deploy from CI instead of a Railway repo trigger. A fallback if Railpack
  can't build the workspace.
