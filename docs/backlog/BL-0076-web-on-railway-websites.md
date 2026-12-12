---
id: BL-0076
title: Serve the web app from Railway Websites instead of a Caddy container
status: done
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

**Verdict: go, with accepted trade-offs.** The first pass stopped on question
5. A follow-up found that IaC accepts a Website declared as an ordinary
`service()` (see row 5), so that blocker is gone. Questions 3 and 7 are
accepted regressions (see "Decisions").

The trial ran on a throwaway Website service, `web-static`, in **dev only**. It
was created with `serviceCreate(kind: WEBSITE)` and served at
`web-static-dev.up.railway.app`. Production was not touched.

| # | Question | Answer |
|---|---|---|
| 1 | Workspace build | **Works, no Dockerfile.** Railpack honours service variables `RAILPACK_INSTALL_CMD=pnpm install --frozen-lockfile --filter=pantry --filter=@pantry/web...`, `RAILPACK_BUILD_CMD=pnpm build --filter=@pantry/web...` and `RAILPACK_SPA_OUTPUT_DIR=apps/web/dist`. All four workspace packages built first, and the deployment recorded `website.runtime: static`. |
| 2 | `VITE_CONVEX_URL` | **Works.** The service variable reached the build and was inlined into the bundle. |
| 3 | Missing assets 404 | **Not achievable.** The SPA fallback is auto-detected and global: `/assets/does-not-exist.js` returns `index.html` with a 200. `_redirects` (`/assets/* /404.html 404` before `/* /index.html 200`) had no effect. Turning off SPA detection with `RAILPACK_NO_SPA=1` made Railpack stop treating the output as static, and the build failed. |
| 3a | Cache headers (new) | **The docs are wrong for this layout.** Hashed bundles were served `public, max-age=0, must-revalidate, s-maxage=31536000`, not `immutable`. A `_headers` rule for `/assets/*` fixes the real bundles, but it also stamps `immutable` on the `index.html` that the fallback serves for a *missing* asset. A rollback that re-introduces that hash would then be poisoned in any browser that cached the miss. The choice is between revalidating every bundle (ETag, so it costs a 304) and that edge case. Brotli is served. |
| 4 | Domain | **A new service gets a new domain**, so `SITE_URL` moves at cutover. The API also has `serviceKindUpdate`, which converts an existing service to a Website in place and would keep `web`'s domain. But it redeploys in **every environment at once**, so it can't be tried on dev alone, and "a Website can't be made an ordinary service yet": it is one-way. |
| 5 | Config-as-code | **Works if the Website is declared as an ordinary service.** `railway` 3.22.0 (latest) has no Website kind in `railway/iac`, although the GraphQL API does (`ServiceKind.WEBSITE`). Left undeclared, the Website is planned for deletion ("Delete service web-static"). That fails `railway-iac.yml`, which refuses destructive plans, and would fail `promote.yml`'s topology check on every promotion. Declared as `service("web-static", { source: github(...), build: { builder: "RAILPACK" }, cdn: { enabled: true } })`, `railway config plan --detailed-exit-code` on dev exits 0 with "already up to date". The SDK doesn't see the kind, so it doesn't fight it. **Caveats:** IaC can't *create* a Website. Each environment's service is created once with `serviceCreate(kind: WEBSITE)` and only declared afterwards. Kind drift is invisible to `plan`. |
| 6 | Pinned promotion | **Works once the repo is connected.** `serviceInstanceDeployV2(commitSha: 0d96a7b…)` built that exact commit (`meta.commitHash` matched) as a static release. **Hazard:** on a service with no repo source (one created by `railway up`), the same call returns a deployment id, succeeds, and silently redeploys the last upload, ignoring `commitSha`. `deploy_service` would report success for the wrong code. |
| 7 | Request logs | **None.** `railway logs --http` returned nothing for the Website after repeated requests, while `web`'s request appeared within 20s. Edge tracing exists but was not tried. |

A failed Website build left the previous release serving, which is the
behaviour we want.

### Decisions

- **Question 3: accepted.** A missing `/assets/*` file returns `index.html`
  with a 200, not a 404. A stale tab's lazy chunk fails to load either way;
  only the browser error message differs. Drop that assertion from the smoke
  checks.
- **Question 3a: `_headers` marks `/assets/*` `immutable`.** This matches
  today's Caddy behaviour for every real bundle. The cost is the rollback
  edge case in row 3a, which needs a cached miss for a hash that a later
  rollback brings back.
- **Question 4: a new service plus a `SITE_URL` move.** `serviceKindUpdate`
  can't be staged per environment and can't be undone.
- **Question 6:** `deploy_service` fails if the deployment's `meta.commitHash`
  differs from `$SHA`, so a Website that lost its repo source can't pass a
  promotion with the wrong code.
- **Question 7: accepted.** There are no request logs. Edge tracing is the
  fallback if a routing bug needs diagnosing.

## Progress

- **2026-12-12: steps 1 and 2 are done.** #273 declared `web-static` in
  `.railway/railway.ts` (dev only), added `_headers`, and made
  `wait_for_service` fail a deployment with no recorded commit. Dev was then
  cut over: `SITE_URL_DEV` was set to `https://web-static-dev.up.railway.app`
  and dev Convex re-provisioned (`deploy-convex.yml`, `--preserve-auth-keys`).
  On `web-static` in a browser: sign-up, sign-out and sign-in, a directly
  loaded `/plan` with the session kept, and `/recipes/catalog` rendering
  catalog recipes all work, with no console errors.
- **2026-12-12: domains renamed to say what they serve.** The generated
  `web-static-<env>` names were replaced with `pantry-app-dev` and
  `pantry-app-prod` (`*.up.railway.app`). Dev's `SITE_URL` was moved again and
  verified with sign-in and a `/plan` deep link.
- **2026-12-12: production bootstrap.** The `convex-dashboard`
  `sleepApplication` drift is now declared, so promotions pass their topology
  check. `web-static`'s production instance came from an IaC apply (it's a
  Website, because the kind is per service). Its production `main` trigger was
  deleted, its domain renamed, and its variables set. `promote.yml` deploys
  `web-static` instead of `web`. Step 3 finishes with the `SITE_URL_PROD`
  switch and a promotion.
- **2026-12-12: production cut over (step 3 done).** `SITE_URL_PROD` was set to
  `https://pantry-app-prod.up.railway.app` and `b7ca073` promoted
  ([run 48935824869](https://github.com/michaellyoungg/pantry/actions/runs/48935824869)).
  The topology check passed, Convex was re-provisioned, and `web-static` was
  deployed at exactly that commit as a static release. Checked: deep links
  serve the app, the bundle inlines production Convex, bundles are
  `immutable`, and the logged-out app boots with no console errors. The first
  production build, queued by the bootstrap apply before the variables were
  set, failed (`go: not found`, from the root build) and was never served.
- **2026-12-12: step 4 done, `web` retired.** The `web` service was removed
  from `.railway/railway.ts` and deleted in both environments, along with its
  `*-115d`/`*-2d058` domains. `apps/web/Dockerfile`, `apps/web/Caddyfile`,
  `scripts/smoke-web-image.sh` and `.dockerignore` (used only by that image)
  were deleted too. The declared production domain was corrected to
  `pantry-app-prod`; `plan` doesn't compare domains, so it had never flagged
  the stale `pantry-app`.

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
