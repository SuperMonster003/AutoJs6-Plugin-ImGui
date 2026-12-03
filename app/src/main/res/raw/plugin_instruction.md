The ImGui plugin brings the Dear ImGui immediate-mode interface to AutoJs6 scripts: through the global object `imgui`, scripts draw widgets in a floating window, in the current AutoJs6 screen or in a full-screen layer. It suits lightweight interfaces such as debug panels, parameter tuning and status displays.

### Getting started

1. Make sure this plugin is enabled in the AutoJs6 Plugin Center.
2. Run `imgui.runExample("widget-overview")` in a script to open a built-in example; the first time a floating window opens, grant AutoJs6 the floating window permission when prompted.
3. Write your own windows with `imgui.createWindow`, following the examples below.

### Main features

- **Three window kinds**: a floating window (`launchFloaty`), full-screen drawing in the current AutoJs6 screen (`launch`) and a privileged layer started through Shizuku or Root (`launchPrivileged`).
- **Widgets**: more than 60 widgets such as buttons, sliders, input fields and tables, plus menus, popups and tooltips; helpers such as `withWindow` and `withTable` pair the begin and end calls.
- **Ready-made components**: a log window (`logWindow`), toasts (`toast`), dialogs that return a Promise (`alert`, `confirm` and others), a frame rate panel and a data table.
- **Appearance**: built-in themes (`Themes`) and appearance presets (`Appearance`); TTF or OTF fonts can be loaded, and common Simplified Chinese glyphs and Material icons are built in.
- **Images and drawing**: `createTexture` shows an image or screenshot as a texture, and draw lists provide lines, shapes, text and images.
- **Session control**: while running, switch touch passthrough, transparency and screenshot protection, collapse to a mini floating ball, save the window layout or capture the window as an image.
- **Built-in examples**: 10 runnable examples; list them with `imgui.listExamples()` and read the source with `imgui.getExampleSource(name)`.

### Using it in scripts

The following script opens a floating window with a toggle, a slider and a button. The render callback runs once per frame, widgets are drawn again every frame, and values to keep are created with `imgui.ref`:

```js
let enabled = imgui.ref(true);
let volume = imgui.ref(0.5);

imgui.createWindow(function (ui, session) {
    ui.withWindow("Panel", null, ui.WindowFlags.NoCollapse, function () {
        ui.text("Dear ImGui " + ui.version());
        ui.toggle("Enabled", enabled);
        ui.sliderFloat("Volume", volume, 0, 1, "%.2f");
        if (ui.button("Close")) {
            session.close();
        }
    });
}, { width: 320, height: 220, theme: imgui.Themes.ModernDark });
```

List the built-in examples and open one of them (it closes after 3 seconds):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- Sizes and positions in the `createWindow` options are in dp, while coordinates and sizes inside a frame are in px; convert with `ui.dp()` and `ui.px()`.
- AutoJs6 runs one session at a time, and a new session closes the old one; one session can submit several root windows.
- `imgui` works only in Rhino scripts. Node.js and Bun scripts can start a Rhino script that opens the window with `engines.execScript` and talk to it through `events.broadcast`.

### Requirements

- Android 7.0 or later, AutoJs6 6.8.0 or later, and a device that supports OpenGL ES 3.0.
- Floating windows need the AutoJs6 floating window permission; the privileged layer needs Shizuku or Root set up in AutoJs6 and no floating window permission.

### FAQ

**Why some characters are shown as `?`**

The built-in font only covers common Simplified Chinese, kana and CJK punctuation, so Traditional-only and rare characters and Korean are shown as `?`. Pass `systemCjkFont: true` in the `createWindow` options to let the system draw missing characters, or load a TTF or OTF font with `fontPath`.

**Why an existing window closes when a new one opens**

AutoJs6 runs only one ImGui session at a time, and a new session closes the old one, including sessions of other scripts. For several panels, submit several root windows with `withWindow` in the render callback of one session.

See [AutoJs6 documentation > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui) for the complete API, and the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui) for other information.
