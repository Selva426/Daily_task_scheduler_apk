# Daily Arc

Daily Arc is an offline-friendly productivity tracker packaged for Android with Capacitor. It has three editable daily priorities, customizable daily habits, weekly and monthly goals with in-app reminders, a monthly calendar, progress summaries, streaks, and dark/light themes. Tasks have no fixed times. Your goals, habits, and check-ins are stored locally on your device.

The Android launcher icon uses `assets\icon.png` (1024 x 1024); `assets\icon.svg` is the scalable source artwork. The Capacitor asset generator creates adaptive launcher icons and splash-screen resources for Android.

## Create the GitHub repository, build workflow, and APK

This checkout already has a GitHub repository and the APK workflow. To set up a new repository:

1. On GitHub, choose **New repository**, give it a name, and choose public or private. Leave **Add a README**, `.gitignore`, and license unchecked to create an empty remote repository.
2. Open PowerShell in the project folder (the folder containing `package.json`). This checkout is already a Git repository on `main`; run `git init` only if you are starting from a folder that is not already a Git repository.
3. Stage and commit the project, then use `main` as the branch. For an existing checkout, commit only when you have changes to push:

   ```powershell
   git add .
   git commit -m "Initial app version"
   git branch -M main
   ```

4. Connect the empty GitHub repository. Replace the placeholders with your username and repository name. Run **one** remote command: use `git remote add` if there is no `origin`, or `git remote set-url` if `origin` points to a different repository. This checkout already has `origin` configured.

   ```powershell
   # Only if origin is not configured:
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   ```

   ```powershell
   # Only if origin points to a different repository:
   git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
   ```

   Then push:

   ```powershell
   git push -u origin main
   ```

5. Include `.github/workflows/build.yml` in the pushed branch. It runs on pushes to `main` and supports manual runs from **Actions**. It installs Node 20 and Java 17, creates the Android project, syncs the web app, builds the debug APK, and uploads the `daily-arc-apk` artifact.
6. To trigger a build, push a commit to `main`, or open **Actions → Build APK → Run workflow** and select `main`.
7. When the run succeeds, open it in **Actions**, download the `daily-arc-apk` artifact, unzip it, then install `app-debug.apk` on your Android device. Android may ask you to allow installs from that source.

The workflow builds a debug APK for testing and direct installation; publishing through Google Play requires a separately signed release build.

The workflow file is `.github/workflows/build.yml`. The Android project is generated in CI; the local `android` folder is intentionally ignored by Git.

## Build locally (Windows)

Install Node.js, Android Studio with the Android SDK, and JDK 17. From this project directory:

```powershell
npm.cmd install
npm.cmd run android:add
npm.cmd run android:apk
```

Run `npm.cmd run android:add` only once per checkout. `npm.cmd run android:apk` generates the app icon assets before building. The debug APK is written to `android\app\build\outputs\apk\debug\app-debug.apk`.

## Use the app

- Add or edit up to three important tasks for each day, then check them off as you finish. Each date has its own tasks.
- Check off routines, or edit their names and icons, add new ones, and remove them in **Settings**. Training-day and rest-day routines are separate; switch between them on **Today**.
- Track water with the +250 ml, +500 ml, and +1 L buttons. Reaching your adjustable daily target automatically completes the water routine; **Undo last** reverses the most recent entry.
- Open **Tracker** to browse the monthly calendar and review a day's completion.
- Set weekly and monthly goals; **Today** keeps unfinished goals visible as in-app reminders.
- Customize goals, habits, the tracking start date, and dark/light appearance in **Settings**.

The app does not require an account or network connection for tracking priorities, habits, goals, and daily progress. Goal reminders appear in the app; tasks are not assigned notification times.
