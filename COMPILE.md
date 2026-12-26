# Compiling RadioPlayer

This repo contains only the Swift sources (`RadioPlayer/`), not an Xcode
project. You create the project once in Xcode, drop these files in, and
build.

## Requirements

- A Mac running macOS with **Xcode** installed (Xcode 15 or newer
  recommended; the code needs iOS 15+ APIs).
- An **Apple ID**. A free account is enough to run on your own iPhone
  (the app expires after 7 days on a free account). No paid developer
  membership is needed — the stream is public and uses no entitlements
  beyond background audio.
- An iPhone or the iOS Simulator. The simulator plays audio too, but
  background playback is only meaningful on a real device.

## Step 1 — Create the Xcode project

1. Open Xcode → **Create New Project…** (or File → New → Project).
2. Choose **iOS → App** and click **Next**.
3. Fill in:
   - **Product Name:** `RadioPlayer`
   - **Organization Identifier:** anything unique, e.g. `org.0hex01`
     (the bundle ID becomes `org.0hex01.RadioPlayer`)
   - **Interface:** SwiftUI
   - **Language:** Swift
   - **Storage:** None (uncheck Core Data, tests optional)
4. Save it anywhere outside this repo.

## Step 2 — Replace the generated sources

Xcode generates `RadioPlayerApp.swift` and `ContentView.swift` in the
project's `RadioPlayer/` group. Replace them with this repo's files:

```sh
cd /path/to/YourNewProject/RadioPlayer/RadioPlayer   # the group folder
cp /path/to/iphone-radio-player/RadioPlayer/*.swift .
```

Or in Xcode: delete the two generated files (Move to Trash), then drag
`RadioPlayer/RadioPlayerApp.swift` and `RadioPlayer/ContentView.swift`
from this repo into the project navigator's `RadioPlayer` group.
Check **"Copy items if needed"** and add them to the **RadioPlayer**
target when prompted.

## Step 3 — Enable background audio

So playback continues when the screen locks or you switch apps:

1. Select the project (blue icon) → the **RadioPlayer** target →
   **Signing & Capabilities** tab.
2. Click **+ Capability** → add **Background Modes**.
3. Tick **Audio, AirPlay, and Picture in Picture**.

(Equivalent: add `audio` to the `UIBackgroundModes` array in Info.plist.)

## Step 4 — Set signing and deployment target

1. Still in the target settings → **Signing & Capabilities**: enable
   **Automatically manage signing** and pick your Apple ID under
   **Team**.
2. **General** tab → **Minimum Deployments**: set **iOS 15.0** or later.

## Step 5 — Build and run

### On your iPhone

1. Plug the iPhone in (or use Wi-Fi after first pairing), unlock it,
   and tap **Trust** if asked.
2. In Xcode's device picker (top bar), select your iPhone.
3. **Product → Run** (⌘R). On a free account the first launch may fail
   until you approve the certificate on the phone:
   **Settings → General → VPN & Device Management → your Apple ID →
   Trust**, then run again.
4. Press **Play** — you should hear the stream. Lock the screen to
   confirm background audio keeps playing.

### On the Simulator

Pick any iPhone simulator in the device picker and press ⌘R.
Background-audio locking isn't testable there; audio itself works.

## Command-line build (optional)

Once the `.xcodeproj` exists you can also build from a terminal:

```sh
# Simulator build (no signing needed)
xcodebuild -project RadioPlayer.xcodeproj -scheme RadioPlayer \
    -destination 'platform=iOS Simulator,name=iPhone 15' build

# Device build (needs a signing team configured in the project)
xcodebuild -project RadioPlayer.xcodeproj -scheme RadioPlayer \
    -destination 'generic/platform=iOS' build
```

## Notes

- No dependencies, CocoaPods, or Swift packages — just `SwiftUI`,
  `AVFoundation`, and `MediaPlayer`.
- The stream URL is hardcoded in `RadioPlayer.streamURL`
  (`https://radio.primarymail.org/0hex01.mp3`) and needs no token.
- If the app name matters for the home screen, the display name comes
  from the target's **Display Name** (General tab) — set it to
  `RadioPlayer` or `0hex01 RADIO` as you like.
