[← mVoice на русском](../README.md) · [mVoice in English](README.en.md) · [Interactive benchmark](https://dkaraush.github.io/tinyasr/benchmark.html)

# TinyASR · результаты тестов / benchmark data

Данные авторов TinyASR из [карточки модели Telegram](https://huggingface.co/TelegramMessenger/TinyASR#models--benchmarks) и [таблицы тестов](https://github.com/dkaraush/tinyasr/blob/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/benchmark.html) для версии движка в mVoice 0.6.4. Для сравнения в README выбраны шесть моделей, строки FLEURS и результаты на M5 Pro. Строки и столбцы поменяли местами для удобства чтения. [Замеры самого приложения](MEASUREMENTS.md) приведены отдельно.

The results come from [Telegram’s model card](https://huggingface.co/TelegramMessenger/TinyASR#models--benchmarks) and the [TinyASR benchmark](https://github.com/dkaraush/tinyasr/blob/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/benchmark.html) for the engine revision used in mVoice 0.6.4. The README compares six models from the FLEURS and M5 Pro results, with rows and columns swapped for readability. [App measurements](MEASUREMENTS.md) are separate.

| Данные / Data | Содержание / Contents |
|:--|:--|
| [Карточка модели / Model card](tinyasr-card.csv) | 81 строка с вариантами письма / 81 rows including script variants · WER / CER (%) |
| [Слова / Word error rate](tinyasr-wer.csv) | 209 тестов / tests · 73 языка / languages · 25 систем / systems |
| [Символы / Character error rate](tinyasr-cer.csv) | Те же тесты, по символам / Same tests, measured by character |
| [Особые случаи / Scoring notes](tinyasr-notes.csv) | Неполные выборки и транслитерация / Partial coverage and uroman transliteration |

**Как читать.** Сравнивайте модели в одной строке. Чем меньше число, тем лучше. Пустая ячейка или прочерк означает, что авторы не привели результат. В карточке модели сохранены округление и одиночные значения из оригинала. В полной таблице одинаковые языки могут встречаться в нескольких наборах записей. У каждой системы свой набор тестов, поэтому общее среднее может вводить в заблуждение.

**How to read.** Compare systems within the same row. Lower error rates are better. A blank or dash means no score was reported. The model card retains the original rounding and single values. In the full tables, each row represents a language and dataset pair. Coverage differs by system, so overall averages can be misleading.

## WER · ошибки в словах / word errors (%)

Ошибки — это замены, пропуски и лишние слова в пересчёте на 100 слов эталона. Из-за лишних слов WER может превышать 100%.

WER counts substitutions, deletions and insertions per 100 reference words. Insertions can push it above 100%.

| | Test | TinyASR | GigaAM Multi v2 | ML Kit Basic | Chirp 3 | Apple Speech | Apple Dictation | Whisper Small | Large v3 | Turbo |
|:--|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RU | FLEURS | 5.11 | 2.70 | 11.57 | 2.01 | — | 10.75 | 10.01 | 3.37 | 3.65 |
| RU | Common Voice 17 | 7.58 | 2.09 | 15.29 | 4.18 | — | 14.17 | 17.14 | 5.17 | 5.73 |
| RU | Common Voice 27 | 6.16 | 1.95 | 13.17 | 4.66 | — | 14.20 | 14.93 | 6.10 | 6.34 |
| RU | GOLOS (crowd) | 16.69 | 3.43 | 19.21 | 14.07 | — | 17.40 | 29.65 | 14.32 | 13.97 |
| RU | RuLibriSpeech | 12.48 | 3.20 | 23.84 | 14.58 | — | 21.21 | 23.13 | 8.82 | 9.74 |
| EN | FLEURS | 7.77 | 4.95 | 11.62 | 3.38 | 7.43 | 12.12 | 6.69 | 4.09 | 4.69 |
| EN | Common Voice 17 | 13.48 | 7.03 | 22.32 | 8.92 | 11.67 | 20.43 | 14.89 | 8.50 | 10.36 |
| EN | AMI (IHM) | 27.70 | 14.22 | 38.87 | 18.61 | 20.57 | 31.82 | 35.82 | 38.52 | 23.32 |
| EN | Common Voice 27 | 16.51 | 8.08 | 26.87 | 10.96 | 14.70 | 22.45 | 16.64 | 11.49 | 19.20 |
| EN | LibriSpeech (other) | 8.30 | 3.67 | 18.11 | 4.66 | 4.04 | 15.90 | 7.02 | 3.34 | 3.63 |
| EN | VoxPopuli | 9.49 | 6.55 | 16.79 | 8.81 | 10.53 | 15.77 | 8.91 | 9.35 | 11.91 |
| UK | FLEURS | 6.55 | — | — | 3.70 | — | 12.94 | 20.52 | 5.85 | 6.87 |
| UK | Common Voice 17 | 8.57 | — | — | 6.46 | — | 15.17 | 30.30 | 10.60 | 13.38 |
| UK | Common Voice 27 | 9.16 | — | — | 7.64 | — | 17.19 | 33.57 | 13.35 | 15.36 |

<details>
<summary><strong>CER · ошибки в символах / character errors (%)</strong></summary>

| | Test | TinyASR | GigaAM Multi v2 | ML Kit Basic | Chirp 3 | Apple Speech | Apple Dictation | Whisper Small | Large v3 | Turbo |
|:--|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| RU | FLEURS | 1.38 | 0.97 | 3.40 | 0.68 | — | 2.98 | 2.59 | 0.88 | 0.90 |
| RU | Common Voice 17 | 2.08 | 0.68 | 5.41 | 1.41 | — | 4.45 | 5.05 | 1.47 | 1.58 |
| RU | Common Voice 27 | 1.45 | 0.50 | 3.95 | 1.68 | — | 4.49 | 4.28 | 1.86 | 1.54 |
| RU | GOLOS (crowd) | 7.07 | 1.64 | 8.83 | 7.80 | — | 10.07 | 11.11 | 6.74 | 6.17 |
| RU | RuLibriSpeech | 3.54 | 0.71 | 6.38 | 10.15 | — | 5.89 | 6.41 | 2.05 | 2.87 |
| EN | FLEURS | 3.40 | 1.92 | 5.63 | 1.54 | 3.21 | 5.56 | 2.87 | 1.71 | 1.99 |
| EN | Common Voice 17 | 6.63 | 3.22 | 12.91 | 4.44 | 5.80 | 11.73 | 7.48 | 4.33 | 5.36 |
| EN | AMI (IHM) | 19.97 | 8.81 | 30.89 | 11.75 | 12.45 | 23.98 | 23.40 | 26.41 | 15.95 |
| EN | Common Voice 27 | 8.62 | 3.57 | 16.21 | 6.00 | 7.36 | 13.19 | 8.64 | 6.28 | 9.90 |
| EN | LibriSpeech (other) | 3.45 | 1.44 | 9.77 | 1.98 | 1.65 | 7.57 | 3.05 | 1.41 | 1.55 |
| EN | VoxPopuli | 5.01 | 3.88 | 9.75 | 4.81 | 5.39 | 8.16 | 4.65 | 5.65 | 8.10 |
| UK | FLEURS | 1.83 | — | — | 1.18 | — | 5.98 | 5.25 | 1.59 | 1.79 |
| UK | Common Voice 17 | 2.04 | — | — | 1.86 | — | 7.10 | 8.33 | 2.59 | 4.84 |
| UK | Common Voice 27 | 2.12 | — | — | 2.25 | — | 8.40 | 9.19 | 3.16 | 3.92 |

</details>

## Размер и скорость / Size and speed

Число 120× означает 120 секунд аудио за секунду вычислений. Больше — быстрее. Для TinyASR на M5 Pro использованы четыре потока и полный контекст (beam 4). У других систем отличаются реализации и ускорители. На смартфоне и видеокарте измерения проводили отдельно. Скорость модели не учитывает весь путь от нажатия клавиши до появления текста в редакторе.

A rate of 120× means 120 seconds of audio processed per second of computation. Higher is faster. TinyASR used four threads and full context (beam 4) on the M5 Pro. Implementations and accelerators vary. Model throughput does not measure end-to-end dictation latency.

| System | Parameters | Download | Galaxy Z Fold7 | Mac M5 Pro | RTX PRO 6000 |
|:--|--:|--:|--:|--:|--:|
| Telegram (tinyasr) | ≈60M | ≈34 MB | 38.7× | 120× | 1317× |
| Google (MLKit Basic) | ? | ≈50 MB | 12.5× | — | — |
| Apple (Speech) | ? | ≈182 MB | — | 65.7× | — |
| Apple (Dictation) | ? | ≈540 MB | — | 34.4× | — |
| Moonshine | 27-61M | ≈120 MB | — | 127× | 1259× |
| Whisper Tiny | 39M | 78 MB | — | 124× | 2072× |
| Whisper Base | 74M | 148 MB | — | 103× | 1069× |
| Whisper Small | 244M | 488 MB | — | 65.5× | 964× |
| OWSM v4 Base | 102M | 408 MB | — | — | 2063× |
| Whisper Large v3 | 1.55B | 3.1 GB | — | 18.9× | 260× |
| Whisper Large v3 Turbo | 809M | 1.6 GB | — | 40.4× | 481× |
| Cohere Transcribe 2 | 2.0B | 4.0 GB | — | 71.9× | 254× |
| Cohere Transcribe 2 Nano | 450M | 900 MB | — | 174× | 526× |
| Parakeet TDT 0.6B v3 | 600M | 1.2 GB | — | 67.1× | 631× |
| omniASR-LLM-7B | 7.0B | 29.1 GB | — | — | 17.8× |
| omniASR-CTC-300M | 300M | 600 MB | — | — | 909× |
| Qwen3-ASR 1.7B | 1.7B | 3.5 GB | — | 19.2× | 261× |
| Qwen3-ASR 0.6B | 600M | 1.2 GB | — | 36.3× | 315× |
| GigaAM Multi v2 | 776M | 1.5 GB | — | 31.3× | 115× |
| OWSM v4 Small | 370M | 1.5 GB | — | — | 781× |
| OWSM v4 Medium | 1.02B | 3.9 GB | — | — | 352× |
| SenseVoice-Small | 234M | 470 MB | — | 104× | 313× |
| Google Chirp 3 | Cloud | API | — | — | — |
| MAI Transcribe 2.5 | Cloud | API | — | — | — |
| Voxtral Small Transcribe 3 | Cloud | API | — | — | — |

В столбце Download сохранены оценки авторов теста. В README мы указываем размер файлов, если он известен. После распаковки [en-ru-uk.tzf](https://huggingface.co/TelegramMessenger/TinyASR/tree/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models) занимает 38 257 705 байт, а [веса GigaAM Multilingual v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2/tree/main) — 1,57 ГБ. Для Whisper использованы [файлы whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp/tree/main) ggml-small.bin и ggml-large-v3.bin. Для диктовки Apple и Parakeet приведены оценки загрузки из таблицы. Размер зависит от формата и сжатия. Сопоставимых замеров памяти в таблице авторов нет.

The Download column preserves the benchmark estimates. The README uses file sizes where available. The unpacked en-ru-uk.tzf is 38,257,705 bytes and GigaAM Multilingual v2 weights take up 1.57 GB. Whisper sizes refer to [whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp/tree/main) files ggml-small.bin and ggml-large-v3.bin. Apple Dictation and Parakeet use the download estimates above. Sizes vary by format and compression. The benchmark provides no comparable memory measurements.

### Источники / Sources

Данные приведены в другом порядке и формате, без пересчёта оценок. Numerical results have been rearranged and converted to Markdown and CSV without recalculating the scores.

- [TelegramMessenger/TinyASR · model card](https://huggingface.co/TelegramMessenger/TinyASR/blob/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/README.md)
- [dkaraush/tinyasr · README](https://github.com/dkaraush/tinyasr/blob/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/README.md) · [benchmark.html](https://github.com/dkaraush/tinyasr/blob/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/benchmark.html)
- [Apache License 2.0](../ThirdParty/Apache-2.0.txt) · [Уведомления / Notices](../ThirdParty/NOTICE.md)
