# Bag-drop identity check (React Native, TypeScript)

Matches the traveller at a self-service bag drop. Written in TypeScript, targeting React Native.

The kiosk captures a face, matches it to the boarding record, and calls staff on a miss.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## A few caveats

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Full pipeline

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Happy to take fixes — open an issue if something looks off.
