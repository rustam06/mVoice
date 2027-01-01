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
  mVoice turns your voice into finished text in any window, from a messaging app to your email client. Hold down the shortcut key, speak, then let go. Your words appear right away, neatly typed and punctuated.
</p>

<p align="center">
  mVoice uses <a href="https://huggingface.co/TelegramMessenger/TinyASR">TinyASR</a>, Telegram’s speech recognition system, which currently offers the best balance of accuracy, size and resource use for Russian speech recognition.<br>
  It turns speech into text right on your Mac, privately and without an internet connection.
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

We chose TinyASR for its combination of speed, small size and accuracy in recognizing Russian speech. In the [authors’ benchmark on a Mac with an M5 Pro](https://dkaraush.github.io/tinyasr/benchmark.html), the model processed about two minutes of audio per second. Thanks to 4-bit compression, **Russian, English and Ukrainian fit in a single 38.3 MB file**.

On the Russian FLEURS recordings, TinyASR made about **5 errors per 100 words**. Sber’s GigaAM and Whisper Large v3 each made about 3, Google Chirp 3 made 2 and Whisper Small made 10.

Below are the [TinyASR authors’ benchmark results](https://dkaraush.github.io/tinyasr/benchmark.html). They used 400 short recordings per language. The table shows the **word error rate (WER, %)**. It counts substitutions, omissions and extra words. Lower is better. A dash means no result was reported.

**Size** is the size of the model file on disk. The ≈ symbol marks estimated download sizes. Google Chirp 3 processes speech in the cloud.

| Model | Size | Russian | English | Ukrainian |
|:--|--:|--:|--:|--:|
| **TinyASR** | **38.3 MB** | **5.11** | **7.77** | **6.55** |
| GigaAM Multi v2 | 1.57 GB | 2.70 | 4.95 | — |
| Google ML Kit Basic | ≈50 MB | 11.57 | 11.62 | — |
| Google Chirp 3 | Cloud | 2.01 | 3.38 | 3.70 |
| Apple Speech | ≈182 MB | — | 7.43 | — |
| Apple Dictation | ≈540 MB | 10.75 | 12.12 | 12.94 |
| Whisper Tiny | 78 MB | 34.55 | 14.15 | 60.96 |
| Whisper Base | 148 MB | 20.18 | 11.67 | 39.50 |
| Whisper Small | 488 MB | 10.01 | 6.69 | 20.52 |
| Whisper Large v3 Turbo | 1.62 GB | 3.65 | 4.69 | 6.87 |
| Whisper Large v3 | 3.10 GB | 3.37 | 4.09 | 5.85 |
| Parakeet TDT 0.6B v3 | ≈1.2 GB | 4.81 | 4.85 | 6.60 |

**What about Sber’s GigaAM?** [GigaAM Multilingual v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2) made fewer errors in all five Russian and six English tests that included both models. It even outperformed Whisper Large v3 on the Russian FLEURS recordings. But Sber’s [GigaAM model weights](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2/tree/main) take up **1.57 GB**, about **41 times** the size of mVoice’s three-language file. Ukrainian is absent from the list of 21 supported languages.

Speed also matters for everyday dictation. In one second on the M5 Pro, TinyASR processed **120 seconds of audio** and GigaAM processed **31.3 seconds**. With TinyASR, all three languages are available from the start and the app stays compact.

**How much RAM do you need?** [Telegram](https://huggingface.co/TelegramMessenger/TinyASR) estimates that one TinyASR model uses about 100 MiB. That excludes the rest of the app. The benchmark provides no comparable memory measurements for GigaAM or other models. A difference in file size doesn’t imply the same difference in memory use.

<details>
<summary><strong>Compare results on Common Voice 17 and 27</strong></summary>

**Common Voice 17.** In Ukrainian, TinyASR made fewer errors than Whisper Large v3. In English, TinyASR outperformed Whisper Small, although the reverse was true on the FLEURS recordings.

| Model | Size | Russian | English | Ukrainian |
|:--|--:|--:|--:|--:|
| **TinyASR** | **38.3 MB** | **7.58** | **13.48** | **8.57** |
| GigaAM Multi v2 | 1.57 GB | 2.09 | 7.03 | — |
| Google ML Kit Basic | ≈50 MB | 15.29 | 22.32 | — |
| Google Chirp 3 | Cloud | 4.18 | 8.92 | 6.46 |
| Apple Speech | ≈182 MB | — | 11.67 | — |
| Apple Dictation | ≈540 MB | 14.17 | 20.43 | 15.17 |
| Whisper Tiny | 78 MB | 49.09 | 29.44 | 63.24 |
| Whisper Base | 148 MB | 35.59 | 21.66 | 48.63 |
| Whisper Small | 488 MB | 17.14 | 14.89 | 30.30 |
| Whisper Large v3 Turbo | 1.62 GB | 5.73 | 10.36 | 13.38 |
| Whisper Large v3 | 3.10 GB | 5.17 | 8.50 | 10.60 |
| Parakeet TDT 0.6B v3 | ≈1.2 GB | 6.45 | 6.66 | 4.88 |

**Common Voice 27.** In Russian, TinyASR and Whisper Large v3 scored similarly, with word error rates of 6.16% and 6.10%, respectively.

| Model | Size | Russian | English | Ukrainian |
|:--|--:|--:|--:|--:|
| **TinyASR** | **38.3 MB** | **6.16** | **16.51** | **9.16** |
| GigaAM Multi v2 | 1.57 GB | 1.95 | 8.08 | — |
| Google ML Kit Basic | ≈50 MB | 13.17 | 26.87 | — |
| Google Chirp 3 | Cloud | 4.66 | 10.96 | 7.64 |
| Apple Speech | ≈182 MB | — | 14.70 | — |
| Apple Dictation | ≈540 MB | 14.20 | 22.45 | 17.19 |
| Whisper Tiny | 78 MB | 43.86 | 34.20 | 66.50 |
| Whisper Base | 148 MB | 35.87 | 28.23 | 55.76 |
| Whisper Small | 488 MB | 14.93 | 16.64 | 33.57 |
| Whisper Large v3 Turbo | 1.62 GB | 6.34 | 19.20 | 15.36 |
| Whisper Large v3 | 3.10 GB | 6.10 | 11.49 | 13.35 |
| Parakeet TDT 0.6B v3 | ≈1.2 GB | 5.85 | 8.71 | 6.27 |

Google ML Kit Basic runs on the device. Google Chirp 3 is a cloud service. The authors evaluated Apple Speech and Apple Dictation separately. For Apple Dictation in Russian, this test included 399 of the 400 recordings. Noise, your microphone, your accent and proper names can affect your results.

</details>

<details>
<summary><strong>Speed on Mac, model sizes, memory and all 209 tests</strong></summary>

In the [benchmark on a Mac with an M5 Pro](https://dkaraush.github.io/tinyasr/benchmark.html), TinyASR processed about 120 seconds of audio per second. Whisper Tiny processed 124 seconds, Small 65.5, Large v3 Turbo 40.4 and Large v3 18.9. On a Samsung Galaxy Z Fold7, TinyASR processed 38.7 seconds of audio per second and Google ML Kit Basic processed 12.5. The authors used different acceleration methods on each platform. These figures can’t predict exactly when text will appear in your editor.

[In our own mVoice test](MEASUREMENTS.md) on an Apple M4, the text was ready 63 ms after the end of the phrase. This was the median of 30 runs using a single synthesized phrase in version 0.4.0, excluding microphone and insertion latency.

**Where the sizes come from.** For TinyASR, we used the [en-ru-uk.tzf](https://huggingface.co/TelegramMessenger/TinyASR/tree/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models) file bundled with mVoice, which uses 4-bit weights. For GigaAM, we used model.safetensors, and for Whisper, the [ggml files from whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp/tree/main). Compression and file format affect size. The authors may have tested other formats of the same model.

**mVoice memory use.** In [a test on an Apple M4](MEASUREMENTS.md) with the setting used in version 0.6.1, peak memory use while transcribing a ten-minute recording fell from 314 to 142 MiB. 10 seconds after the window closed, the app used 82 MiB instead of 225 MiB. Results may vary on other Macs.

**RAM usage.** For reference, the [whisper.cpp authors](https://github.com/ggml-org/whisper.cpp#memory-usage) estimate about 273 MB for Tiny, 388 MB for Base, 852 MB for Small and 3.9 GB for the Large family. These estimates apply to that runtime. To compare it with TinyASR and GigaAM, you’d need to run the models on the same Mac with the same recordings and measure peak memory use.

[Original Telegram table](tinyasr-card.csv) · [All tests, speed and test conditions](BENCHMARKS.md) · [Word errors](tinyasr-wer.csv) · [Character errors](tinyasr-cer.csv)

</details>


## Dictation

Place the cursor where you want the text or select the text to replace. Hold **right ⌘**, wait for “Speak” and dictate. Pauses won’t stop the recording. Release the key and mVoice will insert the text without sending the message.

- **Without holding the key.** Choose “Press to start and stop”. Press once to start and again to finish.
- **Dictation key.** Right ⌘, either Option (⌥) key or either Control (⌃) key.
- **Cancel.** Press Esc or ⌘C. The latter also copies the selection.

Keep the cursor in place until the text appears. mVoice skips insertion in password fields and when it detects a change of field or loss of focus. If the text doesn’t appear, check the tip in the mVoice menu.

## Transcribing files

Drag a file onto the mVoice icon in the menu bar or choose **“Transcribe a file…”**. Supported formats include **M4A, MP3 and WAV** audio and **MP4, MOV and M4V** video with audio that macOS supports.

mVoice uses both stereo channels and all enabled audio tracks, choosing one of the alternate dubs. It detects a single language for the entire recording. You can change it in the “Recording language” menu.

| Task | How to do it |
|---|---|
| Find a phrase | ⌘F to search, ⌘G for the next match |
| Listen to a passage | Click a word. After scrolling manually, click “Back to playback” to follow the speech again |
| Copy text | Select a passage and press ⌘C or choose “Copy all” |
| Save the result | “Export” → PDF, TXT or Markdown. If there are multiple paragraphs, Markdown adds a timestamp to each one |

**Save the text before closing the window.** There’s no transcript history. ⌘M minimizes the window to the Dock. ⌘W closes it and leaves mVoice in the menu bar.

### Translating a transcript

On **macOS 15 or later**, click “Translate to English” for a Russian recording or “Translate to Russian” for an English one. Apple Translation runs on your Mac and may prompt you to download languages.

Search, copy and export use the selected view — **“Original”, “Translation” or “Both”**. The last option lets you save both languages in one document. Click the translation to hear the original sentence.

<details>
<summary>View a transcript with its translation</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/transcript-dark.png">
    <img src="assets/transcript-light.png" width="624" alt="A meeting transcript in Both mode. The English translation appears below each Russian paragraph.">
  </picture>
</p>
</details>

## Languages

Russian is selected at launch. You can change the language in the **“Dictation language”** menu without switching keyboard layouts. **“More languages…”** offers 35 packs. There are 94 options in total, including writing systems and regional variants. For files, mVoice automatically suggests the pack you need.

## Dictionary

Open **“Dictionary…” → “Add”**. In “What the app hears”, enter the variants separated by commas. In “How to write it”, enter the name, abbreviation or emoji you want. Replacements apply only to dictation.

> “Update the readme and open git hub” → “Update the README and open GitHub”.

## Privacy

Speech, files and your dictionary stay on your Mac. Dictation leaves the clipboard untouched. File transcription doesn’t require a microphone. At your request, mVoice downloads language packs from Hugging Face or checks for updates on GitHub.

## Installation

1. [Download the DMG](https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.dmg), open it and drag mVoice to Applications.
2. Launch mVoice from Applications. Click the **six bars** next to the clock.
3. For dictation, allow microphone access and text entry in the apps you use. Follow the prompts in the mVoice menu.

[ZIP, 43.2 MB](https://github.com/rustam06/mVoice/releases/download/v0.6.4/mVoice-0.6.4-macOS-universal.zip) · [SHA-256 checksums](https://github.com/rustam06/mVoice/releases/download/v0.6.4/SHA256SUMS)

<details>
<summary>If macOS can’t verify the developer</summary>

mVoice is signed locally and hasn’t been notarized by Apple. After the first attempt to open it, go to **System Settings → Privacy & Security**. Click “Open Anyway” for mVoice only if you trust the source and are sure the file is genuine. [Apple’s instructions](https://support.apple.com/en-us/102445)

If macOS reports that the file is damaged or contains malware, do not open it.

</details>

**Updating.** Choose “Check for updates…”. Before replacing the app, save your transcripts and click “Quit”. Your dictionary, dictation key and mode will be preserved.

---

<p align="center">
  Idea and testing by <a href="https://github.com/rustam06">maximejo</a> &nbsp;·&nbsp; Code by <a href="https://github.com/codex">Codex</a><br>
  <a href="MEASUREMENTS.md">Tests for 0.6.4 (build 22)</a> · <a href="../ThirdParty/NOTICE.md">Components</a> · <a href="../CONTRIBUTORS.md">Contributors</a> · <a href="../LICENSE">MIT license</a>
</p>
