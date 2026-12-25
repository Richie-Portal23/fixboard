<div align="center">

# Fix Board

### Circle it. Say it. Fix it. See it live.

**The visual side of Claude Code.** Look at your app on a tablet, circle what's wrong, say what you want, and your AI coding agent fixes it. One tap and you're looking at the new version.

<img src="demo.gif" alt="Circling a problem on the tablet, saying the fix, and seeing the app update" width="720">

**Free during early access** · Android tablet + Windows PC · Works with Claude Code, Codex, Gemini CLI and other AI coding agents

[**Download**](#get-set-up-in-3-steps) · [**Watch it in action**](https://www.youtube.com/@FixBoardApp) · [**Discord**](https://discord.gg/XvbHmUPppT)

</div>

---

## Why Fix Board

Building with an AI agent is fast until you have to *describe* what's wrong. "The button in the top corner is a bit too far left and the text overlaps when you scroll…" Typing that into a terminal is slow, and the AI still has to guess what you mean.

With Fix Board you just **show it**:

1. **Look.** Open your app or web page, on the tablet or on your phone. Your phone's screen shows live on the board.
2. **Circle it.** Draw right on the screen: circle it, cross it out, point an arrow at it.
3. **Say it.** Talk the way you'd talk to someone next to you. Your words are written out as you speak.
4. **Fix it.** Tap Send. Your picture and words go to the AI agent on your PC, and it gets to work.
5. **See it live.** When it's done, one tap puts the new version on your tablet or phone. Not right yet? Circle it again.

You stay on the tablet, testing and talking, while your AI writes the code.

## What it works on

- **Phone apps:** your real phone's screen mirrors onto the board, and new builds go straight to the phone.
- **Tablet apps:** test them right on the tablet, with Fix Board floating over them.
- **Web pages:** open your site and circle what needs fixing.
- **Anything else your AI works on:** if you can see it, you can circle it and say it.

## What it's like

- **A row for every fix.** Each one shows where it's at: Sent, Working, Ready, Check It.
- **Talk to your AI** in the board's chat whenever you want.
- **Mockups:** your AI can send you designs to look at, and you circle and comment on them like anything else.
- **Several projects:** switch between apps and websites, each with its own AI.
- **Record your screen** with your voice and camera, to share what you're building.

I built a whole new app and its website from scratch with Fix Board in two days, and I build Fix Board with Fix Board itself every day.

---

## Fix Board has no AI of its own

Fix Board doesn't include any AI. It's the go-between: it carries what you draw and say from your tablet to **your own AI coding agent** on your PC, whichever one you use (Claude Code, Codex, Gemini CLI or another), and brings its answers back.

That means:
- **You** choose and set up your AI agent, and its provider's terms and privacy rules apply to it.
- **Any costs** for your AI agent are between you and its provider.
- **Every change** your AI agent makes to your code, apps or files is its own work and your responsibility. Review its work and keep backups.

---

## It's early: come try it

Fix Board is brand new, and you'd be one of the first people to use it. It works well every day, but expect rough edges. If you try it, I'd love to hear how setup went, especially if you got stuck. Tell me on [Discord](https://discord.gg/XvbHmUPppT).

## Before you start

- **Your tablet, phone and PC need to be on the same Wi-Fi.**
- An **Android tablet** (Android 10 or newer).
- A **Windows PC** (Mac not tested yet) with Python 3.9 or newer, and an AI coding agent you already use.
- An **Android phone** (optional, Android 10 or newer), to show your phone's screen on the board.

**Your voice uses your tablet's own speech-to-text.** Fix Board has no speech engine built in, which keeps it small (about 3 MB). How well it hears you depends on your tablet: newer tablets with Google's on-device speech work best. Some tablets without Google's apps (such as Amazon Fire) may have no speech-to-text, and then the Mic won't work on them.

## Get set up in 3 steps

### 1. On your tablet: Fix Board

[**Download Fix Board for your tablet**](https://github.com/Richie-Portal23/fixboard/releases/latest/download/fixboard.apk)

<img src="qr-tablet.png" alt="QR code to download Fix Board for your tablet" width="160"><br>Scan with your tablet's camera.

### 2. On your phone: Fix Board Mirror (optional)

Shows your phone's screen live on the board. Open your app on your phone, and circle and talk over it on the tablet. When your AI finishes a fix, your app's newest version goes onto your phone too, while it's showing.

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

Fix Board is made by Richie at Portal 23 Inc. © 2026 Portal 23 Inc. · support@fixboard.ca
