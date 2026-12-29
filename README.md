
# Mountain Linux (Ural) 🏔️

> Ultra-lightweight Alpine Linux-based distribution for legacy hardware · Ультралёгкий дистрибутив на базе Alpine Linux для старого железа
>

[English](#english) · [Русский](#русский) · [Polski](#polski) · [Deutsch](#deutsch) · [Español](#español) · [Français](#français)

 (https://cmikuplus.github.io/mountainlinux)
and visit our website!
---

| Minimum requirements | Recommended requirements |
| :--- | :--- |
| **225 MB of RAM** | **512 MB of RAM** |
| **2GB of Disk for system.** | **4GB of Disk for system and utilities** |
| Intel: Pentium 4 (64-bit), Celeron D, Core 2 Duo (Without desktop) | Intel: Core 2 Duo, Pentium G, Celeron G, Atom (x86_64) (Without desktop) |
| AMD: Sempron 64, Athlon 64, OLD Turion (Without desktop) | AMD: Athlon II X2, Phenom II X2, Athlon 3000G (Without desktop) |
| Intel: Core 2 Duo, Pentium Dual-Core (with desktop) | Intel: Core 2 Duo (E8400+), Pentium G, Core i3/i5 (with desktop) |
| AMD: Athlon 64 X2, Athlon II X2, Sempron/Athlon 64 (with desktop) | AMD: Athlon II X4, Phenom II X4, FX, Ryzen 3 (with desktop) |


## English

**Mountain Linux** (`Ural`) is a minimalist, fast distribution built on top of **Alpine Linux** for older PCs, netbooks, and low-RAM machines. The visual identity revolves around Ural mountain peaks (**M**) and clean terminal tooling.

### Quick Facts

| Property | Value |
| :--- | :--- |
| **Codename** | Ural (`1.0`) |
| **Base** | Alpine Linux |
| **Shell & Tooling** | `bash` scripts, CLI-first |
| **Planned Desktop** | Fluxbox + PCManFM + `xfce4-panel` |
| **Fallback Mode** | TTY / text-based installer |
| **Website** | [https://cmikuplus.github.io/mountainlinux](https://cmikuplus.github.io/mountainlinux) |

### Included Utilities

- **`about-mountain`** — localized CLI system dashboard (`en`, `ru`, `pl`, `de`, `es`, `fr`):
  - Auto-detects language from `LC_ALL` / `LC_MESSAGES` / `LANG` or accepts a language argument.
  - Adapts contrast to light and dark terminals (`--light`, `--dark`, plus `COLORFGBG` heuristic).
  - Prints real kernel (`uname -r`), architecture (`uname -m`), RAM usage, uptime, and detects active desktop vs. `user in tty`.

### Usage Examples

- `doas apk add --no-cache bash`
- `doas chmod +x /usr/local/bin/about-mountain`
- `about-mountain` / `about-mountain --dark` / `about-mountain --light` / `about-mountain ru`

### Roadmap

- [x] `about-mountain` CLI dashboard with multi-language & contrast support
- [ ] `setup-mountain` installer (text mode + graphical wrapper)
- [ ] Custom Alpine ISO build pipeline & GitHub Releases
- [ ] Fluxbox + PCManFM + `xfce4-panel` default theme pack

---

## Русский

**Mountain Linux** (`Ural`) — ультралёгкий и быстрый дистрибутив на базе **Alpine Linux** для старых ПК, нетбуков и систем с ограниченной оперативной памятью. Визуальный стиль строится вокруг уральских вершин (**M**) и аккуратных консольных утилит.

### Основные параметры

| Параметр | Значение |
| :--- | :--- |
| **Кодовое имя** | Ural (`1.0`) |
| **База** | Alpine Linux |
| **Скрипты и CLI** | `bash`, упор на терминал |
| **Окружение** | Fluxbox + PCManFM + `xfce4-panel` |
| **Резервный режим** | TTY / текстовый установщик |
| **Сайт** | [https://cmikuplus.github.io/mountainlinux](https://cmikuplus.github.io/mountainlinux) |

### Утилиты

- **`about-mountain`** — локализованный CLI-дашборд системы (`en`, `ru`, `pl`, `de`, `es`, `fr`):
  - Определяет язык по `LC_ALL` / `LC_MESSAGES` / `LANG` или по аргументу командной строки.
  - Подбирает контраст под светлые и тёмные терминалы (`--light`, `--dark`, автопроверка `COLORFGBG`).
  - Показывает реальные ядро (`uname -r`), архитектуру (`uname -m`), ОЗУ, аптайм и статус сессии (`user in tty` вне графики).

### Дорожная карта

- [x] CLI-дашборд `about-mountain` с мультиязычностью и автоконтрастом
- [ ] Установщик `setup-mountain` (текстовый режим + графическая обёртка)
- [ ] Пайплайн сборки кастомного ISO на базе Alpine и GitHub Releases
- [ ] Базовая тема для Fluxbox + PCManFM + `xfce4-panel`

---

## Polski

**Mountain Linux** (`Ural`) to ultralekka dystrybucja oparta na **Alpine Linux**, zaprojektowana pod starszy sprzęt, netbooki i maszyny z małą ilością RAM. Motywem przewodnim są szczyty Uralu (**M**) oraz lekkie narzędzia terminalowe.

| Cecha | Wartość |
| :--- | :--- |
| **Nazwa kodowa** | Ural (`1.0`) |
| **Baza** | Alpine Linux |
| **Środowisko** | Fluxbox + PCManFM + `xfce4-panel` |
| **Strona** | [https://cmikuplus.github.io/mountainlinux](https://cmikuplus.github.io/mountainlinux) |

- [x] Panel CLI `about-mountain` (wielojęzyczność i kontrast)
- [ ] Instalator `setup-mountain` (tryb tekstowy + nakładka GUI)
- [ ] Pipeline budowy obrazu ISO i GitHub Releases

---

## Deutsch

**Mountain Linux** (`Ural`) ist eine schlanke Distribution auf Basis von **Alpine Linux** für ältere Hardware und Systeme mit wenig RAM.

| Merkmal | Wert |
| :--- | :--- |
| **Codename** | Ural (`1.0`) |
| **Basis** | Alpine Linux |
| **Desktop** | Fluxbox + PCManFM + `xfce4-panel` |
| **Webseite** | [https://cmikuplus.github.io/mountainlinux](https://cmikuplus.github.io/mountainlinux) |

- [x] CLI-Dashboard `about-mountain` mit Mehrsprachigkeit & Kontrast
- [ ] Installer `setup-mountain` (Textmodus + grafischer Wrapper)
- [ ] Eigene Alpine-ISO-Pipeline & GitHub Releases

---

## Español

**Mountain Linux** (`Ural`) es una distribución ultraligera basada en **Alpine Linux**, pensada para equipos antiguos y con poca RAM.

| Propiedad | Valor |
| :--- | :--- |
| **Nombre en clave** | Ural (`1.0`) |
| **Base** | Alpine Linux |
| **Escritorio** | Fluxbox + PCManFM + `xfce4-panel` |
| **Sitio web** | [https://cmikuplus.github.io/mountainlinux](https://cmikuplus.github.io/mountainlinux) |

- [x] Panel CLI `about-mountain` con varios idiomas y contraste
- [ ] Instalador `setup-mountain` (modo texto + envoltorio gráfico)
- [ ] Compilación de ISO personalizada y GitHub Releases

---

## Français

**Mountain Linux** (`Ural`) est une distribution ultralégère basée sur **Alpine Linux**, pensée pour le matériel ancien et la faible mémoire.

| Propriété | Valeur |
| :--- | :--- |
| **Nom de code** | Ural (`1.0`) |
| **Base** | Alpine Linux |
| **Bureau** | Fluxbox + PCManFM + `xfce4-panel` |
| **Site web** | [https://cmikuplus.github.io/mountainlinux](https://cmikuplus.github.io/mountainlinux) |

- [x] Tableau de bord CLI `about-mountain` (multilingue et contraste)
- [ ] Installateur `setup-mountain` (texte + interface graphique)
- [ ] Pipeline ISO personnalisé et GitHub Releases

