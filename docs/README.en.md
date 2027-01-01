<p align="center">
  <a href="../README.md" lang="ru">Русский</a> &nbsp;·&nbsp; <strong>English</strong> &nbsp;·&nbsp; <a href="https://github.com/rustam06/mVoice/releases">All releases</a>
</p>

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/voice-dark.svg">
    <img src="assets/voice.svg" width="408" alt="">
  </picture><br>
  mVoice
</h1>

<p align="center">
  <strong>Dictate text and transcribe audio and video on your Mac.</strong>
</p>

<p align="center">
  Hold the right ⌘ key, speak, then release it to insert text at your cursor.<br>
  To transcribe a recording, drag an audio or video file onto the mVoice menu bar icon.
</p>

<p align="center">
  <a href="https://huggingface.co/TelegramMessenger/TinyASR">TinyASR</a> runs on your Mac. English, Russian and Ukrainian work offline out of the box.
</p>

<p align="center">
  <a href="https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.dmg"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/download-en-dark.svg">
    <img src="assets/download-en.svg" width="218" alt="Download mVoice for Mac as a DMG">
  </picture></a><br>
  <a href="https://github.com/rustam06/mVoice/releases/tag/v0.6.4">Version 0.6.4</a> · 45.1 MB DMG<br>
  macOS 13 or later · Apple Silicon and Intel
</p>

<p align="center">
  <a href="#installation">Install</a> ·
  <a href="#dictation">Dictation</a> ·
  <a href="#transcribe-a-file">Files</a> ·
  <a href="#translating-a-transcript">Translation</a> ·
  <a href="#languages">Languages</a> ·
  <a href="#dictionary">Dictionary</a> ·
  <a href="#why-tinyasr">Model and tests</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#questions-and-answers">Help</a>
</p>

## What’s new in 0.6.4

- **Short replies and long pauses.** Short words before or after a long pause are less likely to go missing. You decide when to stop recording.
- **Text goes to the original field.** mVoice starts checking the field as soon as you press the key. If mVoice detects a window change or can’t confirm the cursor position, it cancels insertion.
- **Recordings with multiple speakers.** mVoice combines speech recorded on separate channels or audio tracks. If a WAV header indicates the file was cut short, you’ll see a warning above the transcript.

[Full release notes and upgrade instructions (Russian)](https://github.com/rustam06/mVoice/releases/tag/v0.6.4) · [Test results (Russian)](MEASUREMENTS.md)

## Getting started

**Write a message.** Click in the text field and hold the right <kbd>⌘</kbd> key. Wait for **Говорите** (Speak), dictate your message and release the key. You can review and edit the text before sending it. mVoice never sends the message for you.

**Review a recording.** Drag a voice memo or meeting video onto the mVoice icon near the clock. Click any word in the transcript to hear that part of the recording. On macOS 15 or later, you can [translate transcripts between English and Russian](#translating-a-transcript).

mVoice is an independent app. You can use it without an account or the Telegram app. The menus are in Russian. [Download additional languages](#languages) as you need them.

## Why TinyASR

TinyASR includes a speech recognition library and a set of compact models. mVoice starts recognizing speech while you’re still talking. It adds punctuation automatically. When you transcribe a file, TinyLID identifies the language and TinyPAR breaks long transcripts into paragraphs.

We chose TinyASR for its speed, small size and accuracy in Russian. In the [authors’ Mac M5 Pro benchmark](https://dkaraush.github.io/tinyasr/benchmark.html), it processed about two minutes of audio per second. With 4-bit model weights, **one 38.3 MB file covers English, Russian and Ukrainian.**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/model-sizes-dark.svg">
    <img src="assets/model-sizes.svg" width="680" alt="Model files on disk. TinyASR 38.3 MB, Whisper Small 488 MB, GigaAM Multi v2 1.57 GB, Whisper Large v3 Turbo 1.62 GB, Whisper Large v3 3.10 GB.">
  </picture>
</p>

### How often do the models make mistakes?

On the English FLEURS recordings, TinyASR made about **8 errors per 100 words**. Whisper Small made about 7, Sber’s GigaAM about 5, Whisper Large v3 about 4 and Google Chirp 3 about 3.

The [TinyASR authors’ benchmark](https://dkaraush.github.io/tinyasr/benchmark.html) used 400 short recordings per language for this comparison. **Word error rate (WER, %)** counts substitutions, omissions and extra words. Lower is better. A dash means no score was reported.

**Size** refers to the model file on disk. The ≈ symbol marks an estimated download size. Google Chirp 3 processes speech in the cloud.

| Model | Size | English | Russian | Ukrainian |
|:--|--:|--:|--:|--:|
| **TinyASR** | **38.3 MB** | **7.77** | **5.11** | **6.55** |
| GigaAM Multi v2 | 1.57 GB | 4.95 | 2.70 | — |
| Google ML Kit Basic | ≈50 MB | 11.62 | 11.57 | — |
| Google Chirp 3 | Cloud | 3.38 | 2.01 | 3.70 |
| Apple Speech | ≈182 MB | 7.43 | — | — |
| Apple Dictation | ≈540 MB | 12.12 | 10.75 | 12.94 |
| Whisper Tiny | 78 MB | 14.15 | 34.55 | 60.96 |
| Whisper Base | 148 MB | 11.67 | 20.18 | 39.50 |
| Whisper Small | 488 MB | 6.69 | 10.01 | 20.52 |
| Whisper Large v3 Turbo | 1.62 GB | 4.69 | 3.65 | 6.87 |
| Whisper Large v3 | 3.10 GB | 4.09 | 3.37 | 5.85 |
| Parakeet TDT 0.6B v3 | ≈1.2 GB | 4.85 | 4.81 | 6.60 |

**Why not use Sber’s GigaAM?** [GigaAM Multilingual v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2) made fewer errors across all five Russian and six English tests that covered both models. It even outperformed Whisper Large v3 on Russian FLEURS. Its [model weights](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2/tree/main) take up **1.57 GB**, about **41 times** the size of the three-language file in mVoice. Ukrainian is absent from GigaAM’s list of 21 languages.

Speed also matters for everyday dictation. In one second on the M5 Pro, TinyASR processed **120 seconds of audio** and GigaAM processed **31.3 seconds**. TinyASR keeps mVoice small while including all three languages from the start.

**How much RAM does it take?** [Telegram](https://huggingface.co/TelegramMessenger/TinyASR) estimates about 100 MiB for one TinyASR model. That excludes the rest of the app. The benchmark provides no comparable RAM measurements for GigaAM or the other models. A 41-fold difference in file size doesn’t imply a 41-fold difference in RAM usage.

<details>
<summary><strong>Compare Common Voice 17 and 27</strong></summary>

**Common Voice 17.** On these recordings, TinyASR outperformed Whisper Large v3 in Ukrainian and Whisper Small in English.

| Model | Size | English | Russian | Ukrainian |
|:--|--:|--:|--:|--:|
| **TinyASR** | **38.3 MB** | **13.48** | **7.58** | **8.57** |
| GigaAM Multi v2 | 1.57 GB | 7.03 | 2.09 | — |
| Google ML Kit Basic | ≈50 MB | 22.32 | 15.29 | — |
| Google Chirp 3 | Cloud | 8.92 | 4.18 | 6.46 |
| Apple Speech | ≈182 MB | 11.67 | — | — |
| Apple Dictation | ≈540 MB | 20.43 | 14.17 | 15.17 |
| Whisper Tiny | 78 MB | 29.44 | 49.09 | 63.24 |
| Whisper Base | 148 MB | 21.66 | 35.59 | 48.63 |
| Whisper Small | 488 MB | 14.89 | 17.14 | 30.30 |
| Whisper Large v3 Turbo | 1.62 GB | 10.36 | 5.73 | 13.38 |
| Whisper Large v3 | 3.10 GB | 8.50 | 5.17 | 10.60 |
| Parakeet TDT 0.6B v3 | ≈1.2 GB | 6.66 | 6.45 | 4.88 |

**Common Voice 27.** On Russian recordings, TinyASR and Whisper Large v3 were close at 6.16% and 6.10% respectively.

| Model | Size | English | Russian | Ukrainian |
|:--|--:|--:|--:|--:|
| **TinyASR** | **38.3 MB** | **16.51** | **6.16** | **9.16** |
| GigaAM Multi v2 | 1.57 GB | 8.08 | 1.95 | — |
| Google ML Kit Basic | ≈50 MB | 26.87 | 13.17 | — |
| Google Chirp 3 | Cloud | 10.96 | 4.66 | 7.64 |
| Apple Speech | ≈182 MB | 14.70 | — | — |
| Apple Dictation | ≈540 MB | 22.45 | 14.20 | 17.19 |
| Whisper Tiny | 78 MB | 34.20 | 43.86 | 66.50 |
| Whisper Base | 148 MB | 28.23 | 35.87 | 55.76 |
| Whisper Small | 488 MB | 16.64 | 14.93 | 33.57 |
| Whisper Large v3 Turbo | 1.62 GB | 19.20 | 6.34 | 15.36 |
| Whisper Large v3 | 3.10 GB | 11.49 | 6.10 | 13.35 |
| Parakeet TDT 0.6B v3 | ≈1.2 GB | 8.71 | 5.85 | 6.27 |

Google ML Kit Basic runs on the device. Google Chirp 3 runs in the cloud. The authors tested Apple Speech and Apple Dictation separately. Apple Dictation was scored on 399 of the 400 Russian clips in this test. Your microphone, accent, background noise and proper names can all affect the result.

</details>

<details>
<summary><strong>Mac performance, model sizes, memory and all 209 tests</strong></summary>

In the [authors’ Mac M5 Pro test](https://dkaraush.github.io/tinyasr/benchmark.html), TinyASR processed about 120 seconds of audio per second. Whisper Tiny processed 124, Small 65.5, Large v3 Turbo 40.4 and Large v3 18.9. On the Samsung Galaxy Z Fold7, TinyASR processed 38.7 seconds of audio per second and Google ML Kit Basic processed 12.5. Implementations vary. These figures measure model throughput, so they won’t tell you exactly when text will appear in your editor.

[In our own mVoice test](MEASUREMENTS.md) on an Apple M4, text was ready 63 ms after the audio ended. That was the median of 30 runs with one synthesized phrase in mVoice 0.4.0, excluding microphone and insertion latency.

**Size sources.** We used the 4-bit [en-ru-uk.tzf](https://huggingface.co/TelegramMessenger/TinyASR/tree/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models) file bundled with mVoice, model.safetensors for GigaAM and the [ggml files from whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp/tree/main) for Whisper. Compression and format affect size. The benchmark may use different formats of the same models.

**mVoice memory use.** In [a test on an Apple M4](MEASUREMENTS.md) with the setting used in 0.6.1, peak memory during transcription of a ten-minute recording fell from 314 to 142 MiB. Ten seconds after closing the window, the app used 82 MiB, down from 225 MiB. Results may vary on other Macs.

**RAM usage.** The [whisper.cpp authors](https://github.com/ggml-org/whisper.cpp#memory-usage) estimate about 273 MB for Tiny, 388 MB for Base, 852 MB for Small and 3.9 GB for the Large family. These figures apply to that runtime. A direct comparison with TinyASR and GigaAM would require measuring peak memory on the same Mac with the same recordings.

[Telegram model card data](tinyasr-card.csv) · [Full results and methodology](BENCHMARKS.md) · [Word errors](tinyasr-wer.csv) · [Character errors](tinyasr-cer.csv)

</details>

## Installation

1. [Download the DMG](https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.dmg), open it and drag mVoice onto the Applications folder.
2. Open mVoice from Applications. Look for the six vertical bars near the clock in your menu bar. You can now eject the disk image.
3. Allow microphone access and text entry. If macOS asks you to choose apps, select the editors you use. If no prompt appears, click the mVoice icon for guidance.

[ZIP, 43.2 MB](https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.zip) · [SHA-256 checksums](https://github.com/rustam06/mVoice/releases/download/v0.6.4/SHA256SUMS)

> [!IMPORTANT]
> **If macOS can’t verify the developer.** This build has an ad hoc signature and hasn’t been notarized by Apple. If you trust the source and are sure the file is genuine, try opening it once, then go to **System Settings → Privacy & Security**. Find mVoice and click **Open Anyway**. This exception applies only to mVoice. [Apple’s instructions](https://support.apple.com/en-us/102445)
>
> If macOS reports damage or malware, do not open the file.

**Upgrading mVoice?** Save any transcripts you want to keep. Choose **Выйти** (Quit) in the old app and replace it in Applications. Versions before 0.4.2 use the old update feed, so download the installer manually. Your dictionary and recording mode will carry over. macOS may ask for permissions again.

To check for new versions, choose **Проверить обновления…** (Check for updates) in the menu. You decide when to install an update.

## Dictation

1. Click where you want the text to appear, such as a note, a chat or the Codex message field.
2. Hold the dictation key. By default, it’s the <kbd>⌘</kbd> key **to the right of the space bar**. Wait for **Говорите** (Speak).
3. Speak at your own pace. Pause as long as you need. Release the key to insert the whole phrase once.

To replace a selection, highlight the text before pressing the dictation key. Keep the cursor and selection in place until the result appears.

Press <kbd>Esc</kbd> during recording to cancel. If mVoice detects a change of field, it cancels insertion. In both modes, <kbd>⌘</kbd> + <kbd>C</kbd> copies the selection as usual and cancels dictation.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/menu-dark.png">
    <img src="assets/menu-light.png" width="378" alt="mVoice menu showing the dictation mode, key and language">
  </picture>
</p>

For longer notes, choose **Нажать для старта и остановки** (Press to start and stop). Tap the dictation key once to start and again to finish.

**To change the key**, open the mVoice menu and choose **Клавиша диктовки** (Dictation key). Choose right <kbd>⌘</kbd> Command, either <kbd>⌥</kbd> Option key or either <kbd>⌃</kbd> Control key. **По умолчанию** (Default) restores right <kbd>⌘</kbd>. mVoice remembers both your key and your mode after a restart.

## Transcribe a file

Drag one recording onto the **six vertical bars** in the menu bar. Release it when you see **Отпустите, чтобы расшифровать** (Drop to transcribe). You can also click the icon and choose **Расшифровать файл…** (Transcribe a file).

<p align="center">
  <img src="assets/drop.gif" width="680" alt="A voice memo dragged to mVoice triggers the drop hint, progress bar and transcript."><br>
  <sub>Illustrated example. Actual processing time varies.</sub>
</p>

Use **M4A, MP3 or WAV** audio, or **MP4, MOV or M4V** video with an audio track macOS can decode. mVoice transcribes spoken words. It doesn’t analyze video frames or transcribe music into notation.

**Separate voices.** mVoice uses both stereo channels, even when one is silent. For videos and multitrack M4A files, it combines enabled tracks and selects one track from each group of alternate soundtracks. For example, **Дорожек 2 из 3** means that transcription and playback use two of the three tracks. The selection depends on how the recording app labeled them.

**Incomplete WAV files.** If the file is shorter than its header indicates, mVoice displays a warning above the transcript. Save the text you have. You’ll need the complete recording to transcribe the rest.

mVoice picks **one language for the entire file**. If you dictate in English and receive a recording in Russian, your microphone language stays the same. A recording that mixes languages may contain errors. To try again, choose **Язык записи** (Recording language).

Animated bars indicate language detection. A percentage shows transcription progress. Dictation becomes available again when processing finishes or you cancel it.

While the transcript window is open, mVoice appears in the **Dock** and the <kbd>⌘</kbd> + <kbd>Tab</kbd> app switcher. Minimize the window with <kbd>⌘</kbd> + <kbd>M</kbd> and click the mVoice icon in the Dock to return to the same recording. Close the window with <kbd>⌘</kbd> + <kbd>W</kbd> to keep mVoice running in the menu bar. To quit, press <kbd>⌘</kbd> + <kbd>Q</kbd> while mVoice is active.

If transcription is still in progress, mVoice asks you to confirm before closing the window or quitting. Choose **Продолжить** (Continue) to keep transcribing. If you stop the process, you’ll need to start over next time.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/transcript-dark.png">
    <img src="assets/transcript-light.png" width="624" alt="A meeting transcript in Both mode with an English translation below each Russian paragraph">
  </picture>
</p>

| To | How |
|:--|:--|
| Find a phrase | Press <kbd>⌘</kbd> + <kbd>F</kbd>. Jump to the next match with <kbd>⌘</kbd> + <kbd>G</kbd> |
| Replay a passage | Click a word to play from its approximate position |
| Read at your own pace | Scroll while the recording plays. Click **К воспроизведению** (Back to playback) to follow the audio again. Clicking a word also resumes automatic scrolling and plays from the selected passage |
| Copy text | Choose **Скопировать всё** (Copy all) or select a passage and press <kbd>⌘</kbd> + <kbd>C</kbd> |
| Save a document | Choose **Экспорт** (Export) and select PDF, TXT or Markdown |

PDF, TXT and copied text have no timestamps. Markdown adds a timestamp to each paragraph when there’s more than one. **Save the text before closing the window.** mVoice keeps no transcript history. If you transcribe the recording again, mVoice warns you about unsaved text. Choose **Оставить** (Keep) to return to it.

### Translating a transcript

On macOS 15 or later, choose **Перевести на русский** (Translate to Russian) above an English transcript or **Перевести на английский** (Translate to English) above a Russian one. Apple Translation processes the text on your Mac. macOS may ask to download languages the first time. Dictation and the original transcript stay unchanged.

**Вместе** (Both) shows each translation below its original paragraph. Switch between **Оригинал** (Original), **Перевод** (Translation) and **Вместе** without translating again or losing your place in the recording. Click an original word to play from that word or click a translated word to play from the start of the corresponding sentence in the original recording.

Search, Copy All and Export use the current view. To keep both languages, export them to **separate files** or select **Вместе** to save them in one document.

You can keep reading and switch views while exporting. The file uses the view you selected when you started the export. Wait for it to finish before closing the window.

If your Mac goes to sleep or you lock the screen during translation, the original stays in the window. Start the translation again when you return.

## Languages

**For dictation**, open **Язык диктовки** (Dictation language) and choose your language. You can keep your keyboard layout. Dictation defaults to Russian each time you launch mVoice.

**To add a language**, choose **Язык диктовки → Ещё языки…** (Dictation language → More languages), search for the language and click **Скачать** (Download). There are 35 optional packs. Including the built-in languages, you can choose from 94 options counting regional and script variants.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.png">
    <img src="assets/languages-light.png" width="560" alt="Language search, the installed French and German pack and buttons for downloading additional packs">
  </picture>
</p>

**For a file**, mVoice offers to download the missing pack. Click **Скачать и расшифровать** (Download and transcribe). Processing resumes automatically. French and German, for example, share one 32.3 MB pack. Download it once to use both languages offline.

In **Ещё языки…**, you can repair a damaged pack or remove the whole pack. Switch your dictation language to a different pack before removing the active one.

## Dictionary

The dictionary fixes recurring names, app names and abbreviations **before inserting dictated text**. These rules don’t affect file transcripts.

> **You say** “Open the read me file.”<br>
> **With the rule below** Open the README file.

Open **Словарь…** (Dictionary) from the mVoice menu. Five examples are built in.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dictionary-dark.png">
    <img src="assets/dictionary-light.png" width="600" alt="Searchable dictionary with five built-in replacements">
  </picture>
</p>

### Add a replacement

1. Click **Добавить** (Add).
2. In **Что слышит приложение** (What the app hears), enter `read me file`. Separate alternate spellings with commas.
3. In **Как писать** (What to write), enter `README file` and click **Сохранить** (Save).

The replacement can also be a compound emoji. For example, map `developer emoji` to 👩‍💻. Use the spelling mVoice produces when you dictate the phrase.

The same steps work for names. Here, two Russian spellings become Obsidian.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/replacement-dark.png">
    <img src="assets/replacement-light.png" width="448" alt="New replacement form with two Russian spellings for Obsidian">
  </picture>
</p>

<details>
<summary><strong>Edit, delete or disable replacements</strong></summary>

- **To edit an entry**, search for it, click the row, make your changes and save.
- **To delete it**, click the trash icon and confirm.
- **To pause replacements**, turn off the switch at the top right. Your entries stay in place.
- **For words with multiple meanings**, use a phrase. Replacing “read me file” leaves “Read me a story” alone. When two entries match, the longer phrase wins.

The dictionary matches whole words and ignores capitalization.

</details>

## Privacy

- Dictation and file transcription run on your Mac. File transcription does not use the microphone. mVoice keeps no recording or transcript history.
- Dictation leaves the clipboard untouched. File transcripts go to the clipboard only when you copy them. Export saves a file to the location you choose.
- Your dictation key, mode, dictionary and downloaded packs stay on your Mac. Packs are stored in `~/Library/Application Support/mVoice/Languages`.
- On your request, mVoice checks GitHub for releases or downloads a language pack from Hugging Face. It does not send recordings, text or your dictionary.

<details>
<summary><strong>Why does mVoice need permission to control other apps?</strong></summary>

mVoice uses this permission to detect your dictation key, check the focused field and insert your text. It checks the cursor position without reading the field contents. Once inserted, the text is available to the editor just like text you type.

This permission allows more than text entry. If macOS offers a choice, grant access only to the apps where you dictate. Full Disk Access isn’t required.

</details>

## Questions and answers

<details>
<summary><strong>Why didn’t the text appear?</strong></summary>

Click the mVoice icon in the menu bar. The message at the top can help explain what happened.

- You changed windows, fields or the selection. If mVoice detects a switch, it cancels insertion even if you return to the original field.
- You pressed <kbd>⌘</kbd> + <kbd>C</kbd> while recording. Start dictating again after copying.
- Dictation is disabled in password fields.
- Some editors can’t reliably report the cursor position.
- The text may be too long for a single insertion in this field. Try dictating it in shorter parts.
- In **Obsidian**, switch from Reading view to Live Preview or Source mode and click inside the note.

In a floating panel, click the text field before dictating and keep the panel open until the text appears. If macOS cannot confirm the destination, mVoice cancels insertion. Check that mVoice has permission to control the app that owns the panel. Some editors do not support safe insertion in floating panels.

If macOS cannot find the cursor, click the field and start dictating again.

If the editor didn’t confirm insertion, check the text first. To avoid duplicates, mVoice doesn’t automatically try again.

</details>

<details>
<summary><strong>Why does the first word go missing or the recording sound quiet?</strong></summary>

Wait for **Говорите** (Speak). It appears when mVoice starts receiving audio. A Bluetooth headset sometimes takes a moment to connect.

For quiet audio, click the mVoice icon → **Выбрать микрофон…** (Choose microphone) and check that the input level moves when you speak. If it does, check the dictation language.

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
- The DMG and ZIP contain the same app for Apple Silicon and Intel, including the base model, voice detector, TinyLID for file language detection and TinyPAR for paragraph breaks.
- The app has an ad hoc signature without a Developer ID.
- For version 0.6.4 (build 22), we tested recognition with synthesized speech and insertion in a dedicated test window on an Apple M4 running macOS 27.3.1. Intel tests ran through Rosetta. We haven’t tested this build on a physical Intel Mac or older versions of macOS.
- Windows and Linux builds are not available yet.

On the [releases page](https://github.com/rustam06/mVoice/releases), choose the **DMG** or **ZIP** named after the app. GitHub’s **Source code** archives contain only documentation, images and licenses. The source lives in a separate private repository.

[Measurements (Russian)](MEASUREMENTS.md) · [Third-party notices](../ThirdParty/NOTICE.md)

</details>

---

<p align="center">
  Idea and testing by <a href="https://github.com/rustam06">maximejo</a> &nbsp;·&nbsp; Code by <a href="https://github.com/codex">Codex</a><br>
  <a href="../CONTRIBUTORS.md">Contributors</a> · <a href="../LICENSE">MIT license</a>
</p>
