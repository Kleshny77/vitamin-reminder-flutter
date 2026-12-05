# Vitamin Reminder

[Русский](README.md) · **English**

A Flutter app for organizing vitamin intake. Choose a supplement from the catalog, set a schedule, receive reminders, and log completed doses. The project includes iOS, Android, and macOS builds.

See [docs/PROJECT.md](docs/PROJECT.md) for the product description, the problems it addresses, and its user benefits.

---

## Quick start

### 1. Requirements

- [Flutter](https://docs.flutter.dev/get-started/install) on the stable channel.
- For iOS or macOS, install Xcode and accept the license (`sudo xcodebuild -license`).
- For Android, install Android Studio or the SDK and have an emulator or device available.

Check your environment with Flutter:

```bash
flutter doctor
```

### 2. Clone and install dependencies

```bash
git clone https://github.com/Kleshny77/vitamin-reminder-flutter.git
cd vitamin-reminder-flutter
flutter pub get
```

### 3. Configure Firebase for authentication and the catalog

1. Install the [Firebase CLI](https://firebase.google.com/docs/cli), for example with `brew install firebase-cli`, then run `firebase login`.
2. Install FlutterFire CLI and configure it from the project root.

```bash
dart pub global activate flutterfire_cli
export PATH="$PATH:$HOME/.pub-cache/bin"
flutterfire configure
```

In the prompt, choose your Firebase project and select the iOS, Android, and macOS platforms. FlutterFire generates `lib/firebase_options.dart`.

3. Open your project in the [Firebase Console](https://console.firebase.google.com), go to **Authentication → Sign-in method**, and enable **Email/Password**.

Until Firebase is configured, the app shows a setup guide in place of sign-in.

### 4. Run the app

List available devices:

```bash
flutter devices
```

Run the command for your target:

```bash
# iOS (open Simulator first)
flutter run -d ios
# If several devices are available: flutter run -d "iPhone Air"

# Android (emulator or USB device)
flutter run -d android

# macOS
flutter run -d macos

# Browser (for testing)
flutter run -d chrome
```

---

## Build

```bash
flutter build ios
flutter build macos
```

Use Xcode for signing and uploading builds.

---

## Features

- **Authentication.** Welcome, email and password registration and sign-in, and password recovery through Firebase Auth.
- **Profile.** First name, last name, email, and avatar through Firestore and Storage.
- **Supplement cabinet.** A Firestore catalog of 20 popular vitamins. Add an item from the catalog or create your own, then set its name, form, dose, and intake time. Edit or remove items as needed.
- **Schedule.** Calendar, daily doses, taken or missed status, and local notifications.
- **Statistics.** Monthly statistics for each reminder.
- **Onboarding.** Hints during the first visit.
- **Analytics.** Firebase events for successful and failed sign-in and registration attempts.

---

## Code quality and tests

- **Linting and formatting.** The app uses `flutter_lints` in `pubspec.yaml` and `analysis_options.yaml`. Run `dart format` to format the code and `flutter analyze` to check it.
- **Tests.** Unit tests cover authentication domain logic. Widget tests cover the sign-in and registration screens and workflows. Run `flutter test`.
- **Architecture.** The app has Domain, Data, and Presentation layers. `main.dart` assembles dependencies and the UI works with abstractions such as `AuthRepository`.

---

## Common issues

- **No iOS or Android devices.** Start a simulator or emulator and run `flutter devices` again.
- **Simulator error (device's data is no longer present).** Run `xcrun simctl delete unavailable` to remove unavailable simulators.

---

## Flutter documentation

- [Flutter documentation](https://docs.flutter.dev/)
- [Lab: build your first app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook](https://docs.flutter.dev/cookbook)

## Firebase data access

Apply the [Firestore rules](firestore.rules) to your own Firebase project. The vitamin catalog is read-only and reminders are restricted to their owners. In Google Cloud, check that client keys are restricted to Firebase services, and verify the active rules version in Firebase Console after deployment.
