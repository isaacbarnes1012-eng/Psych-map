# Fonts

The app's one font set (Isaac, 2026-12-17): **Young Serif** for titles, **Nunito** for everything else (Isaac first picked Fraunces for titles, then switched back to Young Serif the same day).

Both are under the SIL Open Font License 1.1 (`*-OFL.txt` here, from github.com/google/fonts, checked 2026-12-17): free
to use, embed and ship with commercial software; the fonts may not be sold on their own. Neither declares a Reserved
Font Name, so the trimmed copies below may keep their names. Keep the OFL files next to the fonts in every copy.

| File | What it is |
|---|---|
| `Nunito-latin.woff2` | Nunito, Latin characters, variable weight 300-900. The app's text. |
| `YoungSerif-latin.woff2` | Young Serif, Latin characters, its one weight (400; never set it bold). Titles. |
| `pdf/*.ttf` | Static Nunito Regular and Bold and Young Serif Regular, Windows-1252 characters only, embedded in the notes PDF. |
| `pdf/metrics.json` | Character widths and font numbers the PDF writer needs. |

Made by `python learn/make_fonts.py <folder with the Google Fonts files Nunito[wght].ttf and
YoungSerif-Regular.ttf> learn/page/fonts` (needs `pip install fonttools brotli`).

Self-hosted so the page works offline and sends no visitor data to Google.

**Text size rule (Isaac, 2026-12-17):** every font size is in `rem`, never `px`, so text follows the reader's own text
size (iPhone Text Size and Larger Text, or the browser's setting). Keep this on every future font change.
