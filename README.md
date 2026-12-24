<p align="center">
  <img src="images/logo.png" width="120" alt="ASTER logo: a star and its orbit">
</p>

<h1 align="center">ASTER</h1>

<p align="center">
  <b>A calm, private web browser for Windows 11.</b><br>
  Light to download, quick to open, and built so that your AI assistant never looks over your shoulder.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/aster-browser/aster-releases?label=version&color=9275f5" alt="Latest version">
  <img src="https://img.shields.io/badge/platform-Windows%2011-45bfff" alt="Windows 11">
  <img src="https://img.shields.io/badge/status-private%20beta-e8b25c" alt="Private beta">
</p>

<p align="center">
  <img src="images/new-tab-dark.png" alt="ASTER's New Tab page in the dark theme">
</p>

> [!NOTE]
> ASTER is in **private beta**. Testing is by invitation for now, and things will break. Keep your usual browser for banking, health, work and any account that matters.

## Why ASTER?

Browsers have become places where someone else is always in the room: an assistant that reads your tabs, statistics sent home, sponsored tiles, an account to sign in to. ASTER starts from the opposite idea.

- 🔒 **Your assistant sees only what you write to it.** ALIA has no access to your pages, tabs, history or passwords. It is not a setting: there is no path between them.
- 🔑 **Your AI, your key.** Connect a provider with your own key, or a model running on your own computer. Keys are kept in Windows Credential Manager, never in a file.
- 📭 **No statistics, no crash reports, no account.** ASTER sends its author nothing about you.
- 🪶 **About 11 MB.** ASTER uses the web engine that Windows 11 already keeps up to date, so there is nothing heavy to install.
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
| **Tracking prevention** | The engine's balanced protection is always on. |
| **Careful by default** | Requests for camera, microphone, location and notifications are refused. |
| **Automatic updates** | Checked at most once a day, signed, tested before they replace the old version, installed when you close ASTER. If a new version keeps crashing at start, the previous one comes back. |

<p align="center">
  <img src="images/settings-light.png" alt="ASTER's settings in the light theme">
</p>

## In progress

- 🛡️ **Built-in ad blocker** (being built now). ASTER's own, with public filter lists, an on/off switch and exceptions per site.
- 🔐 **"Continue with Google" and other sign-ins that use a small window.** They may fail today.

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

## How does it compare?

| | ASTER | Elsewhere |
|---|---|---|
| **AI and your pages** | ALIA cannot read them | Gemini in Chrome [shares the current tab by default](https://support.google.com/chrome/answer/16283624). In Edge, Copilot's access to page content is [on by default outside the EU](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/edgeentracopilotpagecontext) for work accounts. Both can be turned off. |
| **Data sent to the maker** | No statistics, no crash reports | Edge [collects required diagnostic data](https://support.microsoft.com/en-us/edge/learn-more-about-diagnostic-data-collection-in-microsoft-edge). |
| **Choice of AI** | Your own key or a local model | [Brave does this too](https://brave.com/blog/byom-nightly/), and we think it is the right idea. |
| **Ad blocking** | Coming, built in | Brave has it today. Chrome [no longer runs the original uBlock Origin](https://adguard.com/en/blog/ublock-origin-disabled-chrome.html). |

**Where the others are ahead.** Chrome, Edge, Firefox and Brave are mature. They have downloads, password managers, sync, large extension stores and years of testing by millions of people. ASTER is young and does not. If you need those today, use them; if you like where ASTER is going, help us get there.

## Good to know

- **Requirements:** Windows 11 (64-bit) and Microsoft Edge WebView2, which is already on almost every Windows 11 computer.
- **The engine is Microsoft's.** Pages are displayed by WebView2, based on Chromium. Its SmartScreen protection may check addresses with Microsoft, and Windows may send Microsoft crash reports about it, depending on your Windows settings.
- **Your data stays on your computer**, in `%LOCALAPPDATA%\ASTER`. It is not encrypted: someone using your Windows session could read it.
- **What you write to ALIA** goes to the AI provider you chose, under its own terms. With a local model, it stays on your computer.

## About this repository

This is where ASTER publishes its updates. You do not need to download anything here if you already have ASTER: it updates itself. The files in [Releases](https://github.com/aster-browser/aster-releases/releases) are used by the updater, which only accepts a version carrying ASTER's own signature.

ASTER's source code is not public at this stage. © The author of ASTER, all rights reserved.
