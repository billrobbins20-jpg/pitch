# Pitch Trainer: set up as an app

A one-off setup of about 5 minutes on your MacBook. After that it opens from an icon on your iPhone and Mac, and works offline.

## 1. Put it online once (GitHub Pages, free)

1. Go to github.com and create a **new repository** called `pitch`. Make it **Public**.
2. On the new repo page, click **Add file → Upload files**.
3. Drag in all the files from this folder (`index.html`, `sw.js`, `manifest.webmanifest`, the three `.png` icons) and click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
5. Wait about a minute. Your app is now at `https://YOUR-USERNAME.github.io/pitch/`

## 2. iPhone

1. Open that link in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Open it from the new icon once while you have signal. From then on it works offline.

## 3. MacBook

- **Safari:** open the link, then **File → Add to Dock**.
- **Chrome:** open the link, then click the install icon at the right of the address bar.

It opens in its own window from the Dock or Launchpad, and also works offline.

## Good to know

- Your scores are saved separately on each device (phone and Mac don't sync).
- Allow the microphone when asked. On iPhone it may ask again now and then.
- To update the app later, upload the new `index.html` to the repo. Devices pick it up next time they open it online.
