# ULTRON APK build guide

## GitHub Actions (no PC required)
1. Upload this project to a GitHub repository.
2. Open **Actions** → **Build ULTRON APK**.
3. Tap **Run workflow**.
4. When it finishes, open the workflow run and download the **ULTRON-release** artifact.

## Codemagic
1. Connect the GitHub repository to Codemagic.
2. Select the `ultron-android` workflow from `codemagic.yaml`.
3. Start a build.
4. Download the generated `app-release.apk` artifact.

## Local Android Studio
Use Android Studio with JDK 17 and Android SDK 35. The project uses Android Gradle Plugin 8.7.3 and Kotlin 2.0.21.
