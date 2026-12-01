# Changelog

## Unreleased

### Added
- Index of every file and folder name under the chosen locations, including hidden files, app data and cloud folders (cloud-only files are indexed by name and never downloaded).
- Content search across plain text and code, PDFs (with text recognition for scanned pages), Word, RTF, OpenDocument, PowerPoint, Excel, EPUB, HTML, email files, and text in images.
- Query syntax: phrases, exclusions, `name:`, `content:`, `ext:`, `kind:`, `size:`, `modified:`, `created:`, `in:` / `-in:`, `hidden:`, `cloud:`.
- Accent- and case-insensitive matching in every script (Greek included) and English stemming.
- Regex search over names, contents and extracted document text, powered by a bundled ripgrep.
- Live updates from filesystem events, resuming where Moria left off after a restart.
- Optional semantic search ("Meaning") and plain-language requests ("Ask") using Apple's on-device models, off by default.
- Mac app: search modes (Everything, Names, Contents, Regex, Ask), a filter bar with editable chips and kind facets, a home screen of recently changed files and collections, saved searches, sortable results that show why each file matched, a preview/info inspector with match navigation, a ⌘K action palette, and a glass quick-search panel on a global shortcut.
- Full menus and shortcuts, Open With, Move to Trash, Export Results (CSV), Services for text and Finder folders, `moria://` links, Dock and menu bar menus, Help window, pause/rescan/rebuild indexing, and settings for locations, contents, intelligence and the index.
- Power searching: a criteria builder (⇧⌘F) with name, extension, contents, kind, path, folder, size, date, hidden and cloud criteria that round-trips to query text; name operators (`name:foo*`, `name:*foo`, `name:=foo`, `name:/regex/`), `path:` and `-ext:`; a regex builder (⌥⌘R) with building blocks, common patterns, live testing and explanations; saved searches (including regex) that can be edited, renamed, duplicated and reordered; sorting by any column including Where, Extension and Created.
- `moria` command-line tool sharing the app's index: `index`, `watch`, `search` (`--regex`, `--semantic`, `--ask`, `--json`, `--show`), `stats`, `config`.
- Undo (⌘Z) for Move to Trash puts the files back where they were and back in the index.
- VoiceOver reads quick search and action palette rows as buttons, announces the row the arrow keys select, and opens or runs it on activation.
- Folders added to the sidebar with Choose Folder… are kept across windows and launches; Locations have a context menu (Show in Finder, Remove from Sidebar).
- Choose Folder… opens as a sheet on its window instead of blocking the whole app.
- Reduce Motion: the action palette fades in and match stepping jumps instead of scrolling. Increase Contrast: filter chips and match labels get a stronger fill and a solid outline.
- The Delete key removes the selected saved search, and ⌘Z brings a deleted saved search back.
- Edit › Next Match and Previous Match (⌘G / ⇧⌘G) step through the matching lines in the preview.
- Dropping a folder from Finder on a Moria window searches inside it.
- Find Similar (with Meaning on): `similar:<file>` lists the documents closest in meaning to a file, narrowed by any filters or words; in the File menu, the action palette and result context menus, and in the CLI.
- `moria mcp`: a Model Context Protocol server (stdio) with read-only `search`, `regex_search` and `index_status` tools for local AI agents.
- Finder tags: `tag:red,"Needs Review"` and `-tag:done` filters, a Tags criterion, an optional Tags column, tags in the preview info, and tag suggestions. Tags are read where contents are read and follow changes live; an existing index is rescanned once to pick them up.
- Greek and Russian stemming: a word finds its other forms in names, contents, exclusions and highlighted excerpts (“αποδείξεις” finds “απόδειξη”), without re-indexing.
- External drives and network volumes: an ejected location keeps its entries (shown as Offline, with a note in the sidebar and preview) instead of being deleted, files waiting to be read wait for the drive, and a returning drive is read again. The resume point is checked per location rather than only for the first.
- Photo, audio and document details: `taken:` (EXIF date taken), `duration:>10m` (audio and video length) and `author:` (PDF and Office authors), with criteria, optional Date Taken, Duration and Author columns, and rows in the preview info. Existing indexes read the details in the background.
- Photos are found by what they show: words like “beach”, “document” or “dog” match Vision’s high-precision labels for a photo (“In picture”, with the labels as the excerpt). On by default beside text recognition (Settings › Contents, `imageLabels`); existing photos are read once in the background.
- Duplicates: `duplicates:yes` lists identical files in groups (most space wasted first, “N copies” on each), narrowed by any filters or words; a Duplicates collection covers files over 1 MB outside Library. Files are compared by size, then the first 64 KB, then in full, and hashes are kept for the next search. Hard links count once; cloud-only files are never read.
- Shortcuts actions: Search in Moria (opens a search) and Find Files with Moria (returns matching files to the next action without showing Moria), both using the query syntax, with Spotlight phrases.
- Upgrading an existing index: the first launch applies four schema migrations (about 6 seconds on a 4-million-entry index, before the window appears), then rescans every location once to read Finder tags, then reads photo, audio and document details and photo labels in the background (on the order of an hour for tens of thousands of photos).
- A file that keeps changing while it waits to be read (an active log, or the index’s own files inside an indexed folder) is given up on after three tries instead of being read again forever; it is tried again when it next changes.
- Updates through Sparkle: Moria › Check for Updates…, automatic checks (asked at the second launch; Settings › General), and releases published on GitHub as notarized disk images.
- Stop Search (⌘., or Stop in the status bar and while searching) ends a running search, keeping the results it already found; typing a new search stops the old one at once, including slow filter-only, regex and duplicate searches that used to run to the end.
- `moria config --set` covers every setting, including the names-only folders (`contentExcludedPaths`, `contentExcludedNames`) and `extractHiddenContent`; list values are trimmed.
- Folders chosen with Choose Folder… (filter bar, sidebar, criteria builder) and files chosen for Similar To are matched by the path the filesystem reports, so a folder reached through a link (`~/Dropbox`, `/tmp`) finds its files like a dropped folder does.
- The criteria builder's match count uses the window's mode and filters (or the saved search's when editing), as Search does.
- `moria mcp` also speaks the 2026-07-28 protocol revision, which drops the `initialize` handshake: it answers `server/discover`, serves requests that name their protocol version in `_meta`, and refuses other versions with the ones it supports. Handshake clients (2025-11-25 and earlier) work as before.
- `moria search --regex` takes `--filters "ext:swift in:~/Code"` to narrow the files, as the app's filters and the MCP tool's `filters` do.
- Settings › Locations and Contents: the folder-name lists keep an edit when the field loses focus, not only on Return.
- Rescan Now resumes paused indexing, as Rebuild Index does; before, the scan waited behind the pause with no sign of it.
- Failures reading the index status, the home screen, a result's excerpt or the number of documents Meaning would cover are shown in the status bar instead of leaving blanks.
- A change to what is crawled saves the settings and forgets the FSEvents resume point in one transaction, so a crash between the two can no longer leave new rules with an old resume point.
- Regex results keep the chosen sort (Name, Size, …) as they arrive, as the column header says; before, rows came in the order they were found. New rows slide in below the ones shown, and the list goes back to the top only for a new search.
- The home screen's recent files and the sidebar counts load when the window opens, also while the sidebar is collapsed (they never loaded then); the counts run at once instead of one after another.
- The home screen keeps the thumbnails of recently changed files, so it comes back as it was instead of regenerating them on every visit; thumbnails fade in, and cards respond to the pointer smoothly.
- Motion: the results area cross-fades between the home screen, results and the empty states, and shows “Searching…” only once a search has run for a moment instead of flashing it on every keystroke; filter chips and kind facets grow in and out; result counts in the status bar, sidebar and home screen roll to new digits; the preview's current match slides; the quick search panel fades in and grows for its results. Everything stays still with Reduce Motion.
- When nothing matches while the index is still being built, the empty state says that the scan or the reading of contents is still under way.
- Regex search no longer fails with “The process's output exceeded the limit of 131072 bytes” when a pattern matches inside a minified bundle or any file with a very long line; the line shown is cut to 300 characters, as for document text. The app, the CLI and `moria mcp` were all affected.
- Spoken words in recordings: with “Transcribe speech in audio and video” on (Settings › Contents, `transcribeRecordings`; off by default), voice memos, meetings and videos are searchable by what is said. Transcripts are made on this Mac in the system language, one recording at a time after everything else is read, and recordings over three hours are skipped. Each matching line carries the time it was said at; selecting a recording shows a player, and clicking a line (or ⌘G) plays from there. Transcripts are kept like PDF text, so Regex and Meaning cover them.
- Answers from files: the Answer mode (⌘6, with Ask turned on in Settings › Intelligence) replies to a question such as “what does the lease say about pets?” from the text of your files. Moria finds the files that bear on the question, hands the on-device model a passage from each, and shows the answer as it is written with numbered sources; a citation or a source selects the file, previewed with its matching lines. The answer draws on those passages only and says when they don't settle the question. `moria search --answer "…"` does the same in the terminal (`--json` for the answer and sources). The passages are sized to the model on your Mac: more and longer ones with macOS 27's larger model.
- Ranking, as in Spotlight and launchers: a search that names an app (“saf”, “final cut”) lists the app first, from the Applications folders, in quick search and the main window; what you open or show in Finder for a search comes first the next time you type it (and higher for a search it begins), fading over weeks; and a word at the start of a later word in a file name (“budget” in “Q3 budget.xlsx”) ranks above a word inside one.
- New layout, as Finder and Mail do it: the search mode is a scope bar under the search field instead of a menu; filters are tokens in the field (a typed `ext:pdf` becomes one on Space, Delete removes the last one), chosen from the toolbar's Filter menu; the Criteria builder is a toolbar button; the row under the scope bar appears only for the Regex builder, what Ask understood, Clear Filters and the kind facets. In a narrow window the Filter and Criteria buttons stay while the help button goes to the overflow menu first (macOS 26.1 and later).

### Removed
- Automated test suite (`MoriaCoreTests` and `MoriaAppTests` targets).

