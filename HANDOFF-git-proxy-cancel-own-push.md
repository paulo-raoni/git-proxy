# Handoff: finos/git-proxy — only the pusher or an admin can cancel a push

> **Do not merge this branch.** It exists only to persist this report outside the
> cloud session. The code lives on branch `fix/cancel-own-push` of the fork
> `paulo-raoni/git-proxy`.

- **Fork / fix branch:** `paulo-raoni/git-proxy` @ `fix/cancel-own-push` (commit `4ded45a`, 1 commit on top of `upstream/main` `b79614b`)
- **Target issue:** https://github.com/finos/git-proxy/issues/1029 — "Restrict users from canceling another user's push requests"
- **Prepared on:** 2026-11-30

---

## 1. Which issue and why

**#1029**: `POST /api/v1/push/:id/cancel` calls `db.canUserCancelPush`, which today returns `true` for **any** user listed in the repo's `canPush`/`canAuthorise`. Any contributor can therefore cancel someone else's held push, while an admin who is not on the repo gets a 403 (the existing test `should not allow a non-committer to cancel a push (even if admin)` locked that in).

Both maintainer comments on the issue point the same way:

- kriswest (2025-05-23): keep the admin's ability to cancel "if/when necessary".
- jescalada (2025-07-26): agrees admins must keep it — "Perhaps only admins should be allowed to cancel any PR".

Why this one and not the others (sweep on 2026-11-30 of open issues labelled `good first issue` / `help wanted` / `bug`, plus issues with Type=Bug):

| Issue                                                                | State                                                                | Why not                                                                                                                                                                                                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| #1415 Limit repos a user has access to                               | `good first issue`, 4 comments, unassigned, no PR                    | **Feature with open design**: kriswest/grovesy want to keep an open "all projects" view (config-controlled) plus a "just show my stuff" filter; andypols proposes "mark project as private" plus that filter. No agreed design to implement yet. |
| #1919 Push approval links lose their destination after sign-in (Bug) | open PR **#1920** (andypols)                                         | Already taken.                                                                                                                                                                                                                                   |
| #1931 Diff view WCAG contrast                                        | author: "I'm preparing a PR"                                         | Already taken.                                                                                                                                                                                                                                   |
| #1705 Deleting/renaming a user leaves grants behind                  | **elkampu: "I'd like to take this"** (2026-09-04), milestone 2.5.0   | Already claimed; touches all three sink backends.                                                                                                                                                                                                |
| #1589 authorisedList wildcards                                       | relabelled `enhancement`; jescalada raised licence-approval concerns | Design contested.                                                                                                                                                                                                                                |
| #1914 Wildcard push permissions                                      | maintainer asking for opinions                                       | Design open.                                                                                                                                                                                                                                     |

#1029 is not labelled `bug`, but it is a small, reproducible, testable authorization fix whose direction maintainers already stated, and nobody owns it.

## 2. Duplicate / claim check (2026-11-30)

- #1029: **no assignee, no labels, no linked PR, no "I'll take this"**. Only the two maintainer comments above; last activity 2025-07-26.
- Search for PRs in `finos/git-proxy` mentioning `#1029`: only unrelated dependabot/renovate PRs (number matched by coincidence). No PR touches `canUserCancelPush`.
- `git log upstream/main` for `src/db/index.ts` / `src/service/routes/push.ts`: no recent change to the cancel rule.

## 3. What changed

One commit: `fix(db): only let the pusher or an admin cancel a push`.

**`src/db/index.ts` — `canUserCancelPush`** (only caller: `src/service/routes/push.ts`):

| Who                                                                                                      | Before                          | After                                                       |
| -------------------------------------------------------------------------------------------------------- | ------------------------------- | ----------------------------------------------------------- |
| Admin (`findUser(user).admin`)                                                                           | only if on canPush/canAuthorise | **always**                                                  |
| The pusher (`action.user`, case-insensitive, with `pusherVerified`) still on canPush/canAuthorise        | yes                             | yes                                                         |
| The pusher after losing canPush/canAuthorise                                                             | no                              | no                                                          |
| **Another user** on canPush/canAuthorise                                                                 | **yes**                         | **no**                                                      |
| Recorded user of a record **without** `pusherVerified` (legacy record; `user` may come from commit data) | yes, if on the repo             | **no** (admin only), same as the approve route already does |
| Push does not exist                                                                                      | no                              | no                                                          |

- No changes to the route, response messages, DB backends or config. Only `getPush`, `findUser` and `isUserPushAllowed` are used, and all three exist in fs, mongo and postgres, so sink parity is unaffected.
- `website/docs/configuration/push-identity.md` already says identity decides "whether they may cancel the push later"; no doc change needed.
- The Cypress cancel test (`cypress/e2e/docker/push-details.cy.js`) logs in as the pusher, so it should keep passing. It was **not run** (see §4).

**Tests**

- `test/testDb.test.ts`: the old cancel test became a `describe('canUserCancelPush')` block with dedicated users (pusher, other, admin). It covers a missing push; the pusher with and without canPush, including case-insensitivity; another user on canPush+canAuthorise is denied; a record without `pusherVerified` is denied to its recorded user and allowed to an admin; an admin outside the repo is allowed. Cleanup runs in `finally`/`afterAll`.
- `test/testPush.test.ts` (HTTP): the pusher cancels their own push → 200; a committer cancels someone else's push → 403; an admin cancels anyone's push → 200 (this flips the old "even if admin" → 403 test).

## 4. What ran, results, and what did not run (Node v22.23.5)

| Command                                                                      | Result                                                                                                                                                                                                 |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `npm ci`                                                                     | **Fails on upstream/main**: `package-lock.json` is out of sync with `package.json` (`Missing: typescript@5.9.3 from lock file`). Unrelated to this fix; a candidate for a separate small contribution. |
| `CYPRESS_INSTALL_BINARY=0 npm install`                                       | OK. It modified the local `package-lock.json`, which was **not committed**. Cypress binary not installed (download failed in the sandbox).                                                             |
| `npm run build`                                                              | OK (generate-config-types + build-ui + build-ts).                                                                                                                                                      |
| Full `npm test` (`vitest --run --config test/vitest.config.ts --dir ./test`) | **134 files passed, 14 skipped; 2123 tests passed, 211 skipped, 0 failed.**                                                                                                                            |
| Before/after, `test/testDb.test.ts` + `test/testPush.test.ts`                | With `src/db/index.ts` from upstream/main: **5 failed** / 77 passed (exactly the new behaviour cases). With the fix: **82 passed**.                                                                    |
| `npm run lint`                                                               | 0 errors; 1 pre-existing warning (`cypress/e2e/tagPush.cy.js:65`, `cypress/unsafe-to-chain-command`).                                                                                                  |
| `npm run format:check`                                                       | OK.                                                                                                                                                                                                    |
| `npm run check-types` (`tsc`)                                                | OK.                                                                                                                                                                                                    |
| `commitlint` on the commit                                                   | OK (the pre-commit hook also ran prettier + eslint on the staged files).                                                                                                                               |

**Not run:**

- `npm run test:e2e` (needs Docker).
- Cypress (binary missing).
- The suites skipped by default: Mongo/Postgres `*.integration.test.ts` and `hybridCache.integration.test.ts`. They need a database, and the change does not touch the backends.
- CodeCov.

Gotcha: `test/plugin/plugin.test.ts` only passes **after** `npm run build`, because it imports `dist/`. Without a build it fails 6/6 on clean main as well.

**Config schema:** not modified, so no type or doc regeneration was needed.

### Who did which step

- Main session: orchestration, issue selection, re-running every check above, applying the review fixes, the commit, the push and this handoff.
- A web-fetch subagent read the comment threads of #1415, #1029, #1705 and #1589.
- An implementation subagent wrote the first version of the code and tests.
- An independent review subagent reviewed the diff before the push and found no blocker. Its should-fix (require `pusherVerified`) and its test nits (cleanup in `finally`, `TEST_USERNAME_2` instead of a hard-coded string) were applied.
- The model used for each step is listed in the session's final chat message, not here.

## 5. Issue comment (post **before** the PR)

The change alters behaviour in both directions: committers lose a permission and admins gain one. The issue also has no triage label. Recommendation: comment first, then open the PR after a maintainer reacts, or open it as a draft at the same time.

```markdown
Hi! I'd like to pick this up, following the direction from @kriswest and @jescalada above.

Proposed rule for `canUserCancelPush`:

- **Admins** can cancel any push (today an admin who isn't on the repo gets a 403).
- **Anyone else** can only cancel **their own** push, i.e. when they are the recorded pusher, and only while they still have push/authorise rights on the repo.
- Records written without a verified pusher identity (`pusherVerified` unset) can only be cancelled by an admin, the same way the approve route already refuses them.

No route, response, config or backend changes: it's confined to `canUserCancelPush` in `src/db/index.ts`, plus tests.

One open question: should a pusher who has since lost access to the repo still be able to withdraw their own pending push? I kept the existing requirement (still needs push/authorise rights), but I'm happy to drop it if you prefer.

I have a branch ready with tests and will open a PR if this direction sounds right.
```

## 6. PR title and body

**Title**

```
fix(db): only let the pusher or an admin cancel a push
```

**Body** (follows the repo's PR template)

```markdown
## Description

`POST /api/v1/push/:id/cancel` used `canUserCancelPush`, which allowed **any** user with push or authorise rights on a repository to cancel **any** held push for it, including pushes made by other people. At the same time, an admin who was not listed on the repository could not cancel at all.

Following the direction in the issue, `canUserCancelPush` now allows:

- **admins**, for any push;
- **the recorded pusher**, for their own push, while they still have push or authorise rights on the repository.

Records without a verified pusher identity (`pusherVerified` unset, where `user` may come from the pushed objects) can only be cancelled by an admin. This matches how the approve route already refuses such records.

The change is confined to `canUserCancelPush` in `src/db/index.ts`. It only uses `getPush`, `findUser` and `isUserPushAllowed`, so the fs, mongo and postgres backends stay at parity. The route, response messages and config are unchanged.

**Behaviour change for reviewers:** a committer who is not the pusher now gets `403` when cancelling, and an admin who is not on the repository now gets `200` (the previous test `should not allow a non-committer to cancel a push (even if admin)` encoded the old behaviour and was flipped).

**Out of scope, possible follow-up:** the UI requests `GET /api/v1/push/:id/permissions`, which no route serves, and falls back to `canCancel: true`. So the Cancel button is still shown to users who will now get a 403. I can open a separate issue for that.

AI assistance: I used Claude Code to help explore the codebase, draft the change and the tests, and review the diff. I reviewed, ran and verified everything before submitting.

## Related Issue

Resolves #1029

## Checklist

### General

- [x] I have read the [CONTRIBUTING.md](../CONTRIBUTING.md) guidelines
- [x] Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) format
- [x] I have a [FINOS CLA](https://finosfoundation.atlassian.net/wiki/spaces/FINOS/pages/75530375/Contribution+Compliance+Requirements) on file

### Documentation

- [x] Documentation has been added/updated for any new features (no new feature; `website/docs/configuration/push-identity.md` already describes identity deciding who may cancel)

### Configuration

- [ ] If configuration schema (`config.schema.json`) was modified: (not modified)
  - [ ] TypeScript types regenerated (`npm run generate-config-types`)
  - [ ] Schema reference docs regenerated (`npm run gen-schema-doc`)

### Tests

- [x] Tests have been added/updated for new functionality
- [x] Unit tests pass (`npm test`)
- [x] Linting and formatting pass (`npm run lint` and `npm run format:check`)
- [x] Type checks pass (`npm run check-types`)

Unit tests: 2123 passed, 211 skipped (Mongo/Postgres integration suites that need a database). The new cases fail against `main` (5 failures) and pass with this change. e2e/Cypress not run locally.
```

Only tick "I have a FINOS CLA on file" once §7 is done.

## 7. FINOS EasyCLA (Paulo's step)

1. The commit author is `paulo-raoni` with your GitHub account email. **Check that this email is verified on your GitHub account** and is the one you will sign the CLA with. If it is not, change the author before opening the PR (§8).
2. When the PR opens, the EasyCLA bot comments with a link. As an individual contributor, sign the **ICLA** through that link (LF/EasyCLA login with GitHub). If you are contributing on behalf of an employer, you need the employer's CCLA instead, or authorization from the company's CLA manager.
3. Wait for the `EasyCLA` check to turn green. If it stays red because of the email, fix the author and push again.
4. Reference: https://community.finos.org/docs/governance/Software-Projects/easycla

## 8. Commands to open the PR from the fork (on your machine)

Review the branch:

```bash
git fetch https://github.com/paulo-raoni/git-proxy.git fix/cancel-own-push && git log -1 --stat FETCH_HEAD && git diff b79614b FETCH_HEAD
```

Optional: if the CLA email is different, rewrite the author onto a **new** branch, so no force-push is needed (then use `--head paulo-raoni:fix/cancel-own-push-v2` below):

```bash
git checkout -b fix/cancel-own-push-v2 FETCH_HEAD && git commit --amend --no-edit --reset-author && git push -u origin fix/cancel-own-push-v2
```

Comment on the issue (save the §5 text as `issue-comment.md`):

```bash
gh issue comment 1029 --repo finos/git-proxy --body-file issue-comment.md
```

Open the PR (save the §6 body as `pr-body.md`; add `--draft` if you want to wait for the maintainers' reply):

```bash
gh pr create --repo finos/git-proxy --base main --head paulo-raoni:fix/cancel-own-push --title "fix(db): only let the pusher or an admin cancel a push" --body-file pr-body.md
```

Watch the checks:

```bash
gh pr checks --repo finos/git-proxy --watch
```

## 9. Follow-ups (not in this PR)

- `package-lock.json` on upstream/main is out of sync (`npm ci` fails with `Missing: typescript@5.9.3`). This could be its own small PR or issue.
- The UI calls `GET /api/v1/push/:id/permissions`, which has no route, so `canCancel`/`canApproveReject` default to `true` (`src/ui/query/usePushPermissionsQuery.ts`) and the buttons are shown to users who then get a 403.

## 10. Update (2026-12-02)

- PR opened as draft: https://github.com/finos/git-proxy/pull/1933
- EasyCLA reported "UNKNOWN COMMIT AUTHOR": the commit email was not linked to the GitHub account.
- With Paulo's explicit approval, the commit author was rewritten to the GitHub noreply address and `fix/cancel-own-push` was force-pushed with lease: `4ded45a` → `1cbda3d` (identical tree, author/committer change only).
- Remaining: Paulo signs the ICLA via the EasyCLA link once the check re-runs (comment `/easycla` on the PR if it does not re-run by itself).
