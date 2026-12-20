# Smart Habit Tracker (Flutter)

Flutter / Dart version of the web app. Same features, same data format, new modern UI.

## Features (all kept from the web version)
- Daily habits with tick, streaks, add / rename / reorder / delete, locked future days
- Week strip + day navigation, daily note
- Study timer (screen stays awake), manual time edit, daily goal, session log
- Focus (Pomodoro) timer: 25/5, 50/10, 90/15
- Insights: month calendar heat-map, KPIs, 7-day chart, per-habit stats
- Monthly PDF report (preview, share, print)
- Profile: name, motto, avatar, XP / level, 8 achievements
- Light / dark / auto theme, backup + restore (same JSON as the web app, so old backups work)

## Get the APK without installing anything
1. Create a GitHub repo and upload everything in this folder (keep the `.github/workflows` folder).
2. Open the **Actions** tab, run **Build APK**, wait about 8 minutes.
3. Download the `habit-tracker-apk` artifact, unzip, copy `app-release.apk` to your phone, install.

## Run on your computer
```
flutter create . --platforms=android --org com.smarthabit --project-name smart_habit_tracker
flutter pub get
dart run flutter_launcher_icons
flutter run
```
For a release build on Android, add `<uses-permission android:name="android.permission.INTERNET"/>`
to `android/app/src/main/AndroidManifest.xml` (needed once to download the Sora font and PDF fonts).
