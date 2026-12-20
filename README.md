# PDF ↔ DOCX Converter — `pdf_docx_converter.py`

Converts documents **PDF → DOCX** and **DOCX → PDF**. Same principle as the
metadata cleaner: the browser is the interface, a local web server on the Python
standard library. Works on **Windows** and **Linux (including ALT Linux)**.

> Difference from the metadata cleaner: a PDF cannot be assembled/disassembled
> with the Python standard library alone — an external engine is required. The
> program finds an available engine itself and uses it.

---

## Conversion engines (in priority order)

| Engine | PDF → DOCX | DOCX → PDF | Installation |
|---|---|---|---|
| **Microsoft Word** (Windows) | ✅ automatically | ✅ automatically | Installed Microsoft Office — nothing else needed |
| **LibreOffice** (headless) | ✅ | ✅ | ALT Linux: `apt-get install LibreOffice` (often already installed). Windows: portable from [libreoffice.org](https://www.libreoffice.org/download/download/) |
| **pdf2docx** (pip) | ✅ fallback | ❌ | `pip3 install --user pdf2docx` |

Priority: on **Windows — Microsoft Word**, on **Linux — LibreOffice**. If neither
is available, `pdf2docx` is used for PDF → DOCX; DOCX → PDF without Word/LibreOffice
is not possible (the program will tell you).

The program **detects** what is available. You can check with:

```bash
python3 pdf_docx_converter.py --check
```

---

## Run

### Windows

Double-click **`pdf_docx_converter.bat`** — the browser will open. Or:

```bat
python pdf_docx_converter.py
```

### ALT Linux / Linux

```bash
chmod +x pdf_docx_converter.sh
./pdf_docx_converter.sh
# or
python3 pdf_docx_converter.py
```

Console mode (no browser):

```bash
python3 pdf_docx_converter.py "Report.pdf"              # PDF → DOCX next to the file
python3 pdf_docx_converter.py "Contract.docx"           # DOCX → PDF next to the file
python3 pdf_docx_converter.py a.pdf b.docx --outdir /tmp/out
```

---

## Interface

* Drag **PDF** and/or **DOCX** files (or a folder) into the window, or select
  them via the buttons.
* The direction is determined **automatically**: `.pdf` → `.docx`, `.docx` → `.pdf`.
* Click **"Convert and download"** — you get a file (if one) or a
  `converted.zip` archive (if several).
* **Originals are not modified** — you download a copy of the result.
* At the top you can see which engines were found (green/red dot) and what to
  install if none are available.

Nothing is sent to the internet: the server listens only on `127.0.0.1`, requests
are protected by a random token. The **"Shut down"** button stops the server.

---

## Command-line parameters

| Parameter | Meaning |
|---|---|
| `paths` | PDF/DOCX files to convert |
| `--outdir FOLDER` | where to put the result (default: next to the source) |
| `--check` | show which engines were found, and exit |
| `--web` | open the web interface (default) |
| `--version` | program version |

Exit codes: `0` — success, `1` — there were errors.

---

## Notes and limitations

* **PDF → DOCX** — the result is editable, but complex layout (tables, columns,
  images) is not transferred perfectly; this is a limitation of all converters.
  Microsoft Word and LibreOffice give the best quality.
* **DOCX → PDF** on Windows is done via Microsoft Word, on Linux — via
  LibreOffice. Without one of them DOCX → PDF is impossible.
* On Windows Word must be closed (the program launches it in hidden mode
  and terminates it after conversion). On first launch, conversion may take
  a few seconds.
* LibreOffice runs in a separate profile, so parallel runs
  do not conflict.
* Original files are not modified in either web or console mode.

---

# Конвертер PDF ↔ DOCX — `pdf_docx_converter.py`

Переводит документы **PDF → DOCX** и **DOCX → PDF**. Тот же принцип, что и у
очистки метаданных: браузер как интерфейс, локальный веб-сервер на стандартной
библиотеке Python. Работает на **Windows** и **Linux (в т.ч. ALT Linux)**.

> Отличие от очистки метаданных: собрать/разобрать PDF средствами одной лишь
> стандартной библиотеки Python нельзя — нужен внешний движок. Программа сама
> находит доступный движок и использует его.

---

## Движки конвертации (в порядке приоритета)

| Движок | PDF → DOCX | DOCX → PDF | Установка |
|---|---|---|---|
| **Microsoft Word** (Windows) | ✅ автоматически | ✅ автоматически | Установленный Microsoft Office — больше ничего не нужно |
| **LibreOffice** (headless) | ✅ | ✅ | ALT Linux: `apt-get install LibreOffice` (часто уже стоит). Windows: portable с [libreoffice.org](https://www.libreoffice.org/download/download/) |
| **pdf2docx** (pip) | ✅ запасной | ❌ | `pip3 install --user pdf2docx` |

Приоритет: на **Windows — Microsoft Word**, на **Linux — LibreOffice**. Если их нет,
для PDF → DOCX используется `pdf2docx`; для DOCX → PDF без Word/LibreOffice
конвертация невозможна (программа скажет об этом).

Программа **сама определяет**, что доступно. Проверить можно:

```bash
python3 pdf_docx_converter.py --check
```

---

## Запуск

### Windows

Дважды щёлкните **`pdf_docx_converter.bat`** — откроется браузер. Или:

```bat
python pdf_docx_converter.py
```

### ALT Linux / Linux

```bash
chmod +x pdf_docx_converter.sh
./pdf_docx_converter.sh
# или
python3 pdf_docx_converter.py
```

Консольный режим (без браузера):

```bash
python3 pdf_docx_converter.py "Отчёт.pdf"              # PDF → DOCX рядом с файлом
python3 pdf_docx_converter.py "Договор.docx"           # DOCX → PDF рядом с файлом
python3 pdf_docx_converter.py a.pdf b.docx --outdir /tmp/out
```

---

## Интерфейс

* Перетащите файлы **PDF** и/или **DOCX** (или папку) в окно, либо выберите
  через кнопки.
* Направление определяется **автоматически**: `.pdf` → `.docx`, `.docx` → `.pdf`.
* Нажмите **«Конвертировать и скачать»** — получите файл (если один) или архив
  `converted.zip` (если несколько).
* **Оригиналы не изменяются** — вы скачиваете копию результата.
* Вверху видно, какие движки найдены (зелёная/красная точка) и что установить,
  если их нет.

Ничего не отправляется в интернет: сервер слушает только `127.0.0.1`, запросы
защищены случайным токеном. Кнопка **«Завершить»** останавливает сервер.

---

## Параметры командной строки

| Параметр | Значение |
|---|---|
| `пути` | файлы PDF/DOCX для конвертации |
| `--outdir ПАПКА` | куда класть результат (по умолчанию рядом с исходником) |
| `--check` | показать, какие движки найдены, и выйти |
| `--web` | открыть веб-интерфейс (по умолчанию) |
| `--version` | версия программы |

Коды возврата: `0` — успех, `1` — были ошибки.

---

## Замечания и ограничения

* **PDF → DOCX** — результат редактируемый, но сложная вёрстка (таблицы,
  колонки, картинки) переносится не идеально; это ограничение всех конвертеров.
  Лучшее качество дают Microsoft Word и LibreOffice.
* **DOCX → PDF** на Windows делается через Microsoft Word, на Linux — через
  LibreOffice. Без одного из них DOCX → PDF невозможен.
* На Windows Word должен быть закрыт (программа запускает его в скрытом режиме
  и завершает после конвертации). При первом запуске конвертация может занять
  несколько секунд.
* LibreOffice запускается в отдельном профиле, поэтому параллельные запуски
  не конфликтуют.
* Оригиналы файлов не изменяются ни в веб-, ни в консольном режиме.
