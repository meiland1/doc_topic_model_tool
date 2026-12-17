# Changelog

## 0.3.1
- **Find themes works in the installed app again.** 0.3.0's installer left out a data file that a newer version of the transformers library needs, so every analysis failed with "Cannot load dependency data, is `kernels` correctly installed?". Running from source wasn't affected. The release build now runs the installed app's self-test before publishing.

## 0.3.0 — plainer app for researchers

The redesign from `docs/FOUNDATION_PLAN.md`: plainer wording, a Quick guide, Read & code rebuilt around comments, simpler exports, and theme naming that says what went wrong.

**Projects from 0.2.x don't open in 0.3.0.** The database was rebuilt and the app refuses old projects and backups with a message rather than guessing at an upgrade. Export what you need (codebook and coded passages) from 0.2.x first. Projects from the earlier 0.3 test builds are upgraded when opened.

Tested on Windows. The macOS build is made by the release workflow but hasn't been tried on a Mac yet.

- **Bundled Ollama 0.40.16** (was 0.12.11). Newer Ollama releases ship Linux and some Mac downloads as `.tar.zst`, so `fetch_resources.py` tries each known file name and needs `zstandard` (now in the `build` extra). Leftover-process cleanup matches anything run from the app's engine folder, which covers the newer `llama-server` runners as well as the old `ollama runner`.
- **Analysis names use local time.** Automatic names like "Analysis 2026-11-21 11:19:15" were in UTC, so they didn't match the comment times beside them.
- Theme cards say "1 passage · 1 document" instead of "1 passages · 1 documents", and the empty import log on Documents & analysis stays hidden until there's something to show.

- **More options when finding themes** (both Find themes and, for keywords, Adjust themes): place leftover passages in their closest theme (off), keyword style (More varied, by default; or Plain counts / Based on meaning), play down words found in every theme (on), keywords per theme (10), how many passages stay unsorted (Fewer / Balanced / More), merge very similar themes automatically (off), and the random seed with "Try a different seed". Reset to recommended puts them all back. About this analysis lists every setting with the value used; runs from before this version say "not recorded" for the new ones.
- **Small collections work:** with about 30 passages or fewer, or "A theme needs at least 1 passage", themes are found by small-collection grouping, and every passage gets a theme. Three whole documents now give themes instead of an error. Two passages is the minimum.
- **Up to 100 themes:** a cap (in Number of themes) combines similar themes after discovery. The hidden 100-theme naming limit and its "Many topics to name" question are gone; naming more than 100 themes starts with a time estimate instead.
- **Exports, simpler:** File → Export has Codebook (CSV or JSON), Coded passages (CSV), Reading guide (Word) and Everything (Excel). The codebook CSV has one row per theme (Theme, Description, Keywords, Passages, Documents, Named by, Example 1–3, Comments); the coded passages CSV one row per passage per theme (Document, Page, Theme, Passage, Coded by, Comments). Tick File → Export → Include technical columns for IDs and character positions. Each CSV gets an "About this export" text file beside it with the settings and comments on documents and the project. The JSON codebook is unchanged apart from comment scopes.
- **Theme naming says what happened:** the status line reports how many themes were named, or why naming didn't work (Ollama's own reason, not just "500 Internal Server Error"). If the graphics card crashes loading the naming model, naming carries on using the processor. After two engine errors in a row the rest keep keyword names instead of failing slowly one by one.
- **Engine memory:** closing the app now ends the naming engine together with its model "runner" processes (on Windows they used to linger), and opening it ends leftovers from a session that didn't close normally (a crash or a stopped terminal), which could each hold 5–7 GB. Only processes from the app's own engine folder are touched. After naming, the model is unloaded straight away instead of being kept for 5 minutes. When the model doesn't fit in memory, naming stops with a plain "Not enough free memory to load …" message instead of trying every theme.
- `scripts/fetch_resources.py` shows download progress. UMAP is told to keep its 0.5 layout (`compatibility_layout=True` on umap-learn 0.6+), so seeds keep giving the same results and the warning is gone.

- **Read & code rebuilt:** one analysis bar (Showing, Adjust themes, Suggest new names, Reviewed %, and ⋯ for History, About this analysis, Rename and the naming model) replaces the rows of controls above the reader. The tree has colour dots, counts, two-line passage previews, search, Sort (most passages or A–Z), + New theme, and right-click Rename / Merge. « (or Ctrl+\\) folds it to a narrow strip that names the current theme. The reader toolbar keeps ◀ Passage n of N ▶ centred, with Highlight: Selected theme | All themes, Find and 💬 Comments on the right. A suggested passage shows Keep / Not this theme; your own coding shows Uncode. The Code as bar gains + New theme. Hide passage list, Show other themes faintly and the Search all documents button are gone (Search all documents is still in the Edit menu, Ctrl+Shift+F).
- **Comments replace memos:** comment on selected text, a theme, a document or the whole project, and pin a thread to keep it at the top. The panel shows This document, This theme or Whole project. Exports and the reading guide include every kind (codebook columns are now theme_comments / passage_comments / document_comments; project comments are in the JSON metadata, format version 3). No names are shown on comments.
- **Schema 4:** projects and backups from the earlier 0.3 builds are upgraded when opened; their memos become comments on the same passage, theme or document. The tree's folded state, the comments panel, its filter and the Highlight choice are saved with the rest of the reading position.

- **Getting around:** the project's name sits in a switcher at the top of every page (Recent projects, Open another, New, Start screen). Going to the start screen no longer closes the project: a "Back to project" card returns to where you were without reloading anything. File → Close project is the only thing that closes it. The Home button and the status line under it are gone.
- **Choosing documents:** Documents & analysis has a tick box on each document (Select all / Select none) and ▶ Find themes sits at the bottom, working on the ticked documents. Ticks are kept while documents are added or removed. Remove from project… also uses the ticks.
- **Quick guide:** the start screen's practice button is now a five-step Quick guide that ends with "Try it on sample interviews". Without a project open, only the first step (start a new project) is active.

- **Plainer wording everywhere (from the rename sheet):** tabs are now Documents & analysis, Themes, Read & code, Charts and Help. "Analyze" is ▶ Find themes; refinement is Adjust themes; Uncategorized is "Not in any theme"; Manual coding only is "My coding only (no analysis)"; buttons use sentence case; Ollama, tokens and BERTopic no longer appear on normal screens. `tests/test_wording.py` keeps the old labels from coming back.
- **File and Edit menus:** File has New, Open, Add documents, Back up, Restore a project, Daily safety copies, Export ▸ (codebook, coded passages, reading guide), Close project and Quit. Edit has Undo/Redo coding, Code selection (Ctrl+Q, as in NVivo; Control+Q on a Mac), Uncode selection, Comment on selection (Ctrl+M), theme actions and Find / Search all. The Create, Open and Import buttons left the Documents page; one Add documents… button stays.
- **One Restore a project dialog:** replaces Restore backup, Recover recent project and Recover from snapshot. Pick a daily safety copy (project and date on one screen) or a backup file.
- **Removed Restore removed documents:** adding the same file again already brings a removed document back with its coding and comments; the remove and import messages now say so.
- **Missing-model messages** say to run `scripts/fetch_resources.py` when running from source, instead of "reinstall the app".

- **Cleanup for 0.3 (no visible change apart from removed options):**
  - Removed Semantic passages and the Short / Standard / Long passage sizes. Passage choices are now Auto, Interview, Paragraphs and Whole document; Auto is the default.
  - Removed the unused segmentation-only runs (`storage/segmentation.py`) and the per-project copy of the embedding model. The model is only loaded from the app's resources folder.
  - The database schema is now version 3, created in one step. Projects and backups from the 0.2 test versions are refused with a plain message instead of being upgraded.
  - Split the two largest files: the Read & code tab is now `gui/read_code/` (one file per area), and the main window's methods are in `project_session.py`, `documents_page.py`, `local_setup.py`, `tasks.py` and `workers.py`. The keyword and naming controls used by both the Find themes and Adjust themes dialogs are in `gui/settings_form.py`; the passage preview is in `gui/passage_preview.py`.
  - GitHub now runs the tests on every pull request (`.github/workflows/tests.yml`).

- **Faster with large analyses:** tested on 44 documents / 18,000 passages / 300 themes. Opening Themes 4.0 s → 1.6 s, selecting a large theme or Uncategorized 1.6 s → 0.1 s, switching analysis 1.0 s → 0.4 s. Keyword lookups no longer copy the run's stored details once per passage, the review count uses a sorted lookup, and the Read & code trees build each branch when it's opened (and once per analysis switch instead of twice). Naming now says when it's loading the model into memory.

- **Developer docs:** `docs/ARCHITECTURE.md` covers layers, main flows, threading and the database; non-obvious functions now note what they expect and leave behind (`Pre:` / `Post:`).

- **Default naming model llama3.1:8b, split model packs:** packs larger than 1.9 GiB are written as `name.tmtpack.001`, `.002`… so they fit GitHub Releases; the app, `--install-model-pack` and the Windows installer read the parts in place without joining them. Missing or damaged parts and low disk space give clear messages before or during install. `llama3.1:8b` is preselected for naming when installed, the naming read timeout rises to 180 s for CPU-only machines, and the installer's memory warning now starts below 12 GB.
- **Packaging checks:** the PyInstaller spec reads its version from `pyproject.toml`, fails when the embedding model or engine is missing, and bundles the stylesheet from the source tree. `fetch_resources.py --engine-gpu` (default `standard`) drops Ollama's CUDA 12 libraries so the Windows installer stays under 2 GiB; the release job refuses files of 2 GiB or more. The Intel Mac build is dropped (PyTorch no longer ships Intel Mac wheels), and the CI test job installs the analysis dependencies it needs.

- **macOS worker stacks:** application-owned Qt workers use a 16 MiB default stack on macOS, incorporating the reported M3 bus-error workaround without globally patching Qt. Native Mac and packaged-build acceptance testing remains required.
- **Local release handoff:** source-only export script and repository transfer/ offline packaging plan in `docs/LOCAL_RELEASE_HANDOFF.md`.

- **Semantic passage scale:** new 128-token minimum target suppresses short similarity splits and merges short final tails when they fit. Preview exposes the target, suppressed splits, and a large-passage-count warning. Saved analyses are unchanged; new runs record `semantic-adjacent-min-v2`.
- **Large naming runs and cancellation:** automatic naming skips runs above 50 topics; explicitly requesting names for a large analysis asks first. Naming reads only bounded excerpts, saving reuses source text per document, and database loops check cancellation. Cancellation during writes rolls back; busy-database errors give recovery guidance without deleting files.

- **Keyboard and larger text:** the start screen scrolls and reflows, setup forms wrap long rows, preview navigation avoids clipping, and passage previews inherit the application font size. Tab moves out of topic/ignored-word editors, and checkbox focus is visibly outlined.
- **Resume reading and simpler setup:** closing or switching projects remembers the workspace document, text selection, analysis, theme, view options, scroll, and tab. Invalid or unavailable saved targets fall back safely. The start screen separates topic readiness from optional naming and collapses technical controls under Advanced local setup.
- **Project guide and practice:** a start-screen practice action creates a separate project with three fictional interviews and a model-free coding exercise. A scrollable Project guide links to importing, checking text, optional topics, manual coding/comments, and exports. Starting fresh keeps earlier practice copies and research projects intact.
- **Read while naming:** completed analyses appear before optional local naming finishes. Naming updates labels in place without changing the selected passage or draft editors. Late updates are checked against the active project, worker, and analysis; researcher edits are protected again inside the final write transaction.
- **Embedding responsiveness:** honor configured batch sizes, retry recognized memory failures with progressively smaller batches/chunks, and show working stage counters. Unrelated errors still fail immediately. Saved analysis diagnostics include stage timings and cache reuse counts.
- **Semantic passages (experimental):** optional local sentence-similarity boundaries, adjustable sensitivity, token-limit enforcement, and cached sentence vectors. Preview and history record the choice. Auto remains the recommended default; semantic splitting is not a claim of better themes.
- **Interview passages:** new transcript-aware option preserves speaker boundaries, joins adjacent turns from the same speaker where they fit, and splits long answers within the token limit. Ambiguous layouts fall back visibly to Auto with all turns retained. Existing saved analyses and other splitting modes are unchanged.

- **Token-safe passages:** new Auto option respects the local embedding model's actual token limit after transcript cleanup and interviewer exclusion. Preview shows token sizes and forced splits. Existing passage options keep their boundaries but require explicit permission for oversized model inputs. Saved analyses/coding are preserved, and new splitting metadata is recorded in history.

- **Automatic recovery:** daily verified snapshots during idle time, retaining the latest seven successful copies. Status and location are visible; scheduling can be disabled per project location. Create an extra snapshot or recover a recent project from the UI, including when its original folder cannot be opened. Snapshot failures do not prevent normal saving.

- **Project backup and restore:** create verified `.tmtbackup` archives from the Project menu and restore into a new folder from the start screen or menu. Existing projects and backups are never overwritten.
- **Comment drafts:** save pending text before backing up, switching documents/projects, or closing. Failed draft writes remain visible and keep the text available for retry.
- **Setup preview stability:** closing Analysis Setup waits for background checks to stop before its dialog can be deleted, fixing the interrupted setup-preview test run.

- **More efficient project search:** load document text only for full-text search candidates within the document filter, stop reading at the result limit, and retrieve theme offsets without building navigation previews.
- **More predictable search:** Enter applies the latest query before opening a passage; immediate searches cancel pending duplicate searches. Comments respect theme filters, display theme tags, and stay grouped with their source document. Searches exceeding 500 matches explain how to narrow the results.

- **One way to rename themes.** Read & code had both "Adjust themes…" and "Suggest new names", and both opened the same dialog (Suggest new theme names is its first choice). The second button is gone.

## 0.2.1 — fixes from testing on 44 interviews

- **Interviewer turns:** speaker labels are now detected generically (any label used at least twice per file: `Interviewer1:`, `P3:`, names, `[00:01:02] R1:`, Otter/Zoom "Speaker 1  00:00:03" lines). Analysis Setup lists every label found across the selected files, with interviewer-like labels pre-ticked; tick or untick to choose. Previously `Interviewer1:` (no space before the number) was not recognized, so only files using `Interviewer:` were filtered.
- **Faster embedding:** passages are embedded in chunks of 1,024 with batches of 64 instead of one call per 16 texts, letting sentence-transformers sort by length. Uses an NVIDIA GPU automatically when the installed PyTorch supports CUDA (installers still ship CPU PyTorch). Cached embeddings are reused, so re-running is much faster.
- **Workspace lag:** the theme list is cached between clicks instead of being recomputed up to 37 times, passage theme labels come from memory, and plain-text documents skip a slow character-mapping loop. On a 44-document / 9,000-passage test project, clicks went from 0.2–0.5 s to 0.01–0.07 s.
- **Clearer highlights:** the current passage is deep navy with white text (no theme uses that colour); other themes are faint when a theme is selected; an **Other themes** toggle hides them. The "Code as" toolbar only appears for text you select, not when the app jumps to a passage.
- **Comments:** edit or delete any comment or reply; edited comments are marked.
- **Visualizations:** built views are saved in the project (`models/views/`) and reopen instantly, including after restarting; they are no longer cleared when you switch tabs. Saved views are marked out of date when coding changes. The limit rises from 5,000 to 30,000 coded passages; maps over 6,000 points show an evenly spaced sample (heatmap and hierarchy use everything).
- Python 3.12.0 is now allowed.

## 0.2.0 — UX redesign (follows the implementation plan)

### Phase 0 — Offline installers
- Theme-finding model is bundled with the app and shared by all projects (`analysis/encoder.py`, `runtime/paths.py`); it loads once per session. Old projects' `models/weights` still work as a fallback.
- Removed the per-project **Download model** step.
- The app runs its own private local AI engine (Ollama) on a loopback-only port with its own model folder, started and stopped automatically (`runtime/engine.py`). Falls back to an existing Ollama for source checkouts.
- Offline guard: Hugging Face and telemetry network access are switched off at startup (`runtime/offline.py`).
- Theme-naming **model packs** (`.tmtpack`) install fully offline (`runtime/model_pack.py`, `scripts/build_model_pack.py`).
- Packaging: PyInstaller spec, Inno Setup installer (per-user, RAM check, installs a model pack found beside it, self-test), ad-hoc-signed macOS disk image, GitHub Actions release workflow with checksums. See `docs/BUILDING.md` and `docs/FIRST_OPEN.md`.
- `--self-test` and `--install-model-pack` command-line options for the installer.

### Phase 1 — Start screen and foundations
- Start screen with recent projects and a **Local setup** panel (Check & repair, Add naming model…). Offline badge in the header.
- One `busy` flag replaces 16 repeated worker checks; theme counts use one database connection; no database query on each document selection.

### Phases 2–3 — Projects, import, Analysis Setup
- **New project** wizard: name first, folder created for you, drag-and-drop files or folders, per-file import status; scanned-PDF detection.
- Passage preview moved from the Documents tab into **Analysis Setup**: passage-size buttons, live counts, document preview with passage boundaries.
- **Leave out interviewer turns** (`analysis/speakers.py`): detected speaker labels; interviewer text is excluded from model input only. Respected by refinement and fit strength.

### Phase 5 — Reader
- Theme-coloured highlights with scrollbar markers; selected theme shown in its own colour.
- Floating selection toolbar (code as a theme, keys 1–9, comment); undo/redo for coding.
- **Ctrl+F** find bar with case and "coded passages only" filters.
- Margin **comments** anchored to text: replies, resolve/reopen, key-quote flag, autosaved drafts (`storage/comments.py`).
- Schema version 2 migration with an automatic backup; passage notes are copied into comments.

### Phases 4 and 6 — Targeted reading and search
- **Overview** tab: theme cards, documents × themes heatmap, coverage bar, "Unusual / ungrouped passages".
- Fit strength (core / borderline) from cached embeddings (`analysis/fit.py`); **Guided reading** dialog with relevance marks and a split-the-theme hint.
- **Reading guide** export to Word (`export/reading_guide.py`).
- **Search all documents** (Ctrl+Shift+F) using SQLite FTS5 with exact offsets, theme tags, and comment search (`storage/search.py`).

### Not done yet / known limits
- Installers have not been built or run on real Windows/macOS machines yet; run the release workflow and test on clean machines with Wi-Fi off. Confirm the pinned Ollama version's asset names.
- The optional multi-seed **stability check** is not implemented.
- Margin comments follow the text as you scroll, but are not pixel-aligned beside each passage.
- Where codings overlap, the later theme's colour shows on top (no striping).
- The workspace still keeps its hidden legacy buttons behind the menus (existing tests depend on them).
- The naming-model dropdown is still under Analysis Setup → Advanced rather than a Settings screen.
- The project has no `LICENSE` file yet; add one before publishing.
