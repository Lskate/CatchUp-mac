<div align="center">

<img src="https://raw.githubusercontent.com/Lskate/CatchUp/main/docs/catchup-welcome.gif" width="360" alt="CatchUp: the tomato mascot says welcome in seven languages">

# CatchUp for macOS

**A pop-up dictionary for games that sends your words straight to Anki, now on the Mac.**
Point at a word, press **⌥Q**, read the translation, and one click turns it into an **Anki** card.

![macOS 14+](https://img.shields.io/badge/macOS-14%2B-000000?logo=apple)
![Free](https://img.shields.io/badge/price-free-brightgreen)

### [⬇ Download for macOS](https://github.com/Lskate/CatchUp-mac/releases/latest/download/CatchUp-mac.dmg) · [All releases](https://github.com/Lskate/CatchUp-mac/releases) · [Website](https://catchup-app.github.io/) · [Docs](https://catchup-app.github.io/docs/#install-mac) · [Discord](https://discord.gg/srXpB7dmvR)

</div>

---

This is the macOS version of [CatchUp](https://github.com/Lskate/CatchUp). Learning a language by playing games in it, reading a visual novel or watching a show with subtitles? Point at the word on screen and press **⌥Q** (Option+Q). CatchUp reads the text on screen, finds the word in its dictionaries and shows the translation on top of the game. One more click and the word is in Anki together with the sentence.

Nothing is injected into the game and its memory is never read: CatchUp only takes a picture of the screen, like screen recording does.

The Windows version lives in [Lskate/CatchUp](https://github.com/Lskate/CatchUp).

## Requirements

- macOS 14 Sonoma or newer
- Apple Silicon or Intel Mac

## Install

1. Download [`CatchUp-mac.dmg`](https://github.com/Lskate/CatchUp-mac/releases/latest/download/CatchUp-mac.dmg) from the latest release.
2. Open the dmg and drag **CatchUp** into the **Applications** folder.
3. Open CatchUp. The app is not notarized by Apple yet, so macOS blocks the first launch. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the message about CatchUp, then confirm. You only need to do this once.
4. The setup wizard walks you through the rest: the language you study, dictionaries, the **Screen Recording** and **Accessibility** permissions, and Anki.
5. Point at a word in a game or video and press **⌥Q**.

CatchUp lives in the menu bar: look for the tomato icon at the top of the screen and right-click it for the menu.

## Permissions

The setup wizard asks for both. They are needed for this:

| Permission | Why |
|---|---|
| **Screen Recording** | to read the word under the cursor off the screen |
| **Accessibility** | for the global hotkey ⌥Q and the pop-up on top of the game |

You can also turn them on later in **System Settings → Privacy & Security**. If CatchUp still can't see the screen after you allow it, quit CatchUp and open it again.

## What's inside

| | |
|---|---|
| **⌥Q over any word** | text recognition on the device, a dictionary entry and pronunciation, right on top of the game |
| **Freeze frame ⌥⇧R** | freezes the frame so you can pick words calmly in fast scenes |
| **Languages** | English, German, French, Spanish, Italian, Portuguese, Polish, Japanese, Serbian (Latin and Cyrillic), Russian, Ukrainian |
| **Dictionaries** | free dictionaries for every language, downloaded in one click from the app, or add your own (StarDict, Yomitan, Lingvo DSL, MDict) |
| **Translation in context** | optional, with your own free Gemini key, stored in the macOS Keychain |
| **Anki** | through AnkiConnect: the word, the sentence, a screenshot and audio in the card |
| **Interface** | light and dark, English and Russian |

## Full-screen games

Turn off the game's own full-screen mode and use windowed mode, then make the window full screen with the green button in its top-left corner. In the game's own full-screen mode macOS doesn't let other windows appear on top of it.

## Updating

Download the new `CatchUp-mac.dmg` and drag CatchUp into Applications again, replacing the old copy. Your words and settings stay.

## Feedback

Questions, a bug, or a word that wasn't recognised? Ask in our [Discord](https://discord.gg/srXpB7dmvR) (there's a #help-mac channel) or open an [issue](https://github.com/Lskate/CatchUp-mac/issues), and attach a screenshot.

If CatchUp helps you, give the repository a ⭐ so other learners can find it.

<div align="center">

© 2026 Lskate · CatchUp is free · [catchup-app.github.io](https://catchup-app.github.io/)

</div>
