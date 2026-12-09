<div align="center">

<img src="docs/images/logo.png" alt="Quant Binder" width="340">

### Binder for RP servers on Windows · Біндер для RP-серверів на Windows

[![Latest release](https://img.shields.io/github/v/release/Error26/Quant-Binder?style=flat-square&color=FFC21A&label=release)](https://github.com/Error26/Quant-Binder/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Error26/Quant-Binder/total?style=flat-square&color=1F2937)](https://github.com/Error26/Quant-Binder/releases)
![Windows 10/11 x64](https://img.shields.io/badge/Windows%2010%20%2F%2011-x64-0078D4?style=flat-square&logo=windows)
[![License: MIT](https://img.shields.io/badge/license-MIT-2EA043?style=flat-square)](LICENSE)

**[English](#english) · [Українська](#українська)**

</div>

---

## English

<p align="center"><img src="docs/images/en/hero.png" alt="Quant Binder in dark and light themes" width="880"></p>

Quant Binder presses keys and types chat text for you in RP games: one hotkey can open the chat, type `/me shows the ID`, wait and press Enter. Binds are grouped into profiles, hints are shown over the game, and everything runs locally on your PC.

<p align="center">
  <a href="https://github.com/Error26/Quant-Binder/releases/latest/download/QuantBinder-Setup.exe"><b>⬇ Download QuantBinder-Setup.exe</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Error26/Quant-Binder/releases">All releases</a>
</p>

### Features

- **Binds with action sequences:** press keys and combinations, type text, show an image, add delays. Drag steps to reorder them.
- **Profiles** for different servers or roles. Switch them with a hotkey without leaving the game.
- **In-game hints (HUD)** in five styles: list, top bar, keys, script step and sidebar. Choose a screen zone or drag the HUD.
- **Three overlay modes:** windowed / borderless, fullscreen without Game Bar, and an optional Xbox Game Bar widget.
- **Scripts:** a simple text format for long RP scenes, with a check before use.
- **Sharing:** send a profile as a `QB1:…` code in Discord or Telegram, or as a `.qrpb` file. You see a preview before import, and imported binds start disabled.
- **Light and dark themes**, English and Ukrainian interface.
- **Updates from GitHub** on the start screen. Only changed files are downloaded, and each one is checked with SHA-256.
- **Emergency stop:** `Ctrl+Alt+F12` stops all macros at once.

<table>
  <tr>
    <td width="50%"><img src="docs/images/en/game-mode.png" alt="Game mode and HUD settings"><br><sub><b>Game mode:</b> HUD style, position and look</sub></td>
    <td width="50%"><img src="docs/images/en/scripts.png" alt="Scripts"><br><sub><b>Scripts:</b> long scenes as plain text</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/en/share.png" alt="Share a profile"><br><sub><b>Sharing:</b> a profile as a code or a file</sub></td>
    <td width="50%"><img src="docs/images/en/settings.png" alt="Settings"><br><sub><b>Settings:</b> theme, language, typing speed</sub></td>
  </tr>
</table>

### Installation

1. Download **`QuantBinder-Setup.exe`** from the [latest release](https://github.com/Error26/Quant-Binder/releases/latest) and run it.
2. Choose a folder (by default `C:\Program Files\Quant Binder`) and press **Install**. If .NET 10 or WebView2 is missing, the installer downloads it from Microsoft and checks the Microsoft signature first.
3. Start Quant Binder from the Start menu. Windows asks for administrator rights: they are needed to send keys to a game that runs as administrator.

<p align="center"><img src="docs/images/en/installer.png" alt="Installer: install, progress, update, uninstall" width="880"></p>

The same installer updates and reinstalls the app. Uninstall it from **Settings → Apps** in Windows: you can keep a backup of your profiles (the next installation offers to restore it) or remove everything from the PC.

**Requirements:** Windows 10 or 11, 64-bit. The installer itself needs nothing extra.

### Language

The interface follows the Windows language: Ukrainian on Ukrainian, Russian and Belarusian Windows, English everywhere else. You can pick the language yourself in **Settings → Interface language**.

### Good to know

- Profiles are stored locally in `%APPDATA%\QuantRP Binder`, logs in `%LOCALAPPDATA%\QuantRP Binder`. Nothing is sent anywhere except the update check on GitHub.
- Quant Binder is an external program: it does not inject into the game process. Whether macros are allowed depends on your server's rules and its anti-cheat; check them first.
- Found a bug? Open an [issue](https://github.com/Error26/Quant-Binder/issues) and attach the log (**Settings → Open error logs**).

Building from source: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) (in Ukrainian).

---

## Українська

<p align="center"><img src="docs/images/uk/hero.png" alt="Quant Binder у темній і світлій темі" width="880"></p>

Quant Binder натискає клавіші й вводить текст у чат замість вас у RP-іграх: одна гаряча клавіша може відкрити чат, написати `/me дістав посвідчення`, зачекати й натиснути Enter. Бінди об'єднуються в профілі, підказки показуються поверх гри, і все працює локально на вашому ПК.

<p align="center">
  <a href="https://github.com/Error26/Quant-Binder/releases/latest/download/QuantBinder-Setup.exe"><b>⬇ Завантажити QuantBinder-Setup.exe</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Error26/Quant-Binder/releases">Усі релізи</a>
</p>

### Можливості

- **Бінди з послідовністю дій:** натискання клавіш і комбінацій, введення тексту, показ зображення, затримки. Кроки можна перетягувати.
- **Профілі** для різних серверів чи ролей. Перемикаються гарячою клавішею, не виходячи з гри.
- **Підказки в грі (HUD)** у п'яти стилях: список, верхня смуга, клавіші, крок сценарію та бокова панель. Можна вибрати зону екрана або перетягнути HUD.
- **Три режими оверлею:** вікно / borderless, повноекранний без Game Bar та опційний віджет Xbox Game Bar.
- **Сценарії:** простий текстовий формат для довгих RP-відіграшів, з перевіркою перед використанням.
- **Обмін профілями:** код `QB1:…` для Discord чи Telegram або файл `.qrpb`. Перед імпортом показується перегляд, а імпортовані бінди спочатку вимкнені.
- **Світла й темна теми**, українська та англійська мови.
- **Оновлення з GitHub** на екрані запуску. Завантажуються лише змінені файли, кожен перевіряється за SHA-256.
- **Аварійна зупинка:** `Ctrl+Alt+F12` зупиняє всі макроси.

<table>
  <tr>
    <td width="50%"><img src="docs/images/uk/game-mode.png" alt="Ігровий режим і налаштування HUD"><br><sub><b>Ігровий режим:</b> стиль, позиція та вигляд HUD</sub></td>
    <td width="50%"><img src="docs/images/uk/scripts.png" alt="Сценарії"><br><sub><b>Сценарії:</b> довгі відіграші звичайним текстом</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/uk/share.png" alt="Поділитися профілем"><br><sub><b>Обмін:</b> профіль кодом або файлом</sub></td>
    <td width="50%"><img src="docs/images/uk/settings.png" alt="Налаштування"><br><sub><b>Налаштування:</b> тема, мова, швидкість введення</sub></td>
  </tr>
</table>

### Встановлення

1. Завантажте **`QuantBinder-Setup.exe`** з [останнього релізу](https://github.com/Error26/Quant-Binder/releases/latest) і запустіть його.
2. Виберіть папку (типово `C:\Program Files\Quant Binder`) і натисніть **Встановити**. Якщо бракує .NET 10 чи WebView2, інсталятор завантажить їх із серверів Microsoft і спершу перевірить підпис Microsoft.
3. Запустіть Quant Binder з меню «Пуск». Windows запитає права адміністратора: вони потрібні, щоб надсилати клавіші в гру, запущену від імені адміністратора.

<p align="center"><img src="docs/images/uk/installer.png" alt="Інсталятор: встановлення, прогрес, оновлення, видалення" width="880"></p>

Цей самий інсталятор оновлює й перевстановлює програму. Видалити її можна в **Параметри → Програми** Windows: із резервною копією профілів (наступне встановлення запропонує її відновити) або повністю з ПК.

**Вимоги:** Windows 10 або 11, 64-біт. Самому інсталятору нічого додатково не потрібно.

### Мова

Мова інтерфейсу береться з Windows: українська для української, російської та білоруської Windows, англійська для решти. Вибрати мову вручну можна в **Налаштування → Мова інтерфейсу**.

### Варто знати

- Профілі зберігаються локально в `%APPDATA%\QuantRP Binder`, журнали в `%LOCALAPPDATA%\QuantRP Binder`. Програма нічого нікуди не надсилає, крім перевірки оновлень на GitHub.
- Quant Binder — зовнішня програма й не втручається в процес гри. Чи дозволені макроси, залежить від правил вашого сервера та його античиту; перевірте їх заздалегідь.
- Знайшли помилку? Створіть [issue](https://github.com/Error26/Quant-Binder/issues) і додайте журнал (**Налаштування → Відкрити журнали помилок**).

Збірка з коду: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

---

<div align="center"><sub>MIT License · © 2026 QuantRP Binder contributors</sub></div>
