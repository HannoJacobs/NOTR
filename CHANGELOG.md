# Changelog

## 1.8

- Remove the hover label from the NOTR menu bar icon. NOTR used the same kind of AppKit tooltip as LIMTR and SOURCR, where the app label could linger on the desktop after the panel was closed.
- Keep NOTR identifiable with an explicit accessibility label on the status button. The icon’s name is available to assistive technology without asking macOS to display it on mouse hover.
- The note icon remains a normal menu bar control. One click opens the quick note panel, and another click follows the controller’s existing close behavior.
- The change is in status item setup. The app leaves the button’s native tooltip unset at launch, so there is no NOTR hover bubble from that button to dismiss in a later interaction.
- Opening and closing the notes panel keeps the established AppKit behavior, including its existing handling of pinning and detachment. No new timer or mouse monitor is involved in the change.
- The editor and saved notes use the same storage and appearance as before. This release reaches the status icon only and requires no migration of existing notes or settings.
- Help attached to controls in the notes panel remains available. Removing the status button’s tooltip affects hovering over the global macOS menu bar icon.
- Both bundle version fields advance to 1.8. The release uses the existing DMG builder and installer, with launch verification from /Applications/NOTR.app and a GitHub asset for this version.

## 1.7

- Fixed a redraw issue that could briefly blank the final line of a note when inserting or deleting text higher up. The line could return as the editor settled, even though its text remained in the note.
- The editor previously reassigned its font and foreground color on each SwiftUI update. AppKit treated those assignments as edits to the entire document, including updates where the note text and appearance were identical.
- The AppKit editor now sets its monospaced font, system label color and caret color during creation. Ordinary typing and save-status updates leave those attributes alone, so unchanged text can keep its existing layout.
- Wrapping is configured when an editor opens and when the preference changes. Turning it back on fits the text to the visible pane immediately. The text container then tracks the editor width as the panel resizes, and unwrapped mode still supports horizontal scrolling.
- Each AppKit text change now goes through the note binding once. The existing draft and autosave behavior uses that binding to keep the model and disk in sync.
- The native editor still accepts model text when opening or reloading a note. It retains the existing selection and deferred-focus handling.
- Added a SwiftUI hosting regression that updates an existing editor with identical text and a new focus token. The previous code reported two full-document AppKit attribute edits. The updated editor retains the text and reports zero attribute edits.
- Version and build advance to 1.7. The corresponding NOTR.dmg contains the signed Release app and uses the existing install workflow.

## 1.6

- Fixed a sticky menu-bar panel that could remain visible after clicking outside, even with the panel pin turned off and the note list showing. The window could be visible while the controller considered it hidden and had already removed its dismissal handlers.
- Deferred note-editor focus previously activated NOTR and called `makeKeyAndOrderFront`. If a dismissal happened before that queued work ran, focus could present the retained window again without going through the panel controller's normal show path.
- Editor focus now only makes the text view first responder when its window is already visible, key, and in the active application. A focus request cannot show a hidden panel, reactivate the application, or take the keyboard away from a native file dialog.
- Queued focus also checks that its token is still current and that the editor still belongs to the intended window. Superseded requests and callbacks for removed editors are ignored; the deferred focus needed when opening a note remains available.
- The panel controller installs its dismissal handlers before activating and presenting the window. If AppKit makes the retained panel key outside that normal path, the controller recovers its presentation state and restores the handlers, with a diagnostic log entry.
- Reopening NOTR from Finder, Spotlight, or `open` now explicitly uses the panel controller's show path. AppKit cannot silently reopen the retained panel with its normal window-reopen behavior and bypass the dismissal lifecycle.
- Explicit hide and the menu-bar toggle also consult the real window visibility. A mismatch in internal presentation state can no longer make the hide action ignore a visible panel. Show logs now include both panel-pin and detached state for diagnosis.
- Kept the existing dismissal rules: app deactivation and clicks on other menu-bar items close an anchored, unpinned panel; pinned and detached panels remain open. Character Viewer interaction continues to use the existing nonactivating-panel exception.
- Added focused AppKit regression tests for hidden-window focus and a dismissal racing queued focus. These exercise actual window visibility after the deferred callback runs. Foreground keyboard focus and native-dialog interaction require the running app because the command-line XCTest host does not activate as a normal application.
- Version and build advance to 1.6. The release uses the existing signed archive, DMG packaging, GitHub release, and installation workflow, with fresh launch-log evidence required from `/Applications/NOTR.app` and live dismissal checks on the installed build.


## 1.5

- NOTR now keeps its release archive and signed app in `build-release.noindex`. The app remains available to the normal installer while the build folder is excluded from Spotlight, preventing build products from appearing beside the installed app as extra launch choices.
- Packaging and installation continue to share `release-common.sh` as the source of their paths. Both scripts now resolve the retained signed app from the excluded directory, so an installer cannot silently pick up a previous bundle from the old build location.
- DMG staging is also inside the excluded build directory while packaging is running. The final disk-image file keeps its existing name and repository-root location, and its app name, Applications shortcut and normal drag-to-install contents retain their contracts.
- The packaging script installs an exit cleanup for `dmg-staging`. That temporary folder and its second app copy are removed on a successful package or on a failed build, signature verification, staging copy or disk-image creation; the signed app needed for installation is retained.
- Cleanup captures the original failure status before attempting removal, so callers still receive the actual build or packaging failure. A removal failure after otherwise successful packaging is reported and returns a nonzero status rather than claiming all cleanup completed.
- The generated build path is explicitly ignored by Git. Retained archives, signed app bundles and intermediate products stay outside source control, without broad changes to macOS Spotlight preferences, indexing state, application settings or user data locations.
- The development runner now builds its deliberate debug app in `build-dev.noindex` and opens that exact path. Development use remains available while its bundle no longer becomes another Spotlight result for NOTR, and release installation continues to target `/Applications/NOTR.app`.
- App version and build advance together to 1.5 to identify this release. Installation still uses the existing signature checks and requires a fresh launch log with the expected version, build and `/Applications/NOTR.app` bundle path; the app UI and its saved preferences are unchanged.

## 1.4

- Fixed an empty "NOTR Settings" window appearing on screen. NOTR was started through the SwiftUI `App` lifecycle, which requires at least one scene, and the only scene it declared was an empty `Settings { EmptyView() }` placeholder kept just to satisfy that requirement. Whenever macOS reopened the running app (launching it again from Finder, Spotlight, `open -a`, or a login item firing while it was already running), SwiftUI presented that placeholder as a large blank, titled window behind the menu-bar panel.
- Root cause: the placeholder scene was never meant to be shown, but SwiftUI treats it as the app's one real window. Nothing in NOTR ever opened it on purpose; the reopen path alone was enough.
- NOTR now starts from a plain AppKit `main.swift` (`NSApplication.shared.run()` with the existing `NOTRAppDelegate`) and declares no SwiftUI scene at all, so there is no window that can surface. `NOTRApp.swift` is deleted. The status item, the panel, and every SwiftUI view inside the panel are unchanged; the in-panel Settings view is a normal SwiftUI view and keeps working.
- Kept keyboard shortcuts working: the SwiftUI lifecycle used to install a hidden main menu, and key equivalents such as ⌘C, ⌘V, ⌘X, ⌘Z, ⇧⌘Z, ⌘A and ⌘Q are dispatched through that menu. `main.swift` now installs an equivalent hidden menu (app menu with Quit, plus an Edit menu with Undo, Redo, Cut, Copy, Paste and Select All), so text editing and copying behave exactly as before.
- NOTR is the sibling where this matters most because notes are typed into the panel: without the hidden Edit menu, copy, paste, cut, undo and select-all in the note editor would have silently stopped working.
- `install-release.sh` no longer requires ripgrep (`rg`), which is not installed on this Mac and made the installer stop before installing anything. The launch-log verification now uses the built-in `grep -E` with the same pattern, so the required evidence line (`applicationDidFinishLaunching ... version=X build=Y bundlePath=/Applications/NOTR.app`) is still enforced.
- The same fix (plain AppKit entry point, hidden Edit menu, grep instead of rg) was made in the menu-bar app template these apps come from, and in the new sibling app LIMTR, so the bug does not come back in future apps.
- Verified locally: the build passes, the installed app launches from `/Applications/NOTR.app`, and reopening the already-running app no longer produces any window other than the menu-bar panel.
- Packaging / full-send: bump CFBundle version from `1.3` to `1.4`, ship `NOTR.dmg` on GitHub release `v1.4`, and reinstall `/Applications/NOTR.app` with launch-log proof for version/build `1.4`.

## 1.3

- Fixed the note body appearing narrower than its window during resize. The header previously had enough intrinsic width to enlarge the fitted AppKit panel, while the editor kept a separate note width. The header and editor now use one live width during the drag.
- The note header is a horizontal scroll viewport sized to that same width. A narrow note can show its back button and title first, then scroll across to list membership, drag, pin, detach, and reload or save controls without forcing the window wider.
- Kept the existing wide-header arrangement: when there is room, the title stays at the left and actions sit at the right. The scrolling behavior only becomes relevant when the controls need more space than the note provides.
- Lowered the practical note-width floor from 280 points to 110 points, enough for roughly two short words in the monospaced editor. The note-body height floor is 48 points so one editable line and the resize corner remain reachable.
- Removed the fixed 900-point maximum from the resize gesture and saved note dimensions. Notes can grow with the user’s drag instead of stopping at a preset width or height.
- Removed the separate 300–1000-point width and 160–1000-point height clamps in the panel controller. Those clamps could silently make the outer window larger or smaller than the note view even after the drag size was correct.
- Preserved per-note size persistence and the existing editor, autosave, pin, detach, and reload actions. The note size is still saved when the resize drag ends; the new size limits apply consistently to the gesture and saved state.
- Verified the debug app with a disposable note: at 110 points, two short words fit and the trailing header actions were reachable by horizontal scrolling; dragging the corner from narrow to wide resized the panel and text area together. A 650-point note kept its controls aligned at the right.
- Packaging / full-send: bump CFBundle version and build to `1.3`, publish the matching `NOTR.dmg` on GitHub release `v1.3`, and install and launch `/Applications/NOTR.app` with log proof for version/build `1.3`.

## 1.2

- Fixed a detached panel getting stranded when the monitor it was parked on is unplugged. NOTR never reacted to a display disconnecting, so an open detached window stayed at coordinates on a display that no longer existed — and because a detached panel never auto-dismisses, the only way back was an unobvious double click on the menu-bar icon (hide, then show).
- Even that recovery was unreliable: when the saved top-left was on no display, placement fell back to `anchorScreen`, the cached screen of the last status-item click. If that click had been on the external monitor's menu bar, the fallback was the very display that had just been unplugged.
- The stranded coordinates were also never corrected, so they stayed in `UserDefaults` and every later show had to rescue them again.
- New `resolveDetachedTopLeft` is the single placement rule for detached mode: it considers only the displays connected right now, picks the one under the window's top-left, otherwise the nearest remaining one (so with three monitors the panel lands next to the unplugged one), and clamps so at least the panel's 300×160 minimum footprint is visible.
- The correction is size-independent on purpose, so it can be persisted without a long note permanently shifting the window up; the existing content-size clamp still keeps the full window on screen for each show and resize. Any correction is saved and logged with before/after coordinates.
- NOTR now observes `NSApplication.didChangeScreenParametersNotification`: plugging, unplugging or rearranging displays drops the cached click screen and re-places an open panel immediately — detached panels are rescued, anchored panels re-read the status item's current display.
- Verified live: with a saved detached top-left of `(1047, 2500)` on a laptop whose visible frame tops out around 949pt, the fixed build logged the rescue, showed the panel at `(1047, 947)` on the built-in display and persisted the corrected position.
- No change to anchored placement, pinning, drag-to-detach, or the dismiss rules for non-detached panels.
- Packaging / full-send: bump CFBundle version to `1.2`, ship `NOTR.dmg` on GitHub release `v1.2`, and reinstall `/Applications/NOTR.app` with launch-log proof for version/build `1.2`.

## 1.1

- Moved the pin-list toolbar from the bottom of the panel to the top, so the drag grip, detach, settings, new-note and Quit controls sit above the list of notes instead of below it.
- The bar now reads in the same place as the note view's own header, so the controls do not jump from top to bottom as you move between the pin list and an open note.
- Putting the drag grip at the top also matches where a window's title bar lives, which makes the drag-to-detach gesture added in `1.0` easier to find.
- Renamed the view from `footer` to `toolbar`; a property called `footer` rendering at the top of the panel is exactly the kind of stale name that misleads the next reader.
- The divider moved with it: the bar is separated from the list below rather than from the list above, so the panel still reads as one grouped surface.
- No behaviour change to any of the controls themselves — same buttons, same order, same actions, same hover and press feedback.
- The empty-state case moves with it too: with no pinned notes the toolbar sits above the placeholder rather than under it.
- Note-view chrome is untouched; that header was already at the top and keeps its back button, title and per-note actions exactly as before.
- Packaging / full-send: bump CFBundle version to `1.1`, ship `NOTR.dmg` on GitHub release `v1.1`, and reinstall `/Applications/NOTR.app` with launch-log proof for version/build `1.1`.

## 1.0

- New third window mode: **drag the panel off the menu bar to detach it.** A grip sits beside the pin button in both the note header and the pin-list footer; drag it to move the window, drag more than 8pt while anchored to tear it off, or double-click to toggle. A detached panel floats above every other app, never auto-dismisses, and remembers its position across hide/show and across launches.
- Detaching suppresses **both** of NOTR's auto-dismiss paths, not just one. The panel closes on app deactivation *and* on a click in the menu-bar strip (the pair that keeps the emoji viewer working while still closing when another menu-bar item opens); a detached window has to ignore both or it would vanish the moment you clicked back into the app you are taking notes about.
- Position is anchored by the window's **top-left** while detached, not its origin. NOTR resizes itself to its content, so anchoring the origin would shove the window up the screen every time a note got longer; anchoring the top-left means it grows downward from where you parked it.
- `windowDidResize` and the content-size callback now route through one detach-aware `positionPanel()` instead of calling `pinToAnchor()` directly. Both previously re-anchored unconditionally, which would have yanked a detached window back under the menu-bar icon on every keystroke that changed the content height.
- The drag grip declares a definite `intrinsicContentSize` in both axes. This matters more here than in a fixed-width panel: NOTR sizes its window from `hostingController.view.fittingSize`, so an `NSViewRepresentable` with no intrinsic size does not merely stretch — it inflates the whole panel to the 1000pt clamp ceiling.
- The pin button hides while detached rather than sitting there inert, and window level is now decided in one place (`applyWindowLevel`) so pinned and detached cannot disagree about whether the panel floats.
- Dragging is implemented as an AppKit mouse-tracking view rather than a SwiftUI `DragGesture`, so the window follows the cursor 1:1 in screen coordinates with no gesture-recognizer latency and no flipped-coordinate conversion. Drag clamping keeps at least 80pt of the window reachable on the screen under the cursor, including across displays.
- Anchored behaviour is untouched: the panel still opens centred under the status item, still clamps to the clicked screen, and pin still works exactly as before for anyone who does not want a floating window.
- Packaging / full-send: bump CFBundle version to `1.0`, ship `NOTR.dmg` on GitHub release `v1.0`, and reinstall `/Applications/NOTR.app` with launch-log proof for version/build `1.0`.

## 0.9

- Focus the note editor automatically when opening **New Note** or selecting a pinned note, so the caret is ready to type without an extra click into the text area.
- Drive focus through an `editorFocusToken` that `PlainTextEditor` observes: on token change it activates the app, keys the panel, and makes the `NSTextView` first responder (with a short deferred retry so the view is in the window hierarchy after SwiftUI swaps to the draft).
- Re-focus when choosing New Note while already on an empty untitled draft, so a second New Note click still lands the caret for typing.
- Keep the header **Save** icon on untitled drafts from `0.8` (`square.and.arrow.down`): enabled once there is content, opens the name/location Save dialog without leaving the note via Back.
- Log `editor focused` with a short token prefix so session diagnostics can confirm autofocus fired after New Note / open.
- Update README to note that New Note is caret-ready immediately.
- Bump the shipped build to `0.9` and publish it as the live GitHub release asset through the same ad-hoc DMG packaging and install-verification pipeline used for prior releases.
- Leave Back / dismiss / Pin to NOTR save prompts unchanged; Save icon remains the in-note path for naming a draft after writing.

## 0.8

- Add an explicit header **Save** control (`square.and.arrow.down`) on untitled drafts so you can name and write the note without leaving the editor via Back.
- The Save icon is enabled only after the draft has meaningful content; empty drafts keep it disabled with help text explaining you need to write first.
- Clicking Save runs the same Save dialog as Back / dismiss (suggested filename from the first line, Cancel keeps the draft open) but leaves you in the note afterward so you can keep editing or pin.
- On untitled drafts the Save icon replaces the Reload control (reload remains for file-backed notes); path bar “Unsaved” / “Not saved yet” behavior is unchanged.
- Wire Save through a public `saveUntitledDraft()` path on app state so Pin-to-NOTR and Back continue to share the same finalize/write/watcher pipeline.
- Update README to document the in-note Save affordance alongside Back and Pin to NOTR as ways to name a draft.
- Bump the shipped build to `0.8` and publish it as the live GitHub release asset through the same ad-hoc DMG packaging and install-verification pipeline used for prior releases.
- Keep write-first New Note behavior from `0.7`: no filename prompt until there is content, whether Save is triggered from the new icon or from leaving/pinning.

## 0.7

- Change **New Note** so it no longer blocks on a Save dialog before you can write: choosing New Note opens an untitled in-memory draft immediately.
- Drafts use an empty path (`Untitled` / “Not saved yet”) and stay out of the pin list and off disk until you name them; typing does not autosave to a temporary file.
- The Save dialog appears only after the draft has meaningful content — when you press Back, dismiss the panel, or choose **Pin to NOTR**. Empty drafts discard with no prompt.
- Suggested filename is derived from the first non-empty line of the draft (sanitized, `.md` by default) so naming happens after the note has substance.
- Cancel on the Save dialog keeps the untitled draft open so you can keep editing; successful save writes the UTF-8 file, starts the normal watcher/autosave path, and optionally pins when save was triggered from **Pin to NOTR**.
- Pin is disabled on empty drafts (with help text explaining you need content first); after content exists, Pin runs save-then-pin in one flow.
- Path bar shows “Unsaved” for drafts with content instead of the normal “Saving…” slot; reload is a no-op on untitled drafts.
- Document the write-first / name-later New Note behavior in README and empty-state copy, and record that full send is the default shipping posture in `AGENTS.md`.
- Bump the shipped build to `0.7` and publish it as the live GitHub release asset through the same ad-hoc DMG packaging and install-verification pipeline used for prior releases.

## 0.6

- Add a true **create new note** path so NOTR is no longer limited to pinning files that already exist elsewhere on disk.
- The footer `+` control is now a menu with **New Note…** and **Pin Existing…**; Pin Existing keeps the previous multi-select open-panel flow for text-ish files.
- **New Note…** presents an `NSSavePanel` (same accessory→regular activation dance as the open panel) so you choose folder and filename each time; default name is `Untitled.md`, with markdown and plain-text types allowed.
- Creating a note writes a fresh UTF-8 file at the chosen path, opens it in the plain-text editor immediately, and starts the existing file watcher / autosave pipeline against that real file.
- New notes start **unpinned**: they are not added to the quick-view list until you explicitly opt in, so a throwaway scratch file can stay on disk without cluttering NOTR.
- While any note is open, the header shows a labeled **Pin to NOTR** / **In NOTR** control for list membership. This is separate from the existing pin-glyph control, which still means “keep the panel open while working in other apps.”
- Toggling list membership on appends the open note (including its current size) into `pinnedNotes` and persists it; toggling off removes it from the list but keeps the editor open and never deletes the file.
- Viewer state is driven by `openNote`, which may or may not be in `pinnedNotes`, so unpinned drafts and pinned notes share one editor path. Going Back leaves an unpinned file on disk only; missing files still prune from the list and clear a deleted open note.
- Empty-state and README copy now mention creating a new note as well as pinning existing files.
- Bump the shipped build to `0.6` and publish it as the live GitHub release asset through the same ad-hoc DMG packaging and install-verification pipeline used for prior releases.

## 0.5

- Fix multi-monitor panel placement so clicking the menu-bar icon on one display no longer opens NOTR on a different display (especially common with vertically stacked screens).
- Root cause: `pinToAnchor` clamped the panel origin against `panel.screen ?? NSScreen.main`. After a prior show — or while the panel still sat at its initial `(0,0)` frame — that screen was often the primary/previous display, so edge clamping shoved the window onto the wrong monitor.
- Resolve the anchor screen from the click itself: prefer the `NSScreen` that contains the mouse location, then the screen that intersects the status-item button frame, and never reuse a stale `panel.screen` for clamping.
- When the status-item button window still reports the primary display's frame after a click on a secondary menu bar (a known multi-monitor AppKit quirk), rebuild the anchor from the click screen's menu-bar bottom and the mouse X so the panel stays under the icon the user actually clicked.
- Horizontal drift ("way left" / "way right" on the correct screen) came from the same wrong-screen clamp: forcing X into another display's `visibleFrame` pushed the panel to that display's edge instead of centering under the icon.
- Keep edge clamping, but only against the resolved click/status-item screen's `visibleFrame`, and keep the panel tucked under that screen's menu bar when height allows.
- Add diagnostic logging for the chosen anchor point, screen frame, and the wrong-screen fallback path so multi-monitor placement regressions are visible in the Application Support session log.
- Bump the shipped build to `0.5` and publish it as the live GitHub release asset through the same ad-hoc DMG packaging and install-verification pipeline used for prior releases.

## 0.4

- Add a pin / keep-on-top toggle so NOTR can stay hovering while you work in another app — useful when reading a note and typing or browsing "behind" it without the panel auto-closing.
- The pin control lives in the note header (next to reload) and in the pin-list footer, so it is available both while viewing a note and from the list overview; it is an overall app setting, not per-note.
- When pinned, the panel skips both auto-dismiss paths (app-deactivation and menu-bar-strip clicks), drops to a floating window level so it stays above document windows, and remains visible after you click into Finder, an editor, a browser, or another app.
- When unpinned, normal menu-bar dismissal returns immediately (hybrid resign-active + menu-bar-strip monitor from `0.3`); if you unpin after already switching away, the panel hides right away instead of lingering.
- Explicit close still works while pinned: clicking the menu-bar status item toggles the panel closed. Pin state is persisted in UserDefaults and survives hide/show and relaunches until you unpin.
- Active pin state is visually obvious — filled `pin.fill` glyph plus an accent-tinted button background — matching the existing press/feedback rule for every clickable control.
- Keep the emoji/Character Viewer behavior from `0.2`/`0.3` intact: pinning only disables auto-dismiss; it does not reintroduce a blanket outside-click monitor that would swallow emoji clicks.
- Add diagnostic logging for pin on/off and for "staying open (pinned)" on resign-active so sticky-mode regressions are easy to trace from the Application Support session log.
- Bump the shipped build to `0.4` and publish it as the live GitHub release asset through the same ad-hoc DMG packaging and install-verification pipeline used for prior releases.

## 0.3

- Fix the bug where clicking a different menu-bar icon while the NOTR panel was open left NOTR lingering on top, so the other item's menu opened underneath it instead of NOTR closing first.
- Root cause: after `0.2` moved dismissal onto `NSApplication.didResignActiveNotification` (to keep the emoji picker working), clicking another menu-bar item never deactivates NOTR — the other item just opens a transient tracking menu — so no dismiss ever fired for that interaction.
- Add a global mouse-down monitor that closes NOTR when a click lands in the menu-bar strip, so clicking any other menu-bar icon now dismisses NOTR immediately and the other menu opens cleanly on top, matching SOURCR's open/close feel.
- Deliberately scope the monitor to menu-bar-strip clicks only, so the macOS Emoji & Symbols (Character Viewer) picker — a non-activating panel that floats below the menu bar — is never treated as a dismiss trigger; the `0.2` emoji-insert fix stays intact.
- Keep the `NSApplication.didResignActiveNotification` observer for genuine app switches (Finder, editor, browser), so switching to another application still dismisses the panel exactly as before.
- Ignore clicks on NOTR's own status item inside the monitor so the icon still toggles the panel open and closed instead of double-dismissing, and ignore in-panel clicks so editing and reordering are unaffected.
- Compute the menu-bar strip from the clicked screen's `frame`/`visibleFrame` inset (falling back to `NSStatusBar.system.thickness`) so the detection works across multiple displays and notch/no-notch layouts.
- Add diagnostic logging (`menu-bar click outside NOTR; dismissing panel`) for the new dismissal path so future dismiss regressions remain traceable from the session log under Application Support.
- Bump the shipped build to `0.3` and publish it as the live GitHub release asset through the same ad-hoc DMG packaging and install-verification pipeline used for `0.1` and `0.2`.

## 0.2

- Fix the bug where clicking an emoji in the macOS Emoji & Symbols (Character Viewer) picker while editing a note would instantly dismiss the NOTR panel, discarding the interaction before the glyph could be inserted.
- Root cause: the panel dismissed itself on a global mouse-down monitor, so any click outside the panel bounds — including clicks landing on the system emoji picker window — was treated as a click-away and closed the panel.
- Replace the global/local mouse-down monitors with an app-deactivation observer (`NSApplication.didResignActiveNotification`); the panel now closes when the user actually switches to another application rather than on raw outside clicks.
- Because the Emoji & Symbols viewer is a non-activating system panel, clicking an emoji keeps NOTR the active app, so the panel stays open and the emoji is inserted into the focused note as expected.
- Keyboard-driven emoji selection (arrow keys plus Return) continues to work exactly as before, and now matches the click-to-insert path so both input methods behave identically.
- Clicking the menu-bar status item still toggles the panel open and closed, since interacting with our own status item does not deactivate the application.
- Clicking into a genuinely different application (Finder, editor, browser, and similar) still dismisses the panel, preserving the normal lightweight menu-bar dismissal behavior.
- Add diagnostic logging for the new dismissal path so future dismiss-related regressions can be traced from the session log under Application Support.
- Bump the shipped build to `0.2` and publish it as the live GitHub release asset via the same ad-hoc DMG packaging and install-verification pipeline used for `0.1`.

## 0.1

- Ship the first NOTR menu-bar quick note viewer as a personal macOS agent app (`LSUIElement`) following the same Swift Package Manager + ad-hoc DMG packaging path used by DICTATR and SOURCR.
- Pin any text-ish file from Finder (markdown, plain text, Python, Swift, JSON, config, and similar) into a persistent quick-view list stored in UserDefaults, with automatic prune when a pinned path disappears from disk.
- Open a pinned file into a monospaced plain-text editor that autosaves on a short debounce after edits, with UTF-8 write-through to the real file on disk and a fixed-width “Saving…” status that never reflows the pane.
- Remember per-note panel width and height so short notes and long docs reopen at the exact size the user last dragged; typing alone never changes the pane size.
- Reorder pins with a grip-handle drag that floats a preview and shows a stable insertion line; order commits only on release so the list stays smooth instead of jittering mid-drag.
- Match system light and dark appearance automatically; expose a Settings toggle for line wrap vs horizontal scroll for long lines.
- Present a borderless rounded panel anchored under the menu-bar note icon with no popover arrow, flush spacing under the status item, and normal menu-bar dismiss-on-click-away behavior.
- Fix first-open `NSOpenPanel` Favorites greying by briefly switching to regular activation when pinning files, and avoid the AppKit/SwiftUI layout recursion crash that previously stack-overflowed when opening a note.
- Add file diagnostics under Application Support (`Logs/latest.log` symlink plus session logs) with version/build/bundlePath launch evidence, plus create-dmg / install-release / release-common scripts for full-send packaging.
- Install verification is gated on the live `/Applications/NOTR.app` launch log showing the expected `0.1` version and build after DMG packaging and GitHub release upload.
