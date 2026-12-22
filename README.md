# Anne Pro 2

My [QMK](https://github.com/qmk/qmk_firmware) layout for the Anne Pro 2, my first QMK keyboard. The story is in [How I stopped looking at my keyboard](https://mbastakis.com/blog/how-i-stopped-looking-at-my-keyboard/#the-anne-pro-2), where you can also click through the layers.

- **Letters:** Dvorak, with QWERTY on a second layer. A third layer is Dvorak with Alt and Cmd swapped for the Mac.
- **Caps Lock:** tap it for Escape, hold it for arrows on C, H, T and N. A, O, E and U become Page Up, Page Down, Home and End, and Space becomes Shift. On QWERTY, a tap is still Caps Lock.
- **Fn1:** hold it for the F keys, and to move the mouse with C, H, T and N. G and R are the mouse buttons.
- **Switching:** hold Fn1 and the right Shift, then press 1 for Dvorak, 2 for QWERTY or 3 for the Mac.

The lights change color with the layer.

## Files

| File | What it is |
| --- | --- |
| `keymap.c` | The layers and their colors |
| `Layout.md` | The layers drawn in text. Some keys are missing, like the mouse |
| `rules.mk`, `config.h` | QMK options |

## Build and flash

The layout is written for the [OpenAnnePro version of QMK](https://github.com/OpenAnnePro/qmk_firmware). That has since moved into QMK itself, where some names are different, so the layout needs changes to build there.

1. Copy the files to `keyboards/annepro2/keymaps/mbastakis`.
2. Run `qmk compile -kb annepro2/c18 -km mbastakis` (or `annepro2/c15`, depending on the board).
3. Hold Esc while plugging the keyboard in, then flash the `.bin` file with [AnnePro2-Tools](https://github.com/OpenAnnePro/AnnePro2-Tools).

## License

GPL-2.0, like QMK. The keymap is based on `default-layer-indicators` from the OpenAnnePro version.
