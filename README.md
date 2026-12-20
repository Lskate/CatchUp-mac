<div align="center">

<img src="https://raw.githubusercontent.com/Lskate/CatchUp/main/docs/catchup-mascot.png" width="120" alt="CatchUp">

# CatchUp for macOS

**A pop-up dictionary for games that sends your words straight to Anki, now on the Mac.**
Point at a word, press **⌥Q**, read the translation, and one click turns it into an **Anki** card.

![macOS 14+](https://img.shields.io/badge/macOS-14%2B-000000?logo=apple)
![Free](https://img.shields.io/badge/price-free-brightgreen)

### [⬇ Download for macOS](https://github.com/Lskate/CatchUp-mac/releases/latest/download/CatchUp-mac.dmg) · [All releases](https://github.com/Lskate/CatchUp-mac/releases) · [Website](https://catchup-app.github.io/) · [Docs](https://catchup-app.github.io/docs/#install-mac)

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
3. Start CatchUp from Applications or Launchpad.

> **"CatchUp can't be opened because Apple cannot check it"?** The app is not notarized by Apple yet. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the message about CatchUp, then confirm. You only need to do this once.

## Permissions

CatchUp asks for two permissions on the first start. Both are needed:

| Permission | Why |
|---|---|
| **Screen Recording** | to read the word under the cursor off the screen |
| **Accessibility** | for the global hotkey ⌥Q and the pop-up on top of the game |

Turn them on in **System Settings → Privacy & Security → Screen & System Audio Recording** and **→ Accessibility**. If CatchUp still can't see the screen after that, quit it and start it again.

## First start

1. Grant the two permissions above.
2. Pick the language you are learning and your own language.
3. Point at a word in a game or video and press **⌥Q**.

## Updating

Download the new `CatchUp-mac.dmg` and drag CatchUp into Applications again, replacing the old copy. Your words and settings stay.

## Feedback

Found a bug or a word that wasn't recognised? Open an [issue](https://github.com/Lskate/CatchUp-mac/issues) and attach a screenshot.

If CatchUp helps you, give the repository a ⭐ so other learners can find it.

<div align="center">

© 2026 Lskate · CatchUp is free · [catchup-app.github.io](https://catchup-app.github.io/)

</div>
