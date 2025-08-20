# ZunoGPT TestFlight Starter (No Mac Needed)

This repo lets you upload a basic **ZunoGPT** app to **TestFlight** using **Codemagic** — so you can install it on your iPhone without a Mac.

## What you need
- Apple Developer account (required by Apple for TestFlight)
- A GitHub account
- The **App Store Connect API key** (create in App Store Connect → Users and Access → Keys)

## 3 steps (5–10 minutes)
1. **Create a GitHub repo** and upload these files (`codemagic.yaml`, `pubspec.yaml`, `lib/main.dart`).
2. Go to **codemagic.io** → Add App → connect your GitHub repo → choose **iOS Release** workflow.
3. In Codemagic:
   - **Code signing**: choose **Automatic** and log in with your Apple ID.
   - **Publishing → App Store Connect**: add API **Issuer ID**, **Key ID**, upload the `.p8` key file.
   - Click **Start build**.

When the build finishes, Codemagic will upload your app to TestFlight. In **App Store Connect → TestFlight → Internal Testing**, add your Apple ID — then open the **TestFlight app** on your iPhone and install **ZunoGPT**.

## Notes
- The app here is a simple mock chat UI so you can click around immediately.
- Later, replace `lib/main.dart` with your real app and keep using the same Codemagic workflow.