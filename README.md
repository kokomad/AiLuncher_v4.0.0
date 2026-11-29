# Ai luncher — Version 4.0.0 "Living Art"

Android launcher built with Kotlin + Jetpack Compose, redesigned around 19 gold / jade / porcelain / paper-cut artworks.

## Developer
- **Name:** khader abo salha
- **Email:** mankhader@gmail.com

## New in 4.0.0
- **Art-driven design:** 19 built-in artworks (res/drawable-nodpi). The accent color, text color and glass style adapt automatically to the selected artwork.
- Cinematic background: slow Ken-Burns zoom, accelerometer parallax, floating gold dust, cross-fade between artworks, adjustable dimming.
- **Artwork gallery** with one-tap "set as system wallpaper" and a **Living Art live wallpaper** that animates the selected artwork.
- Home: live clock, daily card (greeting, battery, next alarm), search pill, "most used" row, pinned apps and a smart dock (phone / messages / camera / browser detected from the device defaults).
- App drawer with A–Z sections, fast scroller, and tolerant search (Arabic normalization, synonyms such as "كاميرا" → camera, typo tolerance).
- Long-press menu on every icon: pin, dock, lock, hide, app info, uninstall.
- Icon shape (circle / squircle / square), icon size, columns, labels, RTL toggle.
- Local assistant understands commands like "افتح الكاميرا" or "غيّر الخلفية" and can fall back to a web search.
- **Backup & restore** of all settings to a JSON file (export + import).
- Back-button navigation, edge-to-edge UI, icons loaded off the main thread, auto-refresh when apps are installed/removed.

## Not yet implemented
- Live weather (needs network permission + provider), notification badges, icon packs, cloud sync, remote generative AI.

## Build
Android Studio, JDK 17, Android SDK 35 → `gradle assembleDebug`
(APK: `app/build/outputs/apk/debug/app-debug.apk`). GitHub Actions workflow included.

## Install as default launcher
Settings → Apps → Default apps → Home app → **Ai luncher** (or use the button inside the app settings).

## Privacy
Everything runs on the device. Hidden apps are hidden only inside this launcher. App lock uses Android's biometric prompt.

## License
MIT — see `LICENSE`.
