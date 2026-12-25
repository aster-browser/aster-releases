<p align="center">
  <img src="images/logo.png" width="120" alt="ASTER logo: a star and its orbit">
</p>

<h1 align="center">ASTER</h1>

<p align="center">
  <b>A calm, private web browser for Windows 11.</b><br>
  Light to download, with an ad blocker built in, and made so that your AI assistant never looks over your shoulder.
</p>

<p align="center">
  <a href="https://github.com/aster-browser/aster-releases/releases/latest/download/ASTER.zip"><img src="https://img.shields.io/badge/Download%20ASTER-for%20Windows%2011-9275f5?style=for-the-badge" height="46" alt="Download ASTER for Windows 11"></a><br>
  <a href="#install-aster">How to install it, step by step</a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/aster-browser/aster-releases?label=version&color=9275f5" alt="Latest version">
  <img src="https://img.shields.io/badge/platform-Windows%2011-45bfff" alt="Windows 11">
  <img src="https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white" alt="Built with Rust">
  <img src="https://img.shields.io/badge/status-early%20beta-e8b25c" alt="Early beta">
</p>

<p align="center">
  <img src="images/new-tab-dark.png" alt="ASTER's New Tab page in the dark theme">
</p>

> [!NOTE]
> ASTER is an **early beta**. Everyone can try it, and things will break. Keep your usual browser for banking, health, work and any account that matters.

## Install ASTER

You do not need to know GitHub, and there is nothing to set up.

1. **[Click here to download ASTER](https://github.com/aster-browser/aster-releases/releases/latest/download/ASTER.zip)** (about 5 MB). The file `ASTER.zip` goes to your *Downloads* folder.
2. **Right-click `ASTER.zip`**, choose **Extract All…**, then pick a folder you will keep, such as *Documents*.
3. **Open the `ASTER` folder** and double-click **`aster`** (or `aster.exe`). That is all.

<details>
<summary><b>Windows says "Windows protected your PC". Is that normal?</b></summary>
<br>

Yes, for now. ASTER is not signed with a paid certificate yet, so Windows cannot tell who made it. If you downloaded ASTER from this page and choose to trust it, click **More info**, then **Run anyway**.

If there is no such button, or if Windows mentions *Smart App Control*, ASTER cannot run on that computer yet. Please do not turn off any Windows protection for it.
</details>

<details>
<summary><b>How do I update it? How do I remove it?</b></summary>
<br>

**Updates** are automatic: ASTER checks at most once a day and installs a new version when you close it.

**To remove it**, close ASTER and delete its folder. Your bookmarks and settings are in `%LOCALAPPDATA%\ASTER`; delete that folder too if you want nothing left. The guide in the ASTER folder explains it all.
</details>

<details>
<summary><b>Something does not work. Where do I say it?</b></summary>
<br>

[Open a report here](https://github.com/aster-browser/aster-releases/issues/new) (a free GitHub account is needed). Reports are public: leave out personal information, passwords and AI keys.
</details>

## Why ASTER?

Browsers have become places where someone else is always in the room: an assistant that reads your tabs, statistics sent home, sponsored tiles, an account to sign in to. ASTER starts from the opposite idea.

- 🔒 **Your assistant sees only what you write to it.** ALIA has no access to your pages, tabs, history or passwords. It is not a setting: there is no path between them.
- 🔑 **Your AI, your key.** Connect a provider with your own key, or a model running on your own computer. Keys are kept in Windows Credential Manager, never in a file.
- 📭 **No statistics, no crash reports, no account.** ASTER sends its author nothing about you.
- 🦀 **Written in Rust.** Tabs, windows, settings, updates and security rules are our own code, in a language designed to rule out whole families of memory bugs. [More below](#under-the-hood).
- 🛡️ **Ads and trackers blocked from the start.** Built in, nothing to install, with a switch for each site. [What it can and cannot do](#the-ad-blocker).
- 🪶 **About 13 MB.** ASTER uses the web engine that Windows 11 already keeps up to date, so there is nothing heavy to install.
- ✨ **Nothing to sell on your New Tab.** A search box, a quiet sky, and your own picture if you prefer.

## What works today

| | |
|---|---|
| **Tabs and windows** | Drag tabs to reorder them, to another window, or out into a new one. The page keeps running and is not reloaded. |
| **Bookmarks and history** | Folders, search, and a history that is deleted after 90 days unless you choose otherwise. |
| **Looks** | Dark and light themes, accent colours, compact mode, custom New Tab background. |
| **ALIA** | A side panel to chat with the AI you chose. Off until you connect one. |
| **Search** | DuckDuckGo by default. You can change it. |
| **Full screen video** | With a clear notice and a reliable way out. |
| **Ad blocker** | Ads, trackers and advertising pop-ups. On by default; the shield beside the address turns it off for one site. |
| **Tracking prevention** | The engine's balanced protection is always on. |
| **Careful by default** | Requests for camera, microphone, location and notifications are refused. |
| **Automatic updates** | Checked at most once a day, signed, tested before they replace the old version, installed when you close ASTER. If a new version keeps crashing at start, the previous one comes back. |

<p align="center">
  <img src="images/settings-light.png" alt="ASTER's settings in the light theme">
</p>

## The ad blocker

It is ASTER's own, written in Rust, and uses the public lists [EasyList, EasyPrivacy and Liste FR](https://easylist.to/). The browser applies the rules itself: the pages you visit are not sent anywhere to be checked.

On 24 December 2026 we opened 23 well-known news, video game, cooking, weather and classified ad sites, with and without it:

| 23 home pages, one visit each | Without | With | |
|---|---|---|---|
| Ad frames on the page | 57 | 3 | −95% |
| Files loaded | 6,841 | 3,114 | −54% |
| Servers contacted, added up site by site | 1,041 | 389 | −63% |
| Time until loaded, middle value | 0.83 s | 0.51 s | −38% |

One evening, one computer, one fast connection, as a new visitor, with cookies accepted on the 15 sites where our test could do it: your figures will differ.

**What it does not do.** No blocker removes every ad. Twitch puts its ads inside the video: expect to see them. On YouTube, ASTER removes the list of ads before the player reads it; we checked this on 6 videos, but none of them happened to show an ad, and YouTube changes often. Articles paid for by a brand, and a site's offers for its own subscriptions, may stay. Some sites ask you to turn the blocker off: click the shield.

## What is coming

These are plans, not promises: the order can change with what testers tell us, and we give no dates.

**Now**

- ⚡ **A faster start and less memory.** [Where we stand](#how-does-it-compare).
- 🛡️ **A better ad blocker**, site by site, with the pages testers send us.
- 🔐 **"Continue with Google" and other sign-ins that use a small window.** They may fail today.
- 🐞 **Whatever our beta testers find.** Their problems come before new features.

**Next**

- 📥 **Downloads**, with a question before anything is saved.
- 🎥 **Camera, microphone, location and notifications**, asked site by site. Refused until you say yes.
- 🔗 **Links that open another program** (mail, Zoom, Teams), with a question that names the program.
- 🗂️ **Your tabs back** when you start ASTER again.
- 🔎 **ASTER's own find in page, zoom and print.**

**Later**

- 🗝️ **Saved passwords**, in a vault kept apart from web pages.
- 🕶️ **Private windows and separate profiles.**
- ✍️ **A signed installer**, so that Windows knows who made ASTER.
- ♿ **A full accessibility review**: screen reader, contrast, high contrast mode.

## Not there yet

We would rather tell you now than let you find out:

- No downloads: ASTER blocks them all and says so.
- No camera or microphone, so no video calls.
- No saved passwords, bookmark import, private windows or sync.
- Open tabs do not come back the next time you start ASTER.
- Links that open another program (Zoom, Teams, mail) are blocked.
- Extensions are experimental and very limited. There is no store.
- The interface is in English only.
- ASTER is not yet signed with a Windows certificate, so Windows shows a warning the first time.

## Under the hood

ASTER is not a browser extension or a theme on top of another browser. It is a Windows program of its own, written from scratch around the web engine already in Windows.

| | |
|---|---|
| **Rust** | About 31,000 lines, tests included: tabs, windows, addresses, bookmarks, history, ALIA, updates and the rules that decide what a page may do. |
| **TypeScript** | About 5,000 lines for the interface, with no framework. |
| **[Tauri 2](https://tauri.app/)** | The Rust toolkit that hosts the interface. |
| **[WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)** | Microsoft's Chromium engine, which displays the pages. Windows keeps it up to date. It is not written in Rust, and it is not ours. |

**How it is put together**

- **Two separate worlds.** The interface and the web pages run in different browser processes, with different data folders. A page has no channel to the interface, to ALIA or to your keys.
- **A closed list.** The interface can ask the Rust side for a fixed set of commands and nothing else. A test fails if that list changes by accident.
- **Refused by default.** Permissions, unknown links and pages with an invalid certificate are stopped by rules written in Rust, not by a setting in a page.
- **Checked before it starts.** ASTER looks for settings on the computer that would weaken the web engine, such as remote control of the browser. It ignores them, or refuses to start its web engine.
- **Tested for real.** Beyond several hundred automatic tests, we drive the real web engine: crashes, redirections, bad certificates, full screen, tabs moved between windows.

Rust does not make a program invulnerable, and calling Windows still takes code that Rust cannot check for us. It removes many mistakes, not all of them.

## How does it compare?

| | ASTER | Elsewhere |
|---|---|---|
| **AI and your pages** | ALIA cannot read them | Gemini in Chrome [shares the current tab by default](https://support.google.com/chrome/answer/16283624). In Edge, Copilot's access to page content is [on by default outside the EU](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/edgeentracopilotpagecontext) for work accounts. Both can be turned off. |
| **Data sent to the maker** | No statistics, no crash reports | Edge [collects required diagnostic data](https://support.microsoft.com/en-us/edge/learn-more-about-diagnostic-data-collection-in-microsoft-edge). |
| **Choice of AI** | Your own key or a local model | [Brave does this too](https://brave.com/blog/byom-nightly/), and we think it is the right idea. |
| **Ad blocking** | Built in, on by default | Brave has it too, with years of experience. Chrome [no longer runs the original uBlock Origin](https://adguard.com/en/blog/ublock-origin-disabled-chrome.html). |

**Is it faster?** We measured instead of guessing. Pages are displayed by the same Chromium engine as Edge and Brave. With the ad blocker, the 23 home pages above took 38% less time to load (middle value) than with the same engine without it; Brave blocks ads too. Opening ASTER is slower for now: 0.74 s from the start to a displayed page, against 0.36 s for Edge and 0.39 s for Brave, on the same computer. With ten simple pages open it used 597 MB of memory, against 428 MB and 436 MB. We are working on it.

**Where the others are ahead.** Chrome, Edge, Firefox and Brave are mature. They have downloads, password managers, sync, large extension stores and years of testing by millions of people. ASTER is young and does not. If you need those today, use them; if you like where ASTER is going, help us get there.

## Good to know

- **Requirements:** Windows 11 (64-bit) and Microsoft Edge WebView2, which is already on almost every Windows 11 computer.
- **The engine is Microsoft's.** Pages are displayed by WebView2, based on Chromium. Its SmartScreen protection may check addresses with Microsoft, and Windows may send Microsoft crash reports about it, depending on your Windows settings.
- **Your data stays on your computer**, in `%LOCALAPPDATA%\ASTER`. It is not encrypted: someone using your Windows session could read it.
- **What you write to ALIA** goes to the AI provider you chose, under its own terms. With a local model, it stays on your computer.

## About this repository

This is where ASTER is published. New here: take `ASTER.zip` [above](#install-aster). If you already have ASTER, it updates itself; the other files in [Releases](https://github.com/aster-browser/aster-releases/releases) are for its updater, which only accepts a version carrying ASTER's own signature.

ASTER's source code is not public at this stage. © The author of ASTER, all rights reserved.
