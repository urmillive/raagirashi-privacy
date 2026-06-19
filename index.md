# RaagiRashi Privacy Policy

_Effective: 2026-06-19_

RaagiRashi is a fully on-device app. There is no backend, no user accounts,
no analytics, no crash reporter, and no collection, transmission, sale, or
sharing of any personal data.

## What the app stores

All data lives only on your device, in app-local storage (AsyncStorage):

- **Selected rashi** — one of the 12 western tropical zodiac signs, or `null`
- **Language preference** — `hinglish`, `english`, or `hindi`
- **Favorite track ids** — local-only references to the track entries embedded
  in the app

That is the entire dataset. Nothing else is persisted. Uninstalling the app
removes everything.

## What we do NOT collect

We do **not** collect, log, transmit, or share:

- Your name, email address, phone number, age, gender, location, or any
  other personal identifier
- Listening history, play counts, track-tap events, time-on-screen, or any
  in-app analytics
- Device identifiers, advertising IDs, or any cross-app data
- Crash reports or telemetry

There is no SDK in this app that does so on our behalf either.

## What the app computes

The "today's vibe" card on the Home screen is computed locally from:

- The current weekday (Sun – Sat)
- The current moon phase (computed deterministically on-device from a
  reference new-moon timestamp)

Every calculation happens on your device. No coordinates, dates, or readings
are sent over the network.

## YouTube hand-off

When you tap a track row, RaagiRashi builds a YouTube search URL
(`https://www.youtube.com/results?search_query=…`) and asks your system
to open it. This is done via Android's `Linking.openURL` — the request
leaves the app and is handled by the YouTube app or your default browser,
which have their own privacy policies. RaagiRashi does not fetch YouTube,
does not embed YouTube, and does not see what plays after the hand-off.

## Permissions we request

- **INTERNET** — used solely to hand off YouTube search URLs to your system
  browser/app via `Linking.openURL`. We do not make any direct network calls
  from inside the app.
- **VIBRATE** — used only to provide a small haptic tap when you change
  settings or tap a track row.

We do **not** request location, camera, microphone, contacts, storage,
notifications, or any other sensitive permission.

## External services

None. The app does not communicate with any server, API, analytics
provider, ad network, crash reporter, or marketing SDK that we own or
operate.

## Children

RaagiRashi does not knowingly collect data from anyone, including children.
The app stores only the settings you set yourself.

## Changes to this policy

If we change this policy, the effective date at the top will move. The
current version is always at
[urmillive.github.io/raagirashi-privacy](https://urmillive.github.io/raagirashi-privacy/).

## Contact

Questions: urmillive@gmail.com
