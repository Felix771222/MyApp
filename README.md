# MyApp - Android Native App

Simple native Android app built with Kotlin.

## Build APK in Cloud (GitHub Actions)

### Steps:

1. **Create GitHub Repository**
   ```bash
   # Create repo on github.com, then:
   cd /root/AndroidProjects/MyApp
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/MyApp.git
   git push -u origin main
   ```

2. **Trigger Build**
   - Go to your repository on github.com
   - Click "Actions" tab
   - Select "Build APK" workflow
   - Click "Run workflow"

3. **Download APK**
   - After build completes, go to Actions → Build APK
   - Click on the run
   - Download `app-debug.apk` from Artifacts

### Build Commands (Local x86_64 machine)
```bash
./gradlew assembleDebug    # Debug APK
./gradlew assembleRelease  # Release APK (requires signing)
./gradlew bundleRelease    # App Bundle (.aab) for Play Store
```

### Project Structure
```
MyApp/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/myapp/
│   │   │   └── MainActivity.kt
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   ├── values/
│   │   │   └── mipmap-*/
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── gradle/wrapper/
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew
```

### Requirements
- compileSdk: 34
- minSdk: 24 (Android 7.0+)
- targetSdk: 34
- Java 17
- Gradle 8.2
- Android Gradle Plugin 8.2.0
