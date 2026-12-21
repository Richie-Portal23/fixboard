# Fix Board

Fix Board was built to make working on your projects feel effortless. Draw on the screen, talk it through, and the AI you've connected on your PC handles the rest.

Works with Android apps, websites, and anything else your AI works on.

Version [1.0] · **Free during early access** ([license](LICENSE.md))

---

## Fix Board has no AI of its own

Fix Board doesn't include any AI. It's the go-between: it carries what you draw and say from your tablet to **your own AI coding agent** on your PC, whichever one you use (Claude Code, Codex, Gemini, Grok or another), and brings its answers back.

That means:
- **You** choose and set up your AI agent, and its provider's terms and privacy rules apply to it.
- **Any costs** for your AI agent are between you and its provider.
- **Every change** your AI agent makes to your code, apps or files is its own work and your responsibility. Review its work and keep backups.

---

## Before you start

- **Your tablet, phone and PC need to be on the same Wi-Fi.**
- An **Android tablet** (Android 10 or newer).
- A **Windows PC** (Mac not tested yet) with Python 3.9 or newer, and an AI coding agent you already use.
- An **Android phone** (optional, Android 10 or newer), to show your phone's screen on the board.

## Get set up in 3 steps

### 1. On your tablet: Fix Board

[**Download Fix Board for your tablet**](https://github.com/Richie-Portal23/fixboard/releases/latest/download/fixboard.apk)

<img src="qr-tablet.png" alt="QR code to download Fix Board for your tablet" width="160"><br>Scan with your tablet's camera.

### 2. On your phone: Fix Board Mirror (optional)

Shows your phone's screen live on the board. Open your app on your phone, and circle and talk over it on the tablet. Tapping Restart puts your app's newest version on your phone too, while it's showing.

[**Download Fix Board Mirror for your phone**](https://github.com/Richie-Portal23/fixboard/releases/latest/download/fixboard-mirror.apk)

<img src="qr-phone.png" alt="QR code to download Fix Board Mirror for your phone" width="160"><br>Scan with your phone's camera.

### 3. On your PC: the PC helper

[**Download the PC helper**](https://github.com/Richie-Portal23/fixboard/releases/latest/download/fixboard-pc.zip)

Unzip it anywhere, open your AI agent in your project's folder, and tell it:

> Read FIXBOARD_FOR_AI.md in the Fix Board PC helper folder, then connect this project to Fix Board.

Tell it where the file is, or drag the file into its chat.

When a code shows on your tablet and in your AI's window, tap **Connect** on the tablet.

### Installing outside the Play Store

Fix Board isn't in the Google Play Store, so Android asks two things the first time:
1. **Allow your browser to install apps:** tap **Settings**, switch it on, and go back.
2. If **Play Protect** warns you that it doesn't recognise the app, tap **More details**, then **Install anyway**.

---

## What Fix Board captures, and where it goes

Fix Board has **no accounts, no ads, no analytics and no servers of its own**. Portal 23 Inc. never receives anything you capture. Everything travels only between your own tablet, phone and PC, over your Wi-Fi, encrypted, after you pair them with a code.

| What | When | Where it goes |
|---|---|---|
| **Pictures of your screen** (with your drawing, and one without) | When you tap Send | To your PC, then to your AI agent. Kept on the tablet in History and on your PC in the PC helper's folder until you delete them. |
| **Your words** | While the Mic is on | Turned into text by your tablet's own speech recognition. Fix Board keeps only the text, never the sound. Where your tablet supports it, this happens on the tablet itself; otherwise Android's speech service may process it online under its own privacy terms. The text goes to your PC and your AI agent when you send. |
| **Your notes and chat** | When you send | To your PC and your AI agent. Kept on the tablet and your PC. |
| **Screen recordings** (the screen, your voice, and the camera bubble if it's on) | Only while you're recording with Record | Saved on the tablet in your videos (DCIM/Fix Board). If you switch on **Copy Recordings To PC** in Settings, they're also copied to your PC. |
| **Your phone's screen** | Only while Fix Board Mirror is showing it | To the tablet, to show in the board's phone. Not saved, unless it's in a picture or recording you take. |
| **Websites you open** | When you tap Open | Shown in your tablet's own web browser. |

**What your AI agent receives:** the pictures, words and notes you send go to your AI agent, and from there to its provider (for example Anthropic, OpenAI or Google) under that provider's terms. Don't send anything you wouldn't want your AI provider to see.

---

## Help and ideas

Questions, ideas or problems? Join us on **Discord**: https://discord.gg/XvbHmUPppT

Watch real fixes on **YouTube**: https://www.youtube.com/@FixBoardApp

## License

Free during early access for individuals, students, non-profits and businesses under USD $500,000 in yearly revenue. Larger businesses can try it free for 60 days, then need a commercial license. Use at your own risk. See [LICENSE](LICENSE.md) for the full terms and [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.md) for the open-source parts included.

Fix Board is made by Portal 23 Inc. © 2026 Portal 23 Inc. · support@fixboard.ca
