# Capture AI Scanner — Android prototype

This is a starter Android Studio project for a Quotex floating overlay.

## Current functions
- Android overlay permission flow
- Floating panel displayed over other apps
- Start/stop overlay service
- Safe placeholder capture button

## Important limitations
- This prototype does NOT capture the screen yet.
- It does NOT analyze Quotex charts or produce BUY/SELL signals.
- A real screen capture feature must use Android MediaProjection and show the system consent prompt.
- Reliable chart analysis needs chart-image processing / validated market data. Do not treat any signal as guaranteed.

## Build
Open this folder in Android Studio and build `app` > `assembleDebug`.
The APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

A GitHub Actions workflow is included to build a debug APK after the project is pushed to GitHub.
