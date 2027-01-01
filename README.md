# raspil-pro

Free browser-based 1D linear cutting calculator for lumber, profiles, and rods (SmartCut-style) with saw kerf support, Excel/tab-separated paste, visual cut maps, and CSV/JSON/TXT/PDF export.

Live demo: https://sashaz686sasha.github.io/raspil-pro/

## Who uses this and why it matters
Carpenters, builders, and DIY makers often plan cut lists in spreadsheets before buying 6m boards. `raspil-pro` turns pasted two-column lists (length and quantity) into visual cutting plans while accounting for blade kerf and minimizing offcuts—without requiring paid desktop software or sign-ups.

## Features
- Paste two-column lists directly from Excel (`length` and `quantity`) or add pieces manually.
- Configure stock lengths (including limited quantities) and saw kerf thickness.
- Visual cut maps with per-board waste and summary stats (yield %, pieces, cuts).
- Export results to Excel-compatible CSV (UTF-8 BOM), JSON project snapshot, TXT report, or print/PDF.

## Roadmap
- Load saved `.json` projects back into the editor.
- Optional trim/end-squaring allowance per stock board.
- Grouping identical cutting layouts for faster shop-floor reading.

## License
MIT
