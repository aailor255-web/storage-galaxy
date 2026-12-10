# Storage Galaxy privacy policy

Storage Galaxy is a free Windows app that shows what takes up space on your PC and helps you clean it up. It runs on your PC. There is no Storage Galaxy server, no account to make, no ads and no tracking.

## What stays on your PC

- The folders and files the app measures, their names and sizes, stay on your PC.
- The app's settings, the things in its black hole and your planet looks are saved in the app's own folder on your PC.
- "About you" (things you ask the AI helper to remember, like your email) is saved on your PC, encrypted by Windows. You can see and remove each one in Settings. Removing the app leaves it in the app's folder, so it comes back if you install again; delete about-me.bin there to remove it for good.

## Google Drive (only if you turn it on)

- Google Drive is off until you turn it on in the app and sign in with Google.
- When you connect, the app asks Google for two permissions on one screen:
  - "drive.file": it can see and change only the files it puts in your Drive itself (in a "Storage Galaxy" folder).
  - "drive.readonly": it can list and download the files already in your Drive, so it can show them as planets or a list and bring them down to your PC. It never changes or deletes anything in your Drive with this one.
- You can untick the second one. Then the app shows only its own files, and you can still move things to Drive.
- When you move something to Drive, it goes straight from your PC to your own Google Drive. The app checks the upload, and only then removes it from your PC. You can bring it back from the app.
- Things you bring down from Drive go to Downloads\From Google Drive on your PC. The copy in Drive stays.
- Your Google sign-in is saved on your PC, encrypted by Windows so only your Windows account can read it. It's only ever sent to Google.
- Storage Galaxy doesn't keep, share or sell anything it gets from Google. Its use of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Names of files in your Drive go to the AI helper only when it looks in your Drive to answer you.
- To stop it, press Disconnect in the app's Google Drive panel, or remove Storage Galaxy at https://myaccount.google.com/permissions.

## AI helper (only if you turn it on)

- The AI helper is off until you paste in your own Anthropic API key. Your key is saved on your PC, encrypted by Windows.
- You pick the Claude model at the bottom of the Ask panel or in Settings (Haiku 5.5 unless you change it), and whether it thinks first. You can also ask the helper to switch.
- When it's on, your questions and details about the files they're about (like names, sizes and folders) are sent to Anthropic's Claude to answer them. So is anything in "About you".
- "Look inside files" (on unless you turn it off in Settings): when it needs to, the helper reads a little of a document, looks at a picture, or looks at a few frames of a video, and that is sent to Claude too. Files that look like passwords, keys or sign-ins are never read. Turn it off and only names, sizes and folder facts are sent.
- When you ask it to restyle planets, their names, what kind of files are in them, their sizes and how they look now are sent.
- Cutting or shrinking a video happens on your PC with Windows' own video tools. The original goes into the black hole, so you can take it back.

## Talk (only if you use it)

- Talk uses Windows' own speech recognition. If you turned on Windows' "Online speech recognition", Microsoft handles your voice as described in Windows' privacy settings.

## Updates

- The app checks this GitHub project for new versions. Like any website, GitHub can see your IP address when it does.

## Questions

Open an issue at https://github.com/aailor255-web/storage-galaxy/issues.
