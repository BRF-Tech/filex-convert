# Changelog

All notable changes to filex-convert are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/). The version in `filex-app.json`
is the one a tag must match.

## [Unreleased]

## [0.2.11] - 2027-01-01

### Changed

- github.com/nwaples/rardecode/v2 v2.4.8 (was v2.4.7).

## [0.2.10] - 2026-12-29

### Changed

- github.com/nwaples/rardecode/v2 v2.4.7 (was v2.4.6).

## [0.2.9] - 2026-12-16

### Changed

- github.com/yuin/goldmark v1.8.8 (was v1.8.7).

## [0.2.8] - 2026-12-14

### Changed

- github.com/klauspost/compress v1.21.0 (was v1.20.5).

## [0.2.7] - 2026-12-10

### Changed

- golang.org/x/image v0.49.0 (was v0.48.0).

## [0.2.6] - 2026-12-02

### Changed

- **ImageMagick reads pictures only: PDF, PostScript, EPS and SVG go to
  poppler, Ghostscript and rsvg.** filex 0.63 runs ImageMagick under its own
  security policy, which refuses to read PDF, PostScript and EPS and starts
  no helper program, so the SVG ImageMagick used to hand to rsvg-convert is
  refused too. The ImageMagick edges SVG → PNG/JPEG/WebP, PDF → PNG/JPEG,
  EPS → PNG and PostScript → PNG are gone, on every filex version: SVG →
  JPEG/WebP (and the other rasters) is now rsvg's PNG re-encoded in the
  sandbox, PDF pages are poppler's with Ghostscript as the one retry, and
  PostScript/EPS pages are Ghostscript's. A server with ImageMagick but
  without rsvg, poppler or Ghostscript no longer offers these targets; the
  format step names the engine that would. Writing a PDF from pictures
  through ImageMagick stays (the policy allows it). MATRIX.md: 1214 direct
  edges, was 1221.

## [0.2.5] - 2026-11-29

### Changed

- github.com/ulikunitz/xz v0.5.18 (was v0.5.17).

## [0.2.4] - 2026-11-26

### Changed

- github.com/klauspost/compress v1.20.5 (was v1.20.4).

## [0.2.3] - 2026-11-10

### Changed

- golang.org/x/image v0.48.0 (was v0.47.0).

## [0.2.2] - 2026-11-09

### Changed

- **The build's hard size limit is 24 MiB, was 16 MiB;** the 8 MiB soft
  warning stays. The limit is this app's own budget: filex accepts a module
  up to 64 MiB (`FILEX_APP_PLUGIN_MAX_WASM_MB`). Go 1.27 alone added 1.1 MiB,
  and 0.2.1 came out 0.3 MiB under the old limit, so the next library or
  compiler update would not have built. MATRIX.md's 7z line no longer names
  the old limit. No new version: the module is the same.
- github.com/klauspost/compress v1.20.4 (was v1.20.3).

## [0.2.1] - 2026-11-08

A patch release: the libraries the module is built from and the compiler
move to their current versions. The conversions, the screens and the
permissions are the same, and it still needs filex 0.50.0 or later.

### Changed

- **Dependencies:** `github.com/klauspost/compress` v1.19.1 → v1.20.3 (zstd
  and the archive formats), `github.com/nwaples/rardecode/v2` v2.4.1 →
  v2.4.6 (RAR), `github.com/yuin/goldmark` v1.7.13 → v1.8.7 (Markdown),
  `golang.org/x/image` v0.39.0 → v0.47.0 (images, and the Go fonts PDFs are
  set in) and `golang.org/x/text` v0.40.0 → v0.43.0. `go.mod` says `go
  1.26.0`, the version these `golang.org/x` modules ask for.
- **The compiler is pinned in `go.mod`:** `toolchain go1.27.3`, was Go
  1.25.5, named in the two workflows and expected on the building machine
  (`GOTOOLCHAIN=local`). Every script now forces the pinned toolchain
  through `GOTOOLCHAIN`, and CI and the release workflow read it from
  `go.mod`, so a build on any machine downloads that compiler and makes the
  release's bytes.
- The module is 15.7 MiB, was 14.5 MiB: Go 1.27 accounts for 1.1 MiB of it
  (the same sources build to 14.5 MiB with Go 1.25.5 and 15.6 MiB with Go
  1.27.3), the libraries for the rest. The build script's hard limit is
  still 16 MiB.
- CI: the GitHub Actions are pinned by commit SHA, at their current
  versions (checkout v7.0.1, setup-go v7.0.0, upload-artifact v7.0.2,
  action-gh-release v3.0.4).

## [0.2.0] - 2026-10-02

### Changed

- **Office documents convert through the ONLYOFFICE connected to filex.**
  filex 0.50 ships and runs no LibreOffice: its office engine is the
  ONLYOFFICE Document Server an administrator connects under External
  services. The converter asks for it by its new name, `engines:office`
  (the permission review says "ONLYOFFICE"), and needs filex 0.50 or later
  (`"filex": ">=0.50.0"`, `min_filex` 0.50.0). Every office edge was
  measured on Document Server 9.4: Word, Excel, PowerPoint and OpenDocument
  to PDF (PDF/A too, which ONLYOFFICE writes as PDF/A-2a), to EPUB and to
  each other, EPUB, HTML and text in, CSV in and out.
- **A missing office engine is said as a server to connect.** The format
  step tells an administrator "Office documents are converted by
  ONLYOFFICE, and none is connected to this server. An administrator
  connects it under External services." beside the list of programs that
  are not installed, and a job that fails on it says "office documents need
  ONLYOFFICE, which is not connected to this server", in all five languages.
  Neither ever names LibreOffice.

- **Spreadsheet to HTML is made in the sandbox.** ONLYOFFICE does not make
  HTML from a spreadsheet (its conversion API answers -7), so XLSX and ODS →
  HTML is no longer an office-engine edge; the sandbox's own route makes it,
  with or without ONLYOFFICE (MATRIX.md: `go*`).

An older converter (0.1.x, `engines:libreoffice`) keeps working on filex
0.50: the two names are one engine and one grant there, and its command line
is read the same way - measured against ONLYOFFICE Document Server 9.4 with
the 0.1.1 build (docx → pdf, docx → odt, xlsx → csv). Its spreadsheet-to-HTML
step is refused by ONLYOFFICE, and its retry takes the sandbox route, so that
target still delivers.

## [0.1.1] - 2026-09-26

### Fixed

- **A Turkish reader reads Turkish, whatever language filex called the
  converter in.** With filex embedded (the `<filex-explorer>` web component
  in a host page, `locale: "tr"`) on an account whose saved language is
  English, the wizard came out half English: its steps, headings and
  buttons were Turkish, while the category headings ("Image", "Document"),
  the described format names ("Plain text (.txt)", "Icon (.ico)"),
  "(re-encode)", every knob's label, help and answers ("Quality", "Preset",
  "Medium (default)", "Combine into one file"), the page-range placeholder
  ("all") and the administrator's grey list were English. filex hands a
  screen the host's guess at the reader's language (the account's saved
  language before the window's own), and those words were picked for that
  guess as single strings. Every word on the screen is now a Text in all
  five languages - a field's label, help and placeholder and every button
  under it included - and the reader's own filex picks the language. The
  reverse case (an English window on a Turkish account) is fixed by the
  same change.
- **A failure is said in the reader's language, all of it.** The reason
  used to be followed by what the engine or the Go decoder said, in English
  ("dönüşüm başarısız oldu (png: invalid format: not a PNG file)",
  "dönüştürücü başarısız oldu (ffmpeg exit 1: Conversion failed!)"). The
  person now reads the reason and, for an engine's failure, the engine's
  name ("(FFmpeg)"); the technical line goes to the plugin's log, where an
  administrator reads it - merged runs included, which logged nothing
  before.
- **The tray's progress line reads the same in every language.** It is one
  string (the SDK's progress call carries no Text), so it names the target
  by a name - "notes.md → TXT", "clip.avi → MP4" - never by a description
  that is right for one reader only.
- Turkish wording: "OpenDocument metni (.odt)", the preset, PDF/A, quality,
  duration and picture help lines, "Baskı öncesi (300 dpi, çözünürlük
  düşürülmez)" and the Combine step's sentence read as Turkish rather than
  as translations.

### Tests

- `TestTheScreenIsTheReadersLanguageNotTheCalls` draws every step of the
  wizard - every kind of knob, Combine, Where, a refused answer, the grey
  list, the screens with no wizard - with the call in English and in
  Turkish, reads each screen as a Turkish and as an English reader, and
  fails on any word both read alike (names and numbers excepted) or any
  English word inside the Turkish. Before the fix it failed on 82 of the
  screens it draws, 655 strings in all.
- `TestAFailureIsReadInTheReadersLanguage` and
  `TestTheTrayLineReadsTheSameInEveryLanguage` do the same for a job's
  message and its progress line; the catalogue check for English left
  behind now covers Turkish too.

## [0.1.0] - 2026-09-21

The first public release. Convert is an app plugin for filex 0.43.0 and
later: right-click files, choose a target format, get the converted files
next to the originals. 73 formats in nine categories, 1223 direct edges;
most of it runs in pure Go inside filex's WebAssembly sandbox, and the rest
through the server's own ffmpeg, ImageMagick, LibreOffice, Ghostscript,
poppler and rsvg. The full table, and the list of what is deliberately not
offered with the reason for each, is `MATRIX.md`.

### The Convert wizard

- **Four steps, one question each**: Format → Combine → Settings → Review,
  under a step strip, with one primary button plus Back on every step.
- **A read-only source asks where the result goes** (filex 0.43). On a
  read-only storage filex still offers *Convert…* (the manifest's output
  says `elsewhere`), and the wizard gains a **Where** step: a folder picker
  starting at the person's default (the first storage they may write), the
  chosen folder shown on the review, and the job answering
  `output: {mode: "folder", dir}` - filex checks the folder before the job
  is queued. A file that can be written beside is unchanged.
- **Format**: every reachable format is a button under its category's own
  heading (*Image*, *Document*, *Archive* …). Pressing one **selects** it -
  the step says "Chosen: PDF" and lights that one button - and **Next**
  moves on. An event carrying several new answers at once (a client that
  fills every group, not a person) changes nothing: the answer the step
  shows stays. The buttons hold only what every selected file can reach with
  the engines present; below them, an administrator reads *Not available on
  this server*: each other target with the engine it would need, by the
  engine's own name ("ImageMagick", "FFmpeg"). What the server lacks is the
  administrator's to fix, so nobody else is shown it - filex's rule for
  anything that depends on the server's setup.
- **The strip never changes under the pointer.** Which steps exist is
  decided by the selection (Combine for several files that can become one;
  Settings when any reachable route has something to set), never by the
  format pressed. A step the chosen conversion does not need stays on the
  strip, is walked past, and says so: *Settings (not needed)*.
- **Combine** asks *one file for all of them* or *one file for each* as two
  buttons: several images → one PDF, one slideshow video or one GIF; any
  files → one archive.
- **Settings** carries every knob the route honours on one step - quality,
  video quality (CRF), max height, preset, audio bitrate, resolution,
  pages, PDF/A, waveform or spectrogram, frame times, duration, icon
  sizes - with its default filled in. There is no "advanced" section.
- **Review** lists the files, the target, every answer in words and the
  route in words ("JPEG → PDF (built in)", "PNG → AVIF (ImageMagick)").
  Its **Convert** button is the only thing that queues a job.
- **English, Turkish, Spanish, German and French** throughout: every
  screen, every format name that is a description rather than a name
  ("Plain text (.txt)" is "Düz metin (.txt)", "Texto sin formato (.txt)",
  "Reiner Text (.txt)", "Texte brut (.txt)"), the knobs, the route line, the
  tray's progress line and the job's final message. One catalogue per
  language (`internal/i18n/catalogue/`), checked by a test for missing keys,
  empty values, mismatched placeholders and English left behind.
  ⚠ Spanish, German and French are AI-translated and have not been read by a
  native speaker yet; the manifest's description says so in each of the five
  languages, and so does the README's *Languages* section. English and
  Turkish are the source languages and carry no such label.

### Conversions

- **Documents without LibreOffice**: Markdown, HTML, plain text, Word
  (.docx), ODT, RTF, PowerPoint (.pptx) and EPUB → PDF, Word, EPUB,
  Markdown, HTML and plain text through one block model; the PDF writer
  embeds the Go fonts (Turkish letters render and copy out) and keeps text
  searchable. With LibreOffice, office documents convert with their layout
  and optional PDF/A.
- **A document keeps its language.** An EPUB, a Word file or an HTML page
  declares the language its source declares - a Word, OpenDocument or
  PowerPoint file's language settings (weighed by how much text each
  marking covers, so English Word with Turkish text is Turkish), RTF
  `\deflang`/`\lang`, an EPUB's `dc:language`, HTML `lang`, a Markdown front
  matter's `lang:` - else the language of the person who ran the
  conversion, else `und` (undetermined). Nothing is declared Turkish, or
  anything else, by default. A Markdown front matter is metadata: its
  `title:` names the document and it is no longer printed as text.
- **Images**: PNG, JPEG, GIF, BMP, TIFF, WebP (lossless), QOI, Netpbm,
  Targa and ICO between each other in pure Go; images → PDF one page per
  image with JPEGs embedded untouched; HEIC, AVIF, PSD, XCF, DDS and EXR
  through ImageMagick; SVG rendering through rsvg.
- **Data**: CSV, TSV, JSON, YAML, XML and TOML between each other; tables
  to Excel (.xlsx), Markdown and HTML; Excel and ODS back out.
- **Archives**: ZIP, TAR, tar.gz, tar.zst and tar.xz between each other,
  RAR and tar.bz2 read; any file can be packed into an archive.
- **Video and audio** (ffmpeg): every common container and codec, animated
  GIF/WebP/APNG, video frames, audio extraction, a waveform or spectrogram
  picture of a sound, still images and slideshows as video, subtitles.
- **PDF** (Ghostscript, poppler): compression presets, PDF/A, pages to
  images with a dpi and a page range, text extraction, PostScript/EPS.
- **Fonts**: TTF/OTF ↔ WOFF; **subtitles**: SRT ↔ WebVTT in pure Go.

### Jobs

- A selection is one job: one output per input, named `<stem>.<ext>` next
  to it (a taken name gets a suffix, nothing is overwritten), progress per
  file in the tray, and a final message that names each failed file and
  why. One failing file does not stop the others.
- When an engine step fails, the planner retries once over a different
  route (poppler → Ghostscript → ImageMagick for PDF pages, LibreOffice →
  pure Go for Word).

### For plugin authors

- `filex-app.json` is the one manifest: the module embeds a copy generated
  from it (`go generate`), so `describe` cannot disagree with the file an
  administrator installs.
- `scripts/build.sh` runs the whole test suite first and produces no module
  when it fails; `--stamp` writes the module's sha256 into the manifest.
- The test suite drives the real plugin assembly over filex's
  `pluginkit/plugintest` fake host: every wizard step against the
  renderer's rules, every language side by side, the grey list, a
  conversion end to end and golden screens.

[Unreleased]: https://github.com/BRF-Tech/filex-convert/compare/v0.2.1...HEAD
[0.2.11]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.11
[0.2.10]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.10
[0.2.9]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.9
[0.2.8]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.8
[0.2.7]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.7
[0.2.6]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.6
[0.2.5]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.5
[0.2.4]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.4
[0.2.3]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.3
[0.2.2]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.2
[0.2.1]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.1
[0.2.0]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.2.0
[0.1.1]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.1.1
[0.1.0]: https://github.com/BRF-Tech/filex-convert/releases/tag/v0.1.0
