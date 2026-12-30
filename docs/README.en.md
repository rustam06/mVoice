<p align="center">
  <a href="../README.md" lang="ru">Русский</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="https://github.com/rustam06/mVoice/releases">All releases</a>
</p>

<h1 align="center">
  <img src="assets/voice.svg" width="408" alt=""><br>
  mVoice
</h1>

<p align="center">
  <strong>Speak and your words appear at the cursor.</strong><br>
  Offline dictation for Mac in English, Russian and Ukrainian.
</p>

<p align="center">
  <a href="https://github.com/rustam06/mVoice/releases/download/v0.4.2/mVoice-0.4.2-macOS-universal.dmg"><img src="assets/download-en.svg" width="218" alt="Download mVoice for Mac as a DMG"></a><br>
  <a href="https://github.com/rustam06/mVoice/releases/tag/v0.4.2">Version 0.4.2</a> · 41.4 MB DMG<br>
  macOS 13 or later · Apple Silicon and Intel
</p>

<p align="center">
  <a href="#what-it-does">Overview</a> ·
  <a href="#why-tinyasr">Model</a> ·
  <a href="#installation">Install</a> ·
  <a href="#how-to-dictate">Dictation</a> ·
  <a href="#dictionary">Dictionary</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#questions-and-answers">FAQ</a>
</p>

---

## What it does

mVoice lives in the Mac menu bar and types in the app you’re using. Open a chat, a note in Obsidian or a task in Codex. Hold the right <kbd>⌘</kbd> key, wait for **Говорите** (Speak) and say a sentence. Release the key to insert the text. You decide when to send it.

> **You say** &nbsp; “Update the readme before lunch.”<br>
> **You get** &nbsp; Update the README before lunch.

- **Work offline.** Your Mac turns speech into text, even on a flight with no Wi-Fi.
- **Download once.** All three languages come with the app. No account or extra downloads needed.
- **Take a breath.** Pause, think and continue. mVoice inserts the whole thought when you finish.
- **Get names right.** Add a spelling to the [dictionary](#dictionary) once. Five entries, including README, come with the app.

## Why TinyASR

mVoice uses [Telegram’s TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) to turn speech into text. We wanted you to be able to download the whole app over a phone hotspot and start dictating in any of the three languages.

### 1. The model fits in 38.3 MB

For comparison, OpenAI’s Whisper Large v3 takes up **3.10 GB** on disk, about **81 times** as much. The entire mVoice installer, model included, is **41.4 MB**.

<p align="center">
  <img src="assets/model-sizes.svg" width="680" alt="Model files on disk. TinyASR 38.3 MB, Whisper Small 488 MB, Whisper Large v3 Turbo 1.62 GB, Whisper Large v3 3.10 GB.">
</p>

### 2. Three languages in one file

Write a work email in English, reply to a friend in Ukrainian and take notes in Russian. Just pick the language from the menu. Your keyboard layout can stay the same.

### 3. How accurate is it?

On Russian recordings in the FLEURS dataset, TinyASR averaged **5 errors per 100 words** and Whisper Small averaged **10**. On Ukrainian, TinyASR came close to Whisper Large v3 Turbo. Here are the [TinyASR team’s results](https://dkaraush.github.io/tinyasr/benchmark.html) for all three languages. Lower is better.

| Model | File size | English | Russian | Ukrainian |
|:--|--:|--:|--:|--:|
| **TinyASR (in mVoice)** | **38.3 MB** | **7.77** | **5.11** | **6.55** |
| Whisper Small | 488 MB | 6.69 | 10.01 | 20.52 |
| Whisper Large v3 Turbo | 1.62 GB | 4.69 | 3.65 | 6.87 |
| Whisper Large v3 | 3.10 GB | 4.09 | 3.37 | 5.85 |

Even Whisper Tiny (78 MB) and Base (148 MB) take more space. On the same Russian recordings they averaged about 35 and 20 errors per 100 words, respectively.

**Where does Whisper do better?** Large v3 was more accurate in all three languages on this dataset, with the biggest gap in English. We chose TinyASR for its accuracy in Russian and Ukrainian and because it lets us fit all three languages into one small download.

### 4. What happens when you release the key?

Your Mac starts processing speech while you talk. In [our Apple M4 test](MEASUREMENTS.md), the text was ready **63 ms** after a five-second phrase ended, including dictionary replacements. That’s less than a tenth of a second. The timing excludes microphone latency and insertion into the editor.

<details>
<summary><strong>How we measured performance and where the numbers come from</strong></summary>

**Accuracy.** Word error rate (WER) counts missing, incorrect and extra words per 100 reference words. The TinyASR team [compared the models](https://dkaraush.github.io/tinyasr/benchmark.html) on the same recordings.

The results change with the dataset. On **Common Voice 27**, for example, TinyASR and Whisper Large v3 scored almost identically on Russian.

| Model | English | Russian | Ukrainian |
|:--|--:|--:|--:|
| **TinyASR** | **16.51%** | **6.16%** | **9.16%** |
| Whisper Small | 16.64% | 14.93% | 33.57% |
| Whisper Large v3 Turbo | 19.20% | 6.34% | 15.36% |
| Whisper Large v3 | 11.49% | 6.10% | 13.35% |

These benchmarks evaluate the models. Your microphone, surroundings and vocabulary also affect the text you get in mVoice.

**File sizes.** We compared the 4-bit [en-ru-uk.tzf](https://huggingface.co/TelegramMessenger/TinyASR/tree/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models) file with whisper.cpp’s [Small](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-small.bin), [Large v3 Turbo](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3-turbo.bin) and [Large v3](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3.bin) files. Smaller compressed versions of Whisper are available too.

**Speed.** We ran the same synthesized Russian phrase 30 times on an Apple M4 with the five built-in dictionary rules in mVoice 0.4.0. The median time from the end of the audio to the final text was 63 ms. We haven’t compared the speed of these models on the same Mac.

</details>

## Installation

1. [Download the DMG](https://github.com/rustam06/mVoice/releases/download/v0.4.2/mVoice-0.4.2-macOS-universal.dmg), open it and drag mVoice onto the Applications folder.
2. Open mVoice from Applications. Look for the microphone icon near the clock in your menu bar. You can now eject the disk image.
3. Allow microphone access and text entry. If macOS asks you to choose apps, select the editors you use. If no prompt appears, click the microphone icon for guidance.

[ZIP, 38.8 MB](https://github.com/rustam06/mVoice/releases/download/v0.4.2/mVoice-0.4.2-macOS-universal.zip) · [SHA-256 checksums](https://github.com/rustam06/mVoice/releases/download/v0.4.2/SHA256SUMS)

> [!IMPORTANT]
> **If macOS can’t verify the developer.** This build has an ad hoc signature and hasn’t been notarized by Apple. If you trust the source and are sure the file is genuine, try opening it once, then go to **System Settings → Privacy & Security**. Find mVoice and click **Open Anyway**. This exception applies only to mVoice. [Apple’s instructions](https://support.apple.com/en-us/102445)
>
> If macOS reports damage or malware, do not open the file.

**Upgrading from 0.4.1 or earlier?** The update feed has moved. Choose **Выйти** (Quit) in the old app and install 0.4.2 manually once. Your dictionary and recording mode will carry over. macOS may ask for permissions again.

## How to dictate

1. Click where you want the text to go.
2. Hold the <kbd>⌘</kbd> key **to the right of the space bar** and wait for **Говорите** (Speak).
3. Say your sentence and release the key. The text appears at the cursor.

Changed your mind? Press <kbd>Esc</kbd> while recording to cancel.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/menu-dark.png">
    <img src="assets/menu-light.png" width="378" alt="The mVoice menu with recording modes, dictation language, dictionary, and update check">
  </picture>
</p>

| To do this | Choose this menu item |
|:--|:--|
| Dictate without holding a key | **Нажать для старта и остановки** (Press to start and stop). Tap the right <kbd>⌘</kbd> once to start and again to finish. |
| Switch languages | **Язык диктовки** (Dictation language). Choose **Русский**, **English** or **Українська**. |
| Check for updates | **Проверить обновления…** (Check for updates). If there’s an update, open its release page. If the check fails, choose **Все версии** (All releases). |

The menus are in Russian. Each time you launch mVoice, Russian is selected for dictation. Choose one language per recording. There’s no automatic language detection or translation.

## Dictionary

If you keep correcting the same word, save a replacement. The dictionary checks your text just before insertion. It can fix a product name or expand a phrase like “my sign off” into “Best wishes, Anna”.

Click the microphone icon and choose **Словарь…** (Dictionary). Five entries are ready to use. The left column shows what mVoice looks for. The right column shows what it will type.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dictionary-dark.png">
    <img src="assets/dictionary-light.png" width="646" alt="Dictionary search and five built-in replacements for README, GitHub, Codex, ChatGPT, and mVoice">
  </picture>
</p>

### Add a replacement

Suppose you say “Update the README file” and get “Update the read me file”.

1. Click **Добавить** (Add).
2. In **Что слышит приложение** (What the app hears), enter `read me file`. Separate alternate spellings with commas.
3. In **Как писать** (What to write), enter `README file` and click **Сохранить** (Save).

The screenshot shows the same steps for two Russian spellings of Obsidian.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/replacement-dark.png">
    <img src="assets/replacement-light.png" width="448" alt="New replacement form with обсидиан and обсидиэн in the first field and Obsidian in the second">
  </picture>
</p>

Changes take effect on your next dictation. There’s no need to restart mVoice.

<details>
<summary><strong>Edit, delete or disable replacements</strong></summary>

- **To edit an entry**, search for it, click the row, make your changes and save.
- **To delete it**, click the trash icon and confirm.
- **To pause replacements**, turn off the switch at the top right. Your entries stay in place.
- **For words with multiple meanings**, use a phrase. Replacing “read me file” leaves “Read me a story” alone. When two entries match, the longer phrase wins.

The dictionary matches whole words and ignores capitalization.

</details>

## Privacy

- The microphone is active only during dictation.
- mVoice processes speech on your Mac. It doesn’t upload audio or text, keep a dictation history or use the clipboard to insert text.
- Your recording mode and dictionary settings stay on your Mac.
- mVoice goes online only when you choose **Проверить обновления…** (Check for updates). It requests a list of releases from GitHub without sending your dictionary, audio or text.

<details>
<summary><strong>Why does mVoice need permission to control other apps?</strong></summary>

mVoice uses this permission to detect the right <kbd>⌘</kbd> key, check the focused field and insert your text. It checks the cursor position without reading the field contents. Once inserted, the text is available to the editor just like text you type.

This permission allows more than text entry. If macOS offers a choice, grant access only to the apps where you dictate. Full Disk Access isn’t required.

</details>

## Questions and answers

<details>
<summary><strong>Why didn’t the text appear?</strong></summary>

Click the microphone icon in the menu bar. The message at the top can help explain what happened.

- Switching windows or fields during dictation cancels insertion.
- Dictation is disabled in password fields.
- Some editors can’t reliably report the cursor position.
- In **Obsidian**, switch from Reading view to Live Preview or Source mode and click inside the note.

If the editor didn’t confirm insertion, check the text first. To avoid duplicates, mVoice doesn’t automatically try again.

</details>

<details>
<summary><strong>Why does the first word go missing or the recording sound quiet?</strong></summary>

Wait for **Говорите** (Speak). It appears when mVoice starts receiving audio. A Bluetooth headset sometimes takes a moment to connect.

For quiet audio, click the microphone icon → **Выбрать микрофон…** (Choose microphone) and check that the input level moves when you speak. If it does, check the dictation language.

If mVoice misses a short word, it may process the same audio once more on your Mac. You don’t need to repeat the word. The app inserts the result only once.

</details>

<details>
<summary><strong>Why does my Mac grant access only until tomorrow?</strong></summary>

Starting with macOS 27.3, you can set access for each app. If you choose **Ask First**, macOS asks again when temporary access expires. After granting access, start dictation again.

For a trusted editor, open **System Settings → Privacy & Security → System & App Protection Override**. Click **ⓘ** next to mVoice and choose **At Any Time** for that editor only.

Earlier macOS versions may list this under **Accessibility**. See Apple’s guides to [app permissions](https://support.apple.com/en-us/149699) and [microphone access](https://support.apple.com/en-us/guide/mac-help/mchla1b1e1fe/mac).

</details>

## For the curious

<details>
<summary><strong>Technical details</strong></summary>

- mVoice is an independent project built with Swift and AppKit.
- It uses a Zipformer model with 4-bit weights (INT4), the [TinyASR engine](https://github.com/dkaraush/tinyasr) and Silero VAD for voice activity detection.
- The DMG and ZIP contain the same app for Apple Silicon and Intel, including the model and voice detector.
- The app has an ad hoc signature without a Developer ID.
- We tested microphone dictation on an Apple M4 running macOS 27.3.1. Intel tests ran through Rosetta. We haven’t tested on a physical Intel Mac or older versions of macOS.
- Windows and Linux builds are not available yet.

On the [releases page](https://github.com/rustam06/mVoice/releases), choose the **DMG** or **ZIP** named after the app. GitHub’s **Source code** archives contain only documentation, images and licenses. The source lives in a separate private repository.

[Measurements (Russian)](MEASUREMENTS.md) · [Third-party notices](../ThirdParty/NOTICE.md)

</details>

---

<p align="center">
  Idea and testing by <a href="https://github.com/rustam06">maximejo</a> &nbsp;·&nbsp; Code by <a href="https://github.com/codex">Codex</a><br>
  <a href="../CONTRIBUTORS.md">Contributors</a> · <a href="../LICENSE">MIT license</a>
</p>
