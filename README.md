# Electronic Publication Analyzer

This is a fast, private, statistic viewer for electronic publications in a singular HTML5 file.

Submit an unencrypted electronic publication and view data about characters, words, estimated pages, estimated reading time, and % of totals, paired with charts, spreadsheets, 5 download formats, and a built-in reader interface. Everything happens inside your browser, except for submitted links.

> **Try:** [reperium.github.io/Electronic-Publication-Analyzer](https://reperium.github.io/Electronic-Publication-Analyzer/Electronic%20Publication%20Analyzer.html). No installs, accounts, or network is required after loading.

## Bonuses

- **Ease** The whole software is a singular Hypertext Markup Language 5 file with inline Cascading Style Sheets 3, JavaScript 2026, and the zip library. Electronic publications are parsed stored on your device. There is no server, no upload, and no analytics. A strict content security policy restricts data from leaking.
- **Fast** Counting runs in a pool of web workers. A 5.7 MB book with 840 chapters and ~2.2 million words is measured end to end at roughly **13.6 million characters per second** in desktop Chrome 160.
- **Compatibility** Electronic Publication 2 and 3 files are supported. Chapters follow the book's table of contents with a toggle for spine items the table of contents skips and a trust check for incomplete table of contents. Electronic Publications encrypted by Digital Rights Management are not able to be decrypted.
- **Volume** Words are counted as runs of letters and digits. All Han, Hiragana and Katakana character counts as words to add support for Chinese and Japanese electronic publications. Zip bomb guards and a size gate blocks hostile files, but offer a manual override..

## Features

### Getting books in
- **Drag and drop** one file, many files, or entire folders (subfolders included), or use the file picker.
- **Paste a web address** — a link to an `.epub` file *or* to an ordinary web page, which is converted into a one-chapter book on the way in. Rows can be added, reordered, deleted and submitted as a batch; sites that refuse cross-origin reads are retried through public proxies automatically, and each refusal is reported with its cause.
- **Two example books** (Frankenstein and A Christmas Carol) are built in for a one-click trial.
- A **processed-file size gate** warns before oversized books, with a deliberate bypass when you still want them.

### Data
- **Summary card** per book: total characters, total words, estimated pages, chapter count, and estimated reading time.
- **Chapter spreadsheet**: number, title, characters, words, pages, and % of total — individual or cumulative, switchable with one pill. Tens of thousands of rows render smoothly thanks to row windowing.
- **Multi-book batches** get a library view with its own totals card, a sortable batch table (by order, author, characters, words, pages or chapters), and a carousel (edge arrows, dot pager, arrow keys) to flip between books.
- **Reading Speed planner**: presets (150 / 250 / 350 / 500 WPM), a 50–500 slider, and a "finish in H hours M minutes" row that derives the speed you'd need. Words-per-page is adjustable, so page estimates match the print edition you care about.

### Charts
- **Chapter-length chart** — one bar per chapter, in words, characters or pages, each bar or cumulative through the book.
- **Library chart** — the same idea, one bar per book in the batch.
- Zoom (buttons, an editable percent, trackpad and touch pinch), scroll (arrows, wheel, touch drag, keyboard), a custom scrollbar, and Maximum / Average / Minimum reference lines.
- Hovering a bar opens a **statistics panel**; pin it, and from there jump straight into the chapter reader or to that book's row in the batch table.

### Chapter reader
- **Click any chapter title** — in the spreadsheet or a chart panel — and the chapter opens in a full-screen reader, lifted straight out of the original file.
- Previous/next chapter turning, with **position memory**: leave and come back, and you resume where you stopped.
- **Plain / formatted text toggle**, a hide-pictures switch, and a reader font control.
- **Find within the chapter** (match counts, prev/next), the book's own internal links stay clickable, and the next chapters are preloaded so turning pages feels instant.
- Print the chapter exactly as you're seeing it — plain or formatted.

### Organize, find, undo
- **Find bars everywhere**: chapters by number or title; the batch table by title, filename, author or batch position; the reader by full-text search. Queries survive a reload, and <kbd>Ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>F</kbd> focuses the view's own finder instead of the browser's.
- **Row selection** with click and shift-click ranges, plus a floating bar that totals the selection's words and estimated reading time.
- **Deletion history with undo/redo** (<kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd>) — remove chapters or whole books, then change your mind, across both views.

### Analyzed Library
- Every book you've analyzed is kept in **IndexedDB** as cover-style cards. Click a card to reopen the book straight from its stored copy — original file not required.
- Newest/oldest ordering, Remove All, and the same undo/redo safety as the tables.
- The corner **Clear All** button wipes stored data after an explicit confirmation.

### Exports & print
- **CSV, JSON, Markdown, Excel (.xlsx)** and **PDF** exports of the chapter table — either all rows or just the ones your find bar matched.
- The PDF is built by a hand-rolled engine inside the file (no libraries, no network) and a **section picker** lets you include only what you want: metadata, statistics, estimates, any of six chart variants, any spreadsheet columns.
- Column pickers for the spreadsheet formats; the original `.epub` can be re-downloaded from any results view.
- A dedicated **print stylesheet** lays reports and charts out as readable pages, with paper copies of the charts and repeated table headers.

### Everyday polish
- **Light, dark and auto theme** (follows the OS), decided before first paint so there's no flash.
- **Installable as a PWA** — own window and icon on desktop and Android from a hosted copy; the manifest is generated at runtime so the single file stays self-contained.
- **Session restore**: reload the page and you land exactly where you were — same view, same table state, same chart metrics — without the entrance animation replaying.
- **Accessible by design**: live regions announce progress without spamming screen readers, all controls are keyboard-reachable, focus is managed in dialogs and the reader, and the whole layout works from phone to desktop.
- Honest, live **progress view**: segmented bar, per-file and per-chapter counters, and an ETA that settles as the workers report.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>F</kbd> | Focus the current view's find bar |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>P</kbd> | Print — the whole report, or just the open chapter in the reader |
| <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Z</kbd> / <kbd>Shift</kbd>+<kbd>Z</kbd> / <kbd>Y</kbd> | Undo / redo a deletion |
| <kbd>←</kbd> / <kbd>→</kbd> | Previous / next book (carousel) or chart scroll |
| <kbd>Esc</kbd> | Step back one level (close reader, dialogs, find bars) |

## Privacy

Nothing is uploaded. Books are read with the browser's own File API, counted in local workers, and stored (if you keep them) only in your browser's IndexedDB and localStorage. The one network touch is the optional pasted-link import, which fetches the address you typed — a strict CSP blocks every other outbound request, including scripts, frames and beacons. DRM-protected books can't be decrypted and are refused outright.

## Credits

- Revamped by **[Leyang Dong](https://github.com/Reperium)** ([repository](https://github.com/Reperium/Electronic-Publication-Analyzer)), entirely enhanced with **GLM 5.5 Flash using maximum reasoning** for free.
- Based on the original **EPUB Word Counter** by **[Pengo Wray](https://github.com/pengowray/word-count-epub)**.
- Bundles [JSZip](https://stuk.github.io/jszip/) 3.10.2.

Released under the [MIT License](https://en.wikipedia.org/wiki/MIT_License).
