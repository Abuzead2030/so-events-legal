[README.md](https://github.com/user-attachments/files/36775419/README.md)
# SO Planner Mobile

Flutter application for SO Events Planner.

## Requirements

- Flutter stable SDK
- Dart 3.12 or newer
- Android SDK
- Firebase project with Android application registration

## Setup

```powershell
cd apps/mobile
flutter pub get
flutter analyze
flutter test
```

## Run

```powershell
flutter run -d chrome
flutter run -d <android-device-id>
```

## Firebase

The Android app uses `android/app/google-services.json`, and Dart initialization uses `lib/firebase_options.dart`.

Before production:

1. Enable Email/Password and Google in Firebase Authentication.
2. Register the Android SHA-1/SHA-256 fingerprints in Firebase.
3. Ensure `google-services.json` contains a Web OAuth client (`oauth_client.client_type = 3`). Re-download it after enabling Google Sign-In. As an alternative, pass `--dart-define=GOOGLE_SERVER_CLIENT_ID=<web-client-id>` to Flutter.
4. Enable Facebook in Firebase Authentication and configure its App ID/Secret and OAuth redirect URI in the Firebase and Meta dashboards.
5. Replace the Facebook App ID and Client Token placeholders in `android/app/src/main/res/values/facebook_auth.xml` and `ios/Runner/Info.plist`; register the Android package and signing key hash in Meta.
6. Create and configure Firestore and Cloud Storage, then deploy `firestore.rules` and `storage.rules`.
7. Provision `admin` and `worker` custom claims through a trusted server. The client only creates customer accounts.

See `docs/PRODUCTION_SETUP.md` for release requirements.

## Android release

Copy `android/key.properties.example` to `android/key.properties`, generate an upload keystore, and update the example values.
Never commit `android/key.properties` or the keystore file.

```powershell
flutter build appbundle --release
flutter build apk --release
```
