# HP Calc

HP Calc ("HP-Like Calculator" v3.20) is an RPN calculator that I wrote for Windows 3.0. This site runs the original `hpcalc.exe` in your browser through [Boxedwine](https://github.com/danoon2/Boxedwine), with the Wine 6.0 file system that Boxedwine ships.

Live page: https://epatey.github.io/hpcalc/

The page takes about a minute to start.

## What is in this repo

- `index.html` is the Boxedwine web page. It starts `hpcalc.exe` with sound off and the `oemfont` overlay.
- `boxedwine.js`, `boxedwine.wasm`, `boxedwine-shell.js` and `boxedwine.css` are the SingleThreaded web build from Boxedwine 26R1, unchanged.
- `boxedwine.zip` is the Wine 6.0 file system from the same release, unchanged.
- `hpcalc.zip` holds `hpcalc.exe`.
- `oemfont.zip` adds a font for the key labels. HP Calc draws some labels, such as √ and ÷, with DOS (CP437) characters. Without this font, Wine shows other characters.

## Credits

- **Boxedwine** by James Bryant and the Boxedwine contributors, licensed under the GNU GPL version 2. The files come from the [Boxedwine 26R1.0 release](https://github.com/danoon2/Boxedwine/releases/tag/26R1.0) (`Boxedwine26R1Web.zip`, folder `SingleThreaded`). Source: [danoon2/Boxedwine at tag 26R1.0](https://github.com/danoon2/Boxedwine/tree/26R1.0). License: [licenses/boxedwine/license.txt](licenses/boxedwine/license.txt).
- **Wine** 6.0 by the Wine project authors, licensed under the GNU LGPL version 2.1 or later. Source: [wine/wine at tag wine-6.0](https://gitlab.winehq.org/wine/wine/-/tree/wine-6.0). License files: [licenses/wine/](licenses/wine/).
- **Font**: the font in `oemfont.zip` is a modified version of "Px437 IBM VGA 8x14" from [The Ultimate Oldschool PC Font Pack](https://int10h.org/oldschool-pc-fonts/) v2.2 by VileR (int10h.org), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). I renamed it to "Courier New", mapped the CP437 glyphs to the CP1252 code points at the same bytes, and trimmed the cell to 12 rows. The modified font is also licensed under CC BY-SA 4.0. Notice and license: [licenses/font/](licenses/font/).
- `boxedwine.zip` also contains the Liberation fonts and the Font Awesome font, as Boxedwine ships them.
