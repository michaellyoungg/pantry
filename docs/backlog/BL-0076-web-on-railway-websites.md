---
id: BL-0076
title: Serve the web app from Railway Websites instead of a Caddy container
status: proposed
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

## Dev trial findings (2026-12-12)

**Verdict: stopped. The `web` container stays.** Question 5 has no workable
answer yet, and the Proposal says to stop in that case. Questions 3 and 7 are
also regressions from what the Caddy image does today. Revisit when
`railway/iac` can declare a Website service (see "When to revisit").

The trial ran on a throwaway Website service, `web-static`, in **dev only**. It
was created with `serviceCreate(kind: WEBSITE)` and served at
`web-static-dev.up.railway.app`. Production was not touched. The service was
deliberately not declared in `.railway/railway.ts`, so delete it once the
trial is over (see question 5).

| # | Question | Answer |
|---|---|---|
| 1 | Workspace build | **Works, no Dockerfile.** Railpack honours service variables `RAILPACK_INSTALL_CMD=pnpm install --frozen-lockfile --filter=pantry --filter=@pantry/web...`, `RAILPACK_BUILD_CMD=pnpm build --filter=@pantry/web...` and `RAILPACK_SPA_OUTPUT_DIR=apps/web/dist`. All four workspace packages built first, and the deployment recorded `website.runtime: static`. |
| 2 | `VITE_CONVEX_URL` | **Works.** The service variable reached the build and was inlined into the bundle. |
| 3 | Missing assets 404 | **Not achievable.** The SPA fallback is auto-detected and global: `/assets/does-not-exist.js` returns `index.html` with a 200. `_redirects` (`/assets/* /404.html 404` before `/* /index.html 200`) had no effect. Turning off SPA detection with `RAILPACK_NO_SPA=1` made Railpack stop treating the output as static, and the build failed. |
| 3a | Cache headers (new) | **The docs are wrong for this layout.** Hashed bundles were served `public, max-age=0, must-revalidate, s-maxage=31536000`, not `immutable`. A `_headers` rule for `/assets/*` fixes the real bundles, but it also stamps `immutable` on the `index.html` that the fallback serves for a *missing* asset. A rollback that re-introduces that hash would then be poisoned in any browser that cached the miss. The choice is between revalidating every bundle (ETag, so it costs a 304) and that edge case. Brotli is served. |
| 4 | Domain | **A new service gets a new domain**, so `SITE_URL` moves at cutover. The API also has `serviceKindUpdate`, which converts an existing service to a Website in place and would keep `web`'s domain. But it redeploys in **every environment at once**, so it can't be tried on dev alone, and "a Website can't be made an ordinary service yet": it is one-way. |
| 5 | Config-as-code | **Blocker.** `railway` 3.22.0 (latest) has no Website kind in `railway/iac`, although the GraphQL API does (`ServiceKind.WEBSITE`). An undeclared Website is planned for deletion (`railway config plan` on dev: "1 to destroy: Delete service web-static"). `railway-iac.yml` refuses destructive plans, so the dev IaC run fails while one exists. In production it would fail `promote.yml`'s topology check on every promotion. |
| 6 | Pinned promotion | **Works once the repo is connected.** `serviceInstanceDeployV2(commitSha: 0d96a7b…)` built that exact commit (`meta.commitHash` matched) as a static release. **Hazard:** on a service with no repo source (one created by `railway up`), the same call returns a deployment id, succeeds, and silently redeploys the last upload, ignoring `commitSha`. `deploy_service` would report success for the wrong code. |
| 7 | Request logs | **None.** `railway logs --http` returned nothing for the Website after repeated requests, while `web`'s request appeared within 20s. Edge tracing exists but was not tried. |

A failed Website build left the previous release serving, which is the
behaviour we want.

### When to revisit

When `railway/iac` gains a Website service kind. Watch the `railway` package's
release notes; the API already has it, so the SDK is likely to follow. At that
point questions 1, 2 and 6 are already answered, and the remaining work is:

- decide question 3a (revalidation vs `_headers`),
- accept or replace the request logs (question 7),
- choose between a new service plus a `SITE_URL` move, or an in-place
  `serviceKindUpdate` that converts both environments in one step,
- add a guard to `deploy_service` that fails if the deployment's
  `meta.commitHash` differs from `$SHA`.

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
