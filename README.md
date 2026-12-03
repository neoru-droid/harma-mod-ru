<!-- NEORU_EN_START -->
[Русский ↓](#ru) · [English Showcase](https://neoru-droid.github.io/en/games/harma/) · [Boosty (EN/RU)](https://boosty.to/cd_tixo/posts/41207992-821b-4d2f-a998-b11eff1c922a)

# HARMA - Mod Menu & Cheat Engine Table (.CT)

Codex of HARMA mod menu (12 options), 8-script .CT table, and save file, plus 7,825-line Russian localization with Alegreya HL and 52 button sprites.

Interface: RU (EN update planned)

## Features

- 7,825 Russian localization lines (cards, artifacts, events, dialogue, 147 achievements), Alegreya HL font, and 52 redrawn menu button sprites
- Codex of HARMA mod menu (12 options): god mode, infinite MP/Focus/Runes, +100 Shield, 1 HP enemies, gold, SP, speed, and live HUD
- Offset-free HARMA_RU_v1.0.CT table (8 scripts) and starter save (Habena Belua, Dimensional Rift, and 500 Worldstones)

## Install

1. Download the latest archive from Releases or Boosty and extract the full folder.
2. On Windows extract and use `winhttp.dll` (0 `.exe`); on Steam Deck / Linux run `install-steamdeck.sh`. Uninstall restores original files in 1 click.

VirusTotal: [HARMA-RU-v1.0.zip - 3/66](https://www.virustotal.com/gui/file/38d1fc7ec0a1d3d2048d94db70db8cb79bbf840e636e20990b8eeb3689af8dd8) · [HARMA-Full-RU-v1.0.zip - 2/67](https://www.virustotal.com/gui/file/8891ce814073832239134ecbec8267d542350df26093e63430b116e279034264) · [HARMA-Trainer-RU-v1.0.zip - 1/72](https://www.virustotal.com/gui/file/bac43ce0f27b9826ba863fda49a668528ffb1ea3bf88dd3812a00907a7d6c5c7) · [HARMA-CheatMod-RU-v1.0.zip - 0/72](https://www.virustotal.com/gui/file/61ba4638a6f54e6f442b0dd1e0de5abbf77b1524c3e2985e9e2fede1ffd53ae2)

## Links

- [English Showcase (demo & screenshots)](https://neoru-droid.github.io/en/games/harma/)
- [Boosty (voluntary support & mirror)](https://boosty.to/cd_tixo/posts/41207992-821b-4d2f-a998-b11eff1c922a)
- [Telegram @neoru_droid (Steam patch fixes)](https://t.me/neoru_droid)
- [All games catalog](https://neoru-droid.github.io/en/)
<!-- NEORU_EN_END -->

---

<a id="ru"></a>

# HARMA - «Кодекс Хармы», таблица .CT и сохранение (v1.0)

**[Живое видео-демо и скриншоты](https://neoru-droid.github.io/games/harma/)** · **[Фиксы патчей в Telegram](https://t.me/neoru_droid)** · **[Все архивы на Boosty](https://boosty.to/cd_tixo/posts/41207992-821b-4d2f-a998-b11eff1c922a)**

Внутриигровое мод-меню «Кодекс Хармы» (12 функций с мгновенным обновлением HUD), русская таблица Cheat Engine (8 скриптов) и готовое сохранение для **HARMA** (`v0.7.2.9`, `build 26966361`, Windows и Steam Deck).

## Скачать

- **[Полное издание 2-в-1 (перевод + «Кодекс Хармы») на Boosty (ранний доступ 7 дней: подписка от 120 ₽ или разовая покупка 150 ₽, далее открыто всем)](https://boosty.to/cd_tixo/posts/41207992-821b-4d2f-a998-b11eff1c922a)**
- **[Бесплатная таблица .CT и готовое сохранение на GitHub Releases](https://github.com/neoru-droid/harma-mod-ru/releases)**
- **[Отдельный русификатор текста, шрифтов и кнопок меню](https://github.com/neoru-droid/harma-ru)**
- **[Страница игры на витрине](https://neoru-droid.github.io/games/harma/)**

![HARMA - «Кодекс Хармы» и русификатор 2-в-1](docs/screenshots/cover_wide.png)

## Установка

1. **Сборка 2-в-1 (Windows):** распакуйте `HARMA-Full-RU-v1.0.zip`, закройте игру и запустите `winhttp.dll (0 .exe)`.
2. **Только мод-меню (Windows):** распакуйте `HARMA-Trainer-RU-v1.0.zip` и запустите `winhttp.dll (0 .exe)` -> **«Установить мод-меню»**.
3. **Steam Deck / Linux (Proton):** выполните в папке архива `sh install-steamdeck.sh`.
4. В игре открывайте «Кодекс Хармы» клавишей `F1`, `F2` или `L3 + R3` на геймпаде. Быстрые клавиши `Alt+1..8` работают без открытия окна.
5. **Удаление:** запустите установщик снова и нажмите **«Удалить мод-меню»** / **«Вернуть оригинал»** (или `sh install-steamdeck.sh --uninstall`).

## Что внутри «Кодекса Хармы»

![Вкладка «Бой и поход» внутриигрового окна «Кодекс Хармы» поверх HARMA](docs/screenshots/mod_1.png)

![Изменённые ресурсы боя и здоровья в HUD игры после включения функций «Кодекса Хармы»](docs/screenshots/mod_2.png)

![Вкладка «О моде» с горячими клавишами и статусом синхронизации](docs/screenshots/mod_3.png)

### Бой и ресурсы
1. `Alt+1` - **Бессмертие** (ОЗ всегда равны максимуму в одиночной игре)
2. `Alt+2` - **Безлимит ресурсов боя** (Мана, Фокус и Руны не тратятся)
3. `Alt+3` - **Щит в бою +100** (с обновлением индикатора в HUD)
4. `Alt+4` - **Ослабить всех врагов до 1 ОЗ**
5. `Alt+5` - **Снять щит со всех врагов**
6. **Скорость игры:** `x1.0 / x1.5 / x2.0 / x3.0`

### Поход, прогресс и пресеты
1. `Alt+6` - **Золото +1 000 / +10 000**
2. `Alt+7` - **Макс. ОЗ +50 и полное лечение**
3. `Alt+8` - **Очки навыков +5 (SP)** и **Повышение уровня**
4. **Открыть Хабену Белуа и Разлом измерений**, **Камни мира +500**
5. **3 пресета в 1 клик** (Комфорт, Максимум, Сброс), автосохранение настроек в `harma_trainer.ini`, автоотключение функций в кооперативе

## Таблица Cheat Engine (`HARMA_RU_v1.0.CT`)

![Русская таблица Cheat Engine с 8 активными скриптами для HARMA](docs/screenshots/ce_1.png)

Отдельная таблица для Cheat Engine 7.5+ (`HARMA-CheatTable-RU-v1.0.zip`) подключается к процессу `HARMA.exe`, динамически ищет поля IL2CPP и отключается в кооперативе: бессмертие, безлимит ресурсов боя (Мана, Фокус, Руны), золото +10 000, макс. ОЗ +50 с лечением, очки навыков +5 (SP), удержание щита = 100, опыт +500 и Камни мира +500.

## Готовое сохранение (`HARMA-Save-RU-v1.0.zip`)

![Экран выбора персонажа с открытой Хабеной Белуа и 500 Камнями мира](docs/screenshots/save_1.png)

Готовое сохранение `GameData.es3` для версии `0.7.2.9`: открыты второй персонаж Хабена Белуа и режим «Разлом измерений» до 3 уровня, Эден Харма и Хабена Белуа прокачаны до 5 уровня, в запасе 500 Камней мира. Скопируйте `GameData.es3` в `%USERPROFILE%\AppData\LocalLow\IndirectShine\HARMA` с заменой (предварительно сделайте резервную копию).

## Обратная связь и проекты автора

Заметили баг после патча игры - пишите в [Issues](https://github.com/neoru-droid/harma-mod-ru/issues).

Предложить свою игру в очередь (`350 ₽`) или заказать разбор вне очереди (`750 ₽`) можно на [Boosty](https://boosty.to/cd_tixo).

Все проекты автора: [каталог на сайте](https://neoru-droid.github.io/) · [каталог на Boosty](https://boosty.to/cd_tixo/posts/2a55d7e9-0f53-4d93-9f66-280981158dec) · [Telegram](https://t.me/neoru_droid)

Лицензия: [MIT](LICENSE)

Автор: `neoru-droid`
