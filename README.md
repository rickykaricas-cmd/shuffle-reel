# Shuffle Reel

A full-screen, swipe-to-scroll video shuffler for your own videos, from:

- **iPhone Photos**: pick videos from your library.
- **Google Drive folders**: paste folder links; every video inside them (subfolders too) is added.

Everything goes into one random mix. When a video ends, the next one plays. Swipe up for the next video, swipe down to go back, tap to pause, and tap the bar to seek.

It is one static web page (`index.html`) with no build step and no server code. Your videos never leave your phone or your Google account.

## 1. Put it online (one time)

It has to be served over HTTPS so Safari will let it sign in to Google. Any static host works. These are the easiest:

- **Netlify Drop** (free, no account needed to try it): go to https://app.netlify.com/drop and drag the `video-shuffle` folder onto it. You get a URL like `https://something.netlify.app`.
- **GitHub Pages**: put this folder in a *public* repo and turn on Pages. Private repos need a paid GitHub plan for Pages. Only the app code is published, never your videos.

## 2. Add it to your iPhone Home Screen

Open the URL in **Safari**, tap **Share**, then **Add to Home Screen**. It opens full-screen like a normal app.

## 3. Google Drive one-time setup (about 5 minutes)

Google requires every app that reads Drive to have its own "Client ID". You create one for yourself:

1. Go to https://console.cloud.google.com/ and create a project (any name).
2. **APIs & Services → Library**: search for **Google Drive API** and click **Enable**.
3. **APIs & Services → OAuth consent screen**: choose **External**, fill in the app name and your email. Under **Test users**, add your own Google address. You can leave it in "Testing" mode.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID**:
   - Application type: **Web application**
   - **Authorized JavaScript origins**: add your site's address, e.g. `https://something.netlify.app` (no trailing slash). The app shows the exact value to paste in its setup section.
5. Copy the **Client ID** (ends in `.apps.googleusercontent.com`) and paste it into the app under *From Google Drive → One-time setup*.

Then paste your folder links (one per line) and tap **Connect & load Drive**. Google will say the app is "unverified". That's expected, because it's your own app: tap **Continue**.

The app asks only for **read-only** Drive access.

## Notes and limits

- **Photos**: a web page can't read your whole library by itself, so you choose the videos in the picker. Your picks last until the app is closed. When you reopen it, pick again; selecting the whole *Videos* album takes a couple of taps.
- **Drive sign-in** lasts about an hour, which is Google's limit for this kind of app. When it expires, a blue banner appears. Tap it to reconnect.
- **Playback**: Drive videos stream directly when Google allows it. If not, each one downloads first and the next one downloads in the background while you watch. Formats Safari can't play, like some `.avi` or `.mkv` files, are skipped automatically.
- Settings (folder links, Client ID, auto-play, fill screen) are saved on the device.
