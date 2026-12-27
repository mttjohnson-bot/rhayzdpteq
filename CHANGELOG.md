# Changelog

All notable changes to this project are documented in this file, grouped by the date they were made.

## 2026-12-27

Only what players load can raise a security alert now. The project is in maintenance, so build and test tooling waits for the refresh that comes before new development.

- **Tooling advisories no longer fail Security** — The weekly run had been red since 2026-12-07 over critical `cross-spawn` and `vite` advisories, both build and lint tooling, while the audit of shipped dependencies was clean. The full-tree audit is still listed in the run summary.
- **Any advisory in a shipped dependency now fails Security** — It used to need high severity or above. `three` is the only shipped dependency, so this adds little noise.
- **Dependabot npm version updates are off** — `open-pull-requests-limit` is 0. Fixes for advisories in `three` still come through the weekly Security audit and Audit Fix. GitHub Actions updates stay on monthly, because the deploy and the audits depend on them.
- **Tooling is refreshed when development resumes** — The session-start dependency report is unchanged and still asks for a refresh before development work. `CLAUDE.md` now records that tooling is left alone until then.

## 2026-11-10

Turn the Security check green again and stop the Audit Fix workflow raising a weekly false alarm. Later the same day, the dependency checks were rescoped so that only what ships to browsers can turn CI red, Dependabot moved to a monthly schedule, and each session now reports when the tooling is due for a refresh.

- **Security fails only on shipped dependencies, or a critical advisory in tooling** — Only `three` is bundled into the site. `npm audit --omit=dev --audit-level=high` now gates it. The rest of `package.json` is build, test and lint tooling, which never reaches a browser, and it fails the check only on a critical advisory. Lower severities are listed in the run summary. Every red Security run so far, including today's `undici` one, was tooling only: `npm audit --omit=dev` was clean throughout. Checked against today's lockfiles: `main` from before #237 failed the old gate and passes both new ones, and current `main` passes both.
- **Audit Fix acts only on advisories in shipped dependencies** — It now compares `npm audit --omit=dev` before and after the fix. Run against the pre-#237 lockfile, it reports nothing to fix, where it had opened issue #235 and gone red over `undici`. When it does find a fix, it still includes whatever tooling fixes `npm audit fix` made in range.
- **Dependabot version updates are monthly** — Both npm and GitHub Actions moved from weekly. Weekly tooling bumps changed nothing players load, yet each one cost a review and a redeploy. The schedule belongs to the whole npm entry, so `three` is monthly too. An advisory in `three` still shows up within a week through the scheduled Security run and Audit Fix. When development resumes after a quiet period, refresh the tooling as part of that work. `main`'s scheduled `npm audit` has been red since 2026-10-26 on a high-severity `undici` advisory, and that one advisory also failed Security on every open Dependabot PR. The three pending Dependabot PRs (#232, #234, #236) are applied here as one change, because each conflicts with the next in `package.json` and the lockfile. Everything affected is dev and test tooling except `three`. After the merge, Dependabot's rebuilt #232 (vitest 5.1.0) was merged too.
- **Sessions now say when the dependencies need a refresh** — The SessionStart hook runs the new `.claude/hooks/dependency-report.sh`. It audits the full tree from the lockfile, installs nothing, and checks when `package-lock.json` last changed. If there is any high or critical advisory, or the lockfile has not changed in 45 days, it tells the agent to refresh the dependencies before any development work. The report runs on every session and never blocks one. A failed audit gets a "run it yourself" note rather than a false alarm. `CLAUDE.md` gains a "Dependency refresh before development" procedure: its own PR, merged first, folding in any open Dependabot PRs. The session startup checklist now points to the report.

- **Fixed the high-severity `undici` advisory: 8.11.2 → 8.12.4** — It covers eight advisories, four of them high (TLS certificate validation bypass, cross-origin redirect cache poisoning, and two denial-of-service bugs). `undici` comes in only through `jsdom`, the unit-test DOM, so nothing that ships to players was exposed. Moving `jsdom` to 30.1.3 picks up the fixed release. `npm audit --audit-level=high` now passes.
- **Applied Dependabot #236: `three` and `@types/three` 0.186 → 0.187.0** — The only production dependency. #236 was green on every Quality check, including E2E and visual regression. It failed only `npm audit`, which was the `undici` advisory on `main`.
- **Applied Dependabot #232: `vitest` and `@vitest/coverage-v8` 5.0.3 → 5.0.4 together** — The exact-peer pair stays in lockstep.
- **Applied Dependabot #234: six dev-tool patch bumps** — `@playwright/test` 1.64.1, `eslint` 10.13.0, `jsdom` 30.1.3, `prettier` 3.9.10, `typescript-eslint` 8.72.0, `vite` 8.3.4. Versions are pinned to exactly what Dependabot offered, so the change matches what CI had already tested on those PRs. A plain re-resolve would have gone further (`vitest` 5.1.0, `@playwright/test` 1.65.0, `vite` 8.3.7, `typescript-eslint` 8.72.2), and those releases had not been through CI here yet. Only `vite` 8.3.7 and `typescript-eslint` 8.72.2 (published 2026-11-09) were still inside Dependabot's 3-day cooldown. An earlier version of this entry wrongly said `vitest` 5.1.0 and Playwright 1.65.0 were too.
- **Merged Dependabot #232: `vitest` and `@vitest/coverage-v8` 5.0.4 → 5.1.0 together** — Dependabot rebuilt #232 against the new `main` and offered 5.1.0. It was green on all nine checks, including E2E and visual regression. Dependabot closed #236 as up to date and replaced #234 with #238, which carries the next round of dev-tool bumps.
- **Audit Fix now proposes a fix only when an advisory actually goes away** — When an advisory has no fix within the existing semver ranges, `npm audit fix` still moves every package on its path to the newest in-range release. A moderate `minimatch` advisory sits under `eslint` 10 and can only be fixed by going back to `eslint` 9. Because of it, every `eslint` or `typescript-eslint` patch release looked like a fix: the workflow pushed a branch, updated issue #235, and went red, with the same 10 advisories before and after. The workflow now captures `npm audit --json` before and after the fix. New `scripts/audit-resolved-advisories.mjs` lists the advisories that disappeared, and only a non-empty list counts. Resolved advisories are listed in the PR or issue body. An audit report that failed to generate stops the run rather than making every advisory look resolved.
- **The remaining moderate `minimatch` advisory is accepted for now** — GHSA-g3hv-75wg-m249 needs `minimatch` 11, which `eslint` 10 does not allow. It is dev-only lint tooling, and Security gates at `high`.

## 2026-10-10

Clear two new `npm audit` advisories that turned the Security check red on `main` and on every open Dependabot PR (#220, #225, #227). Both are in build and test tooling only; nothing that ships to players was affected. With main green again, the rebased Dependabot PRs for `three` and vitest were merged, and the Audit Fix workflow's weekly false positive is fixed.

- **Merged Dependabot #220, bumping `three` 0.186.0 → 0.186.1** — The only production dependency. All checks green after the rebase, including E2E and visual regression.
- **Merged Dependabot #225, bumping `vitest` and `@vitest/coverage-v8` to 5.0.3 together** — The rebase picked up 5.0.3 rather than the 5.0.2 the PR first offered. The exact-peer pair stayed in lockstep.
- **Dependabot closed #227 (seven dev-tool bumps) on rebase** — It reported the dependencies as "updatable in another way". It immediately reopened them as #229, adding `@playwright/test` 1.63.0 → 1.64.0 and `vite` 8.3.3.
- **Fixed the Audit Fix workflow's weekly false positive** — It decided whether `npm audit fix` had changed anything with `git diff`. Node 22's bundled npm 10 strips the `libc` fields that npm 11 writes into the lockfile, so every run saw a diff, pushed a branch, reopened issue #224 with an empty "Packages changed" table, and went red. The workflow now runs the fix with npm 11 and decides by comparing package versions (new `scripts/lockfile-version-diff.mjs`). Metadata-only churn is ignored. Checked against both cases: npm 10 on today's `main` (18-line diff, no version change) is now a no-op, and the pre-#228 lockfile still yields the two real bumps.
- **Audit Fix closes its own stale issue** — A run that finds nothing to fix now closes any open "Automated npm audit fix is waiting for a pull request" issue with a link to the run, so an open issue always means outstanding work.
- **`CLAUDE.md`: agents hand `@dependabot` commands to the user** — The GitHub MCP tools rewrite `@dependabot rebase` so Dependabot ignores it, as happened on all three PRs here. The guidance also now says to regenerate lockfiles with npm 11 to avoid `libc` churn.
- **Bumped `brace-expansion` 5.0.9 → 5.0.12** — Fixes three denial-of-service advisories (GHSA-q2hr-2g5m-vwhr, GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p). It reaches the project only through `eslint` → `minimatch`, and eslint only expands glob patterns from this repo's own config, so it was not exploitable here.
- **Bumped `source-map-js` 1.2.1 → 1.2.2** — Fixes an event-loop denial of service from crafted source maps (GHSA-68fv-2mgg-jv7q). It is pulled in by `vite` (via `postcss`), `jsdom` and `@vitest/coverage-v8`, all of which are dev-only.
- **Lockfile-only change** — `npm audit fix` without `--force`, run with npm 11 so the lockfile keeps its `libc` metadata. `package.json` is untouched, and `npm audit --omit=dev` was already clean before the fix.

## 2026-09-27

Review and merge Dependabot #218, and audit how Dependabot is sorting updates into groups. The PR itself is sound. The run that produced it shows the `vitest` group added on 2026-09-21 was never holding both packages, so that is fixed here. Separately, the agent guidance in `CLAUDE.md` is brought up to date with what web sessions can now do, and a SessionStart hook now prepares each web session automatically.

- **Merged Dependabot #218, bumping `eslint` 10.10.0 → 10.11.0 and `typescript-eslint` 8.70.0 → 8.70.1** — Both are dev-only lint tooling, and nothing in them ships to players. The eslint minor adds a few rule refinements (`no-unsafe-finally` now reports labeled `continue`, `new-cap` only exempts real globals), and none of them fire on this codebase. The typescript-eslint patch is fixes only. All nine CI checks are green. Verified locally on the PR head from a clean `npm ci`: lint at `--max-warnings 0`, Prettier, `tsc --noEmit`, 496 unit tests, a production build, and `npm audit` at zero. Merged unchanged.
- **Fixed the `vitest` Dependabot group, which was only ever holding `vitest`** — Dependabot does not assign a dependency to the first matching group, as the config comments assumed. It runs a "specificity" check, and the run that produced #218 logged `Skipping @vitest/coverage-v8 for group 'vitest' - belongs to more specific group 'dev-dependencies'`. That split the exact-peer pair the group exists to keep together. For patches it would mean two PRs racing the same change. On the next major, `vitest` would land in its group while `@vitest/coverage-v8` arrived as its own PR, and neither could install: a repeat of #211/#212. `dev-dependencies` now excludes `vitest` and `@vitest/*` by name, the same fix `@types/three` got on 2026-09-10, which the same log confirms is working. vitest 5.0.2 was published on 2026-09-25, so the next weekly run would have been the first to hit this.
- **Corrected the `dependabot.yml` comments that said group order decides membership** — The `three` and `vitest` comments said "this group must come first", which is not how Dependabot works. They now point to a single explanation, which quotes the log and notes that any new lockstep group needs a matching `exclude-patterns` entry.
- **Documented Dependabot's default 3-day release cooldown** — Nothing in `dependabot.yml` sets a cooldown, but the updater applies one anyway (`--min-release-age=3`). That is why `three` 0.186.1 and `vite` 8.3.1, both published hours before the 2026-09-24 run, were skipped. They will be offered next week. A comment now records this so a skipped release is not mistaken for a fault.
- **Refreshed the TypeScript 7 ignore rationale** — typescript-eslint 8.70.1 still declares `typescript ">=4.8.4 <6.1.0"`, so the `7.x` ignore is still needed. The comment now cites the current version instead of 8.65.0.
- **Agents now open PRs themselves, and merge when asked** — `CLAUDE.md` said web sessions could not create PRs because `gh` is not installed, so agents had to hand over a PR body to paste. The GitHub MCP tools now cover opening, reading, and merging PRs, reading CI logs, triggering workflows, and watching a PR for CI results and reviews. The "Session Completion" section now has agents open the PR and report the link. They merge only on request, using merge commits to match the repo's history rather than the squash auto-merge the old text described.
- **E2E tests are runnable in web sessions** — The guidance said no browser was available. Chromium is pre-installed at `/opt/pw-browsers`, but Playwright 1.63 looks for a newer build and fails with `Executable doesn't exist`. Setting `PLAYWRIGHT_CHROMIUM_PATH=/opt/pw-browsers/chromium`, which `playwright.config.ts` already honours, fixes it: all 21 functional tests pass. Visual baselines are still CI-only.
- **Added a Dependabot section to `CLAUDE.md`** — It captures the lessons from the last three sessions: read the updater log in Actions, groups resolve by specificity rather than order, recent releases are held back for 3 days, and never hand-merge a lockfile.
- **Filled in the CI/CD section** — It still said "to be configured once the project is scaffolded". It now lists all six workflows, including that docs-only PRs get no Quality or Security checks and that a red Audit Fix run is its intended signal. Also removed the leftover "once scaffolded" notes.
- **Marked the 2026-03-14 session-planning plan as partly superseded** — Its `gh` and E2E constraints no longer hold. The plan points to `CLAUDE.md` as the current source of truth.
- **Web sessions now set themselves up** — A new SessionStart hook (`.claude/hooks/session-start.sh`, registered in `.claude/settings.json`) runs `npm ci` and exports `PLAYWRIGHT_CHROMIUM_PATH` for the session, so lint, type check, unit tests, build, and E2E work without manual steps. It skips the install when `node_modules` is already current: about 4 s on a cold start and near-instant on resume. It does nothing outside Claude Code on the web.
- **The hook uses `npm ci`, not `npm install`, on purpose** — The container's npm 10.9.7 rewrites the npm 11 lockfile on `npm install`, stripping 18 lines of `libc` metadata. Every session would have started with `package-lock.json` modified. `npm ci` never writes the lockfile. `CLAUDE.md` now says to use `npm ci` unless deliberately changing dependencies.

## 2026-09-21

Resolve the four open Dependabot PRs. Two were already mergeable; the other two were the two halves of a single major bump that could never pass CI apart, so the pair is applied here as one change and the grouping rule that split them is corrected.

- **Bumped `vitest` and `@vitest/coverage-v8` together, 4.1.11 → 5.0.1** — This is the change Dependabot #211 and #212 were each trying to make one half of. `@vitest/coverage-v8` declares an *exact* peer on the runner (`peerDependencies.vitest "5.0.0"`), not a range, so bumping either package alone leaves `npm ci` unable to resolve the tree. Both PRs failed at the install step with `ERESOLVE` before a single check ran, which is why Lint & Format, Type Check, and npm audit all went red on each while the downstream jobs reported `skipped`. Neither PR was fixable on its own terms and no number of re-runs would have changed that. Applied as one commit, the install resolves cleanly and both packages land on 5.0.1 — a patch ahead of the 5.0.0 the PRs pinned, since the new `^5.0.0` range admits it.
- **Verified the major against the full gate suite, not just the install** — `npm ci` from a clean tree, lint, Prettier, `tsc --noEmit`, a production build, all 496 unit tests, and `npm run test:coverage` to exercise the coverage reporter itself, which is the package doing the breaking change. No source or config file needed editing; vitest 5 is a drop-in for this project's usage. `npm audit` reports zero vulnerabilities.
- **The vitest 5 tree is 13 packages smaller** — 2 added, 15 removed. `@vitest/expect`, `runner`, `snapshot`, `utils`, and `pretty-format` are no longer separate installs, and the coverage reporter now vendors its istanbul dependencies under `@vitest/istanbul-lib-coverage` and `@vitest/istanbul-lib-report` instead of pulling the upstream `istanbul-*` chain plus `make-dir`, `html-escaper`, and `supports-color`.
- **Added a `vitest` group to `.github/dependabot.yml` so the pair can never split again** — Modelled on the existing `three` group and placed directly after it, above the dev/production groups that would otherwise claim these packages first. Unlike `dev-dependencies`, it sets no `update-types` filter, so it claims majors too. The file's closing note that majors stay ungrouped is what produced #211 and #212 in the first place; it now records the exception for exact-peer pairs, where splitting a bump yields two unmergeable PRs rather than two independently reviewable ones.
- **Merged Dependabot #214, bumping `three` 0.185.1 → 0.186.0 with `@types/three` alongside it** — Both packages moved in the one PR, which confirms the `three` group and the `exclude-patterns` fix from 2026-09-10 are working as intended. All nine checks were green. The `three` bundle chunk grows 153.12 kB → 155.36 kB gzipped, unremarkable against the 5 MB budget.
- **Asked Dependabot to rebase #215, which #214 pushed into conflict** — The grouped dev-dependency PR (`@gltf-transform/core` 4.4.2 → 4.5.0, `@playwright/test` 1.62.1 → 1.63.0, `eslint` 10.9.1 → 10.10.0, `lint-staged` 17.4.1 → 17.5.1, `typescript-eslint` 8.69.0 → 8.70.0, `vite` 8.2.2 → 8.3.0) was green on all nine checks, but `@types/three` sits between `@playwright/test` and `@vitest/coverage-v8` in `devDependencies`, so #214 collided with both of its neighbouring edits. Confirmed by test-merging it locally against the new `main` rather than waiting on GitHub'"'"'s mergeability computation, which still reported `unknown`. Left to `@dependabot rebase` so the lockfile is regenerated by the tooling against the new base instead of being hand-stitched from both sides.

## 2026-09-10

Audit the repository's red checks and the open Dependabot PRs. The Audit Fix workflow's weekly failure is its intended signal, not a regression; the real finding is five moderate advisories sitting on `main` below the audit gate's threshold, cleared by the two changes already waiting.

- **Stopped `@types/three` from being claimed by two Dependabot groups at once** — The `dev-dependencies` group now carries an explicit `exclude-patterns` entry for it. The `three` group is declared first and should have claimed the package on ordering alone, but it did not: #201 bumps `@types/three` 0.185.1 → 0.185.4 on its own in the `three` group, and #207 bumps the same package to the same version again inside the `dev-dependencies` group. Two open PRs were racing to make one change. The exclusion keeps `three` and its type definitions moving together in a single PR, which is the reason the `three` group exists.
- **Identified five moderate advisories on `main` that the Security workflow does not catch** — `npm audit --audit-level=high` reports zero and passes, but plain `npm audit` reports five moderate issues: a path traversal in `@vitest/mocker` affecting `vitest` and `@vitest/coverage-v8` (GHSA-82fw-gwwq-j7x9, four of the five), and an infinite loop in `fflate` on malformed ZIP64 archives (GHSA-px8p-9vwx-vf98). Both are dev-tree only.
- **Confirmed the two pending changes clear all five between them** — Dependabot PR #207 moves the `vitest` family 4.1.10 → 4.1.11, which is the fixed version for the vitest advisory; the `chore/npm-audit-fix` branch moves `fflate` 0.8.2 → 0.8.3. Neither covers the other, so both are needed to reach zero.

## 2026-08-17

Clear the two high-severity advisories failing the Security workflow's npm audit gate, unblock and merge the open Dependabot PRs, and make the Audit Fix workflow fail visibly when it cannot open its own pull request.

- **The Audit Fix workflow now fails when it falls back to opening an issue** — Previously it reported `success` on that path, which made a run needing human action indistinguishable from a run where nothing needed doing. That ambiguity is why three consecutive weekly runs (Aug 3, 10, and 17) correctly detected and pushed a fix that nobody acted on. The job now writes a run summary explaining the situation and then calls `core.setFailed`, so the run goes red in the Actions list and triggers GitHub's scheduled-workflow failure notification. The tracking issue is still created or updated first, so nothing is lost. The behaviour unwinds itself: if Actions is later permitted to open pull requests, the fallback never runs and the job stays green — and if that permission is revoked again, the signal comes back automatically.
- **Merged the two blocked Dependabot PRs** — `@playwright/test` 1.62.0 → 1.62.1, `eslint` 10.8.0 → 10.8.1, `jsdom` 30.0.0 → 30.0.1, `lint-staged` 17.2.0 → 17.3.0, `typescript-eslint` 8.65.0 → 8.67.0, and `vite` 8.1.5 → 8.2.1 (#202). Verified as a combined tree alongside the audit fix before merging, not just individually: lint, format, type check, 496 unit tests, and a production build. The `three` chunk is 153 kB gzipped, unchanged against the 5 MB budget.
- **Updated `brace-expansion` from 5.0.8 to 5.0.9** — Transitive dev dependency via `eslint` → `minimatch`. Fixes a high-severity denial of service through unbounded intermediate arrays, which bypasses the mitigation added for CVE-2026-14257 (GHSA-rgw5-rvv9-x895).
- **Updated `nanoid` from 3.3.16 to 3.3.18** — Transitive dev dependency via `vite` → `postcss`. Fixes a high-severity issue where custom generators loop indefinitely when `size` is zero (GHSA-2v37-7h3g-55p8).
- **Unblocked the `npm audit` gate that was failing every open Dependabot PR** — Both advisories were present on `main`, so the Security workflow's `npm audit --audit-level=high` step failed on every pull request regardless of its contents. Neither vulnerability was introduced by the Dependabot updates, and neither could be fixed by them: Dependabot version updates only move direct dependencies, and both packages sit two levels down. `npm audit` now reports zero vulnerabilities.
- **Applied the fix as a targeted lockfile edit rather than `npm audit fix`** — Both replacements satisfy the existing semver ranges (`^5.0.5` and `^3.3.16`), so only the `version`, `resolved`, and `integrity` fields changed — six lines total. Running `npm audit fix` instead produces a 30-line diff, because it also strips the `libc` metadata from eleven optional platform packages. That churn is not a local-environment artifact as previously recorded: the scheduled Audit Fix workflow's own branch is byte-identical to the local result, so `npm audit fix` drops those fields wherever it runs. Verified with a clean `npm ci`, which revalidates every integrity hash.

## 2026-07-27

Clear the npm audit vulnerabilities failing the weekly Security workflow and blocking the open Dependabot PRs, group Dependabot updates to cut PR churn, automate the recurring audit cleanup, and merge the unblocked dependency updates.

- **Bumped `three` from 0.184.0 to 0.185.1 and `@types/three` from 0.184.1 to 0.185.1 (#195)** — Grouped update, so the library and its type definitions moved together. The rendering-sensitive gates all stayed green: type check, 496 unit tests, functional E2E, and visual regression. The `three` bundle chunk is 153 kB gzipped, comfortably inside the 5 MB budget.
- **Bumped `jsdom` from 29.1.1 to 30.0.0 (#196)** — Major version, dev-only (the unit-test DOM environment; nothing ships to players). The sole breaking change is a raised Node floor of `^22.22.2 || ^24.15.0 || >=26.0.0`. CI runs `node-version: 22`, which resolves to the latest 22.x and satisfies it. Also pulls `undici` 7.28.0 → 8.9.0 and `whatwg-url` 16 → 17 transitively, and adds `CSS.escape()`/`CSS.supports()` plus `getComputedStyle()` pixel conversion.
- **Merged the first grouped Dependabot PR (#191), covering 9 dev-dependency updates** — `eslint` 10.4.0 → 10.8.0, `typescript-eslint` 8.59.1 → 8.65.0, `prettier` 3.8.3 → 3.9.6, `vite` 8.0.14 → 8.1.5, `@playwright/test` 1.60.0 → 1.62.0, `@gltf-transform/core` 4.3.0 → 4.4.2, `lint-staged` 17.0.8 → 17.2.0, and `@vitest/coverage-v8` 4.1.9 → 4.1.10. The new grouping rule collapsed what would previously have been five separate PRs into one.
- **Reformatted `src/game/Player.ts` for Prettier 3.9** — Prettier 3.9 changed how union types are broken in property declarations, which made `npm run format:check` fail and would have taken the blocking Lint & Format CI job with it. Cosmetic only; no behaviour change.
- **Bumped `actions/setup-node` from 6 to 7 (#189) and `actions/cache` from 5 to 6 (#183)** — Both majors are ESM migrations with no input or output changes. All workflows now use `setup-node@v7` and `cache@v6` consistently.
- **Held back `typescript` 6.0.3 → 7.0.2 (#192) and added a Dependabot ignore rule for the 7.x line** — Blocked upstream: `typescript-eslint` (including 8.65.0) declares a peer range of `>=4.8.4 <6.1.0`, so TypeScript 7 fails `npm ci` with `ERESOLVE`. The ignore is scoped to `7.x` in `.github/dependabot.yml` rather than applied via a `@dependabot` comment, so it lives in version control where it can be seen and removed, instead of in Dependabot's hidden per-repository state. TypeScript 6.x minor and patch updates still come through, and TypeScript 8 will be offered when it lands. Remove the entry once `typescript-eslint` widens its peer range.
- **Updated `postcss` from 8.5.15 to 8.5.23** — Transitive dependency via `vite`. Fixes a high-severity path traversal in previous source map auto-loading, where a crafted `sourceMappingURL` leads to arbitrary `.map` file disclosure (GHSA-r28c-9q8g-f849).
- **Updated `brace-expansion` from 5.0.6 to 5.0.8** — Transitive dependency. Fixes two high-severity denial-of-service issues: exponential-time expansion of consecutive non-expanding `{}` groups (GHSA-3jxr-9vmj-r5cp) and unbounded expansion length causing an out-of-memory process crash (GHSA-mh99-v99m-4gvg).
- **Updated `nanoid` from 3.3.12 to 3.3.16** — Transitive dependency pulled forward alongside the `postcss` update. No advisory; version bump only.
- **Renamed the Security workflow's audit step to "Audit dependencies"** — The step was labelled "Audit production dependencies", but `npm audit --audit-level=high` covers dev dependencies too. Every vulnerability it has flagged to date has come from the dev toolchain, so the old name misdescribed what the gate actually enforces. Behaviour is unchanged — the gate still audits the full dependency tree.
- **Hardened the Audit Fix workflow against blocked pull-request creation** — The repository has "Allow GitHub Actions to create and approve pull requests" disabled, which no workflow `permissions:` block can override, so `pulls.create` returns 403. The workflow now catches that specific refusal and opens (or refreshes) a single tracking issue instead, carrying the same version table, audit state, and quality-gate results plus a one-click compare link. The fix branch is pushed either way, so the verified change is never lost. Any other API error still fails the run loudly.
- **Added a scheduled "Audit Fix" workflow (`.github/workflows/audit-fix.yml`)** — Runs `npm audit fix` every Monday at 06:00 UTC, two hours before the Security workflow's weekly audit, and can also be triggered manually. If the lockfile changes, it verifies the result against lint, format, type check, build, and unit tests, then opens a PR on the `chore/npm-audit-fix` branch — or refreshes that PR in place if one is already open. The PR body lists every package version that moved and reports anything `npm audit fix` could not resolve within the existing semver ranges. `--force` is never used, so no major version bumps are proposed unattended. This closes the loop on the transitive dev dependencies that Dependabot version updates never touch.
- **Grouped Dependabot updates in `.github/dependabot.yml`** — Minor and patch bumps now arrive as one PR per group (`dev-dependencies`, `production-dependencies`, `github-actions`) instead of one PR per package. The five currently-open npm bumps would have landed as a single PR. `three` and `@types/three` get a dedicated group so the library and its type definitions always move together, and major bumps stay ungrouped so each one keeps its own PR, CI run, and revert path. Also added an `open-pull-requests-limit` of 5 for npm.

## 2026-06-24

Merge safe Dependabot updates and clear npm audit security vulnerabilities blocking the remaining dependency PRs.

- **Merged Dependabot updates `@playwright/test` 1.59.1 → 1.60.0 (#176), `vite` 8.0.13 → 8.0.14 (#177), and `eslint` 10.2.1 → 10.4.0 (#178)** — Low-risk minor/patch dev-dependency bumps with all CI checks green.
- **Updated `vite` from 8.0.14 to 8.1.0** — Fixes two high-severity vulnerabilities: `server.fs.deny` bypass on Windows alternate paths (GHSA-fx2h-pf6j-xcff) and launch-editor NTLMv2 hash disclosure via UNC path handling on Windows (GHSA-v6wh-96g9-6wx3). Caret range unchanged; lockfile updated.
- **Updated `undici` from 7.25.0 to 7.28.0** — Transitive dependency via `jsdom`. Fixes multiple high-severity issues including TLS certificate validation bypass in SOCKS5 ProxyAgent (GHSA-vmh5-mc38-953g), shared-cache information disclosure (GHSA-pr7r-676h-xcf6), Set-Cookie header injection (GHSA-p88m-4jfj-68fv), and WebSocket denial of service (GHSA-vxpw-j846-p89q).
- **Updated `brace-expansion` from 5.0.5 to 5.0.6** — Transitive dependency. Fixes a moderate-severity ReDoS where a large numeric range defeats the documented `max` DoS protection (GHSA-jxxr-4gwj-5jf2).

## 2026-05-20

Consolidate open Dependabot dependency updates into a single batch.

- **Bumped `three` from 0.183.2 to 0.184.0 and `@types/three` from 0.183.1 to 0.184.1** — Grouped update (must move together) from Dependabot PR #174.
- **Bumped `jsdom` from 29.0.2 to 29.1.1** — `getComputedStyle()` optimizations and CSS fixes (`border-radius` serialization, `background-origin`/`background-clip`, ratio CSS unit, style cache invalidation). From Dependabot PR #173.
- **Bumped `vite` from 8.0.8 to 8.0.13** — Rolldown rc.17, HMR client logger fixes, CSS minification warning improvements, and additional optimizer/dev-server bug fixes. Caret range unchanged; lockfile updated. From Dependabot PR #172.
- **Bumped `typescript-eslint` from 8.59.0 to 8.59.4** — Patch fixes to `no-unnecessary-type-assertion`, `no-unnecessary-type-arguments`, and `no-unnecessary-condition` rules. From Dependabot PR #171.
- **Bumped `typescript` from 6.0.2 to 6.0.3** — Hardened ATA package name filtering and marked class property initializers as containers. From Dependabot PR #170.

## 2026-04-17

Fix npm audit security vulnerabilities blocking dependabot PRs.

- **Updated vite from 8.0.3 to 8.0.8** — Fixes three high-severity vulnerabilities: path traversal in optimized deps `.map` handling (GHSA-4w7w-66w2-5vf9), `server.fs.deny` bypass with queries (GHSA-v2wj-q39q-566r), and arbitrary file read via dev server WebSocket (GHSA-p9ff-h696-f583).
- **Updated brace-expansion from 5.0.4 to 5.0.5** — Fixes a moderate-severity issue where zero-step sequences cause process hang and memory exhaustion (GHSA-f886-m6hf-6m8v).

## 2026-04-04

Add visual regression tests for menu tabs and Asset Library; fix snapshot update workflow and TypeScript 6.0.2 compatibility.

- **Added visual regression screenshots for all menu tabs** — New test file captures screenshots of the Inventory, Skills, Controls, and Settings tabs when opened from the hub. These run in the non-blocking visual regression CI job alongside the existing title-screen and hub-hud snapshots.
- **Added visual regression screenshot for the Asset Library** — Captures the HUD overlay when the player enters the Asset Library through the east door, matching the existing hub-hud screenshot approach.

- **Fixed visual snapshot update workflow not overwriting existing baselines** — The `--update-snapshots` flag in Playwright 1.47+ defaults to `missing` mode, which only creates snapshots that don't exist yet but skips existing ones. Changed to `--update-snapshots=all` so the "Update Visual Snapshots" workflow actually regenerates all baselines from the current code.
- **Added "Force rebuild" checkbox to Update Visual Snapshots workflow** — When checked, deletes existing snapshots before regenerating and always commits the result, even if the images appear binary-identical. Useful when you want to guarantee fresh baselines.

- **Removed deprecated `baseUrl` from tsconfig.json** — TypeScript 6.0 deprecates the `baseUrl` compiler option (TS5101). Removed it and updated `paths` entries to use relative paths (`"./src/*"` instead of `"src/*"`), which is supported since TypeScript 4.1. This unblocks the dependabot PR (#150) that bumps TypeScript from 5.9.3 to 6.0.2.

## 2026-03-26

Fix npm audit security vulnerabilities.

- **Updated picomatch from 4.0.3 to 4.0.4** — Fixes a high-severity ReDoS vulnerability via extglob quantifiers (GHSA-c2c7-rcm5-vvqj) and a method injection issue in POSIX character classes (GHSA-3v7f-55p6-f55p).
- **Updated yaml from 2.8.2 to 2.8.3** — Fixes a moderate-severity stack overflow via deeply nested YAML collections (GHSA-48c2-rrv3-qjmp).

## 2026-03-24

Add bug handling workflow guidance to CLAUDE.md.

- **Added bug reproduction workflow to CLAUDE.md** — New "Bug Handling Workflow" section establishes a three-phase process: understand the bug through clarifying questions, write a failing test that reproduces it before touching source code, then fix and prove the fix with a passing test. This prevents premature fixes, misunderstood bugs, and regressions from slipping back in.

## 2026-03-20

Fix boss floating bug on floors 2 and 3; upgrade Vite 7 to 8 (Rolldown).

- **Upgraded Vite from 7.3.1 to 8.0.1** — Vite 8 replaces Rollup with Rolldown, a Rust-based bundler delivering significantly faster production builds. Migrated `manualChunks` (removed in Vite 8) to Rolldown's `codeSplitting` option, and moved multi-page `input` config from `rollupOptions` to `rolldownOptions`. Build output and chunk splitting behavior are preserved.

- **Fixed bosses floating upward after slam attack** — Bosses on floors 2 and 3 would rise into the air and never come back down, floating progressively higher with each slam. The `abilityTimer` (0.5s) expired at the same moment the rise phase ended, preventing the fall phase from ever executing. The slam ability now keeps itself alive until the boss's Y position returns to ground level, ensuring the full rise-and-fall animation always completes regardless of frame timing.

## 2026-03-18

Optimize GLB occlusion system: build-time silhouette generation, layer-based raycasting, fix false positives; fix GitHub Pages deploy cache; fix diagnostics overlay positioning.

- **Fixed diagnostics overlay hidden behind menu button** — The diagnostics panel (FPS/draw calls) was positioned at the same top-right location as the hamburger menu button, causing it to be covered. Moved the diagnostics overlay below the menu button so both are visible simultaneously.

- **Fixed GitHub Pages deploy failure (stale GLB cache)** — The deploy workflow's GLB cache key was based only on `.vox` file hashes, so changes to the conversion script (e.g., adding silhouette generation) didn't invalidate the cache. This caused the "Verify .glb assets exist" step to fail because cached files didn't include the new `-silhouette.glb` outputs. The cache key now includes `scripts/convert-models.mjs` so pipeline changes trigger reconversion. Also fixed in the `convert-models.yml` workflow.

- **Build-time silhouette generation** — The asset pipeline (`convert-models.mjs`) now generates a `{name}-silhouette.glb` alongside each character model. These contain the same geometry scaled 1.15× outward from center, with no colors or normals. At runtime, silhouettes are loaded like any other `.glb` (fast, cached) and the occlusion material is applied. This replaces the previous approach of cloning and merging all mesh geometries at spawn time, which caused multi-second loading stalls.

- **Layer-based occlusion raycasting** — Wall and structure meshes are tagged with `WALL_LAYER` (Three.js layer 1). The occlusion raycaster tests only this layer, scoped to the active scene group. This replaces the previous approach of raycasting against the entire scene graph every 5 frames, which caused continuous stuttering. Check interval increased to 15 frames.

- **Fixed false-positive occlusion on enemies** — Enemies were showing occlusion silhouettes in open areas because floor tiles and other enemies' opaque meshes triggered the raycaster. Layer-based filtering ensures only wall geometry counts as an occluder.

- **Asset verification updated** — `verify-assets.mjs` now checks that both `.glb` and `-silhouette.glb` files exist for every `.vox` source, preventing silent 404s for silhouette assets in production.

- **Graceful fallback** — If a silhouette `.glb` fails to load, the system falls back to a bounding-box silhouette, ensuring occlusion always works.

## 2026-03-17

Extend player level cap from 20 to 100; improve occlusion outlines to match the actual shape of GLB voxel models; fix false-positive occlusion in open areas; fix GLB occlusion sizing bug; fix CI permissions; add resting health regeneration with deep rest tier; fix Update Visual Snapshots workflow; add raycast-based occlusion gating; disable occlusion by default with settings toggle.

- **Deep rest health regeneration (tier 2)** — After 30 seconds of continuous rest (no movement or combat), the player enters "deep rest" which adds an additional 4 HP/second on top of the existing 4 HP/second resting regen, for a total of 8 HP/second. The health bar label changes from "Resting" to "Deep Rest" with a brighter glow. Moving, attacking, or taking damage resets both tiers.

- **Player level cap raised to 100** — The maximum player level has been increased from 20 to 100, allowing continued character progression through higher dungeon floors. The XP curve remains quadratic, so higher levels require significantly more XP.

- **Occlusion outlines disabled by default** — The occlusion silhouette system (which shows colored outlines through walls) is now off by default to avoid performance issues from per-frame raycasting. A new "Occlusion" toggle in the Settings menu lets players enable it for testing. When disabled, all raycasting and silhouette visibility updates are skipped entirely.

- **Raycast-based occlusion gating** — Occlusion silhouettes now only appear when a wall or opaque structure actually blocks the camera's line-of-sight to the character. Previously, the `GreaterDepth` depth test caused silhouettes to show at the edges where the floor was closer to the camera than the scaled-up silhouette mesh, producing a visible cyan/orange/red aura even in open areas. A raycaster now periodically checks (every 5 frames) whether any opaque scene geometry intersects the camera-to-entity line. The silhouette is hidden when the entity is in clear view and shown when occluded, at which point the `GreaterDepth` material correctly renders through the wall.

- **Resting health regeneration** — The player now passively regenerates 4 HP/second when resting: idle (no movement) for 15 seconds and out of combat (no attacks or damage taken) for 15 seconds. A "Resting" label fades in above the health bar when active. Moving, attacking, or taking damage interrupts resting and resets both timers. This gives players a way to recover between encounters without potions.

- **Fixed false-positive occlusion silhouettes in open areas** — Character occlusion outlines (the colored silhouettes visible through walls) were appearing even when characters stood in the middle of a room with no walls in front. The `GreaterDepth` depth test was being triggered by the character's own geometry: the silhouette mesh is scaled 1.15× outward, so at each pixel the character's surface sits in front of the silhouette surface, passing the depth comparison. Fixed by using the WebGL stencil buffer — character meshes now write a stencil marker, and the silhouette material skips pixels where the marker is set. This means only actual walls (or other non-character geometry) trigger the see-through outline.

- **Fixed oversized GLB occlusion outlines** — Occlusion silhouettes for GLB character models were rendering many times larger than the actual characters, filling the screen with blue (player) and red (enemy) shapes. The `createOcclusionSilhouetteFromModel()` function was transforming merged geometry into the model group's local space (raw model coordinates), but the silhouette mesh was added to the parent container which didn't apply the model group's scale/position/rotation. Fixed by transforming geometry into the parent's local space instead, so the model group's transforms are preserved in the baked geometry.

- **Shape-matching occlusion silhouettes for voxel models** — Occlusion outlines behind walls now match the actual shape of the character's GLB model instead of showing a generic box. The new `createOcclusionSilhouetteFromModel()` function traverses the loaded model's meshes, merges their geometries with world transforms, and creates a slightly scaled-up silhouette. This applies to the player, enemies, and bosses. Falls back to the bounding-box approach if geometry merging fails.

- **Fixed Update Visual Snapshots workflow missing model conversion** — The "Update Visual Snapshots" workflow was not converting `.vox` → `.glb` character models before regenerating baselines, unlike the quality workflow which does. This meant screenshots were generated without character models loaded, producing baselines that didn't match what the visual regression job sees. Added the `convert-models.mjs` and `verify-assets.mjs` steps to match the quality workflow's environment.

- **Fixed Visual Regression CI permissions error** — The quality workflow's visual regression job failed with "Resource not accessible by integration" when trying to post a PR comment. Added `pull-requests: write` permission to the workflow so the `GITHUB_TOKEN` can create comments on PRs.

## 2026-03-16

Add occlusion outlines for GLB (voxel art) character models.

- **Fixed missing occlusion outlines on voxel art models** — When characters (player, enemies, bosses) switched to GLB/voxel art models, their wall-occlusion silhouettes disappeared because the silhouette was part of the simple model's children and got hidden during the model swap. Now a new silhouette is dynamically created from the GLB model's bounding box when switching to custom models, using the same depth-tested outline technique (cyan for player, orange for enemies, red for bosses). Switching back to simple models restores the original silhouette.

## 2026-03-15

Fix blocked entrance to Dungeon Structures room in Asset Library; add room layout validation.

- **Fixed blocked entrance to Dungeon Structures room** — The previous room overlap fix (d02c2ee) shifted the Structures room center east (`roomCX: 62`) but left its connector at `connectorCX: 51`. This caused two problems: (1) the Enemy room's east wall (at x≈50.5) physically blocked the connector corridor (x=49.5–52.5), and (2) the connector gap barely overlapped the room entrance (only 0.5 units), leaving the entrance wall nearly solid. Fixed by moving `connectorCX` to 62 to match the room center, placing the connector well inside the room and clear of the Enemy room wall.

- **Added room layout validation to Asset Library** — New `validateRoomBranches()` function runs at module load and checks that (1) every connector gap falls fully within its room bounds, and (2) no room wall overlaps another room's connector corridor. Violations are logged as console errors. This prevents future room resizing or repositioning from silently blocking entrances.

## 2026-03-14

Boss Challenge mode; move Controls & Objective panel to menu tab system; fix enemy voxel model facing direction; add concurrent session rebase-before-push rule; fix Asset Library room overlaps; skip CI checks for documentation-only PRs; switch voxel art models to the default for player character and enemies; fix boss enemy display size in Asset Library; fix vitest upgrade peer dependency conflict and high-severity undici security vulnerability; add session completion workflow requiring auto-PR and auto-merge; reposition modals to top of window; add web session environment guidance to prevent wasted effort.

- **Added Boss Challenge mode for completed floors** — Floors that have been cleared (marked with ★ in the floor selection menu) now offer a choice between "Full Floor" (normal entry from the start) and "Boss Challenge" (skip directly to the boss room). Boss Challenge spawns the player at the edge of the boss room with only the boss present — no regular enemies. This lets players re-fight bosses for practice or loot without replaying the entire floor.

- **Moved Controls & Objective to menu tab system** — The Controls and Objective information panel that was always visible in the top-right corner has been moved into the menu tab bar as a new "Controls" tab, accessible alongside Inventory, Skills, Map, Settings, and Diagnostics. The former panel location now shows a compact "Menu" button with a hamburger icon (three horizontal lines) that opens the menu when clicked.

- **Fixed enemy and boss voxel models facing away from the player** — GLB voxel models have their front facing +Z, but the procedural enemy models face -Z. The facing-angle formula was tuned for -Z, causing voxel enemies to face backwards when chasing or attacking the player. Added a 180° rotation offset when loading GLB models so they correctly face the player.

- **Added concurrent session rebase-before-push rule to CLAUDE.md** — Multiple Claude Code sessions running simultaneously can produce conflicts in append-only files (CHANGELOG.md, SESSION_LOG.md). Added instructions requiring sessions to rebase onto `origin/main` before pushing and to resolve conflicts by keeping all entries from both sides.

- **Fixed Asset Library room overlaps** — The Enemy and Structure rooms on the north side of the corridor overlapped with adjacent rooms (NPC and each other) because the large room widths exceeded the spacing between connector positions. Added `roomCX` offsets to shift room centers away from their connectors, extended the main corridor from X=63 to X=74 to accommodate the shifted rooms, increased the Enemy room depth from 22 to 26 for better wall clearance on the boss rows, and shifted the Training room slightly east to maintain a 2.5-unit gap from the Player Characters room. All rooms now have at least 2 units of gap between them, and models near walls have adequate clearance to be fully visible.

- **Skip CI checks for documentation-only PRs** — Added `paths-ignore` filters to the Quality and Security workflows so that PRs changing only Markdown files, docs, or LICENSE no longer trigger lint, type check, unit tests, bundle size, E2E, visual regression, npm audit, or CodeQL checks. This avoids wasting CI minutes on PRs with no code changes.

- **Added Claude Code web session environment guidance to CLAUDE.md** — New section documents hard constraints of web sessions: `gh` CLI unavailable (do not attempt to install or use workarounds), dependencies not pre-installed (always run `npm install` first), E2E tests cannot run (no browser binary), and no interactive terminal. Updated Session Completion, Quality Gates, and E2E Testing sections to account for these limitations. This prevents sessions from wasting effort on repeated failed attempts to use `gh`, diagnose missing `node_modules`, or run Playwright tests.

- **Repositioned all modals and dialogs to the top of the window** — Modals (Inventory, Skills, Map, Settings, Diagnostics, Vault, Floor Select) and overlay dialogs (Confirm, Item Action, Library Asset) now appear at a fixed position near the top of the viewport instead of being vertically centered. This reserves space for the MenuTabBar at the top and keeps modal content consistently positioned regardless of content height.

- **Switched voxel art models to the default** — The game now defaults to the owl voxel model for the player character and voxel art for all enemies/bosses, instead of simple procedural geometry. Players can still switch back to simple models via the Settings menu. The voxel defaults are applied when entering the hub so the first game session uses the full art style.
- **Added model conversion to E2E CI workflow** — The quality workflow's E2E test jobs now run the `.vox` → `.glb` model conversion pipeline and asset verification before building, matching the deploy workflow. This prevents false console errors from missing model files when the game defaults to voxel art.

- **Added session completion workflow to CLAUDE.md** — Claude Code sessions that produce code changes are now required to open a pull request and enable auto-merge (`gh pr merge --auto --squash`) before the session ends. This eliminates the two-step review process where a human had to wait for CI checks to complete before merging, allowing PR description review and CI results to be available at the same time.

- **Fixed enemy and boss voxel models facing away from the player** — GLB voxel models have their front facing +Z, but the procedural enemy models face -Z. The facing-angle formula was tuned for -Z, causing voxel enemies to face backwards when chasing or attacking the player. Added a 180° rotation offset when loading GLB models so they correctly face the player.

- **Fixed boss enemies appearing tiny in Asset Library** — Boss display meshes in the library were being normalized to unit size (`1.0 / scale`), making them appear the same size as or smaller than regular enemies. Removed the normalization so bosses now display at their actual dungeon scale (2.2–3.0), correctly appearing as the largest enemy type.

- **Fixed `@vitest/coverage-v8` peer dependency conflict** — Bumped `@vitest/coverage-v8` from `^4.0.18` to `^4.1.0` to match the vitest 4.1.0 upgrade (PR #104). The strict peer dependency on the exact vitest version caused `npm ci` to fail in CI.

- **Fixed 6 high-severity `undici` vulnerabilities** — Updated `undici` from 7.22.0 to 7.24.1 to resolve WebSocket parser crash, HTTP request/response smuggling, unbounded memory consumption, unhandled exception, CRLF injection, and DoS via response buffering (GHSA-f269-vfmq-vjvj, GHSA-2mjp-6q6p-2qxm, GHSA-vrm6-8vpv-qv8q, GHSA-v9p9-hfj2-hcw8, GHSA-4992-7rv2-5pvq, GHSA-phc3-fgpg-7m6h). This is a transitive dependency via `jsdom`.

## 2026-03-13

Scale up GLB character models, enemy voxel art models, settings toggle, asset library model sync, library model sizing fix, CI deprecation fixes, and security fix.

- **Fixed high-severity `flatted` vulnerability** — Updated `flatted` from 3.3.x to 3.4.1 to resolve an unbounded recursion DoS vulnerability in `parse()` (GHSA-25h7-pfq9-p65f). This was a transitive dependency via `flat-cache` (used by ESLint).

- **Fixed Asset Library voxel models appearing smaller than in-game** — Enemy and boss GLB models in the Asset Library now apply the same `MODEL_SCALE_DEFAULT` (2x) multiplier used in dungeon floors. Previously the library omitted this multiplier, making voxel models appear at half their in-game size. Boss models were especially tiny due to an additional normalization factor compounding the issue.

- **Scaled up GLB character models with per-model multipliers** — The owl player model now renders at 1.5x size and the owlbear at 2.5x size. All other GLB models (enemies, bosses) render at 2x their previous size. Models were previously normalized to fit within the base player dimensions, making them appear too small. Added `MODEL_SCALE_OWL`, `MODEL_SCALE_OWLBEAR`, and `MODEL_SCALE_DEFAULT` constants for easy tuning.
- **Player collision radius now scales with active character model** — When switching to a larger GLB model, the player's collision radius increases proportionally so movement collision with walls and mobs matches the visual size. Switching back to the simple box model restores the default collision radius.
- **Enlarged Asset Library rooms for scaled-up models** — The Player Characters room expanded from 10×8 to 16×10 tiles with wider pedestal spacing. The Enemies room expanded from 18×16 to 26×22 tiles with increased spacing between rows and columns to prevent model overlap.
- **Model Gallery shows owl at game scale** — The standalone model gallery page now applies the same 1.5x scale multiplier used in-game, with an enlarged grid/ground plane and pulled-back camera to accommodate the larger model.

- **Fixed Asset Library not reflecting enemy model style setting** — The Asset Library now responds to the "Enemy Models" setting toggle, switching enemy and boss display meshes between simple procedural geometry and custom voxel art models. Previously, changing the setting only affected enemies on dungeon floors — the library always showed simple geometry. The library also applies the current model style when first opened.

- **Converted all enemy and boss .vox files to optimized .glb models** — Ran the conversion pipeline for all 17 character models (5 enemy types: grunt, brute, archer, mage, assassin; 10 bosses: Crypt Guardian, Fungal Brute, Forge Titan, Frost Wyrm, Shadow Lord, Sewer Abomination, Inferno Demon, Crystal Golem, Blood Tyrant, Abyssal Overlord; plus 2 player characters). All .glb files verified present.
- **Added GLB model loading for enemies and bosses** — Extended CharacterModelLoader with `loadEnemyModel()` and `loadBossModel()` functions that load and cache enemy/boss .glb models by type ID or boss name. Boss names are automatically mapped to filenames (e.g. "Crypt Guardian" → "cryptguardian.glb").
- **Enemies and bosses can now display custom voxel art models** — Added `setModelStyle('simple' | 'custom')` to both Enemy and Boss classes. When set to 'custom', the procedural box geometry is hidden and replaced with the loaded GLB voxel model, auto-scaled to match the enemy's dimensions. Health bars remain visible on top of custom models.
- **Added "Enemy Models" toggle in Settings** — New settings option lets players switch all enemies between "Simple" (procedural boxes) and "Voxel Art" (custom .glb models). The setting applies immediately to all active enemies and persists for newly spawned enemies. Accessible via the pause menu Settings panel.

Fix Node.js 20 deprecation warnings in deploy workflow.

- **Eliminated upload-artifact Node.js 20 deprecation warning** — Replaced the `actions/upload-pages-artifact@v4` composite action (which internally uses `upload-artifact@v4.6.2` / Node.js 20) with inline tar archiving + `actions/upload-artifact@v7` (Node.js 24 native). The `deploy-pages@v4` warning remains because GitHub has not yet released a Node.js 24 version of that action.
- **Fixed Node.js 20 deprecation warnings for deploy-pages and upload-pages-artifact** — Moved `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24` from step-level env (which didn't propagate to composite action internals like `upload-artifact`) to job-level env on both the `build` and `deploy` jobs. This eliminates the remaining two Node.js 20 deprecation warnings from `actions/upload-pages-artifact@v4` and `actions/deploy-pages@v4`.

## 2026-03-12

Library collision fixes, corridor end gaps, accurate player model display, room transition positioning, GitHub Actions Node.js 24 migration, and CI artifact upload fix.

- **Fixed spurious "No files were found" warning in CI artifact uploads** — Changed the E2E test results upload steps from `if: always()` to `if: failure()` (functional) and `if: steps.visual.outcome == 'failure'` (visual regression). Playwright only creates the `test-results/` directory when tests fail, so uploading unconditionally produced a harmless but noisy warning on every passing run.

- **Updated GitHub Actions to resolve Node.js 20 deprecation warnings** — Upgraded `actions/cache` from v4 to v5 (now runs on Node.js 24 natively) across deploy and convert-models workflows. Added `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24` env for `upload-pages-artifact` (no v5 available yet). Updated all workflows from Node.js 20 to Node.js 22 LTS for the build runtime.

- **Fixed exit position when leaving library** — Previously, exiting the library teleported the player to the center of the hub instead of near the library door. Now exiting the library places the player just outside the library entrance on the hub's east wall, and returning from a dungeon places the player near the portal. Room transitions now feel spatially consistent in both directions.

- **Fixed library exit loop** — Exiting the library placed the player 1.5 units from the library door, but the auto-enter trigger radius is 2.5 units, causing the player to immediately re-enter the library. Increased the exit offset to 3.0 units so the player spawns safely outside the trigger zone.

- **Asset Library now shows actual .glb models for Owl and Owlbear** — The player character pedestals previously displayed hand-built geometric approximations (cylinders, cones, boxes) that didn't match the real voxel art models. Now the Asset Library loads the actual `.glb` models from the conversion pipeline and displays them on pedestals, so what you see in the library matches what you get in gameplay. Falls back to the simple box if `.glb` files aren't available.

- **Fixed invisible wall blocking end of library corridor** — Player movement bounds were capped at X=54 but the corridor extends to X=63. Updated bounds to cover the full library extent so the player can reach the corridor end and all rooms.
- **Fixed floor gaps between corridor and room connectors** — The main corridor floor only extended to the wall center line, leaving a 0.5-unit gap at each connector opening where the wall gap meets the connector floor. Extended the corridor floor to cover the full wall thickness, closing the gaps.

## 2026-03-11

Library layout fixes, wider corridor, and owlbear character selection.

- **Added Owlbear as a selectable player character** — The owlbear voxel model is now available as a player character option in Settings → Character, alongside Simple and Owl. Updated the Asset Library status from "Coming soon" to "Available."

- **Refactored library to corridor-based layout** — Replaced the hub-style entry hall with a long east-west corridor spine that rooms branch off of via short connector corridors. This makes it much easier to add new rooms in the future — just extend the corridor and add a branch. Room signs mark each connector entrance.
- **Added Player Characters room** — New room (south side, first branch) displaying the three player models: Simple (default box), Owl, and Owlbear. Each sits on an inspectable pedestal with model info and flavor text. Geometric display meshes built for owl (with ear tufts, wings, beak) and owlbear (hulking bear body with owl features and claws).
- **Added dedicated NPC Characters room** — Moved the Merchant Vendor out of the entry hall into a separate north-side room for NPC characters. Added a Quest Giver placeholder NPC to preview future hub inhabitants.
- **Added dedicated Training room** — Moved the three practice dummies out of the entry hall into a separate south-side room with a raised platform. Training area is now clearly separated from the display wings.
- **Improved navigation between rooms** — The corridor-and-branch layout eliminates the cluttered entry hall where training dummies, NPCs, and corridor openings were all competing for space. Each room is now accessed via a clearly visible connector corridor with consistent 3-tile-wide openings.
- **Widened main corridor from 3 to 5 tiles** — The main east-west corridor spine is now much more spacious, matching the scale of the rooms it connects.
- **Fixed floor tile gaps at doorway openings** — Extended the corridor floor to cover the area under wall positions so that doorway openings no longer have visible gaps between the corridor and connector floors.
- **Fixed room overlaps** — Spread room connector positions along the corridor so that rooms on the same side (north or south) no longer overlap each other. The Enemies and Dungeon Structures rooms (north) and Training and Items rooms (south) are now properly spaced apart.

## 2026-03-08

Boss hitbox fix and touch inventory fix.

- **Fixed touch inventory action menu not appearing** — The TouchProvider only marked itself as active for joystick and button touches on the game canvas, causing touches on inventory items to fall through to the MouseProvider. This switched the detected input device from "touch" to "keyboard," preventing the touch-friendly item action dialog (Use/Equip/Drop) from appearing. Now any touch on the screen keeps the provider active for device detection, so the action menu reliably appears when tapping inventory items.
- **Fixed boss hitbox not scaling with model size** — Player attack hit detection now accounts for the target's collision radius, so hits register at the edge of the boss model rather than requiring the player to push into the boss's center. Also fixed auto-face targeting to use the same edge-distance calculation for consistent behavior.

## 2026-03-07

Asset pipeline overhaul, character models, balance tuning, and favicon.

- **Replaced broken conversion pipeline with Node.js script** — The previous `convert-models.sh` relied on external tools (`v-optimizer`, `gltfpack`) at URLs that didn't exist, causing the deploy workflow to fail. Replaced with `convert-models.mjs`, a self-contained Node.js script using `@gltf-transform/core` that requires no external tool downloads.
- **Fixed GLB asset pipeline** — The deploy workflow now converts `.vox` models to optimized `.glb` files during CI with caching, ensuring GLTFLoader is the only model loader used.
- **Removed VoxLoader** — Deleted `VoxLoader.ts` entirely. There is no runtime `.vox` fallback. If `.glb` files are missing, the conversion pipeline must be fixed — not worked around.
- **Removed duplicate .vox files from public/** — Source `.vox` files now live only in `assets/characters/` (the canonical location). The `public/assets/characters/` directory is reserved for generated `.glb` output.
- **Added build-time asset verification** — New `verify-assets.mjs` script checks that every source `.vox` file has a corresponding `.glb` output before building. Fails the deploy if assets are missing.
- **Added build-time asset manifest check** — New `verify-build-assets.mjs` script scans source code for asset path references and verifies each one exists in `dist/`, catching silent 404s before deployment.
- **Added post-deploy smoke test** — After deploying to GitHub Pages, CI now curls key asset URLs and fails if any return 404, catching deployment issues immediately.
- **Improved CharacterModelLoader diagnostics** — GLB load failures now log detailed error messages with remediation steps including the exact command to run.
- **Added runtime asset health report** — In dev mode, the app logs a console table of all expected assets and their HTTP status on startup, making pipeline issues immediately visible.
- **Added CLAUDE.md asset pipeline guardrails** — New "Asset Pipeline" section with explicit rules preventing future sessions from adding runtime `.vox` loaders or duplicating `.vox` files.
- **Added favicon** — Created SVG and ICO favicons with "RP" letters (gold on dark purple) to eliminate 404 errors on GitHub Pages. Added `<link>` tags to `index.html` for both formats.
- **Added runtime VoxLoader (later removed)** — Temporary `.vox` fallback loader and model gallery page, subsequently replaced by the proper GLB pipeline above.
- **Added character model switching** — New "Character" setting in the Settings menu lets players switch between the default simple box model and the Owl voxel model (.glb loaded via Three.js GLTFLoader).
- **Created .vox-to-.glb conversion pipeline** — Node.js script (`scripts/convert-models.mjs`) converts MagicaVoxel .vox files to optimized .glb using @gltf-transform/core, with MD5-based skip logic to avoid redundant conversions.
- **Added CI workflow for model conversion** — GitHub Actions workflow (`convert-models.yml`) runs the conversion with cache keyed on .vox file hashes, so unchanged models are never re-processed.
- **Added CharacterModelLoader** — New module (`src/rendering/CharacterModelLoader.ts`) handles async GLB loading with caching, cloning, and graceful fallback on load failure.
- **Created VR/WebXR plan document** — 5-phase development plan for Meta Quest 2 support covering immersive rendering via WebXR sessions, XR controller input provider, VR comfort options, VR-compatible UI strategies, and VR-specific gameplay enhancements.
- **Doubled regular enemy damage** — Base enemy attack damage increased from 10 to 20, making trash mobs more threatening and encouraging defensive play and gear upgrades.
- **Halved boss damage again** — All boss damage multipliers quartered (to offset the doubled base) across all 10 floors, resulting in a net 50% reduction from previous values.

## 2026-03-06

Balance tuning, UI bug fixes, menu tab bar, and mouse interaction fixes.

- **Doubled regular enemy health** — Base enemy HP increased from 40 to 80, making trash mobs more durable and encouraging use of skills and gear upgrades.
- **Halved boss damage** — All boss damage multipliers reduced by 50% across all 10 floors, making boss fights less punishing and more about sustained combat.
- **Increased boss health to 150%** — Boss HP multipliers adjusted upward by 50%, creating longer boss encounters that reward consistent play.
- **Doubled Regeneration rate** — The Guardian skill tree's Regeneration node now grants +1 HP/sec per rank (up from +0.5), making the defensive path more viable.
- **Added 3rd Regeneration tier** — Regeneration now supports 3 ranks (up from 2), allowing a maximum of +3 HP/sec for fully invested Guardian builds.
- **Fixed description overflow in tooltips** — Item descriptions that exceeded the fixed-height tooltip panel were cut off. The tooltip now auto-sizes downward to fit all content.
- **Fixed vault item hover descriptions** — Hovering over items in the Vault storage screen didn't display the item description tooltip. Mouse hover now updates the selected item and shows its stats in the tooltip panel, matching Inventory behavior.
- **Fixed confusing tab-switch hint** — The keyboard hint below the tab bar displayed `[ / ]: switch tab`, which looked like the `/` key was the shortcut. Changed to `[ and ]: switch tab` to clearly indicate the bracket keys.
- **Removed per-tab shortcut labels** — Tab buttons previously showed shortcut keys for some tabs but not others, creating an inconsistent appearance. All tabs now display only their name.
- **Fixed tooltip hover jitter** — Hovering over inventory items caused the tooltip panel to resize, which shifted item positions and caused a rapid jitter loop. The tooltip panel now has a fixed height so its content never causes layout reflows.
- **Applied jitter fix to Vault UI** — The same fixed-height tooltip was applied to the Vault storage screen which had the same issue.
- **Visual tab bar** — Added a `MenuTabBar` component that appears at the top of the screen whenever any menu panel is open. Displays clickable tabs for Inventory, Skills, Map, Settings, and Diagnostics with the active tab highlighted.
- **ESC key conflict fix** — Fixed a bug where pressing Escape while any menu was open would close it then immediately reopen Settings. ESC now only maps to `toggleMenu`.
- **Keyboard tab cycling** — Added `[` and `]` key bindings for switching between menu tabs.
- **Map shortcut key** — Added `M` key to directly open/close the Map tab from gameplay (dungeon only).
- **Unified ESC handling** — ESC now closes any open overlay (including Floor Select and Library Dialog), not just tab-system menus.
- **Default menu tab** — ESC now opens the Inventory tab (instead of Settings) as the default menu when nothing else is open.
- **Tab cycling skips disabled tabs** — When cycling tabs with `[`/`]` or LB/RB, the Map tab is automatically skipped when not in a dungeon.
- **Inventory selection tracking** — Mouse hover and click now update the selection highlight to match the hovered/clicked item.
- **Settings close button fix** — The X button in the Settings menu now responds to mouse clicks. The MouseProvider was mapping left-click to a `uiConfirm` action that triggered a DOM re-render before the button's click event could fire.
- **UI click isolation** — Mouse clicks on UI overlay elements no longer emit game actions through the input action system.

## 2026-03-05

Full map tab, diagnostics, settings menu, item vault, documentation reorganization, and quality Phase 6.

- **Full map tab** — Added a Map tab (`src/ui/MapUI.ts`) accessible via the menu tab cycling system. Shows the entire revealed dungeon layout with zoom and pan controls.
- **Map discovery percentage** — The map tab displays the percentage of non-empty tiles that have been revealed by the player.
- **Key indicators** — Entrance (blue), exit (green), boss room outline (red), and player position (blue dot) are highlighted on the map with a color legend.
- **Zoom and pan** — Zoom in with Enter/A button, zoom out with X/R1, pan with arrow keys/D-pad. Map auto-centers on the player when opened.
- **Five-tab menu system** — Extended the menu tab cycling from 4 tabs to 5 tabs. Map tab is only available while in a dungeon.
- **Minimap data sharing** — Added getters to the Minimap class so the full map can reuse the fog-of-war state.
- **Diagnostics info tab** — Added a Diagnostics tab (`src/ui/DiagnosticsInfoUI.ts`) accessible via the menu tab cycling system. Displays OS, browser, screen resolution, viewport size, GPU name, live FPS/draw calls, active input device, and connected gamepad name.
- **OS and browser detection** — Detects operating system and browser from the user agent string with version numbers.
- **Controller status** — Shows the active input device and the connected gamepad's name and ID in real-time.
- **Four-tab menu system** — Extended the menu tab cycling from 3 tabs to 4 tabs (Inventory, Skills, Settings, Diagnostics).
- **DiagnosticsOverlay getters** — Added `fps` and `drawCalls` public getters to the existing DiagnosticsOverlay for data sharing.
- **Settings menu** — Added a Settings panel (`src/ui/SettingsUI.ts`) accessible via Start button on gamepad or Escape on keyboard. Includes camera mode, controller detection, and diagnostics overlay toggle.
- **First-person camera mode** — Extended `GameCamera` to support a first-person view at player eye level. Toggle via Settings menu.
- **Diagnostics overlay** — Added a real-time FPS counter and draw call display in the top-right corner with color-coded FPS indicator.
- **Gamepad Start button opens menu** — The Start button (button 9) now opens the Settings panel as a pause menu.
- **LB/RB tab cycling** — When a menu overlay is open, pressing LB or RB on a gamepad cycles between tabs.
- **New input actions** — Added `toggleMenu`, `tabLeft`, and `tabRight` actions to the input system.
- **Vault storage system** — Added a VaultStorage class (`src/rpg/VaultStorage.ts`) with a 48-slot capacity for long-term item storage.
- **Vault UI overlay** — Added a two-column vault dialog (`src/ui/VaultUI.ts`) with full keyboard, gamepad, and touch support.
- **Vault chest in Hub** — Added a decorative chest object on the west wall of the Hub. Walk near it and press E to open the vault.
- **Save/load integration** — Vault contents persist across saves via the existing localStorage save system.
- **Documentation structure** — Created a `docs/` directory with separate sections for player-facing and developer-facing documentation.
- **Player guide** — Created `docs/player/PLAYER_GUIDE.md` covering game startup, controls, dungeon floors, combat mechanics, enemy types, RPG systems, saving, HUD elements, and troubleshooting.
- **Development roadmap** — Created `docs/development/ROADMAP.md` organizing all project work into Completed, Ready to Build, and Needs Planning categories.
- **Architecture overview** — Created `docs/development/ARCHITECTURE.md` documenting the tech stack, project structure, and architectural patterns.
- **AI session log** — Created `docs/development/SESSION_LOG.md` with a template for capturing AI session prompts, plans, and outcomes.
- **Planning docs reorganized** — Moved `PLAN.md` and `QUALITY_PLAN.md` into `docs/development/plans/` with descriptive filenames.
- **CLAUDE.md documentation rules** — Added a "Documentation Maintenance" section with standing requirements for keeping all docs current.
- **Coverage thresholds enforced** — Added `thresholds` configuration to `vitest.config.ts` requiring 80% line, 80% function, and 70% branch coverage.
- **Bundle size CI gate** — Added a `bundle-size` job to the quality workflow that fails if gzipped size exceeds 5 MB.
- **Consolidated CI workflow** — Restructured `.github/workflows/quality.yml` with a clear job dependency graph.
- **README quality badges** — Added live status badges for the Quality workflow, Deploy workflow, and MIT license.
- **Quality roadmap completed** — Updated `QUALITY_PLAN.md` to mark Phase 6 as complete.

## 2026-03-04

Security scanning — Phase 5 of the quality roadmap.

- **Dependabot configuration** — Added `.github/dependabot.yml` to automate weekly dependency update PRs for both npm packages and GitHub Actions workflows.
- **Security CI workflow** — Created `.github/workflows/security.yml` that runs on every push to main, every PR, and on a weekly schedule. Two jobs: `npm audit --audit-level=high` and CodeQL static analysis.
- **`npm run audit` script** — Added a convenience `audit` script to `package.json` for local vulnerability checking.
- **Error overlay in main.ts** — Wrapped `Game.start()` in a top-level try/catch with a red overlay on failure and an `unhandledrejection` handler.
- **SaveManager localStorage hardening** — All localStorage calls now wrapped in try/catch so private browsing mode or full storage degrades gracefully.
- **GamepadProvider graceful degradation** — Wrapped `navigator.getGamepads()` in a try/catch for restrictive browser contexts.
- **Inventory.fromJSON validation** — Added a `safeMigrate` helper that validates each raw item from save data before processing. Corrupt items are silently skipped.

## 2026-03-02

E2E testing, visual regression, pre-commit hooks, and bundle analysis — Phases 3 & 4 of the quality roadmap.

- **Playwright E2E test framework** — Installed `@playwright/test` and created `playwright.config.ts` configured for headless Chromium against the production build.
- **23 E2E tests across 4 test files** — Comprehensive browser-based tests covering game loading, menu screen, new game flow, and hub navigation.
- **Visual regression baselines** — Generated screenshot baselines for the title screen and hub HUD stored in `tests/e2e/__snapshots__/`.
- **Split E2E CI into functional and visual jobs** — Functional E2E tests are a required merge gate. Visual regression tests are non-blocking with bot comments on failure.
- **Visual regression tagged `@visual`** — Screenshot comparison tests tagged for independent run/skip. New npm scripts: `test:e2e:functional`, `test:e2e:visual`, `test:e2e:update-snapshots`.
- **Update Visual Snapshots workflow** — Added a manually-triggered GitHub Actions workflow (`update-snapshots.yml`) that regenerates screenshot baselines in CI.
- **CLAUDE.md E2E guidance** — Documented E2E test categories, when to run locally vs. CI, and how visual regression baselines work.
- **Pre-commit quality gates** — Installed Husky and lint-staged so every `git commit` automatically lints and formats staged TypeScript files. Commits are blocked if ESLint errors remain after auto-fix.
- **Bundle analysis tooling** — Added `rollup-plugin-visualizer` to the Vite build gated behind `ANALYZE=true`. Running `npm run analyze` produces an interactive treemap at `dist/stats.html`.
- **New npm scripts** — Added `analyze` script for on-demand bundle visualization.
- **CLAUDE.md quality guidance** — Added a "Quality Gates" section documenting the pre-commit hook, the full pre-commit checklist, and the bundle size budget.

## 2026-02-27

Touch input fixes and legacy input system removal.

- **Death/win overlay now dismissible by tap** — Changed both overlays from `pointer-events: none` to `pointer-events: auto` and added a click handler so tapping anywhere exits the screen.
- **Inventory touch action dialog** — Tapping a bag item on a touch device now opens a contextual action dialog (Equip/Use, Drop, Cancel) instead of immediately acting on the item.
- **Inventory hint text adapts to device** — The hint line at the bottom of the inventory panel now updates whenever the active device changes.
- **Library inspect dialog dismissible by tap** — Added a tap-outside-to-close handler on the backdrop overlay and a dedicated "Close" button inside the dialog box.
- **Removed InputManager.ts** — Deleted the legacy `InputManager` class that was fully replaced by ActionManager and the provider-based input system.
- **Updated documentation references** — Updated GAME_PLAN.md, QUALITY_PLAN.md, and PLAN.md to reference ActionManager instead of InputManager.
- **Input system unit tests** — Added 116 unit tests across 6 test files covering the entire input abstraction layer. Total test count increased from 335 to 451.
- **Coverage config expanded** — Added input system files to the vitest coverage include list.

## 2026-02-26

Input abstraction layer — Phases 4 & 5: Touch provider, virtual controls, and device detection.

- **Touch provider** — Added `TouchProvider` implementing the `InputProvider` interface, enabling full touch-screen gameplay.
- **Virtual joystick** — A floating joystick appears where the user first touches the left half of the screen with analog axis values, deadzone filtering, and diagonal normalization.
- **On-screen action buttons** — Four semi-transparent circular buttons on the right side of the screen: ATK, E, I, and K.
- **Auto-detection** — Touch controls automatically appear on first touch event and hide when keyboard or mouse input is detected.
- **Touch-safe overlays** — Death and win screen overlays now use `pointer-events: none` so touch events pass through to virtual buttons.
- **Canvas touch-action** — Added `touch-action: none` to the canvas to prevent browser default touch behaviors.
- **Primary device tracking** — ActionManager now tracks a `primaryDevice` property reflecting the most recently used input device.
- **Device-adaptive HUD prompts** — All interaction prompts now show device-appropriate hint text.
- **Active device indicator** — The HUD bottom-right corner shows a brief device indicator that fades after 3 seconds.
- **Context-sensitive InstructionsPanel** — The controls cheat sheet dynamically updates based on the active device.
- **Touch controls polish** — Added CSS transitions for smooth button press/release animations, haptic feedback via `navigator.vibrate()`, and responsive scaling.
- **Removed per-frame gamepad polling** — Eliminated redundant `setGamepadConnected()` calls since `updateActiveDevice()` handles device tracking centrally.

## 2026-02-24

Input abstraction layer — Phases 1–3: ActionManager, providers, and full migration.

- **Action type system** — Defined `InputAction` union type covering all game actions in `src/game/InputAction.ts` with default mapping configurations for keyboard, mouse, and gamepad.
- **Input provider interface** — Created `InputProvider` interface and `InputProviderState` type establishing the contract all input devices implement.
- **Keyboard provider** — Standalone `KeyboardProvider` that maps key codes to named actions with digital-to-axis conversion and proper cancellation.
- **Mouse provider** — Standalone `MouseProvider` mapping button clicks to actions and tracking normalized mouse position.
- **Gamepad provider** — Standalone `GamepadProvider` polling `navigator.getGamepads()` each frame with deadzone filtering. No synthetic keyboard events.
- **ActionManager** — Central class merging state from all active providers into a unified action-based API.
- **Game.ts migrated to ActionManager** — Replaced all `InputManager` usage with semantic actions.
- **Player.ts migrated to ActionManager** — Player movement and combat input now use the action-based API.
- **All UI components migrated to ActionManager** — Six UI components now use `handleActions(actions)` instead of raw key listeners.
- **Game.ts routes actions to active overlays** — Added `routeUIActions()` method delegating input to the active UI overlay.
- **Gamepad works natively in all UI** — Gamepad D-pad, A/B buttons, and shoulder buttons work in every UI screen without synthetic keyboard events.
- **ConfirmDialog integrated with InventoryUI** — The drop-item confirmation dialog is now action-driven.
- **Floor selection uses selectFloor actions** — FloorSelectUI now uses `selectFloor0`–`selectFloor9` actions for direct number-key floor selection.

## 2026-02-20

Unit testing, linting infrastructure, quality planning, boss difficulty overhaul, and Shadow Lord invisibility.

- **Vitest test framework** — Installed Vitest, @vitest/coverage-v8, and jsdom. Created `vitest.config.ts` with v8 coverage provider.
- **335 unit tests across 13 test files** — Comprehensive test coverage for all pure-logic modules: math utilities, EventBus, constants, PlayerStats, LevelSystem, LootTable, DungeonGenerator, FloorConfig, SaveManager, SkillTree, Inventory, ObstacleSystem, and dungeon types.
- **98% test coverage** — Achieved 98% statement, 94% branch, 100% function, and 99% line coverage across all tested modules.
- **CI test job** — Added a `test` job to `.github/workflows/quality.yml` that runs after lint and typecheck.
- **ESLint v9 with TypeScript support** — Installed ESLint v9 with flat config extending recommended TypeScript rules.
- **Prettier formatting** — Installed Prettier with single quotes, trailing commas, and 100-character line width. Applied across all source files.
- **Lint error fixes** — Fixed 8 lint errors in the existing codebase.
- **CI quality workflow** — Created `.github/workflows/quality.yml` for lint, format check, and type check on every PR and push to main.
- **QUALITY_PLAN.md revised** — Reviewed and corrected the quality roadmap. Added Current State Baseline, Testability Map, expanded Phase 2 test files, visual regression details, expanded Phase 5 error handling audit, and bundle size monitoring.
- **QUALITY_PLAN.md created** — Six-phase testing and quality improvement roadmap.
- **4× boss HP and damage** — Every boss's health and melee damage multipliers quadrupled.
- **Faster, more aggressive bosses** — Boss movement speed increased ~30–40%, base attack cooldowns reduced ~30–35%.
- **Amplified charge ability** — Charge speed increased from 4× to 6×, damage from 1.5× to 2.5×, duration extended, cooldown cut.
- **Wider slam AoE** — Slam radius expanded from 3 to 5 units, damage from 2× to 3.5×, cooldown reduced.
- **More frequent summons** — Summon cooldown dropped from 8s to 5s, cap doubled from 3 to 6.
- **Aggressive teleport** — Teleport range increased, cooldown reduced from 6s to 3.5s.
- **Earlier, stronger enrage** — Enrage triggers at 50% HP (up from 30%), with increased speed and damage bonuses.
- **More frequent ability use** — Per-frame ability trigger chance doubled from 2% to 4%.
- **Boss fading invisibility ability** — Shadow Lord (Floor 5) cycles between ghostly peek state and full concealment with a haunting transparency effect.

## 2026-02-19

Asset Library usability improvements — item selection, collision, and spacing.

- **Centralized floor count constant** — Introduced a `TOTAL_FLOORS` constant so all UI displays automatically reflect the correct number of floors. Fixed HUD and menu save-slot displays showing "/5" instead of "/10".
- **Library item selection fix** — Reworked the highlight algorithm to strongly prioritize proximity over facing direction. Reduced detection range and increased distance penalty.
- **Library pedestal collision** — Display pedestals now have collision boxes, preventing the player from walking through items.
- **Library item spacing** — Increased spacing between displayed assets in all library wings and expanded rooms to accommodate wider layouts.

## 2026-02-18

Asset library and weapon system polish, focusing on combat feedback and animation visuals.

- **Asset Library room** — Added a dedicated room in the hub for inspecting all game assets during development, with 3 training dummies for damage testing. Library auto-enters on proximity instead of requiring an E key press.
- **Weapon swing animations** — Implemented weapon swing visuals in the hub and during dungeon combat, with fixed player facing direction and proper weapon visibility. Movement is restricted to 1/4 speed while the attack button is held, and enemies now have solid collision that blocks player movement during combat.
- **Build version display** — Added a build version indicator to the title screen for tracking deployed versions.
- **Saved weapons migration** — Fixed old save files that don't have the weapon subtype field by automatically migrating them to the correct format, preventing weapons from becoming invisible when loaded from older saves.

## 2026-02-17

Combat refinement and collision improvements.

- **Attack movement restriction** — Restrict player movement during attacks and add enemy solid collision so enemies block the player instead of being walked through.

## 2026-02-14

Improved visual clarity by adding character silhouettes that show through walls, so the player and enemies are never lost behind geometry. Also added a proper README and updated the license copyright.

- **Occlusion silhouettes** — Player, enemies, and bosses now render semi-transparent outlines (cyan for player, orange-red for enemies, red for bosses) when occluded by walls, using a GreaterDepth test pass so characters are always visible.
- **README and credits** — Added a full README with game overview, feature list, GitHub Pages play link, development setup, controls reference, and tech stack summary. Updated the LICENSE copyright holder to Matt Johnson and Nathaniel Johnson.

## 2026-02-13

A massive day of development spanning the final two milestones, a game rename, major dungeon scaling, and a full gamepad/keyboard accessibility pass across every UI screen.

### Milestones completed

- **Milestone 5: Persistence & Polish** — Implemented save/load via localStorage with auto-save on hub return and every 30 seconds. Added 5 distinct floor themes (Stone Crypt, Mossy Caverns, Lava Forge, Frozen Depths, Shadow Sanctum) each with unique colors, lighting, and fog. Introduced boss encounters on every floor with special abilities (charge, slam, summon minions, teleport, enrage at low HP), larger models with crown markers, and dedicated health bars. The exit now requires defeating the boss before ascending. Added polished HUD elements including floor name display and boss health bar. Added initial gamepad support with left stick movement and button mappings for core actions.
- **Milestone 6: Final Boss & Release** — Expanded levels with configurable grid sizes (80–120 tiles), wider corridors (3–4 tiles), larger rooms with pillars, and dedicated boss rooms (16–24 tiles). Introduced 5 enemy types (grunt, brute, archer, mage, assassin) with unique visuals and stats, plus captain variants with gold crowns. Added a knockback system and enhanced the boss with 5 abilities. Implemented 4 save slots with selection UI, delete with confirmation, and game completion tracking. Expanded inventory with 24-slot bag, 5 weapon categories (sword, axe, mace, dagger, spear), 4 potion types, and a consumable buff system. Floor 5 Shadow Lord serves as the final boss with a victory screen on defeat. Performance tuning: shadow follows player, disabled AA, capped pixel ratio at 1.5.

### Game identity and scaling

- **Renamed to "Rhayzd Pteq"** — Updated the HTML page title and menu screen title from "Dungeon Ascent" to the new name.
- **4x dungeon scale** — Doubled grid dimensions in both axes for 4x total area across all 5 floors. Room counts quadrupled (e.g. Floor 1 went from 10 to 40 rooms). Increased placement attempts from 500 to 2000 to reliably fill the larger grids. Enemy density per room stays the same, so total enemies scale naturally with the room count.

### Gamepad and keyboard accessibility

- **Title screen and floor select** — Gamepad D-pad and A button now work on the title screen and floor select dialog by dispatching synthetic KeyboardEvents from the InputManager. Added a gamepad connection indicator on the title screen and updated hint text.
- **Inventory navigation** — D-pad navigates between equipment slots and bag items, A button equips/unequips or uses consumables, B button closes the dialog. Selection is highlighted with a purple outline and auto-scrolls in the bag list.
- **Skill tree, death screen, and tooltips** — D-pad left/right switches skill branches, up/down navigates nodes, A allocates points, B closes. Death screen accepts gamepad A in addition to keyboard. Inventory now shows an item stats tooltip panel for gamepad/keyboard users (replacing the mouse-only title attribute).
- **Item drop** — Added X key and gamepad R1 to drop the selected bag item, with a custom in-game confirmation dialog supporting keyboard, mouse, and gamepad input (defaults to Cancel to prevent accidents).

### Bug fixes

- **Floor selection** — Fixed a bug where canceling floor selection left `floorSelectOpen=true`, permanently blocking player movement. Also fixed Enter key and number key selection calling `hide()` before the `onSelect` callback (which nulled the callback). Added arrow key and A/D key navigation for save slot selection on the title screen.
- **Continuous attack** — Added hold-to-attack: holding the mouse button or Space key now continuously attacks when the cooldown expires (previously required repeated clicks). Then fixed a follow-up bug where gamepad polling set `mouseDown=true` on button press but never cleared it on release, causing permanent auto-attack after any gamepad input.

## 2026-02-12

The game went from an empty repo to a fully playable dungeon crawler in a single day, completing Milestones 1 through 4 — project scaffolding, hub world, dungeon generation, combat, and the full RPG progression system.

### Milestones completed

- **Milestone 1: Hub & Movement** — Scaffolded the Vite + TypeScript + Three.js project. Built a game state machine (Menu, Hub, Dungeon), a hand-built hub scene with voxel checkerboard floor, walls, corner pillars, and an animated purple portal. Added a player character (blue cube) with WASD movement and isometric camera follow. Portal interaction (press E) transitions to a dungeon room; press E at the green exit tile to return to hub. Hub persists in memory while dungeon scenes are created and destroyed per run. Production build came in at 122KB gzipped.
- **Milestone 2: Dungeon Generation & Transitions** — Added procedural dungeon generation with room placement, L-shaped corridors, walls, and doors connected via Prim's MST. Rendering uses InstancedMesh for batched voxel geometry. Implemented tile-based collision, a fog-of-war minimap that reveals as the player explores, a floor selection UI at the portal (5 floors with unlock progression), and a floor indicator in the HUD.
- **Milestone 3: Combat** — Introduced real-time action combat with melee attacks (click or Space), enemy AI with patrol/chase/attack behaviors, a health system with death and respawn, and floating damage numbers. Enemies spawn in dungeon rooms and scale in difficulty per floor. Added an EventBus for decoupled combat communication, health bar HUD, and i-frames on the player.
- **Milestone 4: RPG Systems** — Full RPG progression: XP and leveling with enemies granting floor-scaled XP, a 3-branch skill tree (Warrior, Guardian, Scout) with 4 tiers and multi-rank nodes, randomized loot drops with rarity tiers (common through epic) and procedural names, an inventory system with 3 equipment slots and a 20-slot bag, and consumable items. Combat now uses computed stats (attack, defense, maxHP, crit chance, movement speed) derived from base attributes, equipment, and skill modifiers.

### Infrastructure and fixes

- **GitHub Pages deployment** — Added a GitHub Actions workflow that builds and deploys to GitHub Pages on push to main. Set the Vite base path to `/rhayzdpteq/` for correct asset URLs.
- **Movement direction fix** — Negated the isometric rotation angle so WASD maps to screen-relative directions (W=up, S=down, A=left, D=right). Added an instructions overlay showing controls and current objective.
- **Deploy workflow fix** — Changed the workflow trigger from `master` to `main` to match the repo's default branch.

## 2026-02-11

- **Initial commit** — Created the repository with the MIT license, CLAUDE.md with foundational AI assistant guidance, and the game design document (GAME_PLAN.md) capturing all architectural decisions: Three.js + TypeScript + Vite stack, voxel art style, isometric camera, real-time combat, procedural generation, localStorage saves, and 6 development milestones. Also added the hub area concept to the game plan establishing the Menu → Hub → Dungeon → Hub game loop.
