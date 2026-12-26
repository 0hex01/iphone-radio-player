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

## Full command-line recipe (XcodeGen)

Everything below runs in Terminal — no manual clicking through Xcode.
It uses [XcodeGen](https://github.com/yonaskolb/XcodeGen) to generate the
`.xcodeproj` from a spec file.

```sh
# 1. Install XcodeGen (one time)
brew install xcodegen

# 2. Get the sources
git clone https://github.com/0hex01/iphone-radio-player.git
cd iphone-radio-player

# 3. Write the project spec — bundle ID, iOS 15 floor, background audio
cat > project.yml <<'YAML'
name: RadioPlayer
options:
  bundleIdPrefix: org.0hex01
targets:
  RadioPlayer:
    type: application
    platform: iOS
    deploymentTarget: "15.0"
    sources:
      - path: RadioPlayer
    info:
      path: RadioPlayer-Info.plist
      properties:
        CFBundleDisplayName: RadioPlayer
        UILaunchScreen_Generation: true
        UIBackgroundModes: [audio]
        UISupportedInterfaceOrientations: [UIInterfaceOrientationPortrait]
    settings:
      base:
        PRODUCT_BUNDLE_IDENTIFIER: org.0hex01.RadioPlayer
        SWIFT_VERSION: "5.0"
        GENERATE_INFOPLIST_FILE: NO
        CODE_SIGN_STYLE: Automatic
        DEVELOPMENT_TEAM: ""            # free-account team id works; or set yours
        TARGETED_DEVICE_FAMILY: "1,2"   # iPhone + iPad
YAML

# 4. Generate the Xcode project
xcodegen generate

# 5a. Build for the Simulator and launch it
xcodebuild -project RadioPlayer.xcodeproj -scheme RadioPlayer \
    -destination 'platform=iOS Simulator,name=iPhone 15' build

xcrun simctl boot "iPhone 15" 2>/dev/null || true
open -a Simulator
xcodebuild -project RadioPlayer.xcodeproj -scheme RadioPlayer \
    -destination 'platform=iOS Simulator,name=iPhone 15' \
    -derivedDataPath build derivedData
APP=build/Build/Products/Debug-iphonesimulator/RadioPlayer.app
xcrun simctl install booted "$APP"
xcrun simctl launch booted org.0hex01.RadioPlayer

# 5b. Build for a physical iPhone instead — fill in your team ID first:
#     Xcode → Settings → Accounts shows the Personal Team ID, or read it:
#     security find-certificate -c "Apple Development" -p | openssl x509 -subject
xcodebuild -project RadioPlayer.xcodeproj -scheme RadioPlayer \
    -destination 'generic/platform=iOS' \
    DEVELOPMENT_TEAM=YOURTEAMID \
    -allowProvisioningUpdates build

# 6. Install to a connected iPhone (Apple Configurator 2 CLI, cfgutil —
#    or just press Run in Xcode once the project exists)
xcodebuild -project RadioPlayer.xcodeproj -scheme RadioPlayer \
    -destination 'platform=iOS,name=Your iPhone' \
    DEVELOPMENT_TEAM=YOURTEAMID -allowProvisioningUpdates \
    build test-without-building 2>/dev/null || true
```

The generated `RadioPlayer-Info.plist` lands inside `RadioPlayer-Info.plist`
at the repo root — already wired in by the spec (`UIBackgroundModes: [audio]`
is what keeps the stream alive with the screen locked).

If you'd rather not install XcodeGen, steps 1–4 of the GUI guide above
achieve the same result; the `xcodebuild` lines work against either
project.
