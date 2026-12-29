# CLAUDE.md

This is the Android app and widget for Lasting Tales. Read `docs/design.md`
first. The website, API and database live in a separate private repo.

## This repo is public

Code, history, issues, pull requests and CI logs can be read by anyone.

- Never commit or print signing keys, passwords, tokens or other secrets.
- Keep testers' names and personal details, and private plans, out of
  everything here.
- An APK can be unpacked, so nothing in the app can be secret. The OAuth
  `client_id` is not a secret. There is no client secret.

## Branches and versions

Work goes into a **version branch**, never straight into `main`. `main` holds
only finished versions, and every release is built from it.

1. **Start a version.** The lead makes `version/<x.y.z>` from the latest
   `main`. Its first change sets the new version name and a higher version
   code. There is one version branch open at a time, apart from urgent fixes.
2. **Build issues.** Branch from the latest version branch
   (`feat/<short-name>` or `bug/<short-name>`) and open the PR **into the
   version branch**. The owner reviews and merges.
3. **Finish the version.** When its issues are merged and tested, the lead
   opens one PR from the version branch into `main`, titled
   `Version <x.y.z>`, with short release notes. The owner merges it with a
   **merge commit**, not a squash, so `main` and the version keep one history.
4. **Release.** The owner starts the release job, which builds from `main`
   and tags the commit `v<x.y.z>`. Delete the version branch afterwards.

- **Closing issues:** GitHub closes issues only when a PR reaches `main`. Issue
  PRs start with `Part of #N`. The version PR has one `Closes #N` line for each
  issue in it.
- **Urgent fixes:** make a version branch from `main` with the next patch number
  (such as `0.3.1`), release it, then merge `main` into the open version
  branch and raise its version code if needed.
- Each version has a milestone listing its issues.

## Ways of working

- One issue, one branch, one small PR. Build only what the owner names.
- Keep each PR to at most 200 changed lines of code. Tests, docs, the Gradle
  wrapper, and drawables converted from supplied artwork don't count.
- Issue PR descriptions start with `Part of #N` and have **Summary**, **Files**,
  **Tests and checks** and **Manual test**. Say plainly what was not tested on
  a real phone.
- Keep `docs/design.md` current when behaviour changes.

## Rules for the app

- **Requests cost the owner money or quota.** Contact the API only at the
  moments listed in `docs/design.md`. Never poll.
- The website's API must be live before the app uses it. If an issue needs an
  endpoint that doesn't exist, stop and say so.
- Older versions of the app stay in use, so don't rely on every phone being
  up to date.
- Release and signing jobs run only from `main`, never on pull requests or
  version branches.
- The application ID is `io.github.lastingtales`. It must never change.
