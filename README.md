# Voicy

Voicy is a Swift menu bar app for dictating WhatsApp messages on a Mac with `Control+Space`. It transcribes speech on the Mac, matches the name against your Contacts, and lets you review the recipient and edit the message before sending.

## Requirements

- A Mac with Apple silicon running macOS 26 or later.
- Xcode 26 or its Command Line Tools, with the macOS 26 SDK.
- WhatsApp Desktop installed and signed in.
- Microphone, Speech Recognition, and Contacts permissions. Voicy requests these when it starts.
- Optional Accessibility permission lets Voicy submit the message after you confirm. Without it, open WhatsApp and check that the chat and message are correct before pressing Enter.
- To use Right Option as a second push-to-talk key, grant Voicy Input Monitoring in System Settings, then quit and relaunch Voicy.

Voicy uses Apple's on-device Speech framework and opens chats in WhatsApp Desktop. It reads no API key.

## Build and run

From the repository root, build a locally signed debug bundle.

```sh
VOICY_SIGN_ID=- ./build.sh debug
```

Open `dist/Voicy.app` from Finder. Grant the requested permissions and look for the microphone in the menu bar. Hold `Control+Space`, say "message Alex that I'll be late" with a name from your Contacts, and release the keys. Check the recipient and message on the confirmation card before choosing Send.

The command above uses ad hoc signing. macOS may ask for permissions again after a rebuild. For a stable signing identity, see the [signing instructions](REPO-HYGIENE.md#stable-signing).

## Tests

```sh
swift build
.build/debug/Voicy --unit-tests --test-stress
```

The executable runs the test suites directly. GitHub Actions runs the same commands on macOS 26. The suites cover parsing, contact matching, text cleanup, and send checks with fixtures. Live microphone capture and actual WhatsApp delivery require manual testing.

## Limitations

- Speech recognition depends on the languages installed on the Mac. It can mishear names and message text.
- Automatic sending depends on WhatsApp Desktop exposing its composer through Accessibility. A closed window or an existing draft can prevent submission. Voicy reports "Message sent" when it can read the composer after submission and the full expected message no longer appears in it. The composer may still contain other text. Delivery remains unverified.
- Incoming voice-note transcription, Telegram, and iMessage are outside the app's current messaging flow.
- The project has no notarized release.

[MIT license](LICENSE)
