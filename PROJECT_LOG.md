# PROJECT_LOG — журнал проекта LLPlayer (append-only)

> Append-only журнал всех сессий (DEV-NOTES п.1). Новое добавляется снизу.

## 2026-06-19 — Сессия архитектора (чат)
- Изучены: руководство по переносу, релиз v0.3.0 (бинарники), wiki (README, Whisper-Engine,
  issue #12 про экспорт SRT), DEV-NOTES.
- Решение по ASR: faster-whisper + CUDA (есть RTX 3050); модель medium -> large-v3.
- Read-only разведка окружения: VC++ 2022 установлен (v14.44); GPU RTX 3050 (4 GB);
  CPU i5-12400F (6c/12t), RAM ~16 GB; `dotnet` не в PATH; конфиг LLPlayer не создан.
- Развёрнута двухагентная схема: созданы CONTEXT.md, AGENTS.md, CLAUDE.md,
  tasks/TASK.md (TASK-001), tasks/REPORT.md, этот журнал.
- Передано кодеру: TASK-001 (проверки окружения, обновление yt-dlp, бутстрап конфига,
  разведка путей faster-whisper). GUI-шаги оставлены пользователю.
- Ожидается: заполненный tasks/REPORT.md -> проверка архитектором -> архив в tasks/done/.

## 2026-06-19 — TASK-001 принят, заведён TASK-002 (GitHub)
- TASK-001 выполнен кодером (Claude Sonnet 4.6): .NET 10 (10.0.9), VC++ 14.44, GPU RTX 3050,
  yt-dlp обновлён 2025.08.20 -> 2026.06.09, разведаны пути portable-конфига и faster-whisper.
  Пункт 5 PARTIAL (конфиги пишутся только после GUI). Архитектор принял -> архив
  `tasks/done/TASK-001/` (TASK + REPORT + ACCEPTED).
- Новая цель пользователя: выложить наши документы на GitHub
  (`git@github.com:Yuri-Sverdlov/IVRIT-MEDIA-PLAYER.git`, репозиторий пустой) и
  синхронизировать на ПК №2 в существующую папку.
- Решения пользователя: scope = только папка `LLPlayer\` (доки, без бинарников и без
  перенос-руководства/install-скрипта); доступ = SSH.
- Архитектор подготовил: `.gitignore` (whitelist: только доки + tasks/), `README.md`
  (с инструкцией синхронизации для ПК №2), TASK-002 (git-пуш по SSH, с критической
  проверкой что бинарники не попадут в коммит), свежий REPORT.md.
- По DEV-NOTES п.3 коммит/push делает кодер в терминале (TASK-002 — явное git-исключение);
  архитектор проверит результат через `git ls-remote`.

