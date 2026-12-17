# Graphite Monochrome

A monochrome dark theme for **Android Studio** and other **IntelliJ-based IDEs**.

Graphite Monochrome keeps a clean, calm dark interface and recolors it with a graphite palette. Most of the UI stays monochrome, while errors, warnings, success states, and info messages use distinct colors so they are easy to recognize.

## Preview

![Graphite Monochrome screenshot](assets/screenshot.png)

- Dark graphite surfaces
- Monochrome tool windows, tabs, menus, and editor background
- Red errors, amber warnings, green success, and blue info
- Matching editor color scheme for syntax highlighting, diagnostics, and the console

## Palette

| Role | Color |
| --- | --- |
| Surface | `#111111` |
| Surface container | `#121212` |
| Primary accent | `#AAAAAA` |
| Secondary accent | `#A7A7A7` |
| Highlight | `#CCCCCC` |
| Muted text | `#828282` |
| Outline | `#3C3C3C` |
| Error | `#F07178` |
| Warning | `#FFC857` |
| Success | `#7BD88F` |
| Info | `#82AAFF` |

The palette is based on the **Noctalia Monochrome** community palette, with a few semantic diagnostic colors added for clarity.

## Install from Releases

1. Open the **Releases** page of this repository.
2. Download the latest `graphite-monochrome-theme-<version>.zip` from the release assets.
3. In Android Studio, open **Settings/Preferences > Plugins**.
4. Click the gear icon and choose **Install Plugin from Disk...**.
5. Select the downloaded ZIP file and restart the IDE.
6. Open **Settings/Preferences > Appearance & Behavior > Appearance**.
7. Set **Theme** to **Graphite Monochrome**.

The editor color scheme is bundled with the theme and is normally selected automatically. To apply it manually, open **Settings/Preferences > Editor > Color Scheme** and choose **Graphite Monochrome**.

## Where the color scheme lives

The editor color scheme is in:

```text
src/main/resources/themes/graphite-monochrome.xml
```

The UI theme is in:

```text
src/main/resources/themes/graphite-monochrome.theme.json
```

The theme JSON links to the editor scheme with:

```json
"editorScheme": "/themes/graphite-monochrome.xml"
```

In the IDE, the editor scheme appears under **Settings/Preferences > Editor > Color Scheme > Graphite Monochrome**.

## Build the theme yourself

### Requirements

- JDK 17 or newer
- Gradle 8.x, or the included Gradle wrapper

### Build the plugin ZIP

On Linux or macOS:

```bash
cd graphite-monochrome-theme
chmod +x gradlew
./gradlew buildPlugin
```

On Windows:

```bat
cd graphite-monochrome-theme
gradlew.bat buildPlugin
```

If you do not use the wrapper, install Gradle 8.x and run:

```bash
gradle buildPlugin
```

The plugin ZIP is created in:

```text
build/distributions/graphite-monochrome-theme-<version>.zip
```

Install that ZIP with **Install Plugin from Disk...** as described above.

### Run a development IDE

To start a sandboxed IntelliJ Platform instance with the theme installed:

```bash
./gradlew runIde
```

The first build downloads the IntelliJ Platform SDK, so it can take a while.

## Customize the theme

- **UI colors:** edit `src/main/resources/themes/graphite-monochrome.theme.json`
- **Syntax highlighting and diagnostic colors:** edit `src/main/resources/themes/graphite-monochrome.xml`

After changing either file, rebuild the plugin and reinstall it, or run `./gradlew runIde` to test the changes.

## Project layout

```text
graphite-monochrome-theme/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
├── gradlew.bat
├── gradle/wrapper/
├── assets/screenshot.png
├── README.md
├── LICENSE
└── src/main/resources/
    ├── META-INF/plugin.xml
    └── themes/
        ├── graphite-monochrome.theme.json
        └── graphite-monochrome.xml
```

## License

MIT. See [LICENSE](LICENSE).

## Credits

- Palette inspired by the [Noctalia Monochrome community palette](https://github.com/noctalia-dev/community-palettes/tree/main/Monochrome).
- Built using the IntelliJ Platform theme format.
