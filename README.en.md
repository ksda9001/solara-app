# Solara App — Android client prototype

[简体中文](README.md)

An Android client prototype for Solara. It uses Kotlin and Jetpack Compose as a native container and loads the web player inside a WebView. Related web project: [Solara](https://github.com/ksda9001/Solara).

## Implemented behavior

- Compose UI integrated with an Android WebView.
- Web navigation, hardware back handling, and full-screen web content handling.
- JavaScript, DOM storage, and browser console logging.
- Application icons and light/dark theme resources.

This is not an independent music decoder: catalog, playback, authorization, and network behavior depend on the loaded website.

## Build

Use Android Studio compatible with the Gradle configuration, JDK 17 or compatible, and Android SDK 35. Gradle declares minimum Android API 24 and target API 35.

```sh
./gradlew assembleDebug
```

On Windows run `gradlew.bat assembleDebug`. A successful debug build normally appears in `app/build/outputs/apk/debug/`. No build or installation was performed in this documentation review.

## Security notes

The current WebView prototype includes permissive SSL-error handling and mixed-content settings; it is unsuitable for handling account credentials, sensitive data, or untrusted websites in production. Restore strict TLS verification, restrict content origins, and review the WebView configuration before a release. Only play audio you have permission to use.

## Layout

| Path | Purpose |
| --- | --- |
| [MainActivity.kt](app/src/main/java/com/nornsinteractive/solara/MainActivity.kt) | Main Compose/WebView entry point |
| [app/build.gradle.kts](app/build.gradle.kts) | Version, SDK levels, dependencies |
| [gradle/libs.versions.toml](gradle/libs.versions.toml) | Dependency version catalog |
| [app/src/main/res](app/src/main/res) | Android resources, icons, themes |

## License

There is no standalone license file. Do not assume the web project's separate license automatically applies here.
