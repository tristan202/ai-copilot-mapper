# AI Copilot Mapper

Opens your favorite AI with the Windows Copilot key or your own hotkey. Built with Tauri and shares its look with [Skal](../Skal) and [Torrentry](../Torrentry). The AI page is shown in WebView2 (Microsoft Edge), so signing in with Google works. The installer is about 3 MB.

## Features

- Lives in the system tray. Closing the window hides it; Exit is in the tray menu.
- The Copilot key (Win + Shift + F23) or a hotkey you record opens the selected AI, either in the built-in window or in your default browser.
- Built-in, in four collapsible groups: general assistants (Gemini, ChatGPT, Claude, Mistral), web search and social media (Perplexity, Copilot, Grok, Meta AI), open models (DeepSeek, Qwen, Kimi) and images, video and music (Midjourney, Ideogram, Runway, Kling, Suno). Add your own services, including local ones such as `http://localhost:3000`.
- Any service can be set to always open in your default browser (✎ → "Always open in browser").
- Logins are kept between starts.
- Pause the hotkey from the tray menu, start with Windows, 7 languages.
- Dark or light theme (Settings → Light theme); the Windows title bar follows.
- Updates itself: checks GitHub at startup and every 12 hours and asks before installing. Settings also has **Check for updates now**.

| Key | Action |
|---|---|
| Ctrl+B | Show/hide sidebar |
| F5 | Reload |
| Alt+← / Alt+→ | Back / forward |

## Building

Requires Node.js, Rust and Visual Studio Build Tools with the C++ workload.

```
npm install
npm start        # tauri dev
npm run build    # installer in src-tauri/target/release/bundle/nsis
npm test         # hotkey.js
```

The build also signs the update files that the in-app updater downloads, so it needs the private signing key: set `TAURI_SIGNING_PRIVATE_KEY` to the key file (`%USERPROFILE%\.taurii-copilot-mapper.key`) and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` to an empty string before building. The public key is in `src-tauri/tauri.conf.json`. A release needs the installer, its `.sig` file and a `latest.json` uploaded to GitHub; the app reads `latest.json` from the latest release. GitHub turns the spaces in the installer name into dots, so the URL in `latest.json` must use the dotted name (`AI.Copilot.Mapper_<version>_x64-setup.exe`). Keep the key safe: without it, installed copies can't be updated in-app.

## Layout

- `renderer/` – the user interface; `strings.js` holds all texts, `theme.js` sets the dark or light theme before the page is drawn, `hotkey.js` converts between key presses and hotkey text, `tauri-api.js` wraps the Tauri commands as `window.api`.
- `src-tauri/src/main.rs` – window, tray, storage (`prefs.json` in the app config folder) and commands. The AI page is a second webview laid exactly over `#view` in the UI.
- `src-tauri/src/hook.rs` – low-level keyboard hook in its own thread: catches the hotkey and swallows it (Windows does not let normal programs register the Copilot key), and records a new one.

Back/forward buttons are always enabled, because WebView2 does not report whether there is a page to go back to.
