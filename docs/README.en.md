<p align="center">
  <a href="../README.md" lang="ru">Русский</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="https://github.com/rustam06/mVoice/releases">All releases</a>
</p>

<h1 align="center">
  <img src="assets/voice.svg" width="408" alt=""><br>
  mVoice
</h1>

<p align="center">
  <strong>Dictation for Mac in English, Russian, and Ukrainian</strong><br>
  Speak and your words appear right at the cursor.
</p>

<p align="center">
  <a href="https://github.com/rustam06/mVoice/releases/tag/v0.4.2"><strong>0.4.2 · 41.4 MB DMG</strong></a> &nbsp;·&nbsp; <strong>3 languages</strong> &nbsp;·&nbsp; <strong>Works offline</strong>
</p>

Reply to a message, capture an idea in Obsidian, or explain a task in Codex without switching windows. Pause to think for as long as you need. When you finish, mVoice inserts the whole thought at once. You can edit it before you hit Send.

> **You say** &nbsp; “Update the read me file.”<br>
> **You see** &nbsp; Update the README file.

A [personal dictionary](#dictionary) makes that possible. Teach it once that “read me file” means “README file” and it will use that spelling the next time you dictate.

## Why TinyASR

For a quick reply, you want the text to appear as soon as you finish speaking. For a long note, you want to keep talking while your Mac catches up. [Telegram’s TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) processes speech as you speak, right on your Mac. The app comes with the model built in. There’s no account to create, model to pick, or second download to wait for.

**All three languages fit in one 38.3 MB file.** Switch from an English email to a Ukrainian message by choosing the language in the menu. Your audio stays on your Mac, even on a flight with no Wi-Fi.

<p align="center">
  <img src="assets/model-sizes.svg" width="680" alt="Model file sizes. TinyASR 38.3 MB, Whisper Small 488 MB, Whisper Large v3 Turbo 1.62 GB, Whisper Large v3 3.10 GB.">
</p>

**The Whisper Large v3 file is about 81 times the size of TinyASR.** How close are they on accuracy? On Russian Common Voice 27, word error rates were nearly identical at **6.16% for TinyASR and 6.10% for Large v3**. On English FLEURS, Large v3 had a clearer advantage at 4.09% compared with TinyASR’s 7.77%. [Benchmarks from the TinyASR team](https://dkaraush.github.io/tinyasr/benchmark.html)

In [our Apple M4 test](MEASUREMENTS.md), the **text was ready 63 ms after the audio ended**, including dictionary replacements. That’s the median of 30 runs with a five-second phrase in synthesized Russian speech. The measurement excludes microphone and editor delays.

<details>
<summary><strong>Compare accuracy across all three languages and see the sources</strong></summary>

The table shows word error rate (WER) on the same FLEURS recordings for each language. Lower is better. The score counts missing, incorrect, and extra words. These are [the TinyASR team’s results](https://dkaraush.github.io/tinyasr/benchmark.html). Your voice, vocabulary, and microphone can all affect accuracy.

| Model | English | Russian | Ukrainian |
|:--|--:|--:|--:|
| **TinyASR** | **7.77%** | **5.11%** | **6.55%** |
| Whisper Small | 6.69% | 10.01% | 20.52% |
| Whisper Large v3 Turbo | 4.69% | 3.65% | 6.87% |
| Whisper Large v3 | 4.09% | 3.37% | 5.85% |

The chart compares files on disk. mVoice uses [en-ru-uk.tzf](https://huggingface.co/TelegramMessenger/TinyASR/tree/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models) with 4-bit weights. The Whisper files are the whisper.cpp versions of [Small](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-small.bin), [Large v3 Turbo](https://huggingface.co/ggerganov/whisper.cpp/tree/main), and [Large v3](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3.bin). Smaller Whisper variants exist. File size depends on the format and weight compression. We haven’t compared inference speeds on the same Mac.

The DMG (41.4 MB) and ZIP (38.8 MB) contain the same app for Apple Silicon and Intel, including the speech recognition model and a voice activity detector.

</details>

## Install on your Mac

<p align="center">
  <a href="https://github.com/rustam06/mVoice/releases/download/v0.4.2/mVoice-0.4.2-macOS-universal.dmg"><img src="assets/download-en.svg" width="218" alt="Download mVoice for Mac as a DMG"></a><br>
  <strong>mVoice 0.4.2</strong> · Pre-release · 41.4 MB DMG<br>
  macOS 13 or later · Apple Silicon and Intel<br>
  <a href="https://github.com/rustam06/mVoice/releases/download/v0.4.2/mVoice-0.4.2-macOS-universal.zip">Download ZIP, 38.8 MB</a>
</p>

**Upgrading from 0.4.1 or earlier?** The update feed has moved. Choose **Выйти** (Quit) in the old app and install 0.4.2 manually once. Your dictionary and recording mode will carry over. For future updates, choose **Проверить обновления…** (Check for updates).

1. **Click Download for Mac** and open the DMG. Drag mVoice onto the Applications folder in the same window.
2. **Open mVoice** from Applications. Look for the microphone in the menu bar near the clock. You can now eject the disk image.
3. **Allow microphone access and text input.** If there’s no prompt, click the menu bar icon for guidance. If macOS asks which apps to allow, select the editors where you want to dictate.

> This build has an ad hoc signature and hasn’t been notarized by Apple. macOS may block it or ask for permissions again after an update. Keep macOS protections enabled.

## Start dictating

**The menus are in Russian.** To dictate in English, click the menu bar icon and choose **Язык диктовки** (Dictation language) → **English**. The app starts in Russian each time you launch it.

Click in a text field. Hold the <kbd>⌘</kbd> key **to the right of the space bar**. When you see **Говорите** (Speak), start talking. Release the key to insert the text. Press <kbd>Esc</kbd> while recording to cancel.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/menu-dark.png">
    <img src="assets/menu-light.png" width="378" alt="The mVoice 0.4.1 menu with recording modes, dictation language, dictionary, and update check">
  </picture>
</p>

- **Удерживать** (Hold) is the default mode.
- **Нажать для старта и остановки** (Press to start and stop) lets you dictate hands-free between two taps of the right <kbd>⌘</kbd> key.
- **Проверить обновления…** (Check for updates) looks for a newer release on GitHub and offers to open its page. If the check fails, choose **Все версии** (All releases).

## Dictionary

If you keep correcting the same name or phrase, give it a dictionary entry. mVoice checks the recognized text just before it inserts it. You can fix a product name, spell a colleague’s surname, or expand “my sign off” into “Best wishes, Anna”.

Click the menu bar icon and choose **Словарь…** (Dictionary). Five examples are ready to use. The left column shows what mVoice looks for. The right column shows what it will type.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dictionary-dark.png">
    <img src="assets/dictionary-light.png" width="646" alt="Dictionary search and five built-in replacements for README, GitHub, Codex, ChatGPT, and mVoice">
  </picture>
</p>

### Add a replacement

Suppose you dictate “Update the README file” and the result says “Update the read me file”.

1. Click **Добавить** (Add).
2. In **Что слышит приложение** (What the app hears), type the words as they appeared in the text, such as `read me file`. Separate different spellings with commas.
3. In **Как писать** (What to write), type `README file` and click **Сохранить** (Save).

The screenshot shows the same steps for two Russian spellings of Obsidian. Either spelling produces **Obsidian**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/replacement-dark.png">
    <img src="assets/replacement-light.png" width="448" alt="New replacement form with обсидиан and обсидиэн in the first field and Obsidian in the second">
  </picture>
</p>

Return to your editor and dictate again. Changes take effect with the next recording.

### Manage your entries

- **Find and edit.** Search for either spelling. Click the row, make your changes, and save.
- **Delete.** Click the trash icon next to an entry and confirm.
- **Pause replacements.** Turn off the switch at the top right. Your list stays on your Mac and dictation continues without replacements.

**When a word has two meanings**, use a longer phrase. A rule for “read me file” lets you keep “read me a story” as ordinary text. The longest matching phrase wins. Matching ignores capitalization and uses whole words.

## More details

<details>
<summary><strong>How do I switch languages?</strong></summary>

Open **Язык диктовки** and choose **English**, **Русский** (Russian), or **Українська** (Ukrainian). Try “Please send me the meeting notes tomorrow morning” in English or “Будь ласка, надішліть мені план зустрічі завтра вранці” in Ukrainian.

Each recording uses one language. Its name appears next to **Говорите** while you speak. Your choice lasts until you switch languages or quit. You can keep your keyboard layout. Language detection and translation are not available.

</details>

<details>
<summary><strong>What if my Mac misses the first word?</strong></summary>

Wait for **Говорите**. It appears once the microphone starts delivering audio. A wireless headset may take a moment to connect.

If the sound is too quiet, click the menu bar icon and choose **Выбрать микрофон…** (Choose microphone) when prompted. Check that the input level moves as you speak. If it does, check the dictation language.

If a short recording comes back empty, mVoice may process the same audio once more on your Mac. You don’t need to repeat the word while it’s processing. The app makes a single insertion attempt.

</details>

<details>
<summary><strong>Why does macOS ask again tomorrow?</strong></summary>

On macOS 27.3 and later, your Mac can ask for separate permission for each editor. With **Ask First**, it asks again when temporary access expires. After granting access, start dictation again.

For an editor you trust, open **System Settings → Privacy &amp; Security → System &amp; App Protection Override**. Click **ⓘ** next to mVoice (maximejoVoice in 0.4.0) and choose **At Any Time** for that editor only.

Full Disk Access isn’t required. Earlier macOS versions may list app control under **Accessibility**. See Apple’s guides to [app permissions](https://support.apple.com/en-us/149699) and [microphone access](https://support.apple.com/guide/mac-help/mchla1b1e1fe/mac).

</details>

<details>
<summary><strong>What happens to my audio and text?</strong></summary>

The microphone is active only during dictation. mVoice processes speech on your Mac. It doesn’t upload audio or text, keep a dictation history, or use the clipboard for insertion. Your recording mode and dictionary settings are saved locally.

The app goes online only when you choose **Проверить обновления…** (Check for updates). It requests a list of public releases from GitHub without sending your dictionary, audio, or text. The check never runs automatically at launch or during dictation.

App control permissions allow more than text entry. Grant access only to apps where you want to dictate. mVoice uses this access to handle the right <kbd>⌘</kbd> key, check the focused field, and insert text. It checks the cursor position without reading the field contents. Once inserted, the text is available to the editor just like text you type.

[SHA-256 checksums for the DMG and ZIP](https://github.com/rustam06/mVoice/releases/download/v0.4.2/SHA256SUMS)

</details>

<details>
<summary><strong>Why didn’t the text appear?</strong></summary>

Click the menu bar icon to see what happened. Moving to a different window or field while dictating cancels insertion. Password fields are blocked. Some editors don’t reliably report the cursor position.

**In Obsidian**, open the note in editing view and click in the text. Live Preview and Source mode are supported. Reading view doesn’t accept dictation.

If an editor can’t confirm insertion, check the field before trying again. mVoice avoids duplicate text by making only one insertion attempt.

</details>

<details>
<summary><strong>Technical details</strong></summary>

On the [releases page](https://github.com/rustam06/mVoice/releases), choose the **DMG** or **ZIP** named after the app. GitHub’s **Source code** archives contain only documentation, images and licenses. The mVoice source lives in a separate private repository.

mVoice is an independent Swift and AppKit project. It uses a Zipformer model with 4-bit weights (INT4), the [TinyASR engine](https://github.com/dkaraush/tinyasr), and Silero VAD for voice activity detection.

The Mac build is signed locally without a Developer ID. Testing used an Apple M4 running macOS 27.3.1. Intel tests ran through Rosetta. We haven’t tested on a physical Intel Mac or older macOS releases. Windows and Linux builds are not available yet.

[Measurements (Russian)](MEASUREMENTS.md) · [Third-party notices](../ThirdParty/NOTICE.md)

</details>

---

<p align="center">
  Idea and testing by <a href="https://github.com/rustam06">maximejo</a> &nbsp;·&nbsp; Code by <a href="https://github.com/codex">Codex</a><br>
  <a href="../CONTRIBUTORS.md">Contributors</a> · <a href="../LICENSE">MIT license</a>
</p>
