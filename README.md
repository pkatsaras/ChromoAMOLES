# Chrono AMOLED

A resource-only Watch Face Format 2 watch face for Wear OS 5, designed for the Xiaomi Watch 2 Pro.

## Design
- True black AMOLED background with a subtle graphite outer ring.
- Silver hour and minute hands, orange seconds hand, and orange/silver center pin.
- Five configurable complication positions:
  - Steps (default provider: step count)
  - Heart rate (supports ranged value and short text)
  - Watch battery (default provider: watch battery)
  - Date (default provider: day and date)
  - Weather / text (short or long text)
- WFF version 2; minimum Wear OS 5 / API 34.

## Build and validation
Every push to `main` runs Google's Watch Face Format validator before building the debug APK with Gradle. The workflow publishes the APK as the `Chrono-AMOLED-debug` artifact.

## Install
Download and extract the artifact ZIP, then install the APK on a compatible Wear OS watch using a Wear OS-compatible installer or ADB from a paired computer. The APK must be tested on the target watch to confirm rendering and complication-provider behavior.
