# Screenshots

Current guest captures were regenerated on **October 22, 2026** from the working-tree JavaVCPU/JV-DOS bytecode on disposable disks. They show the actual 256 by 256 palette framebuffer, enlarged exactly 3x to **768 by 768** by the headless regression runner. No host window borders are included. The normal Swing display scales to 800 by 800.

## JV-DOS 2.0

| Startup | Command help |
| --- | --- |
| ![JV-DOS 2.0 banner and drive-aware prompt](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-shell.png) | ![Current HELP command list](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-help.png) |
| Click the display before typing; prompt starts at `0:\>`. | HELP covers everyday commands; programming syntax lives in the [JVS guide](JVS-programming). |

| Directory | Source editor |
| --- | --- |
| ![DIR listing bundled applications and sample files](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-directory.png) | ![DOS EDIT with highlighted arithmetic JVS](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-editor.png) |
| One JVFS volume per disk, with folders and 24-bit file sizes. | `EDIT MATH.JVS`; Esc saves and exits. |

| JVS source execution | COM execution |
| --- | --- |
| ![MATH printing 42 then zero after byte overflow](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-jvs-run.png) | ![HELLO COM output and return to DOS](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-com-run.png) |
| Direct `MATH` resolves MATH.JVS. | Direct `HELLO` resolves HELLO.COM. |

See [Getting started](Getting-started), [JV-DOS](JV-DOS) and [COM programming](COM-programming).

## Documents and media

| Document pager | Palette image |
| --- | --- |
| ![VIEW WELCOME.TXT](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-document.png) | ![IMAGE SMILE.IMG](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-image.png) |
| Arrows/Page Up/Page Down navigate; Esc closes. | Esc, Enter or Q closes the image viewer. |

![PLAY THEME.JMT active command](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/dos-music.png)

The PLAY command remains visible while music runs; there is no graphical transport or waveform. Esc stops and silences playback. See [media formats](Disk-and-media-formats).

## JCTRL desktop

| Files | Resident DOS window |
| --- | --- |
| ![JCTRL Files with bundled JCTRL, TextEdit and Paint](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/desktop-files.png) | ![Resident DOS directory listing in a movable window](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/jctrl-dos.png) |

| JVS source reader | Palette viewer |
| --- | --- |
| ![JCTRL source viewer for MATH.JVS](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/jctrl-source.png) | ![JCTRL viewing SMILE.IMG](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/jctrl-image.png) |

See [JCTRL desktop](Experimental-desktop) for window controls, file moves, DOS commands and application memory.

## Bundled apps and setup

| Paint | TextEdit |
| --- | --- |
| ![Paint palette and connected red brush strokes](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/jctrl-paint.png) | ![TextEdit highlighted JVS source and caret](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/textedit-jvs.png) |
| 128 by 96 canvas; F7 saves PAINT.JVI. | 4 KiB text/hex editor; F7 saves. |

![Self-contained JCTRLSET.COM setup wizard in DOS](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/jctrl-setup.png)

The setup capture comes from `installerRegression`, before answering its install prompt. See [JCTRL applications](JCTRL-applications) and [Installers](Installers).

## Optional applications

| WEB reader | Link chooser |
| --- | --- |
| ![WEB rendering a local test page](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/web-browser.png) | ![WEB numbered links from a local fixture](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/web-links.png) |

| GET-form address editing | Pong |
| --- | --- |
| ![Editable GET form query in WEB](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/web-form.png) | ![Pong running in the graphics application window](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/jctrl-pong.png) |

WEB captures use local regression-server fixtures, not live websites. See [application controls](JCTRL-applications) and [the gateway helper](Tooling-and-Disk-Workshop#optional-web-https-gateway).

## Earlier Disk Workshop captures

These are **archival screenshots**, not a capture of the current Workshop. The following browser captures are retained from **October 11, 2026**. They show the tool's editor/preview/composer layout, before the current JVFS folder and bundle-install updates. Current controls and limits are documented in [Tooling and Disk Workshop](Tooling-and-Disk-Workshop).

![Earlier Workshop directory and text editor](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/workshop-text.png)

![Earlier Workshop palette preview](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/workshop-image.png)

![Earlier Workshop tune composer](https://raw.githubusercontent.com/wiki/Infer4Y/JavaVCPU/images/workshop-tune.png)

Guest capture regeneration and wiki-image publishing are documented in [tools/wiki](https://github.com/Infer4Y/JavaVCPU/blob/master/tools/wiki/README.md).
