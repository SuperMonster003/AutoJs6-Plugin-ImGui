******

### Release History

******

# v1.18.3

###### 2026/12/04

* `Improvement` Rewrote the instructions shown in Plugin Center in five parts: getting started, main features, using it in scripts, requirements and FAQ
* `Improvement` Updated the links to autojs6.com to their GitHub addresses (the domain expires in March 2027)

# v1.18.2

###### 2026/11/18

* `Improvement` Redesigned the plugin icon as a single-color glyph on a transparent background that stays clear in both light and dark themes

# v1.18.1

###### 2026/11/02

* `Fix` session.on: a ready listener added after createWindow returned never ran, because the window is usually ready by then. It now gets the event once
* `Fix` session.once: the listener did not get the session as its second argument. It now gets (event, session), the same as with session.on

# v1.18.0

###### 2026/11/01

* `Feature` setNextWindowFocus() and setNextWindowCollapsed(collapsed, condition) let a script focus or fold one window of a session, for the next begin or withWindow. The example multi-window has a button for each
* `Fix` dataTable: the render function of a column was documented but never called. It now draws the cells of that column
* `Fix` launchPrivileged: on Android 12 and later, touches on the temporary text box and the keyboard did not arrive, and a touch outside did not close the box. The layer is now hidden while the box is open
* `Improvement` imgui.d.ts describes the API precisely: every member has a comment with its units and thread, alert / confirm / singleChoice / multiChoice have real signatures, each session event has its own fields, and a misspelled option name is now an error in TypeScript. The toast options title and background, which never did anything, are gone. All bundled examples pass tsc --strict

# v1.17.0

###### 2026/11/01

* `Feature` Multi-select lists: beginMultiSelect / endMultiSelect / setNextItemSelectionUserData / isItemToggledSelection select several rows with a tap, Ctrl+tap, Shift+tap, Ctrl+A and Escape (MultiSelectFlags sets the options). imgui.selectionStorage() keeps the selected rows for you. It works with listClipper: a Shift range can span 100000 rows, even rows that were never drawn. A phone has no Ctrl or Shift key, so the large-list example shows two checkboxes that hold them; docs/LIMITS.md explains the rest.
* `Feature` New example multi-window and new guide docs/MULTI-WINDOW.md: several panels in one session, each with its own position, collapse arrow and close button, and the window you tap comes to the front. Only one session (one Surface) can exist at a time, so "multiple windows" always means windows inside one session, not several floating windows.
* `Fix` Overlay windows in the default TouchMode.Auto: a touch arrived one status bar height below the finger, so controls near the top of a window could miss it and title bars could not be dragged

# v1.16.0

###### 2026/10/31

* `Feature` session.capture(options) takes a picture of the window and returns an image for the images module, for example images.save(session.capture(), path). options.region picks a part of the window, in dp. A window in privileged mode can only be captured between two frames, for example from setTimeout(fn, 0)
* `Feature` createWindow({systemCjkFont: true}) shows every CJK character the device has, including rare ones like 龘 that are missing from the bundled font. Android draws each character when it is first used, so this takes almost no extra memory; docs/LIMITS.md lists what the bundled font covers
* `Feature` createWindow({pinchZoom: true}) lets two fingers change the text size from 0.5 to 3 times; moving both fingers together still scrolls. Read the scale from session.fontScale, set it with session.setFontScale(scale), and listen to the new fontScaleChanged event. The widget-overview example shows all of this
* `Feature` Text input in privileged mode: tapping an inputText now opens a small input box of AutoJs6 with the keyboard (this needs the overlay permission of AutoJs6). The OK button, the done key or a tap elsewhere enters the text at the cursor of the field; text already in the field can not be edited in the box
* `Improvement` Windows now follow changes of the display size (density) and the system font size while they run: text and controls get the new size, and the window keeps its size in dp. configurationChanged has the new fields density, oldDensity, fontScale and oldFontScale. A full-screen window of imgui.launch closes instead (session.closeReason is "configuration-changed"), because Android recreates the Activity it lives in

# v1.15.0

###### 2026/10/30

* `Feature` Keyboard queries: isKeyDown / isKeyPressed / isKeyReleased / getKeyPressedAmount / getKeyName / isKeyChordPressed, plus keyboard shortcuts with shortcut and setNextItemShortcut. Combine keys as ui.Mod.Ctrl | ui.Key.S. The Key constants now cover the whole keyboard: A to Z, Digit0 to Digit9, F1 to F24, the keypad and more
* `Feature` Clipboard: getClipboardText / setClipboardText use the same Android clipboard as the host's getClip / setClip, and so do Ctrl+C / Ctrl+V in text fields. From Android 10 the system lets an app read the clipboard only while it has the input focus; docs/LIMITS.md explains what that means for floating windows
* `Feature` Drag and drop: drag an item onto another with beginDragDropSource / setDragDropPayload / beginDragDropTarget / acceptDragDropPayload and the helpers withDragDropSource / withDragDropTarget (DragDropFlags sets the options). The payload can be a string, a number or any JSON-serializable object, and colors can be dragged from color widgets; see the new section of the widget-overview example
* `Feature` Custom drawing: Path functions (pathLineTo / pathArcTo / pathBezierCubicCurveTo / pathStroke / pathFillConvex and more), pushClipRect / popClipRect on draw lists and windows, and new shapes: addEllipse, addNgon, addQuad and their filled forms, addBezierQuadratic, addRectFilledMultiColor, addConvexPolyFilled, addConcavePolyFilled, addImageQuad, addImageRounded; see the widget-overview example
* `Feature` Simulated touch: addMousePosEvent(x, y) and addMouseButtonEvent(button, down) let a script act like a finger on the window, for example to test a UI automatically. Coordinates are frame pixels, like getMousePos, not the dp of createWindow; the apps below the window are not affected

# v1.14.0

###### 2026/10/30

* `Hint` Behavior change: in a full-screen window opened with imgui.launch, the back key now closes the window (session.closeReason is "back"). To keep the window open, call e.preventDefault() in session.on("back", e). Floating windows (launchFloaty) behave as before
* `Feature` Debug tool windows: showMetricsWindow / showDebugLogWindow / showIdStackToolWindow / showStyleEditor / showAboutWindow / showUserGuide (aliases ShowMetricsWindow and so on) show the built-in Dear ImGui tools; pass imgui.bool(true) to let the close button hide them. The widget-overview example has a new Debug menu that opens them
* `Feature` Table sorting: in a table with the Sortable flag, a tap on a column header changes the sort; tableGetSortSpecs() returns the sort columns and directions (imgui.SortDirection), and specsDirty is true only in the frame they change. The fourth argument of tableSetupColumn is the column's user id. dataTable sorts its rows with sortable: true, and a column's compare function sets a custom order; see the data-table-demo example
* `Feature` Widgets with 2 to 4 values: dragFloat2 / 3 / 4, dragInt2 / 3 / 4, sliderFloat2 / 3 / 4, sliderInt2 / 3 / 4, inputFloat2 / 3 / 4, inputInt2 / 3 / 4, plus dragFloatRange2 / dragIntRange2 for a min-max range and sliderAngle for an angle (stored in radians, shown in degrees). Pass the values as {value: [x, y, z]}, imgui.floats(...) or the new imgui.ints(...); see the new section of the widget-overview example
* `Improvement` With createWindow({debug: true}), a render callback that takes more than 250 ms prints a console.warn with the time and a hint to move slow work (sleep, network, files) to threads.start, at most once every 10 seconds; docs/THREADING.md explains how

# v1.13.0

###### 2026/10/30

* `Hint` Behavior change: to save battery, a window now draws only 10 frames per second after 3 seconds without touch or key input, and stops drawing while the screen is off or locked; the next touch brings back the full frame rate at once. If the window shows an animation or data that changes without input (a timer, a chart, a progress bar), pass idleFps: 0 to createWindow or call session.setIdleFps(0) to keep the full rate
* `Feature` ui.listClipper(itemCount, options, callback) (alias ListClipper) draws only the visible rows, so a list of 100000 rows scrolls smoothly; see the new large-list example
* `Feature` Frame rate control: createWindow options idleFps / idleDelay, session.setFps / setIdleFps / getFps, the session idle / active events and the idle / paused fields
* `Feature` texture.update(source) replaces the picture of a texture and keeps its handle, so the image calls that show it need no change; texture.width / height follow a new size. See the new texture-refresh example, which refreshes a preview twice a second
* `Feature` createTexture and texture.update also accept an ArrayBuffer or a typed array (such as Uint8Array) holding PNG or JPEG data
* `Feature` statsOverlay shows the work time of each frame (the time spent drawing, without waiting for the screen), and snapshot() returns it as workTime
* `Improvement` docs/FRAME-LOOP.md explains the frame rates and power saving, and docs/LIMITS.md the limits of listClipper

# v1.12.0

###### 2026/10/29

* `Hint` Breaking change: positions and sizes of the window are now dp everywhere. createWindow x / y, Session x / y / width / height / displayWidth / displayHeight, setPosition / setSize, event data and floating button x / y used to be px; coordinates inside a frame stay px. See docs/MIGRATION-1.12.md for how to update scripts
* `Hint` Breaking change: a wrong argument (wrong type, NaN, numeric string or value out of range) now throws TypeError or RangeError naming the method and the argument, for example `imgui.sliderFloat: argument "max" must be a finite number`, instead of being converted or clamped silently; window options such as fps, alpha and fontSize are checked the same way
* `Hint` Breaking change: Session and floating button fields are read-only (assigning one throws in strict mode); use the set methods instead. FloatingButton.setPosition no longer takes a source argument, and a number given as a floating button color is read like any other imgui color (0xAABBGGRR, as returned by colorU32) instead of as an Android ARGB color
* `Hint` Breaking change: session events, floating button callbacks and dialog results run on the script thread, where the render callback runs, instead of the Android UI thread; see docs/THREADING.md
* `Feature` imgui.dp() / imgui.px() (aliases Dp / Px) convert between dp and px, and imgui.density gives the number of px per dp
* `Feature` Colors can be given as a packed number, [r, g, b, a], {r, g, b, a} or "#rrggbbaa" everywhere, including textColored / pushStyleColor / setStyleColor / colorButton / tableSetBgColor; separate r, g, b, a arguments still work
* `Feature` background-task example: a worker thread does slow work while the window keeps drawing, with progress and cancel
* `Feature` docs/THREADING.md explains which thread runs each callback and how to do slow work in the background, and docs/MIGRATION-1.12.md lists the script changes needed for this version
* `Fix` Event and floating button callbacks could run at the same time as the render callback, and calling sleep in them threw an error
* `Fix` Session.theme did not change after imgui.setTheme
* `Fix` Dragging the window reported the moved event with source api instead of drag
* `Improvement` Examples use ui.dp() instead of multiplying by window.density
* `Improvement` TypeScript declarations give the unit and allowed range of every size, position and option, and mark Session and floating button fields readonly
* `Improvement` Each GitHub release includes a SHA256SUMS file for checking the downloaded APKs

# v1.11.0

###### 2026/10/29

* `Hint` Global methods that act on the active window session (setTouchable / setMoreTouch / setGlobalAlpha / setSecure / collapseWindow / expandWindow / addButtonEx / getComponent) now throw `imgui.<name>: no active session` when there is no active session; getComponent used to return null
* `Hint` The plot option offset is deprecated; use valuesOffset instead (offset still works)
* `Feature` error event of window sessions: emitted when the render callback or an event callback throws, with error, phase (render or event) and frame; with an error listener the session keeps rendering and the handler may close it, without one the session closes with render-error as before
* `Feature` debug window option: turns on Dear ImGui's error recovery and debug log, reports usage errors such as unmatched Begin / End through console.warn, and shows the Metrics and Debug Log windows
* `Feature` error-handling example showing the error event, debug mode and how to track down common mistakes
* `Feature` docs/ALIASES.md lists every PascalCase alias and how it differs from the Dear ImGui C++ signature
* `Fix` The valuesOffset and stride options of plotLines / plotHistogram had no effect
* `Improvement` Errors in the render callback or an event callback are printed to the console with their stack trace, and a run of the same error is printed only once
* `Improvement` The README describes the aliases as "aliases for common APIs", explains the single-session model (a new session closes the previous one) and how to use new members, and states the target SDK as 37

# v1.10.0

###### 2026/10/29

* `Hint` Requires AutoJs6 6.8.0 or later (versionCode 5935 or higher)
* `Fix` Render callback parameters of createWindow / launchFloaty / launch / launchPrivileged were declared as (session) in the TypeScript declarations; they now match the actual call (ui, session), and the RenderCallback type is added
* `Improvement` Once enabled, the plugin is used directly as the global imgui object, which AutoJs6 registers and which loads the plugin on the first member call, so plugins.load is no longer needed; existing plugins.load("io.github.supermonster003.autojs6.plugin.imgui") calls return the same object
* `Improvement` Example scripts, usage instructions, README and TypeScript declarations follow the global object usage, and the declaration file no longer extends plugins.load with overloads

# v1.9.4

###### 2026/10/05

* `Improvement` Plugin Center icons use the sizes, positions, light and dark artwork, and circular backgrounds adjusted in Icon Studio, retaining reproducible sources and parameters
* `Improvement` Android App info icons share Icon Studio artwork and light/dark backgrounds while preserving transparent Plugin Center artwork and existing launcher choices

# v1.9.3

###### 2026/09/19

* `Fix` SDK XML v4 parsing warnings with AGP 9.1 and APK native alignment checks incorrectly triggered by JVM unit-test assembly tasks, using shared build plugins 1.8.3
* `Improvement` Raise compileSdk and targetSdk to 37 (Android 17); the plugin's behavior does not depend on the new target

# v1.9.2

###### 2026/09/13

* `Fix` Plugin center version and ABI information matches the installed plugin APK
* `Fix` Version dates use a consistent English format
* `Improvement` Validate release APK versions, signing and the complete variant set before creating download artifacts

# v1.9.1

###### 2026/09/11

* `Improvement` Build verification of 16 KB page alignment for 64-bit native libraries, including manifest contract checks and JSON reports

# v1.9.0

###### 2026/08/30

* `Feature` Added the selectable `launchPrivileged` / `WindowMode.Privileged` backend, with explicit `auto`, `shizuku`, and `root` launcher policies and live `Session.getBackendInfo()` diagnostics
* `Feature` Added a reflection-only host adapter that reuses AutoJs6 RootMode, `RootUtils` / `ProcessShell`, and the already-authorized `WrappedShizuku` UserService instead of introducing a second privilege manager
* `Feature` Added authenticated Binder Surface protocol v2: a privileged UID 0/2000 child owns the SurfaceControl layer and transfers only its Surface to the existing complete host renderer
* `Feature` Connected the privileged Type A/Type B `/dev/input` reader to the normal bounded ImGui input queue with an explicit non-grabbing observation policy and `Passthrough` callback control
* `Fix` Selected the authoritative Android 29+ `IContentProvider.call` overload so API 31+ external-provider rendezvous preserves the real Broker authority
* `Fix` Changed the raw `app_process` child to a quit-enabled Looper, eliminating the false `Main thread not allowed to quit` error during otherwise successful cleanup
* `Fix` Restricted normal Broker binding with the AutoJs6 plugin permission, made endpoint registration one-shot, and retained UID, owner, constant-time token, and Binder-death checks
* `Improvement` Upgraded backend capabilities and TypeScript to schema v2, including the host Root/Shizuku state, Binder transport, 256-bit token boundary, renderer location, and direct-input routing policy
* `Improvement` Verified the real AutoJs6 host chain on API 28 Magisk root and API 31 Shizuku 13.5: UID 0/2000 Surface creation, existing JS facade rendering, Type A/Type B input discovery, screenshots, and orphan-free close all passed

# v1.8.0

###### 2026/08/30

* `Feature` Added `moreTouch` window/floating-button options plus session/global `setMoreTouch`, consistently controlling `FLAG_SPLIT_TOUCH` so a button can receive a new finger while another remains down
* `Feature` Added `BackendStatus` and `getBackendCapabilities` with typed status for the production window backend, split touch, privileged process, direct input, Docking, and Multi-Viewport
* `Feature` Built an experimental independent `app_process` renderer vertical slice from SurfaceControl layer through Surface, EGL ES 3, and Dear ImGui, with a 256-bit-token authenticated local-socket frame protocol
* `Feature` Implemented 16/24-byte `/dev/input` event decoding, Type A/Type B multitouch tracking, rotation-aware coordinate mapping, and bounded frame-start input handoff
* `Fix` Activity and overlay split-touch flags can now be changed at runtime; closing restores the host's original flags and existing independent buttons update with the session
* `Fix` The privileged protocol rejects bad magic/version, oversized or truncated payloads, and unauthenticated clients, then cleans up input, EGL, SurfaceControl, and the process after timeout, disconnect, or shutdown
* `Improvement` Verified UID 2000-to-UID 0 socket frames, the independent ImGui layer, and `/dev/input/event6` down/move/up on a rooted API 28 device, while all three connected tests passed on API 28 and API 35 devices
* `Improvement` Added privileged-backend and Docking/Multi-Viewport architecture records, protocol/evdev unit tests, and build-time safety inventory; P6 remains explicitly experimental and cannot yet be selected by ordinary scripts

# v1.7.0

###### 2026/08/30

* `Feature` Published a complete `types/imgui.d.ts` for all 214 callable APIs, 36 constant groups, sessions, components, DrawList, and global/plugin/module entry points, guarded by a strict TypeScript smoke contract
* `Feature` Expanded the bundled library to five directly runnable examples: widget overview, parameter panel, log HUD, data-table demo, and theme gallery
* `Feature` Added an Android instrumented real-Surface render test covering init, frame construction, controls, rendering, a PixelCopy semantic screenshot baseline, and shutdown
* `Feature` Added GitHub Actions PR verification and signed `v*` release automation with signature checks and APK artifact publishing
* `Feature` Added a checksummed Dear ImGui upstream snapshot plus a safe immutable-tag/commit updater with archive verification, dry-run, and whitelisted extraction
* `Fix` Touch, IME, key, and wheel events now enter a bounded lock-free FIFO queue consumed at frame start; lifecycle queue replacement prevents delayed events from reaching a new native session
* `Fix` Frame scheduling now compensates against absolute deadlines, reducing cumulative work-plus-timeout drift and resetting cleanly after late or collapsed frames
* `Improvement` Published and enforced `Limits` for 64 KiB text input, 512 selection items, and 2,048 queued input events, with the configuration decision and safety rationale documented
* `Improvement` Extended build verification to cross-check runtime APIs, aliases, constants, TypeScript declarations, examples, input-queue invariants, and every vendored upstream hash

# v1.6.0

###### 2026/08/30

* `Feature` Added lightweight `imgui.ref(value)` and `{ value: ... }` references across every stateful widget while retaining the legacy Java-array helpers
* `Feature` Added session-managed `logWindow` and stacked, timed `toast` notifications with level colors, export, and deterministic cleanup
* `Feature` Added Promise-based `alert`, `confirm`, `singleChoice`, and `multiChoice` dialogs with queued modal presentation
* `Feature` Added a threshold-colored `statsOverlay` and selectable `dataTable` with stable rows, CRUD operations, toolbar actions, and custom rendering
* `Feature` Bundled the complete `widget-overview` example with `listExamples`, `getExampleSource`, `runExample`, and host-discovery metadata
* `Fix` Pending modal promises now resolve to deterministic cancellation values and all high-level components are disposed when their session closes
* `Fix` Example source lookup is restricted to a contract whitelist and rejects path traversal
* `Fix` Serialized the late-Surface recovery probe with Android holder callbacks, preventing duplicate native initialization on slower devices
* `Improvement` Added `LogLevel` and `ToastPosition`, bringing the constant inventory to 35 groups, plus PascalCase aliases and expanded source verification
* `Improvement` Validated high-level rendering, public example execution, result semantics, and cleanup on a physical OpenGL ES 3.2 device

# v1.5.0

###### 2026/08/30

* `Feature` Added `TouchMode.Touchable` / `Passthrough` / `Auto`; Auto mode uses per-ImGui-window transparent touch proxies so blank overlay areas reach apps underneath
* `Feature` Added session `collapse` / `expand`, a low-FPS mini bubble, independently draggable `addButtonEx`, and runtime alpha and `FLAG_SECURE` controls
* `Feature` Added `imgui.launch` full-screen Activity mode and explicit `launchFloaty` overlay mode; one renderer supports multiple `begin` / `withWindow` roots
* `Feature` Added responsive display tracking, `AlwaysAutoResize` outer-window sizing, optional `iniPath` persistence, and session event callbacks
* `Fix` Surface destruction now detaches and later reattaches without discarding the EGL/ImGui context or managed texture handles
* `Fix` Automatic pass-through uses public Android window/view APIs and limits touch proxies to 64 interactive roots
* `Improvement` Expanded the JNI surface from 186 to 190 bindings and extended source verification across the P3 session facade
* `Improvement` Activity flags, system UI state, overlay windows, touch proxies, and floating buttons are restored or cleaned up deterministically on close
* `Improvement` Declared the OpenGL ES 3.0 hardware requirement in the APK manifest and installation documentation

# v1.4.0

###### 2026/08/30

* `Feature` Added session-managed `createTexture` for file paths, encoded `byte[]` / `ByteBuffer` data, Android `Bitmap`, streams, and AutoJs6 `Image` objects
* `Feature` Added `image` / `imageButton` with natural-size and aspect-ratio helpers, UV ranges, tint colors, and backgrounds
* `Feature` Connected AutoJs6 `images.read` and screenshot results directly to texture creation without recycling caller-owned images
* `Feature` Added window, foreground, and background DrawList layers with line, rectangle, circle, triangle, text, polyline, cubic Bézier, and image primitives
* `Fix` Bitmap uploads now honor row stride and undo Android premultiplied alpha, preserving translucent colors without dark fringes
* `Fix` Texture disposal is deferred until queued draw data has rendered; stale, disposed, and cross-session handles are rejected safely
* `Improvement` Expanded the JNI surface from 172 to 186 bindings and extended source verification across the texture and DrawList facade
* `Improvement` Added 128 MiB encoded-data, 32-megapixel, and OpenGL maximum-size guards, with automatic cleanup of all remaining session textures

# v1.3.0

###### 2026/08/30

* `Feature` Added 11 complete themes through `Themes` / `setTheme(name)`, including Pink, Blue, ModernDark, CyanDusk, OrangeDark, CrystalClear, VibrantNight, and PurpleDream
* `Feature` Added persistent `setStyleColor` and bulk `setStyleProperties`; `createWindow` now accepts `theme`, `appearance`, `style`, and direct rounding, border, and shadow shortcuts
* `Feature` Activated the `AssetManager` font channel with a bundled CJK fallback subset of about 9,800 characters, preserving common Chinese text on stripped systems without Noto CJK
* `Feature` Added `Fonts`, `pushFont` / `popFont` / `withFont`, and `createWindow.fonts` for asset/file fonts, named handles, and Dear ImGui 1.92 dynamic sizes
* `Feature` Bundled a 38-glyph Material Icons subset with the `Icons` table and `icon(name, label)` helper
* `Fix` Theme changes now reset deterministically from the density-scaled baseline while preserving the current font size and global font scales
* `Improvement` Expanded the JNI surface from 167 to 172 bindings; source verification now checks the theme/font facade inventory and SHA-256 integrity of both font assets
* `Improvement` The default and additional fonts merge the CJK fallback and icon glyphs, so scripts do not have to assemble fallback atlases manually

# v1.2.0

###### 2026/08/30

* `Feature` System IME integration: focusing `inputText` / `inputTextMultiline` automatically opens the soft keyboard with composing text, committed text, and editing keys such as Backspace, Enter, and the arrows
* `Feature` Added `setKeyboardFocusHere` so scripts can actively focus the next input widget and hand it to the IME
* `Feature` Two-finger scrolling now has configurable inertial decay through the `fling` / `flingFriction` / `flingMinVelocity` / `flingMaxVelocity` window options
* `Feature` A configurable one-finger long press emits a right click; added the `beginPopupContextItem` / `beginPopupContextWindow` / `withContextItem` / `withContextWindow` context-popup family
* `Fix` Cancelling a window drag, two-finger scroll, or long-press transition now clears the active widget, preventing accidental left clicks and cancelled right-click popups
* `Fix` Registered the SurfaceHolder callback before creating the IME proxy so an already-valid surface cannot leave the rendering session uninitialized
* `Fix` The soft-keyboard request now retries after the overlay gains window focus instead of being lost when Android has not served the IME view yet
* `Fix` Corrected startup documentation to use `plugins.load` by default and describe host auto-mount as an optional AutoJs6 setting
* `Improvement` Extended `verifyImGuiSource` into a three-layer JNI → Java connection → JavaScript facade wrapper-coverage check
* `Improvement` IME composition is synchronized by replacing the previous pre-edit string, so scripts do not have to manage the candidate process

# v1.1.0

###### 2026/08/30

* `Feature` Table API family: `withTable` / `beginTable` / `tableNextRow` / `tableNextColumn` / `tableSetupColumn` / `tableSetupScrollFreeze` / `tableHeadersRow` / `tableSetBgColor` with borders, row stripes, frozen rows/columns, and background colors
* `Feature` Popups and menus: `openPopup` / `withPopup` / `withPopupModal` / `closeCurrentPopup` / `isPopupOpen` / `withMenuBar` / `withMenu` / `menuItem`
* `Feature` Tooltips: `setTooltip` / `setItemTooltip` / `withTooltip` / `withItemTooltip`
* `Feature` Mobile-style `toggle` switch widget with `toggleSwitch` and `ToggleSwitch` aliases
* `Feature` More widgets and text items: `separatorText` / `bullet` / `bulletText` / `labelText` / `textDisabled` / `arrowButton` / `invisibleButton` / `inputInt` / `inputFloat` / `inputTextMultiline` / `listBox` / `withListBox` / `colorPicker3` / `colorPicker4` / `colorButton` / `plotLines` / `plotHistogram` / `treeNodeEx` / `vSliderFloat` / `vSliderInt` / `withCombo`
* `Feature` Style stacks and structure APIs: `pushStyleColor` / `popStyleColor` / `pushStyleVar` / `popStyleVar` / `setWindowFontScale` / `pushId` / `withId` / `withGroup` / `withDisabled` / `indent` / `unindent` / `alignTextToFramePadding`
* `Feature` Scrolling family: `getScrollX/Y` / `getScrollMaxX/Y` / `setScrollX/Y` / `setScrollHereX/Y`
* `Feature` State queries: `isItemActive` / `isItemEdited` / `isItemDeactivatedAfterEdit` / `isItemFocused` / `isWindowHovered` / `isWindowFocused` / `isWindowCollapsed` / `isMouseDown` / `isMouseClicked` / `isMouseDragging` / `getMousePos` / `getMouseDragDelta` / `calcTextSize` / `getFrameHeight` / `framerate`, and more
* `Feature` Input primitives: `addInputCharacters` / `addKeyEvent` / `sendKey` / `addMouseWheel` / `wantTextInput`, laying the event channel for upcoming IME support
* `Feature` Two-finger vertical swipe scrolls window content, automatically distinguished from single-finger window dragging
* `Feature` Constant tables expanded to 24 groups with the new `ChildFlags` / `ComboFlags` / `PopupFlags` / `HoveredFlags` / `FocusedFlags` / `ColorEditFlags` / `TableFlags` / `TableColumnFlags` / `TableRowFlags` / `TableBgTarget` / `Col` / `StyleVar` / `Dir` / `Key` / `ButtonFlags`
* `Fix` Fixed a race between the touch thread and the render thread on the native context; interaction queries now read an end-of-frame snapshot
* `Fix` Added the missing PascalCase aliases for `WantCaptureMouse` and `StyleColorsDark` / `StyleColorsLight` / `StyleColorsClassic`
* `Improvement` Documentation and samples now describe the host-resident global object mechanism and no longer suggest calling `plugins.load`
* `Improvement` The required host version code and the ABI list are now single-sourced from `ImGuiPluginContract` and parsed by the build script
* `Improvement` Every new API ships with a PascalCase alias matching its Dear ImGui counterpart

# v1.0.0

###### 2026/08/29

* `Feature` Global `imgui` object automatically mounted into script engines by the host
* `Feature` Transparent floating windows rendered by Dear ImGui 1.92.9 with configurable dimensions, frame rate, fonts, and blank-area dragging
* `Feature` Immediate-mode window, layout, text, input, selection, color, progress, tree, tab, theme, and demo APIs
* `Feature` Mutable Boolean, integer, floating-point, string, and color references for stateful controls
* `Feature` Localized plugin metadata, usage instructions, README, and changelog for ten languages
* `Dependency` Added the bundled Common Plugin API for plugin discovery metadata
* `Dependency` Added Kotlin standard library and Parcelize runtime version 2.2.21
* `Dependency` Added Apache Commons Compress 1.28.0 and XZ for Java 1.10 for build tooling
* `Dependency` Added JUnit version 4.13.2 for plugin contract tests
