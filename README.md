# PRTS OS — Obsidian Theme

**English** | [Русский](#русский)

A standalone, dark tactical theme for [Obsidian](https://obsidian.md/) inspired by the **Arknights** (PRTS) interface. Features a clean graphite base (`Rhodes Island`) and **23 switchable faction sub-themes** via `cssclasses`, complete with adaptive window chrome (`:has()`), custom callouts, tactical widgets, and an optional script/linguistics module.

![PRTS OS Preview](screenshot.png)
## Gallery / Галерея

| | |
| :---: | :---: |
| ![Preview 1](preview-1.png) | ![Preview 2](preview-2.png) |
| ![Preview 3](preview-3.png) | ![Preview 4](preview-4.png) |
| ![Preview 5](preview-5.png) | ![Preview 6](preview-6.png) |
| ![Preview 7](preview-7.png) | ![Preview 8](preview-8.png) |

## Features
- **24 Visual Profiles:** 1 default Rhodes Island base + 23 Terra faction sub-themes with distinct color palettes, backgrounds, typography, and stamps.
- **Adaptive Interface Chrome:** Active tab, status bar, and accent highlights automatically synchronize with the currently opened note's faction.
- **Custom Callouts & Layout:** `dossier`, `comms`, `infobox`, `multi-column`, `sarkaz-script`, `phonetics`, plus `prts-wide` and `prts-cards` layout classes.
- **Built-in Widgets:** Progress bars, status pills, tactical frames, Bento tiles, timelines, and stat/skill cards.
- **Image Modifiers:** `#portrait`, `#left`, `#blueprint`, `#prts`.

## Installation

### Obsidian Community Themes (Recommended)
1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **PRTS OS**.
3. Click **Install and use**.

### Manual / BRAT
1. Download `theme.css` and `manifest.json` from the latest release (or clone this repository).
2. Place both files into `<YourVault>/.obsidian/themes/PRTS OS/`.
3. Enable **PRTS OS** in **Settings → Appearance → Themes**.

## Faction Sub-Themes (`cssclasses`)

Add any class below to a note's YAML frontmatter to switch its visual profile:

```yaml
---
cssclasses:
  - columbia
---
```

| `cssclasses` | Faction | `cssclasses` | Faction |
| :--- | :--- | :--- | :--- |
| *(none)* | **Rhodes Island** (Default) | `aegir` | **Ægir** |
| `ursus` | **Ursus** | `blacksteel` | **Blacksteel Worldwide** |
| `rhine-lab` | **Rhine Lab** | `bolivar` | **Bolívar** |
| `kazimierz` | **Kazimierz** | `columbia` | **Columbia** |
| `lungmen` | **Lungmen** | `followers` | **Followers** |
| `laterano` | **Laterano** | `higashi` | **Higashi** |
| `iberia` | **Iberia** | `kjerag` | **Kjerag** |
| `kazdel` | **Kazdel** | `minos` | **Minos** |
| `sami` | **Sami** | `rim-billiton` | **RIM Billiton** |
| `leithanien` | **Leithanien** | `sargon` | **Sargon** |
| `victoria` | **Victoria** | `siracusa` | **Siracusa** |
| `babel` | **Babel** | `sweep` | **S.W.E.E.P.** |

## Disclaimer
This is an unofficial, non-commercial fan project. **Arknights**, PRTS, and all related names and faction emblems are trademarks and intellectual property of **Hypergryph** / **Yostar**.

---

<a id="русский"></a>

# PRTS OS — Тема для Obsidian

[English](#prts-os--obsidian-theme) | **Русский**

Самостоятельная тёмная тактическая тема для [Obsidian](https://obsidian.md/) в стилистике интерфейса **Arknights** (PRTS). Включает чистую графитовую базу (`Rhodes Island`) и **23 переключаемые подтемы фракций** через `cssclasses` с адаптивной синхронизацией оболочки (`:has()`), кастомными коллаутами, виджетами и лингвистическим модулем.

## Возможности
- **24 визуальных профиля:** базовая тема Rhodes Island + 23 фракции Терры со своими палитрами, фонами, шрифтами и штампами.
- **Адаптивная оболочка:** активная вкладка, статус-бар и акценты интерфейса автоматически подстраиваются под фракцию открытой заметки.
- **Кастомные коллауты и раскладки:** `dossier`, `comms`, `infobox`, `multi-column`, `sarkaz-script`, `phonetics`, а также классы `prts-wide` (широкий экран) и `prts-cards` (карточки).
- **Встроенные виджеты:** шкалы прогресса, статус-бейджи, тактические рамки, Bento-плитки, таймлайны и карточки характеристик/навыков.
- **Модификаторы изображений:** `#portrait`, `#left`, `#blueprint`, `#prts`.

## Установка

### Каталог тем сообщества Obsidian (Рекомендуется)
1. Откройте **Настройки → Оформление → Темы → Управление**.
2. Найдите **PRTS OS**.
3. Нажмите **Установить и использовать**.

### Вручную / через BRAT
1. Скачайте `theme.css` и `manifest.json` из этого репозитория.
2. Поместите оба файла в папку `<ВашеХранилище>/.obsidian/themes/PRTS OS/`.
3. Включите **PRTS OS** в **Настройки → Оформление → Темы**.

## Подтемы фракций (`cssclasses`)

Укажите нужный класс в YAML-свойствах заметки:

```yaml
---
cssclasses:
  - higashi
---
```

| `cssclasses` | Фракция | `cssclasses` | Фракция |
| :--- | :--- | :--- | :--- |
| *(без класса)* | **Rhodes Island** (База) | `aegir` | **Эгир** |
| `ursus` | **Урсус** | `blacksteel` | **Блэксстил** |
| `rhine-lab` | **Рейн Лаб** | `bolivar` | **Боливар** |
| `kazimierz` | **Казимир** | `columbia` | **Колумбия** |
| `lungmen` | **Лунмэнь** | `followers` | **Последователи** |
| `laterano` | **Латерано** | `higashi` | **Хигаси** |
| `iberia` | **Иберия** | `kjerag` | **Кьераг** |
| `kazdel` | **Каздель** | `minos` | **Минос** |
| `sami` | **Сами** | `rim-billiton` | **Рим Биллитон** |
| `leithanien` | **Лейтания** | `sargon` | **Саргон** |
| `victoria` | **Виктория** | `siracusa` | **Сиракузы** |
| `babel` | **Вавилон** | `sweep` | **S.W.E.E.P.** |

## Дисклеймер
Неофициальный некоммерческий фанатский проект. **Arknights**, PRTS и все связанные названия и эмблемы фракций принадлежат **Hypergryph** / **Yostar**.
