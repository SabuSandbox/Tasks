# Task Tracker

A galaxy-themed task tracker that runs as a web app on GitHub Pages, installs to your phone's home screen, works offline, and syncs your tasks across devices with Firebase.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `firebase-config.js` | Your Firebase settings (sync is off until you fill this in) |
| `firestore.rules` | Database security rules: each person sees only their own tasks |
| `manifest.webmanifest`, `sw.js`, `icons/` | Home-screen icon, app install and offline support |

## 1. Put it on GitHub Pages

1. Commit these files to the root of your repository and push to GitHub.
2. On GitHub, open the repository > **Settings** > **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute, the site is at `https://<your-username>.github.io/<repo-name>/`.

The app works straight away with tasks kept on that device. Do step 2 to sync between devices.

## 2. Turn on sync (Firebase, free plan)

1. Go to <https://console.firebase.google.com>, select **Create a project**, and follow the steps. You can turn off Google Analytics.
2. On the project home page, select the **Web** icon (`</>`) to add a web app. Give it any name. You don't need Firebase Hosting.
3. Copy the `firebaseConfig` object it shows, and paste it into `firebase-config.js` in place of `null`.
4. Open **Build > Authentication > Get started**, then on the **Sign-in method** tab enable:
   - **Email/Password**
   - **Google**
5. Still in Authentication, open **Settings > Authorized domains > Add domain** and add `<your-username>.github.io`.
6. Open **Build > Firestore Database > Create database**, pick a location near you (for example `asia-south1` for Mumbai), and start in **production mode**.
7. On the Firestore **Rules** tab, replace everything with the contents of `firestore.rules`, then select **Publish**.
8. Commit and push `firebase-config.js`.

Open the site and select **Sign in to sync**. Any tasks already on that device are uploaded the first time you sign in. Sign in with the same account on your other devices to see the same list. Changes show up on every device within a second or two, and changes you make offline sync when you're back online.

## 3. Add it to your home screen

- **iPhone or iPad (Safari):** Share button > **Add to Home Screen**.
- **Android (Chrome):** ⋮ menu > **Install app** (or **Add to Home screen**).
- **Computer (Chrome or Edge):** select the install icon in the address bar.

The app opens full screen with the galaxy icon. If Google sign-in doesn't open in the iPhone home-screen app, use email and password instead, or sign in once in Safari.

## Attachments

Double-tap in a task's text box and tap the paperclip to attach files, a whole folder, or a link (for example a Google Drive or OneDrive folder).

- Files are kept on the device straight away, so they work offline.
- Once you're signed in to sync, they're also uploaded to your Firebase database and open on your other devices. This uses Firestore, so it works on the free plan with no Firebase Storage set-up.
- Each file can be up to 10 MB, and a folder up to 60 files. For anything bigger, attach a link instead.
- If you set up sync before attachments were added, paste the new `firestore.rules` into the Rules tab again and select **Publish**, so attachments are allowed.

## Calendar and reminders

- Type a time in a task, like "Call with CA tomorrow at 3pm", and the editor offers to add it to your schedule. You can also double-tap the text and tap the calendar icon to set the date, start and end time, mark it as a meeting, and choose reminders.
- The **Calendar** button above the list shows a month view. Tap a day to see what's scheduled.
- **Reminders 10 and 5 minutes before** appear as a banner with a chime whenever the app is open. Tap **Turn on reminders** in the calendar to also get system notifications while the app is open or in the background.
- **When the app is fully closed**, a web app can't wake itself up to notify you. For alerts you can count on, open a task and tap **Add to phone calendar** (or **Add upcoming to phone calendar** in the calendar view). This adds the event to your phone's calendar with alarms 10 and 5 minutes before. **Google Calendar** opens the event in Google Calendar, which uses your default Google reminders.

## More features

- **Repeating tasks:** in a task's schedule, set Repeat (every day, weekday, week, 2 weeks, month or year), or just write it ("pay rent every month on 5th", "gym every day at 7am"). Completing a repeating task creates the next one, and the calendar shows upcoming repeats. **Add to phone calendar** keeps the repeat.
- **Pin and reorder:** swipe right and tap **Pin** to keep a task at the top. Press and hold a task, then drag it up or down to reorder.
- **Voice input:** double-tap the text box and tap the mic. It uses your browser's speech recognition (Safari and Chrome). If it's not available, the mic on your phone's keyboard works too.
- **Writing pad:** double-tap and tap the pen to write or sketch with your finger or Apple Pencil. It's added to the task as an image. On iPad, Apple Pencil's Scribble also turns handwriting into text directly in the text box.
- **Photo and scan:** in the paperclip menu, **Take a photo** opens the camera. **Scan document** takes one photo per page, cleans the pages up and saves them as a single PDF.
- **Haptics:** light vibrations on swipes, pins, drags and completions on Android, and taps on iPhone with iOS 18 or later.

## Weather

On GitHub Pages, the weather card loads live conditions from Open-Meteo (free, no key needed) for your location. The browser asks to use your location once. If you say no, it shows weather for New Delhi.

## Updating the app

Edit the files and push. Open copies pick up the new version the next time they're opened online.
