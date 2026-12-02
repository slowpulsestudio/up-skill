---
load: on-demand
description: Rules for this After Effects tool. Target (latest AE, ExtendScript ScriptUI panel, personal use), installing into the admin-owned Scripts folder, panel structure, undo groups, match names, rigs built from stock effects, bit depth, testing by driving AE from the terminal and handing work to Premiere as a .mogrt. Read before writing, installing or testing any .jsx, panel, expression or effect rig.
---

# After Effects Tool Rules

Rules for tools that run inside After Effects: script panels that build effect rigs, generate layers or automate a comp. Analysing footage with Python and turning the results into layers is covered by `workflow/footage-analysis`, which sits on top of this skill.

---

**Default target**
Unless the Designer asks for more, every tool targets the newest After Effects installed on the Mac (check `/Applications/Adobe After Effects */`), is a single ExtendScript `.jsx` file that opens as a dockable ScriptUI panel, and is for personal use only. Do not package it as a `.zxp`, sign it, write an installer app, add licensing, or prepare it for the aescripts store unless asked. Do not switch to CEP, UXP or a compiled C++ plugin (the AE SDK) unless the Designer asks, or a stock-effect rig has been tried and shown not to reach the look.

**A failed response looks like:**
- Starting a C++ effect plugin for a look that stock effects plus expressions can build
- Adding `.zxp` packaging, signing or a license check to a personal tool
- Targeting an older AE version that also happens to be installed

---

**Installing: the Designer runs the copy, Claude writes the script that does it**
ScriptUI panels live in `/Applications/Adobe After Effects <version>/Scripts/ScriptUI Panels/`, which is owned by root. Keep the source in the project repo and add an `install.sh` that copies it there with `sudo cp`, then tell the Designer to run it, since it asks for their password. Never run `sudo` yourself. After installing, AE must be restarted, and the panel appears under the Window menu with the file's name. If the tool writes files, reads its own data files or calls `system.callSystem`, the Designer must also turn on **Settings > Scripting & Expressions > Allow Scripts to Write Files and Access Network**. Say so in the install note.

**A failed response looks like:**
- Editing the installed copy in `/Applications` instead of the repo copy
- Running `sudo` from the terminal tool
- Telling the Designer the panel is ready without mentioning the restart or the scripting setting

---

**Panel structure: logic apart from the UI**
Wrap the whole file in one function so nothing leaks into AE's global scope. Build the UI with the dockable pattern (`thisObj instanceof Panel ? thisObj : new Window("palette", ...)`), with resize handling. Keep everything the panel does in plain functions that take arguments and return a result or throw. The button handlers are the only place that reads the selection and shows `alert()`. Expose the core functions on one `$.global` object, and skip building the UI when a test flag is set, so a test script can load the file and call the functions directly.

**A failed response looks like:**
- An `alert()` inside a core function, which blocks any automated test with a dialog nobody can click
- Core logic written inside `onClick` closures, so a test cannot call it
- Globals like `var comp` at the top level of the file

---

**Every action is one undo step**
Wrap every action that changes the project in `app.beginUndoGroup(name)` and `app.endUndoGroup()`, with the end in a `finally` block, so one Cmd+Z undoes the whole action and a thrown error never leaves an undo group open.

**A failed response looks like:**
- An action that takes twenty Cmd+Z presses to undo
- An undo group left open after an error

---

**Find effects and properties by match name, checked in AE**
Add and read effects and properties by match name (`"ADBE Effect Parade"`, `"ADBE Displacement Map"`, `"ADBE Ramp-0001"`), never by display name, which changes with AE's language and between versions. Don't guess match names from memory: when unsure, run a short script in AE that lists each property's `name`, `matchName` and value for the effect, and use what it prints. Dropdown values are 1-based indices. Check them the same way.

**A failed response looks like:**
- `addProperty("Displacement Map")` instead of the match name
- Writing a property index from memory without checking it in AE

---

**Rigs are stock effects, controlled from one place**
Build effects from AE's own effects, expressions and helper layers. Put every control the Designer will change (Slider, Point, Angle, Color, Checkbox controls) on one clearly named control layer, and drive everything else from those with expressions, so the look can be animated with normal keyframes. Expressions read the controls on their own layer (`effect("Angle")(1)`) wherever possible. When they must reach another layer, use a layer reference set by the script, not a layer name typed into the expression, since renaming the layer would break it. Mark generated helper layers (name prefix and layer comment) so a re-run can find and replace them, and delete only layers the tool made.

**A failed response looks like:**
- Baking computed numbers into effect properties instead of linking them to controls
- `thisComp.layer("Footage 1")` inside a generated expression
- Re-running the tool and stacking a second copy of the rig on top of the first

---

**Smooth maps need float bit depth**
Rigs that use a gradient as a map (Displacement Map, Gradient Ramp driving a lookup, smooth mattes) step and band in an 8-bit project, because a ramp across a whole frame has only 256 levels. Set `app.project.bitsPerChannel = 32` (or 16) when the tool applies such a rig, and say in the panel and the readme that it does so, since it changes the Designer's project setting.

**A failed response looks like:**
- A smear or displacement that comes out in visible steps because the project is 8-bit
- Changing the project's bit depth without telling the Designer

---

**Test by driving AE from the terminal, never in the Designer's project**
Check the result in AE yourself before handing over. Write a test `.jsx` that loads the tool with the test flag set, creates a new project with a synthetic source (a solid with Checkerboard or Gradient Ramp), calls the core functions, saves a frame with `comp.saveFrameToPng(time, file)` (check it exists with `typeof`, otherwise render one frame through the render queue), writes a log file, and closes the project without saving. Run it with `osascript -e 'with timeout of 60 seconds' -e 'tell application "Adobe After Effects <version>" to DoScriptFile POSIX file "<path>"' -e 'end timeout'`, then read the log and look at the PNG.
- Before the first run, ask the Designer to save their work and close any open dialog. Creating a new project replaces the open one, and an open dialog blocks every script.
- Don't trust what `osascript` returns. Write results and errors to a log file and read that.
- If a run times out or the log is empty, a dialog is probably open in AE, or the scripting file setting is off. Stop and ask the Designer to look, rather than sending more scripts.

**A failed response looks like:**
- Running a test script while the Designer has unsaved work open
- Sending script after script to an AE that is stuck on a dialog
- Handing over a rig that was never rendered once
- Judging the result from the script's return value instead of the saved frame

---

**Premiere gets a Motion Graphics template, not a panel**
Premiere's scripting cannot build these rigs. When the Designer wants a tool in Premiere, build the rig in AE, expose its controls in the Essential Graphics panel, add a Media Replacement placeholder for the clip it acts on, and export a `.mogrt`. Tell the Designer it may play back slowly in Premiere. Don't write a Premiere panel unless asked.

**A failed response looks like:**
- Starting a Premiere script to rebuild an AE rig
- Exporting a `.mogrt` without a Media Replacement placeholder, so the Designer can't drop their own clip into it
