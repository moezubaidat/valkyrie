# Install, verify and remove Valkyrie

## Before you start

- A 64-bit (arm64) Android phone with about 8 GB of RAM or more.
- About 1 GB of free storage (the app plus about 884 MB of voice files).
- Wi-Fi for the first start.
- At least one API key from an AI service (a free Gemini key is enough to start).
- You are 18 or older.

## 1. Download

1. Go to the **Releases** section of this GitHub page.
2. Download the APK file of the latest release.
3. Only download Valkyrie from this page. Copies from anywhere else may be changed.

## 2. Verify the download (SHA-256)

A SHA-256 check proves your file is exactly the one published here, not damaged or changed.

APK SHA-256: to be added at release

**On Windows** (PowerShell, in the folder where the file is):

```powershell
Get-FileHash .\Valkyrie.apk -Algorithm SHA256
```

**On macOS:**

```
shasum -a 256 Valkyrie.apk
```

**On Linux:**

```
sha256sum Valkyrie.apk
```

Use the real file name of your download in place of `Valkyrie.apk`.

Compare the long code it prints with the one above. Upper or lower case does not matter. **If even one character is different, do not install the file.** Delete it and download again from this page.

On a phone, you can use a trusted file-hash app, or check the file on a computer before copying it to the phone.

## 3. Install

1. Open the APK file on your phone (from Downloads or your file app).
2. Android asks to **allow installs from this source** (your browser or file app). Allow it. You can switch it off again after installing: Settings > Apps > Special app access > Install unknown apps.
3. **Google Play Protect may warn you** that the app is unknown or not from a store. This is normal for apps installed directly. If your file matched the SHA-256 code above, it is the published file.
4. Tap Install.

## 4. First start

1. Read the **"Before we start"** screen. Nothing starts until you tap "I agree".
2. Allow the **microphone** when asked. She listens continuously while the app is open, and in the background with a visible notification. See [PRIVACY.md](PRIVACY.md).
3. Add an API key and tap **Test**.
4. Let the **voice download** finish (about 884 MB, on Wi-Fi). You can pause and resume it. Each file is checked with SHA-256. Until it is done, she answers in text.

## 5. Updating

Install the new APK over the old one. Your chats, keys and voice files stay.

Note: the app's id is not final yet. If a future version uses a new id, it will install as a separate app, and you would set it up again. The release notes will say so.

## 6. Remove the app and its data

**Delete your data but keep the app:**
Settings > About > Data and privacy > **Delete my data**. This removes chats, memory, API keys and settings. Voice files stay, unless you tick "Also remove voice files". The app then closes.

**Remove everything:**
Uninstall Valkyrie (long-press the icon > Uninstall, or Settings > Apps > Valkyrie > Uninstall). This deletes everything the app stored on the phone, including the voice files. The app has no cloud backup, so nothing comes back on a reinstall.

**Data held by AI services:**
Messages and audio clips you already sent are kept by those services under their own terms. Uninstalling cannot delete them. If you want, also delete or rotate your API keys in each service's own dashboard.
