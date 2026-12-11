# Onboarding identity check, Flutter version

Here is a Flutter project in Dart that handles this case. Matches a new hire to the ID they uploaded during onboarding.

HR runs the check once, during the first week, and files the result.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Things to know

The gallery lives on the device, so enrolled faces are gone after an uninstall.

Thanks for reading. Pull requests with small fixes are fine.
