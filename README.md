# SportAgent

SportAgent is an Android application built with Java and Gradle. The project follows a standard Android Studio structure and includes multiple UI sections such as Home, Gallery, and Slideshow.

## Features

- Native Android application
- Java-based source code
- Gradle build system
- Navigation-based user interface
- Separate fragments and view models for different app sections
- Custom drawable and layout resources

## Tech Stack

- Java
- Android SDK
- Gradle
- Android Studio

## Project Structure

```text
SportAgent/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/sportagent/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/
│   │   └── test/
│   ├── build.gradle
│   └── proguard-rules.pro
├── gradle/
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle
```

## Getting Started

### Prerequisites

Make sure you have installed:

- Android Studio
- Android SDK
- JDK compatible with the project's Gradle version
- Git

### Run the Project

1. Clone the repository:

```bash
git clone https://github.com/VasilisMouratidis/SportAgent.git
```

2. Open the project in Android Studio.

3. Let Android Studio sync the Gradle files.

4. Connect an Android device or start an emulator.

5. Click **Run**.

## Build from Terminal

On Windows:

```bash
gradlew.bat assembleDebug
```

On macOS/Linux:

```bash
./gradlew assembleDebug
```

The generated APK will be located in:

```text
app/build/outputs/apk/debug/
```

## Git Ignore Notes

The repository should not include local, generated, or machine-specific files such as:

```text
.gradle/
build/
app/build/
.idea/
local.properties
*.iml
*.apk
*.aab
*.jks
*.keystore
```

These files are ignored because they are either generated automatically or contain local configuration.

## License

This project is currently not licensed. Add a license if you plan to publish or distribute it.
