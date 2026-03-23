# GitToCampus (GitGood) — Wiki Home

Welcome to the official project wiki for **GitToCampus**, a Concordia University campus guide mobile app built by **Team GitGood** for **SOEN 390**.

## Prerequisites - Setting up the Repository

This is an Expo-based React Native app using TypeScript and the managed workflow.

- **Node.js** (version 14 or later): Download from [nodejs.org](https://nodejs.org/).
- **npm** or **yarn**: Comes with Node.js.
- **Expo CLI**: Install globally with `npm install -g @expo/cli`.
- **Android Studio** (for Android development):
  - Download from [developer.android.com/studio](https://developer.android.com/studio).
  - During installation, ensure "Android SDK" is selected.
  - After installation, open Android Studio and install SDK components:
    - Go to **File > Settings > Appearance & Behavior > System Settings > Android SDK**.
    - In "SDK Platforms", select at least Android API 33 (or latest).
    - In "SDK Tools", ensure "Android SDK Platform-Tools" is checked.
- **Expo Go App**:
  - For Android: Download from [Google Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent).
  - For iOS: Download from [App Store](https://apps.apple.com/app/expo-go/id982107779) (requires iOS device).
- **Environment Variables** (for Android):
  - Set `ANDROID_HOME` to `C:\Users\<YourUsername>\AppData\Local\Android\Sdk`.
  - Add `%ANDROID_HOME%\platform-tools` to your PATH.
  - Restart your terminal after setting.
- **Python** (version 3.14): For the backend.
- **Poetry** (For Python package management) 

## How to Run

### General Setup
1. Clone or navigate to the project root.
2. Navigate to the `mobile` directory:
   ```bash
   cd mobile
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

### Running on Android
1. **Set up Android Emulator**:
   - Open Android Studio.
   - Go to **Tools > Device Manager**.
   - Click "Create device", select a phone (e.g., Pixel 4), and download a system image (e.g., Android 13).
   - Start the emulator from Device Manager.

2. **Start the Expo Server**:
   ```bash
   cd mobile/
   npm start
   ```
   - This opens the Expo dev tools in your browser or shows a QR code in the terminal.

3. **Run on Android Emulator**:
   - In a new terminal (while `npm start` is running), run:
     ```bash
     npm run android
     ```
   - Or, in the Expo dev tools browser, click "Run on Android device/emulator".

4. **Run on Physical Android Device**:
   - Enable USB debugging on your device (Settings > Developer Options > USB Debugging).
   - Connect via USB.
   - Run `npm start`, then `npm run android` or scan QR code with Expo Go.

### Running on iOS
- Requires macOS and Xcode.
- Install Xcode from the Mac App Store.
- Run:
  ```bash
  npm start
  ```
  Then:
  ```bash
  npm run ios
  ```
- Or scan QR code with Expo Go on iOS device.

### Running in Expo Go (Easiest for Testing)
- Run `npm start`.
- On your device (Android or iOS), open Expo Go and scan the QR code.
- Ensure your computer and device are on the same Wi-Fi network.

### Microsoft Clarity Setup (Android)

Add this line to your local `.env`:

```env
EXPO_PUBLIC_CLARITY_PROJECT_ID=vplfxyqben
```

#### Install Dependencies

From the `mobile` folder, install packages:

```bash
npm install
```

#### Build and Run Dev Client (Required)

Build and install the Android dev client:

```bash
npx expo run:android
```

Start Metro in dev-client mode:

```bash
npx expo start --dev-client -c
```

#### Verify Clarity Session

1. Open the installed app on an emulator or Android device.
2. Do **not** open it in Expo Go.
3. Use the app for 1 to 2 minutes by navigating screens and tapping around.
4. Check the Microsoft Clarity dashboard for a new session after a short delay.

