DAILY GOALS — Android project

What is included
- Your Daily Goals web interface bundled inside an Android app.
- Goals are stored locally on the device in WebView storage.
- Android daily reminder scheduled for 8:00 AM local device time.
- Reminder is rescheduled after each notification and after device reboot.

Build an APK without a PC (GitHub Actions)
1. Sign in to GitHub and create a new empty repository named DailyGoals.
2. Upload the CONTENTS of this folder to that repository (keep folder structure).
3. Open the repository's Actions tab.
4. Select "Build Daily Goals APK" and press "Run workflow".
5. When it finishes, open the run and download the "Daily-Goals-APK" artifact.
6. Extract the downloaded ZIP. Install app-debug.apk on your Android phone.
7. If Android asks, allow installing apps from that source.

Notes
- On first launch, allow notifications when Android asks.
- Reminder time is 8:00 AM according to the phone's local time.
- Android battery-management settings may delay alarms on some devices.
- This is a debug APK for personal use, not a Play Store release.
- The app's goal list is stored locally; clearing app data or uninstalling may erase it.
