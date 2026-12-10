# Storage Galaxy privacy policy

Storage Galaxy is a free Windows app that shows what takes up space on your PC and helps you clean it up. It runs on your PC. There is no Storage Galaxy server, no account to make, no ads and no tracking.

## What stays on your PC

- The folders and files the app measures, their names and sizes, stay on your PC.
- The app's settings, the things in its black hole, your planet looks and your Planetizers are saved in the app's own folder on your PC.
- Pictures you put on planets, and the video frames the Planet chopper shows on its planet, are read and drawn on your PC only.
- "About you" (things you ask the AI helper to remember, like your email) is saved on your PC, encrypted by Windows. You can see and remove each one in Settings. Removing the app leaves it in the app's folder, so it comes back if you install again; delete about-me.bin there to remove it for good.

## Google Drive (only if you turn it on)

- Google Drive is off until you turn it on in the app and sign in with Google.
- When you connect, the app asks Google for two permissions on one screen:
  - "drive.file": it can see and change only the files it puts in your Drive itself (in a "Storage Galaxy" folder).
  - "drive" (see, edit and delete your Drive files): it can list your Drive so it can show it as planets or a list, bring files down to your PC, and, when you move something out of Drive onto your PC, put the Drive copy in Google Drive's own trash. It only does that after checking the copy on your PC is complete, and only for the things you move. Things in Drive's trash can be brought back from Drive for 30 days.
- You can untick the second one. Then the app shows only its own files, and you can still move things to Drive.
- When you move something to Drive, it goes straight from your PC to your own Google Drive. The app checks the upload, and only then removes it from your PC. You can bring it back from the app.
- Things you move down from Drive go to Downloads\From Google Drive on your PC (Google Docs, Sheets and Slides come down as Word, Excel and PowerPoint files). Once the copy on your PC checks out, the Drive copy goes to Drive's trash.
- Your Google sign-in is saved on your PC, encrypted by Windows so only your Windows account can read it. It's only ever sent to Google.
- Storage Galaxy doesn't keep, share or sell anything it gets from Google. Its use of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Names of files in your Drive go to the AI helper only when it looks in your Drive to answer you.
- To stop it, press Disconnect in the app's Google Drive panel, or remove Storage Galaxy at https://myaccount.google.com/permissions.

## Email adds (beta, only if you turn it on)

- Email adds are off until you turn them on, add the email addresses of people you trust, and sign in with Google with the Gmail box ticked.
- That asks Google for "gmail.readonly": the app can read your Gmail but can never send, change or delete anything in it.
- Every couple of minutes it looks only at new mail from the people you listed that has files attached. Mail from anyone else is not opened. Google must confirm the mail really came from that address, so a faked sender is ignored.
- If the mail asks to add the files to Storage Galaxy, the files are saved on your PC (Downloads\From email, unless you pick another folder). They are never opened or run, and shortcut-type files are skipped.
- If the AI helper is on and "AI reads it first" is on, that mail's sender, subject and text are sent to Anthropic's Claude to check it is really asking to add the files.
- The app keeps a short list of what came in on your PC. Nothing from your Gmail is kept, shared or sold beyond that. To stop it, turn Email adds off, or remove Storage Galaxy at https://myaccount.google.com/permissions.

## AI helper (only if you turn it on)

- The AI helper is off until you paste in your own Anthropic API key. Your key is saved on your PC, encrypted by Windows.
- You pick the Claude model at the bottom of the Ask panel or in Settings (Haiku 5.5 unless you change it), and whether it thinks first. You can also ask the helper to switch.
- When it's on, your questions and details about the files they're about (like names, sizes and folders) are sent to Anthropic's Claude to answer them. So is anything in "About you".
- "Look inside files" (on unless you turn it off in Settings): when it needs to, the helper reads a little of a document, looks at a picture, or looks at a few frames of a video, and that is sent to Claude too. Files that look like passwords, keys or sign-ins are never read. Turn it off and only names, sizes and folder facts are sent.
- When you ask it to restyle planets, their names, what kind of files are in them, their sizes and how they look now are sent.
- Cutting or shrinking a video (the Planet chopper) happens on your PC with Windows' own video tools. The original goes into the black hole, so you can take it back.
- If you ask the helper to set up a Planetizer, it sees the name and contents of that folder, like any other folder it looks at.
- If you ask it to put a picture on a planet, it sees the picture's name and folder. It looks at the picture itself only when "Look inside files" is on.

## Talk (only if you use it)

- Talk uses Windows' own speech recognition. If you turned on Windows' "Online speech recognition", Microsoft handles your voice as described in Windows' privacy settings.

## Planetizer (beta)

- A Planetizer shows one of your folders as a planet on your desktop. It runs on your PC and sends nothing anywhere.

## Updates

- The app checks this GitHub project for new versions. Like any website, GitHub can see your IP address when it does. You can turn this off in the Control center.

## Questions

Open an issue at https://github.com/aailor255-web/storage-galaxy/issues.
