## hyprscreenshot

A simple screenshot utility for Wayland compositors written in hyprtoolkit

![](./assets/preview.png)

## Features

- Annotation on the screenshot
- Copy / Save / Copy + Save
- Decorating the result (shadow / rounding)
- Notifying of the result
- Capturing a region, a monitor or everything without interaction
- Writing the image to stdout
- Live preview of the text in the selection (OCR)
- Changing settings for just one screenshot

See `--help` for more, or the wiki.

## Keybindings
Keybindings are as follows:
| Key | Description |
|-|-|
| `q` / `Escape` | Cancel annotation or exit the app. |
| `y` / `Ctrl`+`c` | Copy the selection and exit. |
| `w` / `Ctrl`+`s` | Save the selection and exit. |
| `Enter` | Save, Copy, and exit. |
| `hjkl` / arrows | Move the selection box (ctrl to move quickly). |
| `Shift`+`hjkl`/arrows | Resize the selection box (ctrl to move quickly). |
| `g` / `G` | Move the selection to the upper and lower edges of the screen respectively. |
| `_` or `^` / `$` | Move the selection to the left and right edges of the screen respectively. |
| `a` / `Ctrl`+`a` | Select the current screen. |
| `o` | Start a new selection at the center of the current screen. |
| `u` / `Ctrl`+`z` | Undo. |
| `r` / `Ctrl`+`y` | Redo. |
| `1..9` | Select the respective tool in the toolbar. |

## Build

```sh
cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE:STRING=Release -S . -B build
cmake --build build -j$(nproc)
```

Dependencies:
- hyprtoolkit
- hyprutils
- cairo
- libpng

Optional:
- tesseract, for OCR. The library is a lot faster than the binary, which is only used if there is no library
