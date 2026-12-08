<p align="center"><img src="logo.svg" width="96" alt="StreamWick logo"></p>

# StreamWick

A free, all-in-one stream assistant for Twitch and YouTube that runs on your own PC: chat bot, AI co-host, alerts, text-to-speech, points, a Points Shop and predictions.

## Download

Get the latest **StreamWick-Setup.exe** from the [Releases page](../../releases/latest), run it, and follow the setup guide that opens.

- Windows 10 or 11, 64-bit.
- Windows may show "Windows protected your PC" because the installer isn't code-signed yet: click **More info → Run anyway**.
- StreamWick updates itself. When it opens, it checks for a new version and shows what's new, with **Update now** or **Skip for now**. If an update arrives while it's open, a pop-up asks you to **Restart now** or **Later**. It never restarts by itself in the middle of a stream, and it backs up your data before every update.

## What happens after you install

The installer needs no admin rights. It adds a desktop and Start-menu shortcut and opens StreamWick straight away. There's no account to make and no password: the dashboard only opens on your own PC.

### 1. The setup guide (about 2 minutes)

The first time you open StreamWick, a short guide walks you through the basics:

1. **Pick a look.** Choose a color theme for the dashboard. You can change it any time.
2. **Connect OBS.** In OBS, open **Tools → WebSocket Server Settings**, tick **Enable WebSocket server**, click **Show Connect Info** and copy the password into StreamWick. Then press **Add alerts to OBS**, and StreamWick adds the alerts to your scene for you.
3. **Pick your alerts.** Every alert needs a picture and a sound. Install the free **Starter Pack** (choose a sound style: Glass, Lo-fi Keys or Synth Pop), or use your own files later.
4. **Connect the AI (optional).** Paste a free Groq or Gemini key so viewers can ask the bot questions with `!ask`. The guide shows you how to get a key in a couple of clicks. You can skip this and do it later.

You can skip the guide and run it again later from the **Setup** page (**Run the setup guide**).

### 2. Connect your channel

Open the **Setup** page from the sidebar:

- **Twitch:** keep **StreamWick's Twitch app** selected (no keys to make), press **Connect my channel**, open twitch.tv/activate and enter the code shown. Advanced users can pick **My own app keys** instead.
- **YouTube (optional):** connect it the same way with a Google sign-in. It takes a few more steps, and the page walks you through each one.
- **Sound tools (optional):** one click installs extra sound tools so you can play sounds louder than 100% and upload more audio types.

The **checklist** at the top of the Setup page shows what's done and what's left. The two chips in the top bar turn green when Twitch and YouTube are connected.

### 3. Find your way around

| Page | What it's for |
| --- | --- |
| **Live Desk** | Everything you need while streaming: test alerts, volume sliders, skip TTS, predictions and a feed of what just happened |
| **Alerts & Sound** | Change each alert's picture, sound, message and volume, and pick a TTS voice |
| **Media Library** | Upload your own images, GIFs, videos and sounds |
| **Overlay Layout** | Drag where alerts show up on your stream |
| **Points & Predictions** | Viewers earn points for watching and bet them on predictions |
| **Commands** | Your chat commands. The chat simulator lets you try them without going live |
| **Teach the AI** | Facts about you, your friends and your running jokes, so `!ask` sounds like your channel |
| **Setup** | The checklist, connections, Starter Pack, backups and help |

Hover any **?** in the dashboard for a short explanation.

### Good to know

- **Closing the window doesn't stop StreamWick.** It keeps running in the system tray (bottom-right of the taskbar) so your alerts and bot stay on. To quit fully, right-click the tray icon and choose **Quit StreamWick**.
- **Your data stays on your PC.** StreamWick makes a backup every day by itself.
- **No message in chat unless you want one.** To have StreamWick say something in chat when it starts, write it on the **Commands** page under **Startup message**.
- **Need help?** On the Setup page, open **Need help? → Copy diagnostics** and paste the report when you ask. It hides your keys automatically.

## Privacy

StreamWick runs on your PC and sends nothing to its maker. What it stores and where your data goes: [Privacy & Terms](https://generaltsl.online/streamwick/privacy/).

## License

Free to use for your own streams. All rights reserved: copying, modifying or redistributing StreamWick isn't allowed. The full license is included with the app.

Made by GeneralTSL.
