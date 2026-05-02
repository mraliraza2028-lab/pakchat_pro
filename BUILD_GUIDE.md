# PakChat Pro: Build Guide

This guide provides instructions on how to set up the development environment, build, and run the PakChat Pro Flutter application.

## 1. Prerequisites

Before you begin, ensure you have the following installed:

*   **Flutter SDK**: Version 3.22.0 or later.
    *   If Flutter is not installed, follow the official installation guide: [Flutter Installation Guide](https://flutter.dev/docs/get-started/install)
*   **Android Studio** or **VS Code**: With Flutter and Dart plugins installed.
*   **Java Development Kit (JDK)**: Version 11 or later.
*   **Android SDK**: Installed via Android Studio.
*   **Xcode** (for iOS development on macOS): Version 15.0 or later.

## 2. Project Setup

1.  **Navigate to the project directory**:

    ```bash
    cd pakchat_pro
    ```

2.  **Get Flutter dependencies**:

    ```bash
    flutter pub get
    ```

3.  **Run Flutter Doctor** to check for any remaining issues:

    ```bash
    flutter doctor
    ```
    Address any issues reported by `flutter doctor` before proceeding.

## 3. Firebase Setup

PakChat Pro uses Firebase for authentication, database, and storage. You need to set up a Firebase project and integrate it with your Flutter application.

1.  **Create a Firebase Project**:
    *   Go to the [Firebase Console](https://console.firebase.google.com/).
    *   Click 

    *   Click "Add project" and follow the steps to create a new project.

2.  **Add Android App to Firebase**:
    *   In the Firebase console, click the Android icon to add an Android app.
    *   Follow the instructions to register your app, download the `google-services.json` file, and place it in `android/app/` directory of your Flutter project.
    *   Add the necessary Firebase SDKs to your Android `build.gradle` files as instructed by Firebase.

3.  **Add iOS App to Firebase**:
    *   In the Firebase console, click the iOS icon to add an iOS app.
    *   Follow the instructions to register your app, download the `GoogleService-Info.plist` file, and place it in `ios/Runner/` directory of your Flutter project.
    *   Add the necessary Firebase SDKs to your iOS project as instructed by Firebase.

4.  **Enable Firebase Services**:
    *   **Authentication**: Enable Email/Password and Phone authentication methods in the Firebase Authentication section.
    *   **Firestore**: Create a Cloud Firestore database in "production mode" or "test mode" (for development).
    *   **Storage**: Set up Firebase Storage with appropriate security rules.
    *   **Cloud Functions**: If using Cloud Functions, set up your development environment for Node.js and deploy functions as needed.

5.  **Uncomment Firebase Initialization in `main.dart`**:
    *   Open `lib/main.dart` and uncomment the line `await Firebase.initializeApp();`.

## 4. Running the Application

### 4.1. On Android Emulator/Device

1.  Ensure an Android emulator is running or an Android device is connected and recognized by `flutter doctor`.
2.  Run the app:

    ```bash
    flutter run
    ```

### 4.2. On iOS Simulator/Device (macOS only)

1.  Ensure an iOS simulator is running or an iOS device is connected and recognized by `flutter doctor`.
2.  Run the app:

    ```bash
    flutter run
    ```

### 4.3. Building for Production

#### Android (APK/AppBundle)

To build a release APK:

```bash
flutter build apk --release
```

To build an AppBundle (recommended for Google Play Store):

```bash
flutter build appbundle --release
```

The output files will be located in `build/app/outputs/flutter-apk/` and `build/app/outputs/bundle/` respectively.

#### iOS (IPA)

To build a release IPA (requires Xcode and an Apple Developer account):

```bash
flutter build ipa
```

The output file will be located in `build/ios/archive/`.

## 5. Source Code Structure

The project follows a modular structure to enhance maintainability and scalability:

```
pakchat_pro/
├── lib/
│   ├── api/                  # API service integrations (e.g., Firebase wrappers)
│   ├── auth/                 # Authentication-related screens, blocs, and services
│   ├── avatars/              # 3D avatar selection and customization logic/UI
│   ├── calls/                # Audio/Video calling logic and UI
│   ├── chat/                 # Chat screens, message models, blocs, and services
│   ├── common/               # Reusable widgets, utilities, constants
│   ├── core/                 # Core app services (e.g., dependency injection, routing)
│   ├── data/                 # Data models, repositories, local storage (Hive)
│   ├── groups_channels/      # Super Groups and Channels logic/UI
│   ├── home/                 # Main navigation and home screen
│   ├── main.dart             # Application entry point
│   ├── models/               # Data models (user, message, group, channel, status)
│   ├── notifications/        # Notification handling logic
│   ├── services/             # Background services, push notification handlers
│   ├── status/               # Status feature logic and UI
│   ├── themes/               # Dark/Light mode themes and styling
│   └── utils/                # Helper functions and extensions
├── assets/
│   ├── images/               # Static images
│   ├── 3d_models/            # 3D avatar models (glTF/GLB)
│   └── fonts/
├── pubspec.yaml              # Project dependencies and metadata
├── README.md
└── ...
```

---

**Author**: Manus AI
**Date**: May 01, 2026
