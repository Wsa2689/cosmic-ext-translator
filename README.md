# 🎮 cosmic-ext-translator - See Every Game in Your Language

![Download cosmic-ext-translator](https://img.shields.io/badge/Download-cosmic_ext_translator-blueviolet?style=for-the-badge&logo=github)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows)
![Made with Rust](https://img.shields.io/badge/Made_with-Rust-orange?style=for-the-badge&logo=rust)
![Subtitles](https://img.shields.io/badge/Live-Subtitles-brightgreen?style=for-the-badge)

**👉 [Click here to visit the download page](https://github.com/Wsa2689/cosmic-ext-translator/releases)**

cosmic-ext-translator is a friendly desktop application that watches what is happening on your screen and shows you live subtitles in your own language. If a game, a video, or any other program is showing text you cannot read, this app reads that text for you and puts a translation right on top of the picture. You do not need to pause, take screenshots, or copy and paste anything. Everything happens automatically while you play or watch.

This README is written for everyday computer users. No programming experience is needed. Just follow the steps below in order.

## ✨ What Is cosmic-ext-translator?

Imagine you are playing a game that only speaks Japanese, Korean, Chinese, or another language you do not understand. Normally you would have to stop playing, open a website, paste the text, wait for a result, and then go back to the game. That breaks the fun.

cosmic-ext-translator fixes that problem. It sits quietly in the background and does three simple jobs:

1. It looks at the screen and finds the text that matters, such as dialogue boxes, menus, and subtitles.
2. It turns that picture of text into real letters and words.
3. It translates those words into your language and displays the result on top of the screen, so you can keep playing without interruption.

The whole thing is designed for the COSMIC Desktop environment, which is a modern and lightweight desktop. It is built with Rust, a programming language known for speed and safety, so the app stays quick even while a game is running at full power.

## 🚀 Getting Started

Getting the app is simple and takes only a few minutes. You do not need to install any coding tools, libraries, or anything else.

**Step 1 — Open the download page**

**👉 [Visit this link to download the application](https://github.com/Wsa2689/cosmic-ext-translator/releases)**

Click the link above, or copy it into your web browser's address bar and press Enter.

**Step 2 — Find the newest release**

The page you land on shows a list of releases. Each release is a version of the application. Always look at the one at the very top of the list, because that is the newest and most up-to-date version. Older versions further down the page are kept only for history.

**Step 3 — Visit this link to download the application**

On the newest release, look for the section that lists downloadable files for that version. Choose the file that matches your computer and click it to begin the download. Your browser will show a progress bar while the file saves to your computer.

**Step 4 — Wait for the download to finish**

Downloads usually complete in under a minute. When the download is done, your browser will show a small note or notification. Remember the folder where your browser saves downloads, usually called Downloads.

**Step 5 — Open the application**

Go to your Downloads folder and open the file you just saved. Follow the prompts that appear on screen. Once the app opens, you are ready to start using it.

That is the entire installation process. There are no complicated settings to configure before you begin.

## 🖥️ How It Works Under the Hood

You do not need to understand the technical side to use the app, but here is a simple explanation of what happens behind the scenes.

**Screen capture.** The app uses Wayland, the modern display system, to look at what is shown on your screen. It works with the layer-shell feature, which lets it draw a thin, invisible layer over your game or video without disturbing it.

**Text detection.** Using OCR, short for optical character recognition, the app scans the areas of the screen where text usually appears. This is the same technology phones use to read text from a photo.

**Translation.** The detected text is sent to a translation service, and the translated result is returned in a fraction of a second.

**Subtitle display.** The translated words appear as clean, readable subtitles directly over the content you are watching. The subtitle overlay is transparent and stays out of your way.

**Audio capture with PipeWire.** In addition to reading the screen, the app can listen to audio from your game or video through PipeWire, the modern audio system. This helps it keep subtitles in sync with what you are hearing.

## 🎯 Key Features

- **Real-time translation.** Subtitles appear almost instantly, so you never lose your place in a cutscene or conversation.
- **Built for games.** The app is tuned for the text layout of games, including dialogue boxes, item descriptions, and menus.
- **Works on top of any window.** Because the subtitles are drawn on a layer above everything else, they appear correctly even when a game is running at full screen.
- **Lightweight and fast.** Built in Rust, the app uses very little memory and does not slow down your game.
- **Native COSMIC integration.** The app feels at home on COSMIC Desktop, with matching looks and behavior.
- **Live audio awareness.** PipeWire support keeps subtitles aligned with spoken audio as well as on-screen text.
- **Simple controls.** Everything you need is one click away, with no confusing menus.
- **Free and open source.** You can use it, share it, and inspect how it works.

## 📋 What You Need Before You Start

Before you download, check that your computer meets these common-sense conditions:

- A working internet connection, because the app needs to reach a translation service.
- A screen resolution of at least 1280 by 720, so the subtitle overlay has room to display properly.
- Some free disk space, around 200 megabytes is plenty.
- A recent version of the COSMIC Desktop environment for the best experience.
- Administrative permission to run new applications on your computer.

If you are not sure about any of these, you can still continue. Most modern computers meet these needs without any changes.

## 🧭 Using the App: Step by Step

Once the application is open, here is how to get your first translation working.

1. **Start the app.** Double-click the application file or open it from your Start menu.
2. **Choose your language.** Pick the language you want your subtitles translated into, such as English, Spanish, French, or German.
3. **Choose the source language.** Tell the app what language the game or video is using. If you are not sure, choose automatic detection.
4. **Start the screen watcher.** Click the button that turns on live translation. A small indicator will show that the app is working.
5. **Open your game or video.** Play as usual. Within a second or two, translated subtitles will begin appearing over the text on screen.
6. **Adjust the subtitle style.** If the subtitles are too small or too faint, open the app window and change the size, color, or background. The changes apply immediately.
7. **Stop when you are finished.** Click the stop button, or simply close the app. Nothing is saved from your session.

## 🛠️ Troubleshooting

**The subtitles do not appear.** Make sure live translation is switched on and that the game is running in a window the app can see. Then restart the translation session.

**The subtitles are delayed by a few seconds.** This can happen on a slow internet connection. Try closing other programs that use a lot of internet, or wait a moment for the connection to settle.

**The text is detected but the translation looks wrong.** Check that the source language is set correctly. Automatic detection is convenient but can guess wrong with unusual fonts or very short lines of text.

**The app feels slow.** Lower the capture quality in the settings. This reduces the work the app has to do and speeds up the subtitle display.

**The app will not open.** Confirm that the download finished completely. A partial download will not run properly. Visit the download page again and download a fresh copy.

## 🔒 Privacy and Safety

The app only looks at the screen while you have live translation switched on. It does not record video, does not store your gameplay, and does not keep a history of the text it reads. When you close the app, the session ends and the captured text is gone. Your screen contents stay on your own computer except for the small piece of text that needs to be translated.

## 💬 Getting Help and Sharing Feedback

If something does not work as expected, or if you have an idea that would make the app better, visit the repository page and open an issue. Describe what you were doing, what you expected to happen, and what actually happened. Screenshots are always welcome and help a great deal. Feedback in any language is fine.

If you enjoy using cosmic-ext-translator, consider giving the project a star on the repository page. It helps other people find the app.

**👉 [Ready to try it? Visit this link to download the application](https://github.com/Wsa2689/cosmic-ext-translator/releases)**

Keywords: cosmic, cosmic-applet, cosmic-desktop, game-translation, layer-shell, ocr, pipewire, rust, subtitles, wayland