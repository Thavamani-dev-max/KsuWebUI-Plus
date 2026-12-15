# KsuWebUI Plus

A standalone KernelSU WebUI client with module home screen shortcuts, custom icons and names, and a One UI style interface.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

KsuWebUI Plus is a standalone app for [KernelSU WebUI](https://kernelsu.org/guide/module-webui.html). It is a fork of [5ec1cff/KsuWebUIStandalone](https://github.com/5ec1cff/KsuWebUIStandalone) and adds per-module home screen shortcuts, custom icons and names, and a One UI inspired interface. It works with Magisk, KernelSU and APatch modules.

The maintainer is Coolapk @l奋斗的小青年. The KernelSU WebUI documentation is at <https://kernelsu.org/guide/module-webui.html>.

### Project layout

```
app/                         应用模块（Kotlin + ViewBinding）
app/src/main/java/.../shortcut   快捷方式模型、存储、图标渲染与 pin 控制
app/src/main/java/.../ui         编辑器、快捷方式管理页、菜单与设置
app/src/main/res/layout          页面与卡片布局
```

## Installation

### Download

Get the latest version from [Releases · latest](https://github.com/fdxqn/KsuWebUI-Plus/releases/latest). The file is named like `KsuWebUI-Plus-1.1-4.apk` and is about 1.8 MB. All versions are listed on the [Releases](https://github.com/fdxqn/KsuWebUI-Plus/releases) page.

- The package name is the same as the official KsuWebUI, but the signature is different. Uninstall the official version first, or Android will report a signature conflict.
- Root permission must be granted on first launch.
- After installation the app is named **KsuWebUI Plus**.

### Requirements

- Android 8.0 (API 26) or later.
- Desktop shortcuts depend on the launcher's support for pinned shortcuts. Some customised ROMs need extra permission or manual confirmation.
- The package name matches upstream (`io.github.a13e300.ksuwebui`), so a self-built package cannot be installed over the upstream-signed version.

### Build from source

You need JDK 21 and Android SDK 35:

```bash
./gradlew assembleDebug
```

Put the release signing configuration in `keystore.properties`. The file is listed in `.gitignore` and is not distributed with the repository:

```properties
storeFile=/path/to/key.jks
storePassword=******
keyAlias=******
keyPassword=******
```

If it is not configured, the release build uses the debug signature.

## Usage

- Read the installed modules and open a module's WebUI directly. You can enable or disable modules and view module information.
- **Desktop shortcuts:** long-press a module card, or tap ⋮ and choose Add to desktop. Tapping the desktop icon opens that module's WebUI directly, without going through the main screen.
- **Custom icons and names:**
  - Icon source: the module's icon, an image of your choice, or a solid colour.
  - Icon text: scales automatically so it does not overflow the icon.
  - Background colour: a preset palette or hexadecimal input.
  - Image cropping: pinch to zoom and drag to position, inside a rounded crop frame with a thin outline.
- **Matches the desktop:** icons are composed using the launcher's adaptive icon rules (the 72/108 safe zone in the centre of the canvas), so the desktop icon is the same as the editor preview.
- **Shortcut management page:** edit shortcuts, remove them from the desktop, or add them again.
- **One UI style interface:** rounded cards, segmented controls, floating menus and settings cards. Light and dark themes follow the system.
- The module WebUI background extends under the status bar while the content stays below it. Status bar icons switch between light and dark to suit the background.
- Module list icons are cached, so icons do not flicker when you open the app.

## License

GPL-3.0. See [LICENSE](LICENSE). When redistributing, keep the original authors' copyright notices and the licence.
