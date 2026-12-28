<img width="600" height="1000" alt="calendar" src="https://github.com/user-attachments/assets/f96b1ac8-b19c-4882-b541-a664cea54e7d" />
<img width="600" height="1000" alt="today" src="https://github.com/user-attachments/assets/3793dac1-8fbf-40a8-bc5f-040fe819f388" />
<img width="600" height="1000" alt="progress" src="https://github.com/user-attachments/assets/ae157c89-075c-4829-8757-44214290a83a" />
# Daily Arc

<div align="center">
  <img src="assets/icon.png" width="104" alt="Daily Arc app icon">
  <h2>Make consistency visible.</h2>
  <p>An offline-friendly Android routine, habit, and hydration tracker.</p>
  <p><strong>Android&nbsp; · &nbsp;Capacitor&nbsp; · &nbsp;GitHub Actions</strong></p>
</div>

Daily Arc helps you focus on a few priorities, build routines that fit your day, and see your consistency over time. Switch between training-day and rest-day schedules, track water, and review your progress in a ring-based calendar.

## Screenshots

<p align="center">
  <img src="assets/screenshots/today.png" width="32%" alt="Today screen with priorities, routines, and daily progress">
  <img src="assets/screenshots/calendar.png" width="32%" alt="Monthly calendar with daily completion rings">
  <img src="assets/screenshots/progress.png" width="32%" alt="Progress screen with streaks and consistency charts">
</p>

<p align="center"><sub>Screenshots use illustrative sample data.</sub></p>

## Features

- **Daily focus:** Set and check off three priorities for each date.
- **Flexible routines:** Separate training and rest-day schedules; edit routine names and icons, add items, or remove them.
- **Water tracking:** Log 250 ml, 500 ml, or 1 L at a time. Set a daily target, automatically complete the linked water routine, and undo the last entry.
- **Consistency calendar:** Browse monthly rings for daily completion and tap dates to review check-ins.
- **Progress at a glance:** Review streaks, monthly completion, weekly consistency, and goals.
- **Private by default:** No account or network connection is needed. Goals, routines, and check-ins stay on the device.
- **Personalized appearance:** Choose light or dark theme.

## Get an Android APK

The repository includes a GitHub Actions workflow at [`.github/workflows/build.yml`](.github/workflows/build.yml). It builds a debug APK on pushes to `main` and can also be started manually.

1. Open the repository on GitHub and select **Actions**.
2. Select **Build APK**. If no build has started, choose **Run workflow** and select `main`.
3. Open the completed run and download the **daily-arc-apk** artifact.
4. Extract `app-debug.apk` from the ZIP and install it on your Android device. Android may ask you to allow installs from that source.

The workflow sets up Node 20 and Java 17, creates the Android project, builds the APK, and uploads it as an artifact. This is a debug build for testing and direct installation; publishing through Google Play requires a separately signed release build.

## Set up the repository and workflow

This project already has a GitHub repository and the APK workflow. To publish a new copy:

1. On GitHub, create a **New repository**. Leave **Add a README**, `.gitignore`, and license unchecked to make an empty repository.
2. Add the project files to the repository root. The root must contain `package.json`, `package-lock.json`, `capacitor.config.json`, `assets/`, `www/`, and `.github/workflows/build.yml`. Do not upload `.git`, `node_modules`, or `android`; the Android project is generated during the build.
3. If you are starting from a folder that is not already a Git repository, open PowerShell there and run:

   ```powershell
   git init
   git add .
   git commit -m "Initial app version"
   git branch -M main
   ```

4. Connect the empty GitHub repository. Use `git remote add` if there is no `origin`, or `git remote set-url` if `origin` points somewhere else:

   ```powershell
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
   ```

   If `origin` already exists, replace the first command with:

   ```powershell
   git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
   ```

5. Include `.github/workflows/build.yml` in the commit and push it to `main`. GitHub Actions will start the build. Future pushes to `main` trigger another build; you can also run it from **Actions → Build APK → Run workflow**.
6. Download the **daily-arc-apk** artifact from the successful workflow run and extract `app-debug.apk`.

This checkout already has `origin` configured and is on `main`; do not run `git init` or add a second `origin` here.

## Build locally on Windows

Install Node.js, Android Studio with the Android SDK, and JDK 17. From the project folder:

```powershell
npm.cmd install
npm.cmd run android:add
npm.cmd run android:apk
```

Run `npm.cmd run android:add` only once per checkout. The debug APK is written to `android\app\build\outputs\apk\debug\app-debug.apk`.

## Project layout

| Path | Purpose |
| --- | --- |
| `www/index.html` | App UI, calendar, and local tracking |
| `assets/icon.png`, `assets/icon.svg` | Android launcher icon source files |
| `assets/screenshots/` | README app screenshots |
| `.github/workflows/build.yml` | GitHub Actions APK build |
| `package.json` | Capacitor commands and dependencies |

Daily Arc works offline for tracking. In-app goal reminders are shown inside the app; tasks are not assigned notification times.
