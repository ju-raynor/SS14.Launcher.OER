/ 🚀 Old Engine Republic (OER) Launcher

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/ju-raynor/SS14.Launcher.OER?style=for-the-badge&label=Последний%20релиз&color=blue)](https://github.com/ju-raynor/SS14.Launcher.OER/releases/latest)
[![Platform](https://img.shields.io/badge/Платформы-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=for-the-badge)](#-быстрое-скачивание-установка-для-игроков)
[![Engine Archive](https://img.shields.io/badge/Архив%20движков-OER.EngineArchive-orange?style=for-the-badge)](https://github.com/ju-raynor/OER.EngineArchive)

**Old Engine Republic (OER)** — кроссплатформенный лаунчер для **Space Station 14**, созданный на базе официального `space-wizards/SS14.Launcher`.

Главная цель проекта — дать игрокам и владельцам серверов возможность свободно находить и подключаться к проектам на старых («древних») версиях движка **RobustToolbox**, которые были удалены из официального манифеста Space Wizards.

---

// ✨ Ключевые особенности

* **Поддержка старых версий движка:** лаунчер использует собственный статический архив [OER.EngineArchive](https://github.com/ju-raynor/OER.EngineArchive) с автоматическим фолбэком на официальный CDN.
* **Единый каталог серверов:** комбинированный хаб объединяет серверы проектов Old Engine Republic и официальный список серверов SS14.
* **Безопасность аккаунта:** используется стандартная система авторизации Space Wizards — вы входите под своей обычной учётной записью SS14.
* **Полная изоляция файлов:** OER хранит скачанные движки, кэш и настройки в отдельной директории (`Old Engine Republic`) и не конфликтует с установленным официальным лаунчером.

---

// 📥 Быстрое скачивание

Скачайте актуальную версию лаунчера со страницы [**Releases**](https://github.com/ju-raynor/SS14.Launcher.OER/releases/latest):

| Операционная система | Архитектура | Файл для скачивания |
| :--- | :--- | :--- |
| **Windows 10 / 11** | x64 | [`OldEngineRepublic_Windows_x64.zip`](https://github.com/ju-raynor/SS14.Launcher.OER/releases/latest/download/OldEngineRepublic_Windows_x64.zip) |
| **Linux** | x64 | [`OldEngineRepublic_Linux_x64.zip`](https://github.com/ju-raynor/SS14.Launcher.OER/releases/latest/download/OldEngineRepublic_Linux_x64.zip) |
| **macOS** | Intel & Apple Silicon | [`OldEngineRepublic_macOS.zip`](https://github.com/ju-raynor/SS14.Launcher.OER/releases/latest/download/OldEngineRepublic_macOS.zip) |

---

// 🎮 Установка и запуск (для игроков)

/// Windows (10 / 11, 64-bit)
1. Скачайте архив **`OldEngineRepublic_Windows_x64.zip`**.
2. Создайте пустую папку (например, `C:\Games\OldEngineRepublic`) и **полностью распакуйте** туда содержимое архива *(не запускайте программу напрямую из ZIP-архива)*.
3. Запустите **`Space Station 14 Launcher.exe`**.
   > *Примечание:* При первом запуске Windows SmartScreen может показать предупреждение (у независимых сборок отсутствует платный сертификат Microsoft). Нажмите **«Подробнее» → «Выполнить в любом случае»**.

/// Linux (x64)
1. Скачайте архив **`OldEngineRepublic_Linux_x64.zip`** и распакуйте в удобную папку (например, `~/Games/OldEngineRepublic`).
2. Откройте терминал в этой директории, выдайте права на выполнение и запустите лаунчер:
   ```bash
   chmod +x SS14.Launcher
   ./SS14.Launcher
   ```

/// macOS (Intel и Apple Silicon)
1. Скачайте архив **`OldEngineRepublic_macOS.zip`**, распакуйте и перенесите приложение в папку **Программы** (*Applications*).
2. При первом запуске, если система заблокирует открытие, нажмите на приложение правой кнопкой мыши → **Открыть** (или разрешите запуск в *Системных настройках → Конфиденциальность и безопасность*).

/// Как зайти на сервер
1. Войдите в свой аккаунт SS14 в правом верхнем углу лаунчера (или используйте гостевой вход, если сервер его разрешает).
2. Откройте вкладку **Серверы** и выберите нужный сервер из списка (или нажмите **Прямое подключение** и введите адрес `ss14://...` вручную).
3. При первом подключении лаунчер сам скачает требуемую старую версию движка и запустит игру.

---

// 🖥️ Для владельцев серверов

Если ваш сервер работает на старой версии RobustToolbox и вы хотите попасть в каталог **Old Engine Republic**:

1. **Узнайте точную версию движка** в репозитории вашей сборки сервера: файл `RobustToolbox/MSBuild/Robust.Engine.Version.props` (или `Robust.Engine.props`), например `270.1.12`.
2. **Узнайте хеш коммита `RobustToolbox`** (выполните в корневой папке вашего сервера):
   ```bash
   git submodule status RobustToolbox
   ```
3. **Убедитесь в доступности сервера:** порт игрового сервера (по умолчанию `1212`) должен быть открыт во внешнюю сеть, а эндпоинты `/status` и `/info` доступны для опроса лаунчером.
4. **Подайте заявку:** откройте **Issue** или **Pull Request** в репозитории [**OER.EngineArchive**](https://github.com/ju-raynor/OER.EngineArchive/issues), указав:
   * Название сервера, язык и уровень RP.
   * Публичный адрес подключения (`ss14://...` или `ss14s://...`).
   * Точную версию движка и 40-значный хеш коммита `RobustToolbox`.

---

// 🛠️ Руководство администратора (сопровождение проекта)

/// 1. Добавление новой версии движка в `OER.EngineArchive`
1. Перейдите в [**OER.EngineArchive → Actions → Build RobustToolbox Client**](https://github.com/ju-raynor/OER.EngineArchive/actions).
2. Нажмите **Run workflow**, укажите точную версию (например, `248.0.0`) и 40-значный хеш коммита `RobustToolbox`.
3. После завершения сборки откройте лог шага **Check Output and Calculate SHA256** и скопируйте хеши для `win-x64`, `linux-x64`, `osx-x64`, `osx-arm64`.
4. Добавьте новую версию в файл `manifest.json` репозитория `OER.EngineArchive` (поле `"sig"` оставляйте пустым `""`) и выполните `git push`.

/// 2. Добавление сервера в каталог (`api/servers`)
1. Откройте файл `api/servers` в репозитории `OER.EngineArchive`.
2. Добавьте новый объект в JSON-массив:
   ```json
   {
     "address": "ss14://ip-или-домен:1212",
     "statusData": {
       "name": "[OER] Название сервера",
       "players": 0,
       "soft_max_players": 50,
       "run_level": 0,
       "tags": ["lang:ru", "rp:med"]
     }
   }
   ```
3. Сохраните файл и выполните `git push origin main`.

/// 3. Публикация обновления лаунчера
1. Запушьте изменения кода в `SS14.Launcher.OER`.
2. Откройте [**SS14.Launcher.OER → Actions → Publish OER Release**](https://github.com/ju-raynor/SS14.Launcher.OER/actions) → **Run workflow** и укажите новый тег версии (например, `v0.1.1`).
3. Готовые архивы для Windows, Linux и macOS автоматически соберутся и прикрепятся к новому релизу.

/// 4. Расположение логов лаунчера
* **Windows:** `%APPDATA%\Old Engine Republic\launcher\logs\`
* **Linux:** `~/.local/share/Old Engine Republic/launcher/logs/`
* **macOS:** `~/Library/Application Support/Old Engine Republic/launcher/logs/`

---

// 📜 Лицензия и благодарности

Всю работу выполнил JURainor для проекта Wild Space - наш Discord https://discord.gg/EpD453WJDf

Проект основан на открытом исходном коде [space-wizards/SS14.Launcher](https://github.com/space-wizards/SS14.Launcher) и распространяется на условиях оригинальной лицензии (MIT).
