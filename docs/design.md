# Design

The agreed design for the first version. The mockups in [`mockups/`](mockups/)
show the look. **Where a mockup and this page differ, this page wins.**
Titles, numbers and other app icons in the mockups are sample content, and
screens 08 and 11 are drawn by Android, so they aren't ours to build.

## Parts

- **App shell:** a Trusted Web Activity (TWA) showing the live website, so
  website changes need no new APK. Not a WebView: a WebView has a separate
  sign-in.
- **Widget and its screens:** native Kotlin, with Jetpack Glance for the widget.
- **Updater:** reads the latest version from this repo's Releases.
- Minimum Android version: 8.0 (API 26).
- Application ID: `io.github.lastingtales`, for good.

## Widget

- Two sizes: **Wide (4×1)** and **Square (2×2)**.
- Each widget follows one journey, which the user picks. Any type with
  chapters or episodes can be picked. Movies can't.

| State | Wide | Square | Button |
| --- | --- | --- | --- |
| Ready | "Chapter 12 of 140" | "Chapter", large number | +1 |
| Tapped, not sent yet | "Episode 25" | "Episode", 25 | Undo and +1 |
| Saved (shown briefly) | "Saved · episode 25" | "Saved" | +1 |
| No connection | "Ep 21 · not synced" | "Not synced" | Undo and +1 |
| Changed elsewhere | The latest number | The latest number | +1 |
| Last one reached | "Episode 30 of 30" | "Episode", 30 | **Finish** |
| Finished, paused or dropped | "Finished" and so on | Same | **Choose another** |
| Signed out | "Sign in to update" | "Sign in" | **Sign in** |
| Journey deleted | "Journey removed" | "Removed" | **Choose another** |

- **Finish** opens the website at that journey's finish step. The widget never
  finishes a journey itself.
- Tapping anywhere else on the widget opens the journey on the website.
- With no total, or an ongoing title: "Chapter 12", no bar, never **Finish**.
- Reaching the total stops +1, even before the change is sent.

## Saving

1. A tap changes the number at once and is stored on the phone.
2. Each tap restarts a **one minute** timer.
3. When it ends, one request per journey sends the **amount** and the
   **starting number** ("+5 from 87"), with a unique ID and the time of the
   last tap.
4. A retry reuses the same ID and content, so it counts once.

- **Undo** clears the taps that haven't been sent. It works only on the phone
  and makes no request. Once a request has started, Undo is gone.
- Taps made while a request is running go into the next batch.
- With no connection, taps wait as one total per journey. Undo works until it
  is sent.
- If progress changed elsewhere, the server refuses. The widget drops the
  unsent taps and shows the latest number, so nothing is counted twice.
- "Saved" shows only after the server confirms.
- Opening the app sends waiting taps straight away.
- Android may run the timer late. Nothing may depend on exact timing.
- The server joins updates within 30 minutes into one timeline entry. The app
  does nothing for this.

## When the app contacts the API

Only:

1. to send taps (the reply has the latest progress)
2. when the app is opened, if the last refresh was over 15 minutes ago
3. when a journey picker is opened, under the same 15 minute rule
4. when the user asks for a refresh in **Your widgets**
5. once a day

One request covers every widget. There is no polling.

## Look

- The server sends the user's light and dark theme colours with their
  journeys. The widget follows the phone's light or dark mode. Until the first
  reply, it uses the default colours in the mockups.
- Widget text uses the phone's own font.
- 28dp corners. Buttons are at least 48dp.
- Long titles stay on one line, ending in "…".
- Buttons are labelled with the action and title, such as "Add one chapter to
  死亡万花筒".

### Baozi

Whole days since the last update, in the user's time zone. Worked out on the
phone, with no request.

| Days | File in `baozi/` |
| --- | --- |
| 0–3 | `1-happy-0-to-3-days.svg` |
| 4–7 | `2-half-cup-4-to-7-days.svg` |
| 8–13 | `3-empty-cup-8-to-13-days.svg` |
| 14–20 | `4-side-eye-2-weeks.svg` |
| 21–27 | `5-shouting-3-weeks.svg` |
| 28–34 | `6-fuming-4-weeks.svg` |
| 35 or more | `7-on-fire-5-weeks-plus.svg` |
| Just tapped or saved | `8-forgiven-just-updated.svg` |

- Always happy for ongoing titles, titles with no total, and finished ones.
- Not shown for paused or dropped journeys.
- Doesn't animate, and is hidden from screen readers.

## Connecting the widget

The widget can't use the website's sign-in, so it has its own: OAuth
authorization code flow with PKCE as a public client, opened in the browser
(Custom Tab), returning through a verified `https` App Link. Tokens are kept
encrypted with a key in the Android Keystore, never logged, and excluded from
backups. Refresh tokens rotate, so only one refresh may run at a time.

The website draws the permission screen (06). The widget may see journeys in
progress and the colour theme, and add progress.

## Updates

- Releases are built from `main` and signed by GitHub Actions, then published
  here with a small `latest.json`. How versions reach `main` is in `CLAUDE.md`.
- The app checks that file at most once a day. A newer version shows **Update
  available** with **Update** and **Later**. Below the minimum version,
  **Later** isn't offered.
- Every release uses the same signing key.
