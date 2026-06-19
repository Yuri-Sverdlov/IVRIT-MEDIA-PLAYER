# TASK-002 — Залить документы проекта на GitHub (SSH) и подготовить синхронизацию

> Активное задание архитектор -> кодер. По схеме DEV-NOTES (раздел 1).
> Это **git-задание** — здесь коммит/push РАЗРЕШЕНЫ (явное исключение из DEV-NOTES п.3).
> Автор: архитектор (чат). Дата: 2026-06-19.
> Рабочая папка (ПК №1): `G:\___Planning_Life_Sphere\IVRIT\LL-PLAYER-GITHAB\LLPlayer`

## Цель
Инициализировать git в папке `LLPlayer\`, закоммитить ТОЛЬКО документы (бинарники/модели
исключены через `.gitignore`) и запушить в пустой репозиторий
`git@github.com:Yuri-Sverdlov/IVRIT-MEDIA-PLAYER.git` по **SSH**.

## Контекст
- Репозиторий на GitHub сейчас пустой (нет коммитов).
- `.gitignore` уже подготовлен архитектором (whitelist: только доки + tasks/).
- Доступ выбран пользователем: **SSH** (remote вида `git@github.com:...`).
- Папка содержит ~470 МБ бинарников/моделей — они НЕ должны попасть в коммит.

## Задачи (по порядку; каждый шаг — команда + вывод в REPORT.md)

### 1. Проверить SSH-доступ к GitHub (НЕ пушить, если не прошёл)
```
ssh -T git@github.com
```
Ожидается строка вида `Hi Yuri-Sverdlov! You've successfully authenticated...`.
Если ключа нет / отказ — статус FAILED, остановиться, описать в REPORT.md что нужно
(сгенерировать ключ `ssh-keygen -t ed25519`, добавить в GitHub > Settings > SSH keys).

### 2. Инициализировать репозиторий
```
git init -b main
git config user.name  "<имя>"     # если ещё не задано глобально
git config user.email "<email>"   # если ещё не задано глобально
```

### 3. КРИТИЧЕСКАЯ ПРОВЕРКА БЕЗОПАСНОСТИ: что попадёт в коммит
```
git add -A
git status --short
```
В выводе должны быть ТОЛЬКО: `.gitignore`, `README.md`, `AGENTS.md`, `CLAUDE.md`,
`CONTEXT.md`, `DEV-NOTES.md`, `PROJECT_LOG.md`, `LLPlayer-РУКОВОДСТВО-ПОЛЬЗОВАТЕЛЯ.md`,
`LLPlayer-РУКОВОДСТВО-ПОЛЬЗОВАТЕЛЯ.docx`, файлы внутри `tasks/`.
Дополнительно: `git ls-files | Measure-Object` — ожидается ~13-15 файлов, суммарный
размер коммита < 1 МБ.
**Если в списке есть ЛЮБОЙ .exe/.dll/.pdb/.7z/.json приложения/папки моделей или runtime —
СТОП.** Не коммитить, откатить `git reset`, сообщить архитектору (значит .gitignore не сработал).

### 4. Коммит
Сообщение — ASCII (консоль cp1252, DEV-NOTES п.4):
```
git commit -m "Add project docs and two-agent workflow (user guide, DEV-NOTES, tasks)"
```

### 5. Привязать remote по SSH и запушить
```
git remote add origin git@github.com:Yuri-Sverdlov/IVRIT-MEDIA-PLAYER.git
git push -u origin main
```

### 6. Проверка результата
```
git ls-remote origin refs/heads/main
git log --oneline -1
```
Зафиксировать хэш коммита локально и на remote (должны совпасть).

## Definition of Done
- Пуш прошёл; `git ls-remote` показывает ветку `main` с тем же хэшем, что и локальный HEAD.
- В коммите НЕТ бинарников/моделей (подтверждено `git ls-files`).
- REPORT.md заполнен (команды + вывод + итоговый хэш).

## Что НЕ делать
- Не коммитить бинарники, модели, `.7z`, `LLPlayer.*.json`, `*.pdb`, папки
  `FFmpeg/ lib/ runtimes/ x64/ Assets/ IpaDic/ Lingua/ Plugins/ Whisper/ whispermodels/
  tesseractmodels/ .claude/`.
- Не использовать `push --force`. Не менять git config глобально без необходимости.
- `install-LLPlayer.ps1` и `LLPlayer-ПЕРЕНОС-полное-руководство.md` (лежат уровнем выше)
  в этот репозиторий НЕ добавлять (решение пользователя: scope = только LLPlayer\).

## Примечание про ПК №2 (для пользователя, агент НЕ выполняет здесь)
Инструкция по синхронизации на компьютере №2 описана в `README.md` (раздел
«Синхронизация на другом компьютере»). Выполняется отдельно на том ПК.
