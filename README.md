# Passport Kiosk Self-Service Check iOS Swift, a small integration example

> Confirm a traveller at a self-service passport kiosk.

**Engine:** On-device engine (framework)  
**Deployment:** Offline on device  
**Language:** Swift  
**SDK repo:** [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS)

## Run it

1. Open the folder in Xcode 15 or newer.
2. Add `facerecognitionsdk.framework` as Embed & Sign.
3. Set your license key in `Verifier.swift`.
4. Run on a physical iPhone.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## How it works

```
Camera  ->  App (Swift)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `App/CheckView.swift`
- `App/FaceVerifier.swift`
- `App/Info.plist`

## About the use case

Kiosks need a live face match and a document read. Show the result on screen and hand off to staff on failure.

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [Face-Recognition-SDK-iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS docs.
