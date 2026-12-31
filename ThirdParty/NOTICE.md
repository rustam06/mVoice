# Сторонние компоненты mVoice

mVoice — независимый проект. Лицензия MIT приложения относится к его собственному коду. У сторонних компонентов сохраняются исходные лицензии.

## TinyASR

- [Движок dkaraush/tinyasr](https://github.com/dkaraush/tinyasr/tree/c2e03f26442ab2e4b9e14c3919a85eede2f86d84), собранный из исходников с C API и стандартной библиотекой Rust.
- [Модель распознавания TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR/tree/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models), встроенный файл `en-ru-uk.tzf` и дополнительные пакеты той же ревизии, загружаемые по выбору пользователя.

Движок и модель распространяются на условиях [Apache License 2.0](Apache-2.0.txt). В закреплённых версиях [движка](https://github.com/dkaraush/tinyasr/blob/c2e03f26442ab2e4b9e14c3919a85eede2f86d84/LICENSE) и [модели](https://huggingface.co/TelegramMessenger/TinyASR/blob/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/LICENSE) одинаковый текст лицензии. Отдельных файлов NOTICE нет.

Для импорта аудио используются также модели [TinyLID и TinyPAR](https://huggingface.co/TelegramMessenger/TinyASR/tree/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models) из той же поставки TinyASR под Apache-2.0.

## Источники данных

По [описанию TinyASR](https://huggingface.co/TelegramMessenger/TinyASR/blob/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/README.md#license), основным источником данных для обучения был [YODAS v3 от ESPnet](https://huggingface.co/datasets/espnet/yodas3). Карточка корпуса и его метаданные содержат сведения о первоисточниках. Исходное аудио YouTube опубликовано под [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Обучающие записи в поставку приложения не входят.

William Chen, Shinnosuke Takamichi, Sayaka Shiota, Satoru Fukayama, Samuele Cornell, Shinji Watanabe. [YODAS v3: Over 1 Million Hours of High-Bandwidth, Stereophonic, Multilingual Speech](https://doi.org/10.21437/Interspeech.2026-386). Interspeech 2026, 5367–5372.

## Silero VAD

Для определения речевых участков используется [Silero VAD](https://github.com/snakers4/silero-vad), Copyright (c) 2020-present Silero Team, [MIT](Silero-VAD-MIT.txt). Файл `silero_vad.onnx` взят из [той же поставки TinyASR](https://huggingface.co/TelegramMessenger/TinyASR/blob/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239/models/silero_vad.onnx.gz). [Исходный текст лицензии Silero](https://github.com/snakers4/silero-vad/blob/caddb3b7ce1dee88a14d5621a0e9a8fdeb2c2c48/LICENSE).

## Rust

Статическая библиотека TinyASR включает части стандартной библиотеки Rust. [Уведомления и лицензии Rust](Rust.txt) соответствуют сборке для Apple Silicon и Intel с Rust 1.101.0.
