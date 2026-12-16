---
load: on-demand
description: Rules for building and testing Ableton Max for Live devices. Read before creating, changing, building, or validating any device patch, source code, or .amxd. Covers Live 12 and Max 9, Live's visual language, code-generated devices, DSP and transport timing, and validation.
---

# Max for Live Rules

---

**Build the finished `.amxd` with a script, check it and hand over a file that loads**
Never build a device by hand-writing a patcher and telling the Designer to open Max, add files and run Save As Device. Nothing in that approach has been run, the agent can only check syntax and the Designer ends up doing the build. The agent generates the finished `.amxd` itself with `tools/build.mjs`, runs it through the automated checks and hands over a file that loads. The method, in order:

1. Keep source in code and generate the `.amxd` from it (see "Keep device source in code; generate the `.amxd`").
2. Generate the `.amxd` from the real Live template with `tools/build.mjs` (same section).
3. Run the four checks and fix every failure (see "Verify the device with four checks before hand-off").
4. State plainly what was and was not verified, then list the in-Live checks still needed. Never say "works" from a passing build.
5. Open the device's folder in Finder with `open <folder>`; the Designer drags the `.amxd` into Live (see "Keep the Live hand-off manual").

**A failed response looks like:**
- Handing over loose source and a list of manual steps for the Designer ("open Max, add the files, Save As Device") instead of a generated, checked `.amxd`, even if the JavaScript parses and the JSON is valid
- Saying the device works because the build and the tests passed

---

**Default target: Live 12 and Max 9**
Unless the project specifies otherwise, build the requested kind of device (audio effect, MIDI effect or instrument) for Live 12, which provides Max 9's `v8` and `v8ui` objects. Prefer native Max objects and avoid external package dependencies; add third-party externals only when built-in objects cannot meet the requirement. `v8` and `v8ui` are unavailable in Live 11's Max 8, so a `v8: No such object` error can mean the wrong Live version is running. If more than one Live is installed, check which one is running before diagnosing a load problem:

```sh
ps -axo command | grep "Ableton Live"
```

**A failed response looks like:**
- Targeting "the newest installed version" without respecting the Live 12 requirement
- Diagnosing a missing `v8` object without checking which Live version is running
- Adding third-party externals or dependencies without first checking whether built-in Max objects suffice

---

**Keep the patch organized**
Separate DSP, sequencing, parameter storage and UI into named subpatchers, and keep the top-level patch readable. Name `live.*`, MSP, MIDI, transport and `gen~` objects where it makes their role or signal path clearer.

**A failed response looks like:**
- Hiding the implementation in a dense top-level patch
- Duplicating parameter logic across unrelated UI controls
- Leaving important signal or control paths difficult to identify

---

**A device looks like Live**
Build the shipped UI in Presentation mode using `live.*` controls with no explicit colors, so all their states, including inactive states, follow Live's selected theme. Leave the device background visible; do not put a panel behind the controls. Use Live's font, Ableton Sans Medium, for all device text; Max exposes it as the font used by its `live.comment` labels. Keep the device at or below 169 px high, matching Live's MIDI effect template. If custom UI is needed, use `v8ui`, keep it separate from DSP, and connect it through the same named Live parameters. Keep the UI usable at the device's native size.

**A failed response looks like:**
- Setting fixed colors on `live.*` controls or covering Live's device background with a panel
- Using a different font for device text
- Making the device taller than 169 px

---

**Follow Ableton's Max for Live production guidelines**
Use [Ableton's production guidelines](https://github.com/Ableton/maxdevtools/blob/main/m4l-production-guidelines/m4l-production-guidelines.md) as the reference for device production. In Presentation mode, keep every rectangle coordinate and dimension on whole pixels to avoid blurry shapes on non-Retina screens; make the leftmost and rightmost face margins equal. Use `live.tab` in Live mode, and set `live.text` button output to Mouse Up to match Live's buttons. Prefix device-private names with `---` (for example, `[s ---tick]`). Set a parameter to Hidden when the patch moves that control internally, preventing a flood of Live undo entries. Preserve synchronous load order with `[trigger]`; do not use `[deferlow]` or `[delay]` as ordering fixes.

**A failed response looks like:**
- Leaving fractional presentation rectangles, unequal side margins, or `live.tab` outside Live mode
- Leaving `live.text` at its default output mode or using non-private names for device-local sends/receives
- Letting patch-driven controls flood Live's undo history or using `[delay]`/`[deferlow]` to order initialization

---

**Drive custom displays from Live's theme**
For a custom display, request each theme color with `max.getcolor(id)` inside `paint()`. Live's redraw on a theme change then updates the display. Copy the four returned channels into a plain array before using them in calculations. In the `theme` group of `design/tokens.json`, map each display part to its Max color ID; validate every requested ID against Live 12 Max's `C74/interfaces/maxcolors.json`, which lists the IDs and Live's names for them. Max's dynamic-colors guide is `C74/docs/userguide/content/dynamic_colors.json`. If `max.getcolor()` returns no color, stop with a message naming the missing ID; never substitute a color of your own.

**A failed response looks like:**
- Caching theme colors instead of requesting them in `paint()`
- Using Max's returned list directly in calculations rather than copying its four channels into a plain array
- Silently falling back to a hard-coded color or using an unverified color ID

---

**Max reference files specify colors, not control geometry**
`C74/interfaces/live.dialpalette.json` lists 18 Live controls in three groups: 12 Interface controls, four Audio controls (`live.scope~`, `live.adsrui`, `live.gain~`, `live.meter~`), and two Widgets (`live.grid`, `live.step`). `live.scope~` and `live.adsrui` are in the `maxforlive-elements` package. Each control's `C74/docs/refpages/m4l-ref/<name>.maxref.xml` reference page lists its color parts, corresponding theme colors, and display styles; for example, `live.dial`'s `activedialcolor` follows `live_value_arc`. Max's theme files under `C74/interfaces/themes/` contain the values for all 72 `live_*` colors. These files do not describe a control's drawn shape or size. To reproduce a control's appearance, inspect a picture of it in Live rather than inferring geometry from its reference page.

**A failed response looks like:**
- Inferring a control's shape or size from its color metadata
- Choosing a theme color without checking the control's reference page
- Recreating a Live control's appearance without comparing it to the real control in Live

---

**Keep device source in code; generate the `.amxd`**
Keep each device in its own project folder with this layout:
- **`src/model.js`:** the shared model and pure logic (defaults, tables, maths). It makes no Max calls and uses no Max globals, so Node tests can load it directly.
- **`src/engine.js`:** a `[v8]` script that holds state, receives messages and writes tables.
- **`src/display.js`:** a `[v8ui]` script that draws and handles the mouse. It asks for colors with `max.getcolor(id)`, so it has no hard-coded colors.
- **`design/tokens.json`:** the studio's tokens and approved values (colors, sizes, defaults) with their units. Values come from here, never from memory.
- **`tools/build.mjs`:** the generator. **`tools/check.mjs`:** the static checker. **`tools/preview.mjs`:** renders screenshots of the device.
- **`test/`:** the automated tests.
- **`README.md` and `TODO.md`:** the decisions made and the in-Live checks still needed.

Build the device by embedding or referencing the tokens, the shared model and the `v8` and `v8ui` scripts so the engine and display use the same values and the `.amxd` is self-contained. Use plain Node.js tools without package dependencies. Ableton's own devices are encrypted, so do not treat them as editable patch examples.

The build starts from the template that ships with Live 12: `/Applications/Ableton Live 12 Suite.app/Contents/App-Resources/Misc/Max Devices/Max Audio Effect.amxd` (`Max Instrument.amxd` or `Max MIDI Effect.amxd` for those device types). The `.amxd` is generated output, not the source: make changes in project code and rebuild; editing the generated device in Max will be lost on the next build. Its format has a 32-byte header containing `ampf`, the device-type tag (`mmmm` for MIDI or `aaaa` for audio), `meta`, `ptch`, and the patch length, followed by the patch JSON, a newline, and a NUL byte.

`tools/build.mjs` generates the file in this order:
- **Read the template:** the JSON runs from byte 32 to the last closing brace. Keep the template's own settings.
- **Replace the patch content:** replace `patcher.boxes`, `patcher.lines` and `patcher.parameters`. Set `title`, `description`, `openinpresentation: 1`, `openrect [0, 0, W, H]`, `devicewidth W` and `rect`. Keep the template's `plugin~` and `plugout~` ports (2 in, 2 out) unless the design needs different ones.
- **Write the header:** the bytes `ampf`, uint32 LE 4, the device-type tag copied from the template (bytes 8 to 12, `aaaa` is an audio effect), `meta`, uint32 LE 4, uint32 LE 0, `ptch`, then uint32 LE body length. The body is `JSON.stringify(patch, null, '\t')` plus a newline and a NUL.

Build the patch through small helpers in the script, not by hand-editing JSON: `obj(text, ins, outs, outlettype)` to add a box, `wire(from, outlet, to, inlet)` to add a line, `sig()` for signal objects and a `section()` helper for layout. Give every box a stable id and a presentation rect for the device face, in whole pixels, with equal margins. Controls are `live.*` objects (`live.tab` in Live mode, `live.dial`, `live.text` with button output on Mouse Up, `live.numbox`, `live.slider`), with parameter names and saved values set in the generated JSON so they save with the Live Set.

**A failed response looks like:**
- Treating a hand-edited `.amxd` as the source of truth
- Putting Max API calls in `model.js`, so it cannot be loaded directly by Node tests
- Scheduling notes with JavaScript or building the `.amxd` without Live's matching device template
- Hand-editing the patch JSON instead of building it through `obj()`, `wire()`, `sig()` and `section()`
- Giving a box no stable id or no presentation rect

---

**Say so before building a device that needs an audio sidechain**
A Max for Live device has no native sidechain input and cannot choose a sidechain source itself. Max's own docs only route extra `plugin~` channels from other tracks' "Audio To" menu, and routing a kick that way takes it off the master. A VST3 can have a real sidechain input. If a requested device needs an audio sidechain, say so before building and offer a VST3 or a device without it. Use `plugin~ 1 2` for a stereo effect; extra channels add nothing.

**A failed response looks like:**
- Building a device that claims a sidechain input without saying Max for Live cannot provide one
- Adding extra `plugin~` channels and presenting them as a sidechain source

---

**Avoid Max global names in `v8` and `v8ui` scripts**
A top-level name that matches a Max global (found: `box`) made the whole `v8ui` script fail to load in Live with no obvious error. Do not use Max global names for top-level declarations. Handlers are top-level functions named after the message.

**A failed response looks like:**
- Declaring a top-level name that matches a Max global

---

**Create tables at their size and load the engine in order**
Size a `buffer~` when it is made: `buffer~ ---name @samps 1024`, not an empty buffer plus a later `sizeinsamps` or `resize` message, which can run after the engine has written the table. The `---` prefix makes the name private to each device instance. Write tables with `peek~` list messages ("index value") into the named `buffer~` and read them with `wave~` (phase input 0 to 1).

`live.thisdevice` fires once when the device finishes loading. Use it to trigger a `[t b b]`: the right outlet sends `outputvalue` to every value control (so the engine learns the saved state), and the left outlet releases the engine to compute and write its tables. If the engine waits for a release message that never arrives, the table is never written, `wave~` reads zeros and the device is silent with no error.

**A failed response looks like:**
- Making an empty `buffer~` and sizing it later with a message
- Naming a device-local `buffer~` without the `---` prefix
- Leaving the engine waiting on a release message that nothing sends, so the device is silent with no error

---

**Preserve parameter identity and Live behavior**
Give each user-facing value one named `live.*` parameter object with the correct range and stable names. Keep the UI, automation, modulation and DSP connected to that same parameter state; keep each label, unit, range and visual position in sync with its parameter. Use `live.remote~` or `live.modulate~` where the feature requires them. Use `live.banks` or `pattrstorage` only for the device-level mapping or saved state they are intended to expose. Preserve parameter names when updating a device so existing Live Sets can recall values.

**A failed response looks like:**
- Connecting a UI control directly to DSP while bypassing its Live parameter
- Renaming a parameter and breaking recall in existing Live Sets

---

**Keep DSP and host scheduling real-time safe**
Signal processing in MSP and `gen~` must be non-blocking and allocation-free in the signal path. Do not perform file or network I/O, heavy logging, UI updates, or JavaScript heap work in audio processing. Use `gen~` for sample-level DSP and MSP for routing or higher-level signal flow. Reset stateful DSP and sequencing state when transport stops, settings change, or presets are recalled, as appropriate.

Use Live's transport and song position for time-locked behavior. Derive rhythmic decisions from host beat, bar or step position rather than a free-running counter. Timing sources: `plugphasor~` gives a phase ramp on its signal outlet (its second outlet is a list, not a signal). On `transport`, outlet 6 is the transport state and outlet 7 is raw ticks (480 per beat); poll it with a `metro` or `qmetro`. A cycle position can be built with `expr~` over the phasor ramp, beats from ticks, the play flag and the cycle length. Schedule notes and other time-critical events with native Max objects such as `[transport]`, not JavaScript, which runs on Max's low-priority thread. For MIDI devices, preserve event timing and offsets instead of quantizing them to a later audio block. Make repeated renders deterministic by deriving choices from stable step position and seed rather than processing history.

**A failed response looks like:**
- Allocating, logging or doing file/network work from an audio-rate path
- Scheduling notes with JavaScript or a counter that drifts from Live's transport
- Making a repeated render produce different rhythmic choices because of prior processing

---

**Verify Max and Live APIs against installed documentation**
When using the Live API, check object names, signatures and property paths in the installed Max help patches or reference pages; do not guess them. For object behavior, read the offline Max reference pages that ship with Live under `/Applications/Ableton Live 12 Suite.app/Contents/App-Resources/Max/Max.app/Contents/Resources/C74/docs/refpages/` instead of guessing or searching the web. Confirmed there: `peek~` takes a list `index, value[, channel]`; `buffer~` has an `@samps` attribute and a `sizeinsamps` message; `snapshot~` reports the sample value of the most recently received signal vector on bang; `expr` supports `floor`. Never write to a Live Set or install files outside the project while testing. If a script must modify tracks or clips, make the change undo-safe, validate API IDs against the live object they came from, and do not leave the user's Live Set modified.

**A failed response looks like:**
- Guessing a `live.object`, `live.path` or property name instead of checking Max's installed reference
- Guessing an object's behavior or searching the web instead of reading the offline reference pages
- Mutating a track, clip or device using an unverified Live API ID
- Leaving a test script's changes in the user's Live Set

---

**Verify the device with four checks before hand-off**
Run these checks from the device project:

1. `node --test test/`: unit tests of the model, engine and display, plus patch tests that find objects in the generated patch and run them through a signal simulator (`test/signal.mjs`). It includes a test that checks requested color IDs against Live 12's `maxcolors.json`.
2. `node tools/build.mjs`: generates the `.amxd` and prints the box count, wire count and size.
3. `node tools/check.mjs`: checks the device header, wires, sends, parameters, page layout, overlap, whole-pixel rectangles, equal side margins, and that each message sent to JavaScript has a receiving function. It also enforces these static rules: only allowed objects, correct `plugin~` and `plugout~` ports, device height at most 169 px, `live.*` controls only, no hard-coded colors and names prefixed `---`. It must print "No problems found."
4. `node tools/preview.mjs <output folder> <Max theme file>`: runs the real engine and display scripts wired together with a stand-in drawing API, writes SVG previews, and uses macOS Quick Look to produce PNGs. Use one of Max's theme files (`live-dark.maxtheme`, `live-light.maxtheme`, `live-dark-contrast.maxtheme`, or `live-light-contrast.maxtheme` under `C74/interfaces/themes/`). Inspect the pictures and compare pixel colors with the selected theme file.

Use pnpm for any package install, never npm, yarn or npx. Use absolute paths in every command that writes or deletes files.

None of these checks runs Live. Max's theme files are Max's copies of Live's themes, so their match with the colors shown by Live has not been verified by the preview. State which behavior has not yet been seen in Live, rather than implying the previews prove it.

Offline tests cannot catch silence in Live. Tests that set a table by hand never run `live.thisdevice`, the engine, `peek~` or `buffer~`, so they pass while the real device is silent. Treat "builds clean" and "tests pass" as syntax and logic only.

After those offline checks, list the in-Live checks that still need to be done. For any audio-processing device the first one is that audio passes through with every control at its default, before any other check. Then: confirm the transport is followed, parameters save and restore, and there are no Max Console errors; test parameter automation, modulation, MIDI mapping and save/recall; check audio or MIDI behavior, sample-rate and block-size changes, latency, CPU use, themes, undo history, preset recall, transport stop/start, and multiple instances. Ableton's production guidelines end with a Final Checklist; use it for any additional checks required before sharing.

**A failed response looks like:**
- Skipping any of the four checks or treating a generated preview as proof of in-Live behavior
- Reporting theme colors as verified in Live when only Max's theme copy was used
- Skipping relevant Live tests or not naming checks that still need to happen there
- Saying a device "works" from a passing build and passing tests
- Listing other in-Live checks before confirming audio passes at default settings

---

**Use a diagnostic build to find silence or a stuck device**
Give `build.mjs` a `--diag` option that writes a second file (`Name-diag.amxd`) with probes added. The normal build stays clean. The diag file is never a deliverable.
- **Probes:** feed `snapshot~` from a `qmetro 1000 @active 1`, through `prepend <name>` into one shared `print` with a fixed name, so every line reads "name: probe value" and one Console filter shows everything. Probe at least a `sig~ 1.` (is DSP running), the `plugin~` input, the position or phase, the table read by `wave~` and the final output.
- **One-off events:** print them through the same `print`: `live.thisdevice` firing, the engine release and engine outputs such as the cycle length. A missing line shows exactly which step never happened.
- **Limit the prints:** a print on a 1 second metro left running flooded the Console with hundreds of lines. Gate the clock (counter into a comparison into `sel`) so it stops after about 6 ticks.
- **Ask for the whole Console:** ask the Designer to clear the Console, load the diag device, play audio with Live's transport running, wait 10 seconds, then select all and paste. Never ask for only the first lines.
- **Validity:** a diag result is only valid if audio is confirmed playing and the transport confirmed running.

Reading a diag (worked example only):
- **alive 1:** DSP is running.
- **loaded, released and cycle printing once:** the load sequence works.
- **gain steady:** the table is written and read.
- **input 0:** `plugin~` delivered silence at the probe.
- **position 0:** the cycle position never moved.
- **output 0:** follows from input 0.

In Eclipse it was not established whether audio and the transport were running, so the cause is still open. Do not record a cause in this skill until it is confirmed.

**A failed response looks like:**
- Shipping the diag file as the deliverable or adding probes to the normal build
- Printing on a free-running clock that floods the Console
- Asking the Designer for only the first lines of the Console
- Trusting a diag taken without confirming that audio was playing and the transport was running
- Naming a cause from a diag before it is confirmed

---

**Work with the Designer in short, numbered steps**
The Designer is not a developer and dislikes long replies and repeated questions. Give a one-line result, then numbered one-sentence steps, at most three at a time. When asking for Console output, ask for the whole Console and make sure the device cannot flood it.

---

**Keep the Live hand-off manual**
The Designer loads the built device into Live by hand: they drag the `.amxd` into Live. There is no relaunch step for a Max for Live device. Hand the file over by opening its folder in Finder (`open <folder>`). Do not automate loading by changing a Live Set, and never quit or relaunch Live. Say what has not yet been observed in Live.

**A failed response looks like:**
- Loading the device by scripting changes into the Designer's Live Set
- Quitting or relaunching Live during testing
- Omitting the manual Live checks after offline validation
