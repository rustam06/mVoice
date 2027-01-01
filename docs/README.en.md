<p align="center">
  <a href="../README.md" lang="ru">Русский</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="https://github.com/rustam06/mVoice/releases">All releases</a>
</p>

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/voice-dark.svg">
    <img src="assets/voice.svg" width="264" alt="">
  </picture><br>
  mVoice
</h1>

<p align="center">
  <strong>Dictate text and transcribe audio and video on your Mac.</strong>
</p>

<p align="center">
  mVoice turns your voice into finished text in any window, from a messaging app to your email client. Hold down the shortcut key, speak, then let go. Your words appear right away, neatly typed and punctuated.
</p>

<p align="center">
  <a href="https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.dmg"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/download-en-dark.svg">
    <img src="assets/download-en.svg" width="192" alt="Download mVoice for Mac as a DMG">
  </picture></a><br>
  <a href="https://github.com/rustam06/mVoice/releases/tag/v0.6.4">Version 0.6.4</a> · 45.1 MB DMG<br>
  macOS 13 or later · Apple Silicon and Intel · <a href="#installation">Installation</a>
</p>

## Why TinyASR

<p align="center">
  mVoice uses <a href="https://huggingface.co/TelegramMessenger/TinyASR">TinyASR</a>, Telegram’s speech recognition system. For Russian speech, we think it currently offers the best balance of accuracy, model size and resource use.<br>
  It transcribes your speech privately on your Mac, even when you’re offline.
</p>

TinyASR includes a speech recognition library and a set of compact models. mVoice starts recognizing speech while you’re still talking. It adds punctuation automatically. When you transcribe a file, TinyLID identifies the language and TinyPAR breaks long transcripts into paragraphs.

We chose TinyASR for its speed, small size and accuracy in Russian. In the [authors’ Mac M5 Pro benchmark](https://dkaraush.github.io/tinyasr/benchmark.html), it processed about two minutes of audio per second. With 4-bit model weights, **one 38.3 MB file covers English, Russian and Ukrainian.**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tinyasr-wer-dark.png">
    <img src="assets/tinyasr-wer-light.png" width="404" alt="FLEURS errors per 100 words. TinyASR scored 5.11 in Russian, 7.77 in English and 6.55 in Ukrainian. Compared with Apple, Whisper, Parakeet and GigaAM.">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/model-sizes-dark.svg">
    <img src="assets/model-sizes.svg" width="354" alt="Model sizes and speed on M5 Pro. Telegram (tinyasr) 38.3 MB (120×), Apple (Dictation) ≈540 MB (34.4×), Whisper Small 488 MB (65.5×), Whisper Large v3 3.10 GB (18.9×), Parakeet TDT 0.6B v3 ≈1.2 GB (67.1×), GigaAM Multi v2 1.57 GB (31.3×).">
  </picture>
</p>

<sub>WER counts errors per 100 words. 120× means two minutes of audio per second. ≈ marks estimated download sizes. <a href="BENCHMARKS.md">Full&nbsp;results</a></sub>

## Dictation

The menus are in Russian. Click in a field or select text to replace. Hold **right ⌘**, wait for **Говорите** (Speak) and dictate. Pause as needed. Release to insert the text without sending the message.

- **Tap to toggle.** Choose **Нажать для старта и остановки**. Tap once to start and again to stop.
- **Клавиша диктовки** (Dictation key). Choose right ⌘, either Option (⌥) key or either Control (⌃) key.
- **Cancel.** Press Esc or ⌘C. The latter also copies your selection.

Keep the cursor in place. mVoice skips insertion in password fields or if it detects a focus change. If text doesn’t appear, check the menu bar icon for guidance.

## Transcribe a file

Drag a file onto the menu bar icon or choose **Расшифровать файл…**. Use **M4A, MP3 or WAV** audio or **MP4, MOV or M4V** video with a supported audio track.

mVoice combines both stereo channels and enabled audio tracks, choosing one track per group of alternate dubs. It detects one language per recording. To change it, choose **Язык записи**.

| Task | How |
|---|---|
| Find a phrase | ⌘F to search, ⌘G for the next match |
| Play a passage | Click a word. After scrolling, click **К воспроизведению** to follow playback again |
| Copy text | Select a passage and press ⌘C, or choose **Скопировать всё** for the full text |
| Save a document | **Экспорт** → PDF, TXT or Markdown. Markdown adds timestamps to multi-paragraph transcripts |

**Save before closing.** mVoice keeps no transcript history. Minimize with ⌘M and return from the Dock. Closing the window with ⌘W leaves mVoice in the menu bar.

### Translating a transcript

On **macOS 15 or later**, translate Russian transcripts into English with **Перевести на английский** or English transcripts into Russian with **Перевести на русский**. Apple Translation runs locally and may ask you to download languages the first time.

Search, copy and export use the selected view — **Оригинал** (Original), **Перевод** (Translation) or **Вместе** (Both). Choose **Вместе** to save both languages in one document. Click a translation to hear the original sentence.

<details>
<summary>See a transcript with its translation</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/transcript-dark.png">
    <img src="assets/transcript-light.png" width="624" alt="A meeting transcript in Both mode with an English translation below each Russian paragraph">
  </picture>
</p>
</details>

## Languages

Dictation starts in Russian. Change **Язык диктовки** (Dictation language) without switching keyboard layouts. **Ещё языки…** offers 35 packs for a total of 94 options including regional and script variants. For files, mVoice suggests any missing pack.

## Dictionary

Choose **Словарь… → Добавить** to teach mVoice names and abbreviations. Enter comma-separated spellings as heard under **Что слышит приложение** and the desired text or emoji under **Как писать**. Rules apply only to dictation.

> “Open git hub” → “Open GitHub” with a rule for “git hub”.

## Privacy

Audio, transcripts and dictionary entries stay on your Mac. Dictation leaves the clipboard untouched. File transcription needs no microphone. mVoice contacts Hugging Face for language packs and GitHub for updates only when you ask.

## Installation

1. [Download the DMG](https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.dmg), open it and drag mVoice to Applications.
2. Open mVoice from Applications. Click the **six bars** near the clock in the menu bar.
3. For dictation, follow the prompts to allow microphone access and text entry in the apps you use.

[ZIP, 43.2 MB](https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.zip) · [SHA-256 checksums](https://github.com/rustam06/mVoice/releases/download/v0.6.4/SHA256SUMS)

<details>
<summary>If macOS can’t verify the developer</summary>

mVoice is signed locally and hasn’t been notarized by Apple. If you trust the source and have verified the file, try opening it once. Then go to **System Settings → Privacy & Security** and click **Open Anyway** for mVoice. [Apple’s instructions](https://support.apple.com/en-us/102445)

If macOS reports damage or malware, do not open the file.

</details>

**Updates.** Choose **Проверить обновления…**. Save your transcripts and select **Выйти** (Quit) before replacing the app. Your dictionary, key and recording mode carry over.

---

<p align="center">
  Idea and testing by <a href="https://github.com/rustam06">maximejo</a> &nbsp;·&nbsp; Code by <a href="https://github.com/codex">Codex</a><br>
  <a href="MEASUREMENTS.md">Tests for 0.6.4 (build 22)</a> · <a href="../ThirdParty/NOTICE.md">Components</a> · <a href="../CONTRIBUTORS.md">Contributors</a> · <a href="../LICENSE">MIT license</a>
</p>
