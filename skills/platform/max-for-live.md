---
load: on-demand
description: Rules for building and testing Ableton Max for Live devices. Read before creating, changing, building, or validating any device patch, source code, or .amxd. Covers Live 12 and Max 9, Live's visual language, code-generated devices, DSP and transport timing, and validation.
---

# Max for Live Rules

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
Keep each device in its own project folder. Store design values and their units in `design/tokens.json`; keep JavaScript in `src/`, with `engine.js` for state in `[v8]`, `display.js` for `[v8ui]`, and `model.js` for shared rules that make no Max calls and can be loaded directly by Node tests. Build the device by embedding the tokens and shared model with the scripts so the engine and display use the same values. Use plain Node.js tools without package dependencies. Ableton's own devices are encrypted, so do not treat them as editable patch examples.

The build starts from the matching Live 12 Max MIDI Effect or Max Audio Effect template. The `.amxd` is generated output, not the source: make changes in project code and rebuild; editing the generated device in Max will be lost on the next build. Its format has a 32-byte header containing `ampf`, the device-type tag (`mmmm` for MIDI or `aaaa` for audio), `meta`, `ptch`, and the patch length, followed by the patch JSON, a newline, and a NUL byte.

**A failed response looks like:**
- Treating a hand-edited `.amxd` as the source of truth
- Putting Max API calls in `model.js`, so it cannot be loaded directly by Node tests
- Scheduling notes with JavaScript or building the `.amxd` without Live's matching device template

---

**Preserve parameter identity and Live behavior**
Give each user-facing value one named `live.*` parameter object with the correct range and stable names. Keep the UI, automation, modulation and DSP connected to that same parameter state; keep each label, unit, range and visual position in sync with its parameter. Use `live.remote~` or `live.modulate~` where the feature requires them. Use `live.banks` or `pattrstorage` only for the device-level mapping or saved state they are intended to expose. Preserve parameter names when updating a device so existing Live Sets can recall values.

**A failed response looks like:**
- Connecting a UI control directly to DSP while bypassing its Live parameter
- Renaming a parameter and breaking recall in existing Live Sets

---

**Keep DSP and host scheduling real-time safe**
Signal processing in MSP and `gen~` must be non-blocking and allocation-free in the signal path. Do not perform file or network I/O, heavy logging, UI updates, or JavaScript heap work in audio processing. Use `gen~` for sample-level DSP and MSP for routing or higher-level signal flow. Reset stateful DSP and sequencing state when transport stops, settings change, or presets are recalled, as appropriate.

Use Live's transport and song position for time-locked behavior. Derive rhythmic decisions from host beat, bar or step position rather than a free-running counter. Schedule notes and other time-critical events with native Max objects such as `[transport]`, not JavaScript, which runs on Max's low-priority thread. For MIDI devices, preserve event timing and offsets instead of quantizing them to a later audio block. Make repeated renders deterministic by deriving choices from stable step position and seed rather than processing history.

**A failed response looks like:**
- Allocating, logging or doing file/network work from an audio-rate path
- Scheduling notes with JavaScript or a counter that drifts from Live's transport
- Making a repeated render produce different rhythmic choices because of prior processing

---

**Verify Max and Live APIs against installed documentation**
When using the Live API, check object names, signatures and property paths in the installed Max help patches or reference pages; do not guess them. Never write to a Live Set or install files outside the project while testing. If a script must modify tracks or clips, make the change undo-safe, validate API IDs against the live object they came from, and do not leave the user's Live Set modified.

**A failed response looks like:**
- Guessing a `live.object`, `live.path` or property name instead of checking Max's installed reference
- Mutating a track, clip or device using an unverified Live API ID
- Leaving a test script's changes in the user's Live Set

---

**Verify the device with four checks before hand-off**
Run these checks from the device project:

1. `node --test test/` — includes a test that checks requested color IDs against Live 12's `maxcolors.json`.
2. `node tools/build.mjs` — generates the `.amxd`.
3. `node tools/check.mjs` — checks the device header, wires, sends, parameters, page layout, overlap, whole-pixel rectangles, equal side margins, and that each message sent to JavaScript has a receiving function.
4. `node tools/preview.mjs <output folder> <Max theme file>` — runs the real engine and display scripts wired together with a stand-in drawing API, writes SVG previews, and uses macOS Quick Look to produce PNGs. Use one of Max's theme files (`live-dark.maxtheme`, `live-light.maxtheme`, `live-dark-contrast.maxtheme`, or `live-light-contrast.maxtheme` under `C74/interfaces/themes/`). Inspect the pictures and compare pixel colors with the selected theme file.

None of these checks runs Live. Max's theme files are Max's copies of Live's themes, so their match with the colors shown by Live has not been verified by the preview. State which behavior has not yet been seen in Live, rather than implying the previews prove it.

After those offline checks, list the in-Live checks that still need to be done: confirm it opens without Max Console errors; test parameter automation, modulation, MIDI mapping and save/recall; check audio or MIDI behavior, sample-rate and block-size changes, latency, CPU use, themes, undo history, preset recall, transport stop/start, and multiple instances. Ableton's production guidelines end with a Final Checklist; use it for any additional checks required before sharing.

**A failed response looks like:**
- Skipping any of the four checks or treating a generated preview as proof of in-Live behavior
- Reporting theme colors as verified in Live when only Max's theme copy was used
- Skipping relevant Live tests or not naming checks that still need to happen there

---

**Keep the Live hand-off manual**
The Designer loads the built device into Live by hand. Do not automate loading by changing a Live Set, and never quit or relaunch Live. Say what has not yet been observed in Live.

**A failed response looks like:**
- Loading the device by scripting changes into the Designer's Live Set
- Quitting or relaunching Live during testing
- Omitting the manual Live checks after offline validation
