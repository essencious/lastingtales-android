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

## Ways of working

- One issue, one branch, one small PR. Build only what the owner names. The
  owner reviews and merges.
- Name branches `feat/<short-name>` or `bug/<short-name>`, from the latest
  `origin/main`.
- Keep each PR to at most 200 changed lines of code. Tests, docs, the Gradle
  wrapper, and drawables converted from supplied artwork don't count.
- PR descriptions start with `Closes #N` and have **Summary**, **Files**,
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
- Release and signing jobs never run on pull requests.
