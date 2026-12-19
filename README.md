# PhoneBox for iPhone (unofficial iOS build)

An unofficial build of the iPhone companion app from [PhoneBox](https://github.com/ersinkoc/phonebox) by ersinkoc
(MIT). The app pairs with the PhoneBox **desktop agent** on your Windows, Linux or macOS computer and shows the PhoneBox
panel (PC stats, media, clock, weather, shortcuts, AI sessions and the other widgets) full-screen on an iPhone.

This repository is a fork. It adds a GitHub Actions workflow that builds an installable `.ipa`, and a few fixes for how
the panel looks on iPhone. The panel, the agent and the Android app are the upstream project's work; the original
README is kept as [README.upstream.md](README.upstream.md).

## What this fork changes

- **`.ipa` build** (`.github/workflows/ios-ipa.yml`): builds the app on a GitHub macOS runner without code signing and
  uploads `PhoneBox.ipa` as the `PhoneBox-ipa` artifact of the run.
- **Full-screen panel**: the panel now fills the screen and keeps clear of the notch, the Dynamic Island and the home
  indicator itself. The options button (the paired computers) is a small round button in the free corner instead of a
  toolbar that took a strip of the screen.
- **Upright layout**: widgets grow over empty columns, and one-row tiles (CPU, GPU, RAM, network) get two rows so their
  text fits. This applies to the automatic upright layout only, and only in the iOS app.
- **`@container` fallback** (`cq-units.js`): on iOS 15, whose WebKit has no `@container` queries, the panel now reads
  them itself, so small tiles hide their second line as designed.
- **New app icon.**

Changes to the shared panel files (`grid.js`, `main.js`, `cq-units.js`) are limited to the iOS app or to engines without
the feature; the Android app is not meant to change.

## Get the app

1. In this repository open **Actions → ios-ipa → Run workflow**. When it finishes, download `PhoneBox-ipa` from the
   run and unzip it. The file is **not signed**.
2. Install it with a tool that signs for you, for example [LiveContainer](https://github.com/khanhduytran0/LiveContainer)
   (import the `.ipa`), or Sideloadly or AltStore with your own Apple ID.
3. Install the PhoneBox desktop agent from the [upstream releases](https://github.com/ersinkoc/phonebox/releases/latest),
   turn on **Wi-Fi & Tailscale** in it, and scan its QR code with the app. Check that the code on the phone matches the
   one on the computer before you confirm.

There is no App Store or TestFlight build, and no automatic updates. Requires iOS 15 or later.

## Known issues

- Tested on one iPhone through LiveContainer. Other devices and signing tools are untested.
- On iOS 15 a card can still show its content slightly low; it does not block use.
- In landscape the Memory card can cut off its last rows when the card is short in your layout; make it taller in the
  layout editor on the computer.
- Pages whose upright layout you placed by hand in the editor keep your layout; the upright changes above do not touch
  them.

## Русский

Неофициальная сборка iPhone-приложения [PhoneBox](https://github.com/ersinkoc/phonebox) (автор ersinkoc, MIT).
Приложение связывается с десктопным агентом PhoneBox на вашем компьютере и показывает панель (статистика ПК, музыка,
часы, погода, ярлыки, ИИ-сеансы и другие виджеты) на весь экран iPhone.

Это форк. Он добавляет workflow GitHub Actions, который собирает устанавливаемый `.ipa`, и правки внешнего вида панели
на iPhone: панель на весь экран с отступами под вырез и индикатор «Домой», заполнение пустых колонок и более высокие
плитки в портрете, поддержка `@container` на iOS 15 и новая иконка.

Получить приложение: **Actions → ios-ipa → Run workflow**, затем скачать артефакт `PhoneBox-ipa`. Файл не подписан:
установите его через LiveContainer, Sideloadly или AltStore. Затем поставьте агент с
[релизов оригинала](https://github.com/ersinkoc/phonebox/releases/latest), включите «Wi-Fi & Tailscale» и отсканируйте QR.
Сборки для App Store и TestFlight нет. Нужен iOS 15 или новее.

Известные проблемы: проверено на одном iPhone через LiveContainer; на iOS 15 содержимое карточек может сидеть чуть
ниже; в ландшафте низкая карточка «Память» обрезает нижние строки (увеличьте её в редакторе раскладки).

## License and credits

MIT, as the upstream project ([LICENSE](LICENSE)). PhoneBox is by ersinkoc and its contributors.
