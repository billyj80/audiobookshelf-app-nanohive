# Audiobookshelf Android App, NanoHive Edition

An unofficial Android version of the [Audiobookshelf mobile app](https://github.com/advplyr/audiobookshelf-app), restyled after the [NanoHive Audiobookshelf Theme](https://github.com/rodzalendo/nanohive-abs-theme). It is not affiliated with either project.

You need your own Audiobookshelf server to use it.

## What’s different from the original app

**Look**

- Warm dark colour scheme with a gold accent, Merriweather headings and rounder corners
- 12 base colours for the dark theme and 6 accent colours, chosen in Settings
- New launcher icon and logo, and a restyled side menu

**Home and reading**

- A swipeable carousel of up to 6 books you’re in the middle of
- Redesigned ebook reader settings: five page colours (Auto, Paper, White, Dark, Black), one page, two pages or scrolling, line spacing, margins, justified and bolder text
- Extra reading fonts: Literata, Merriweather, Atkinson, Lexend and OpenDyslexic

**Ratings and reviews**

- Star ratings and short reviews on book pages, shared with other users of your server
- Goodreads community score, where the server has it set up

**Translations**

- More of the app’s text can now be translated, including the Android Auto menu titles, with Polish updates

## Connecting to your server

The app works with a standard Audiobookshelf server. **Ratings and reviews need the NanoHive proxy**: enter the proxy’s address as the server address in the app. Without it, the ratings panel stays hidden.

The Goodreads score also needs NanoHive’s optional helper container. See the [NanoHive setup instructions](https://github.com/rodzalendo/nanohive-abs-theme#good-to-know).

## Build

Based on app version 0.14.3-beta. This edition is for Android 7.0 (API 24) or later; the iOS project is not included.

You need Node.js (20 or later), JDK 21 and Android Studio with Android SDK 36.

```bash
npm ci
npm run sync            # builds the web app and copies it into the Android project
npx cap open android    # then run from Android Studio
```

To build a debug APK from the command line instead:

```bash
cd android
./gradlew assembleDebug   # Windows: gradlew.bat assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/`.

## Credits and licences

- [Audiobookshelf app](https://github.com/advplyr/audiobookshelf-app) by advplyr, GPL-3.0. This edition is a derivative and is distributed under the same licence (see `LICENSE`).
- [NanoHive Audiobookshelf Theme](https://github.com/rodzalendo/nanohive-abs-theme) by rodzalendo, MIT. The licence text is available in that repository.
- Font licences are in `static/fonts/Merriweather/LICENSES.txt` and `static/fonts/reader/LICENSES.txt`.
