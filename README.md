<!-- Generated from readme.yml by LukeNeedham/ci-workflows (docs/readme.md). Edit readme.yml, not this file. -->
<p align="center">
  <img src="app-icon.png" width="128" alt="TigersGym icon">
</p>

# TigersGym

Tigers Gym, the kickboxing gym in Utrecht, as an app.

## Description

TigersGym is a minimal Android app that wraps [the Tigers Gym website](https://www.tigersgym.nl/), the kickboxing gym in Utrecht, in a
full-screen `WebView`, so it opens like an app. The saves of the page are kept between launches.

## Screenshots

<img src="docs/screenshots/01-Home.png" width="240" alt="Home">

## Getting started as a user

1. Install the latest build from the [AppHub](https://www.lukeneedham.com/apphub) app, or download the APK from the [Releases](https://github.com/LukeNeedham/TigersGym/releases) page.

Requires Android 6.0 (API 23) or newer.

## Getting started as a developer

Requirements: JDK 17 and the Android SDK (platform 36), for example through Android Studio.

```
git clone https://github.com/LukeNeedham/TigersGym.git
cd TigersGym
./gradlew assembleDebug    # the APK is in app/build/outputs/apk/debug/
./gradlew test             # unit tests
```

Every pull request is built by CI, which comments on it with a link to install the APK.

Like all my apps, it follows the shared architecture and conventions (single activity, Jetpack Compose, Navigation 3, MVVM with every page split into a `Page` and a `PageContent`, Koin): see [ci-workflows](https://github.com/LukeNeedham/ci-workflows/blob/main/docs/new-app.md).

- The page and the settings: `WebAppConfig.kt`.
- Icon: `res/drawable-nodpi/ic_launcher_foreground.png` on the `ic_launcher_background` colour in `res/values/colors.xml`.

## Wishlist

What is wanted next is in the [wishlist](https://github.com/LukeNeedham/TigersGym/tree/main/wishlist), one Markdown file per idea.

## License

All rights reserved. See [LICENSE](LICENSE).
