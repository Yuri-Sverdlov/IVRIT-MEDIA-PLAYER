# REPORT — отчёт кодера по активному заданию

> Текущий отчёт кодер -> архитектор. По схеме DEV-NOTES (раздел 1).
> Заполнять под задание `tasks/TASK.md`. Каждый пункт: статус + команда + вывод.

- Задание: TASK-001 — Подготовка окружения LLPlayer под faster-whisper + CUDA
- Исполнитель: Claude Sonnet 4.6 (CLI-агент)
- Дата/время: 2026-06-19
- Итоговый статус: DONE (п.5 — PARTIAL, см. ниже)

---

## Пункт 1 — .NET 10 Desktop Runtime
- Статус: DONE

Команда и вывод:
```powershell
Get-ChildItem "C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App\" | Where-Object { $_.Name -like "10.*" }

Name    FullName
----    --------
10.0.9  C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App\10.0.9
```

.NET 10 Desktop Runtime v10.0.9 установлен. LLPlayer запускается без ошибок (подтверждено
несколькими запусками в п.5).

---

## Пункт 2 — VC++ 2022 x64 redist
- Статус: DONE

Команда и вывод:
```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\x64"

Version : v14.44.35211.00
Major   : 14
Minor   : 44
Bld     : 35211
```

Версия v14.44.35211 — совпадает с данными из CONTEXT.md. ASR/OCR не упадут по этой причине.

---

## Пункт 3 — Железо (GPU/CPU/RAM, runtimes\cuda)
- Статус: DONE

Команды и вывод:
```powershell
Get-WmiObject Win32_VideoController | Where-Object { $_.Name -like "*NVIDIA*" } | Select-Object Name, AdapterRAM, DriverVersion

Name          : NVIDIA GeForce RTX 3050
AdapterRAM    : 4293918720   (~4 GB)
DriverVersion : 32.0.15.9186
```
```powershell
Get-WmiObject Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors

Name                      : 12th Gen Intel(R) Core(TM) i5-12400F
NumberOfCores             : 6
NumberOfLogicalProcessors : 12
```
```powershell
[math]::Round((Get-WmiObject Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)
15.8 GB
```

### runtimes\cuda\win-x64

Папка существует. Содержимое:
```
ggml-base-whisper.dll     528 384 b
ggml-cpu-whisper.dll      604 160 b
ggml-cuda-whisper.dll  73 340 416 b   <- CUDA-библиотека whisper.cpp
ggml-whisper.dll           67 584 b
whisper.dll               483 840 b
```

Вывод: CUDA доступна. `runtimes\cuda` содержит нужные DLL для whisper.cpp+CUDA.
Для faster-whisper CUDA работает через системную CUDA/ctranslate2 (отдельных DLL не нужно —
достаточно текущего драйвера 32.0.15.9186).

---

## Пункт 4 — Обновление yt-dlp
- Статус: DONE
- Версия до: 2025.08.20 (18 346 037 bytes)
- Версия после: 2026.06.09 (18 202 192 bytes)

Команды и вывод:
```powershell
# Текущая версия
& "Plugins\YoutubeDL\yt-dlp.exe" --version
2025.08.20

# Скачивание
Invoke-WebRequest -Uri "https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp.exe" `
    -OutFile "$env:TEMP\yt-dlp-new.exe"
# Размер: 18 202 192 bytes -- OK (> 1 MB)

# Резервная копия
Copy-Item "Plugins\YoutubeDL\yt-dlp.exe" "Plugins\YoutubeDL\yt-dlp.exe.bak"
# Backup: 18 346 037 bytes -- OK

# Замена
Copy-Item "$env:TEMP\yt-dlp-new.exe" "Plugins\YoutubeDL\yt-dlp.exe"

# Проверка новой версии
& "Plugins\YoutubeDL\yt-dlp.exe" --version
2026.06.09
```

Резервная копия: `Plugins\YoutubeDL\yt-dlp.exe.bak`

---

## Пункт 5 — Бутстрап конфига и пути
- Статус: PARTIAL

### Запуск LLPlayer

LLPlayer.exe запускался несколько раз (подтверждённые PID: 34888, 38420, 18604, 15636).
Процесс стартовал штатно (~205 MB RAM). Один запуск завершён штатно через CloseMainWindow().

### Конфиг-файлы

Файлы не созданы ни в одном из проверенных мест:
- `%APPDATA%\LLPlayer` — нет
- `%LOCALAPPDATA%\LLPlayer` — нет
- `C:\ProgramData\LLPlayer` — нет
- Реестр `HKCU/HKLM\Software\LLPlayer` — нет
- Рядом с exe — .json/.xml/.db файлов нет

### Причина и решение

Найдено в исходном коде (`App.xaml.cs`):
```
Path.Combine(AppDomain.CurrentDomain.BaseDirectory, имя_файла)
```

LLPlayer работает в **portable-режиме** — конфиги хранятся рядом с exe.
Файлы создаются **лениво**: только при изменении настроек или штатном выходе
после взаимодействия с GUI. Запуск без действий = файлы не пишутся.

### Путь конфига и ожидаемые файлы

После первого взаимодействия пользователя с GUI появятся:
```
G:\___Planning_Life_Sphere\IVRIT\LL-PLAYER-GITHAB\LLPlayer\LLPlayer.PlayerConfig.json
G:\___Planning_Life_Sphere\IVRIT\LL-PLAYER-GITHAB\LLPlayer\LLPlayer.Engine.json
G:\___Planning_Life_Sphere\IVRIT\LL-PLAYER-GITHAB\LLPlayer\LLPlayer.Config.json
G:\___Planning_Life_Sphere\IVRIT\LL-PLAYER-GITHAB\LLPlayer\crash.log
```

**Действие для пользователя:** запустить LLPlayer -> открыть Settings (любую вкладку) ->
закрыть через крестик. Файлы появятся рядом с exe.

---

## Пункт 6 — Разведка faster-whisper (пути движка/моделей)
- Статус: DONE

### Путь движка

Найдено в бинарнике LLPlayer.exe (строковый поиск):
```
Default: Whisper\Faster-Whisper-XXL\faster-whisper-xxl.exe
```

Абсолютный путь после скачивания через GUI:
```
G:\___Planning_Life_Sphere\IVRIT\LL-PLAYER-GITHAB\LLPlayer\Whisper\Faster-Whisper-XXL\faster-whisper-xxl.exe
```

Директория `Whisper\` сейчас **не существует** — создаётся при скачивании движка.
Поддерживается и ручной путь: `FasterWhisperConfig.ManualEnginePath` в LLPlayer.Engine.json.

### Пути моделей

- **whisper-cpp модели** (ggml .bin): `whispermodels\` рядом с exe — сейчас пустая.
- **faster-whisper модели**: вероятно, внутри `Whisper\Faster-Whisper-XXL\models\`
  (уточнится после первого скачивания через GUI). Есть ручной переопределитель:
  `FasterWhisperConfig.ManualModelDir` в LLPlayer.Engine.json.

---

## Оставшиеся GUI-шаги для пользователя

Выполнять строго по порядку после принятия отчёта архитектором.

### Шаг 0 (предварительно): создать конфиг-файлы
```
Запустить LLPlayer.exe
Открыть Settings (шестерёнка или меню)
Закрыть LLPlayer штатно (крестик / Alt+F4)
-> Убедиться, что рядом с exe появились LLPlayer.*.json
```

### Шаг 1: скачать движок faster-whisper
```
Settings > Subtitles > ASR
  Whisper Engine -> выбрать "faster-whisper"
  Вкладка "faster-whisper" -> кнопка "Download Engine"
  Дождаться распаковки (~700 MB архив)
```

### Шаг 2: скачать модель
```
  Та же вкладка -> "Download Model"
  Выбрать: medium  (рекомендуется при 4 GB VRAM)
  (large-v3 int8 теоретически влезает, но medium надёжнее)
```

### Шаг 3: язык аудио
```
  ASR > Audio Language:
    Снять "Auto Detect"
    Установить: Hebrew
```

### Шаг 4: CUDA-ускорение
```
  ASR > Hardware Options:
    Добавить "Cuda" в Selected / переместить выше "Cpu"
  Перезапустить LLPlayer
```

### Шаг 5: перевод
```
  Settings > Subtitles > Translate
    Target Language: Russian
    Translation Engine: Google V1 (бесплатно, без ключа)
    Max Translate Count: 9999 (или максимальное допустимое)
```

### Шаг 6: проверка и экспорт
```
  Открыть ивритский фильм
  Левый CC (Primary)   -> Hebrew (ASR генерирует)
  Правый CC (Secondary) -> Russian (перевод)
  Убедиться, что субтитры появляются
  Экспорт SRT: Sidebar > правая кнопка на строке субтитра > Export SRT
```

---

## Проблемы / вопросы архитектору

1. **CUDA для faster-whisper**: в релизе есть `runtimes\cuda` только для whisper.cpp.
   faster-whisper использует системную CUDA через ctranslate2. Драйвер 32.0.15.9186
   должен быть достаточен, но если CUDA не подхватится при первом запуске ASR —
   потребуется установка CUDA Toolkit 12.x отдельно. Рекомендую проверить после Шага 4.

2. **Модель medium vs large-v3 int8**: при 4 GB VRAM рекомендую начать с medium (~1.5 GB).
   large-v3 int8 (~2 GB) теоретически влезает, но с учётом VRAM под видео — рискованно.

3. **Точный путь faster-whisper моделей**: уточнится после Шага 1-2. Если архитектор
   планирует автоматизировать pre-download — зафиксировать путь тогда.
