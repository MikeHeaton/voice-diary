# Voice Diary

A one-button voice diary for iPhone. You record a note, OpenAI transcribes it, and the audio and transcript are saved on your phone and backed up to a **Voice Diary** folder in your Google Drive.

The app is four static files: `index.html`, `manifest.webmanifest` and two icons. It has no server. Your OpenAI key and Google sign-in stay on your phone.

---

## 1. Host it on GitHub Pages (free, about 5 minutes)

1. Sign in at github.com and create a **new repository** called `voice-diary`. Make it **Public** (free Pages needs that). The repo only contains the app's code. Your notes and keys are never in it.
2. Click **Add file → Upload files** and drag in every file from this folder. Then click **Commit changes**.
3. Open **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)**, and click **Save**.
4. After a minute or so the app is live at `https://YOUR-USERNAME.github.io/voice-diary/`.

Other hosts work too, as long as they serve over **HTTPS**, because the microphone needs it. Netlify Drop (app.netlify.com/drop) and Cloudflare Pages both work.

## 2. Install it on your iPhone

1. Open the URL in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Always open it from the Home Screen icon. It then runs full-screen and keeps its own storage.

## 3. Add your OpenAI key

1. Tap the gear icon and paste your OpenAI API key.
2. The model defaults to `gpt-transcribe`. You can also pick `gpt-4o-mini-transcribe`, which is cheaper.

Notes you record before adding the key are transcribed once you add it.

## 4. Connect Google Drive (about 10 minutes, one time only)

Go to console.cloud.google.com:

1. **Create a project**, for example "Voice Diary".
2. Go to **APIs & Services → Library**, search for **Google Drive API**, and click **Enable**.
3. Go to **Google Auth Platform** (called *OAuth consent screen* in older layouts):
   - Choose **External**.
   - App name: Voice Diary. Use your own email for both email fields.
   - Under **Audience**, add your Gmail address as a **Test user**. Leave the app in *Testing*; you don't need verification for your own use.
4. Go to **Clients** (or *Credentials*) → **Create client** → **Web application**:
   - Authorised JavaScript origins: `https://YOUR-USERNAME.github.io`
   - Authorised redirect URIs: `https://YOUR-USERNAME.github.io/voice-diary/` (keep the trailing slash)

   The app's Settings screen shows both values exactly as Google needs them.
5. Copy the **Client ID**, paste it into the app's Settings, and tap **Connect Google Drive**.
6. Google will warn that it "hasn't verified this app". Tap **Continue**: it's your own app.

The app only asks for the `drive.file` permission. That lets it see the files it created and nothing else in your Drive.

### What ends up in Drive

```
Voice Diary/
  2026-12-04 21-03 Voice note.m4a
  2026-12-04 21-03 Voice note.txt
  notes.json        ← index that lets another device load your history
```

## How it behaves

- **Saving works offline and without Drive.** Each note goes to the phone's storage first. Transcription and backup happen afterwards and retry the next time you open the app.
- **Google sign-ins last one hour.** If you open the app after that and have notes that aren't backed up yet, a "Reconnect Drive" banner appears. One tap fixes it, and Google normally approves straight away. A green dot on a note means it is backed up.
- **Other devices:** open the same URL, add the client ID and connect. Your history loads from `notes.json`, and recordings download the first time you play them.
- **Editing:** you can correct a transcript in the note view. The change syncs to the .txt file in Drive.
- **Deleting** a note also moves its Drive files to the bin.

## Limits to know about

- iOS stops recording if you lock the phone or switch apps. Keep the app open while you talk.
- iOS may ask for microphone permission again each time the app launches. That is Apple's behaviour for Home Screen web apps.
- OpenAI accepts files up to 25 MB, which is roughly 45 minutes of iPhone audio.
- The daily reminder comes from the iPhone Reminders app. Web apps can't send scheduled notifications without a server.
