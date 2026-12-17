---
name: skill-me-up
description: Fetch the latest skills from the up-skill repo on GitHub, write the always-loaded skills and an index of the rest into AGENTS.md, install the on-demand skills into .claude/skills/, and copy any skill-bundled files into this project. Only run when the user types /skill-me-up.
disable-model-invocation: true
---

## Step -2 — Download a fresh repo snapshot

`raw.githubusercontent.com` is served through a CDN with a real ~5 minute cache that a cache-busting query string does **not** bypass — the cache key ignores query strings. The GitHub archive zip download below is not CDN-cached (`Cache-Control: max-age=0, private`) and is always current. So: download this zip once, at the very start of every run, and read every file needed by every later step from this one extracted snapshot. Never fetch individual files from `raw.githubusercontent.com` in this slash command.

There is never a reason to reuse a cached copy of this zip across runs — every run must hit the network fresh. Download it with a tool/method that cannot serve a locally-cached response (e.g. `curl -sL -H 'Cache-Control: no-cache' -H 'Pragma: no-cache'`, not a fetch tool that might return a cached page). If the tool you're using for downloads has its own cache, disable or bypass it for this request.

```
https://github.com/slowpulsestudio/up-skill/archive/refs/heads/main.zip
```

Extract it to a fresh temp location (do not reuse a temp directory from a previous run). Every path inside is prefixed with `up-skill-main/` (e.g. `up-skill-main/skills/platform/ios.md`).

## Step -1 — Self-update check

Read `.claude/skills/skill-me-up/SKILL.md` from the extracted snapshot (`up-skill-main/.claude/skills/skill-me-up/SKILL.md`).

Compare it to the current contents of `.claude/skills/skill-me-up/SKILL.md` in this project.

- **If they are identical:** continue to Step 0.
- **If they differ:** tell the user: *"There are updates available for `/skill-me-up`. Would you like me to update it now? You'll need to run `/skill-me-up` again after."*
  - If yes: overwrite `.claude/skills/skill-me-up/SKILL.md` with the fetched version and stop. Do not continue setup.
  - If no: continue to Step 0 with the current version.

`/system-my-design` is not universal tooling — it's a per-skill bundled resource (currently only for `platform/juce-vst3-plugin`) and is delivered by Step 2's normal `## Resources` handling. Do not fetch or install it here.

## Step 0 — Skills setup

Check whether a `.skills` file exists in the root of this project. Whichever branch applies determines the **run type** for the rest of this slash command — remember it for Step 5:

- `.skills` already exists → this run is a **refresh** (re-running `/skill-me-up` on an already-set-up project)
- `.skills` does not exist → this run is the **initial setup**

**If `.skills` exists:** read it. It contains a list of skill names, one per line. Skip blank lines and any line starting with `#`.

**If `.skills` does not exist:** ask the questions below in this order and no more than needed: platform and workflow skills (three calls of the question tool), then the image provider if it applies, then one plain-chat message for all typed values together. Wait for each answer before the next message.

Question rules:

- Choices from a fixed list are always asked with the interactive question tool (buttons and checkboxes), never as a numbered list in chat. The tool takes 2 to 4 options per question and at most 4 questions per call, so fit the list to that as set out below.
- Typed answers (URLs, paths) are never asked with the interactive question tool. Ask them as plain chat messages and wait for the reply.
- Every option in the tool is a real skill name or a real value from the lists below, with two exceptions: the project type in the platform question, which is a category, and the "None" option on every multi-select question. Never add options like "I'll paste it", "Skip" or "Later". Never add "Other": the tool already supplies it.
- Every multi-select question ends with a "None" option, so nothing is a forced choice. Choosing "None" means nothing from that question. If "None" is ticked together with other options, ignore "None". Because "None" counts toward the limit of 4, a multi-select question lists at most 3 real options. When a group has more skills than that, split it into more questions, each with its own "None", rather than moving skills between groups. Single-select questions have no "None", since one answer is required.
- Never re-ask a question that has been answered. If an answer is ambiguous or lacks the required data, ask once in plain chat for what is missing, in one short sentence. Do not ask the same question again in the tool.
- Keep question text short. No hints, no apologies, no instructions about how to use the tool (for example "choose Other and type it").

`workflow/general` and `workflow/architecture` are the core rules every project gets, so they are always included and never asked.

**Call 1.** One call with one question:

1. **Project type** (single-select, header "Project type"). There are 8 platforms and the tool shows 4 options, so ask the category first:
   - **App or script** → `platform/ios` — Swift iOS app; `platform/python-mac` — Python desktop app for Mac; `platform/python-cli` — Python local script/CLI tool
   - **Web** → `platform/chrome-extension` — Chrome browser extension; `platform/python-website` — Python web app (FastAPI etc.)
   - **Audio/Video** → `platform/juce-vst3-plugin` — Building a VST3 audio plugin (JUCE/C++); `platform/max-for-live` — Ableton Max for Live device (Max/MSP, Gen~, MIDI or Live API); `platform/after-effects` — After Effects script panel or effect rig (ExtendScript)

**Call 2.** One call with two questions, asked straight after the project type:

2. **Platform** (single-select, header "Platform"): the platforms in the category chosen in question 1, as listed above.
3. **Recommended** (multi-select, header "Recommended", question "Which recommended skills do you want?"). Options: `workflow/git` — source control rules; `workflow/testing` — testing standards; `workflow/docs-style` — writing style rules for human-readable project docs; None. Ticked skills are included, exactly like every other question. Never phrase a question so that ticking means excluding.

**Call 3.** One call with a multi-select question for each skill question that applies to the chosen platform, using the table below, each ending with a "None" option. Ask only those, and never one the platform doesn't list. The tool takes 4 questions per call, so if more than 4 apply, ask the first 4 in call 3 and the rest in a call 4:

| Platform | Question groups asked |
|---|---|
| `platform/ios` | Design |
| `platform/python-mac` | Design, Visual & AI |
| `platform/python-cli` | Web, Visual & AI |
| `platform/chrome-extension` | Design, Web |
| `platform/python-website` | Design, Web, Visual & AI |
| `platform/juce-vst3-plugin` | Design, Audio |
| `platform/max-for-live` | Design, Audio |
| `platform/after-effects` | Visual & AI |

The groups. Design and Web have 4 skills each, so each is asked as two questions. Every question has the header shown:
- **Design**, asked as two questions:
  - Header "Figma": `workflow/figma-read-from-mcp` — Figma, design → code direction; `workflow/figma-write-to-canvas` — Figma write-to-canvas / code → canvas; None
  - Header "Design": `workflow/design-system-gallery` — component gallery for a shared design system; `workflow/prototyping` — prototypes for UX research sessions; None
- **Web**, asked as two questions:
  - Header "Deploy": `workflow/vercel-publish` — the project deploys to Vercel; `workflow/vercel-password` — password gate for Vercel preview deployments; None
  - Header "Web": `workflow/web-scraper` — scrapes data from websites; `workflow/deep-linking` — tree navigation where every node must be linkable by URL; None
- **Audio**, header "Audio", with the options depending on the platform:
  - `platform/juce-vst3-plugin`: `workflow/dsp-prototyping` — tuning audio/DSP algorithms before a real-time port; `workflow/vst-midi-synth` — a played MIDI instrument (synth) rather than an effect; `workflow/juce-ui-rendering` — Figma artwork as JUCE painting code (building the design system library itself, not consuming it); None
  - `platform/max-for-live`: `workflow/dsp-prototyping` — tuning audio/DSP algorithms before a real-time port; `workflow/vst-midi-synth` — a played MIDI instrument (synth) rather than an effect; None. `workflow/juce-ui-rendering` is JUCE only, so never show it for Max for Live.
- **Visual & AI**, header "Visual & AI": `workflow/image-generation` — calls an AI image-generation API; `workflow/generative-video` — renders procedural or generative animation to video files; `workflow/footage-analysis` — scans footage for coloured or moving regions and draws graphics from them; None

The `.skills` order is the selected platform skill first, then the workflow skills in this canonical order, leaving out any that weren't selected: `general`, `architecture`, `git`, `testing`, `docs-style`, `web-scraper`, `deep-linking`, `prototyping`, `figma-read-from-mcp`, `figma-write-to-canvas`, `vercel-publish`, `vercel-password`, `image-generation`, `dsp-prototyping`, `generative-video`, `design-system-gallery`, `juce-ui-rendering`, `vst-midi-synth`, `footage-analysis`.

3. **Follow-up values.** If `workflow/image-generation` was selected, first ask the provider with the question tool: one single-select question, header "Provider", options OpenAI (DALL·E / gpt-image), Replicate and Stability AI, and record the answer as the provider. Then send one plain-chat message that asks for all the values below that apply to the selected skills, together, not one at a time. Skip any for skills that weren't selected:

   - **`workflow/git`** — *"What is the GitHub repo URL for this project? Paste it, or say 'skip'."*
   - **`workflow/figma-read-from-mcp`** or **`workflow/figma-write-to-canvas`** — *"What is the Figma file URL for this project? Paste it, or say 'later'."* Save a pasted URL to `.figma-url` in the project root. On 'later', reply: *"No problem — paste the Figma URL in this chat whenever you're ready and I'll save it to `.figma-url`."* then continue setup. When the user later pastes a URL starting with `https://www.figma.com/`, write it to `.figma-url`.
   - **`workflow/generative-video`** — *"What is the Figma link to your reference images? Paste it, or say 'later'."* Save a pasted link to `.figma-references-url` in the project root. On 'later', reply: *"No problem — paste the Figma link to your reference images in this chat whenever you're ready and I'll save it to `.figma-references-url`."* then continue setup. When the user later pastes a URL starting with `https://www.figma.com/`, write it to `.figma-references-url`.

   Only ask one Figma file URL question even if both `workflow/figma-read-from-mcp` and `workflow/figma-write-to-canvas` were selected. The reference images question is separate: always ask it when `workflow/generative-video` is selected, and never write its answer to `.figma-url`. If both answers were deferred and the user later pastes a Figma URL, ask which one it is before saving it.

   If a reply is missing a requested value or is ambiguous, ask once in plain chat, in one short sentence, for only what is missing.

   **A failed response looks like:**
   - Asking the platform, workflow skills or image provider as a numbered list in chat instead of with the question tool
   - Offering placeholder options such as "I'll paste it", "Skip" or "Later" in the interactive question tool
   - A multi-select question with no "None" option, or with 4 real options so that "None" doesn't fit
   - Moving skills between groups to make room instead of splitting the question
   - Dropping a platform or workflow skill because the list was longer than 4
   - Asking a skill group that the chosen platform doesn't list, such as Audio skills for an iOS app
   - Asking the platform later than call 2
   - A question where ticking an option excludes it, such as "Leave out any of these?"
   - Showing `workflow/juce-ui-rendering` for any platform other than `platform/juce-vst3-plugin`
   - Asking `workflow/general` or `workflow/architecture` as a choice
   - Asking for a URL or other free text through the option tool
   - Asking the same question twice

   Once all questions are answered, write the `.skills` file with the standard comment header followed by the chosen skills, one per line — the selected platform skill first, then the workflow skills in the canonical order given above (so `workflow/general` comes first among them):

   ```
   # This file is only a pseudo-import list for the Up-Skill mechanism — like a
   # requirements.txt for skills. It just names reusable skill files to fetch.
   # It carries NO information about what this project actually is or does.
   # The project's real identity, purpose, and requirements come from the
   # original build/meta-prompt used to create it — not from this file, and
   # not from the generated section of AGENTS.md. Never infer project intent from
   # the skill names listed below.
   ```

Do not proceed to Step 1 until the `.skills` file exists and the skill list is confirmed.

## Step 0b — Git setup (if applicable)

If `workflow/git` is in the skills list, check whether a git remote is already configured by running `git remote get-url origin`.

- If a remote **is already set**, skip this step entirely.
- If **no remote is set** and a repo URL was provided in Step 0, then:
  1. Run `git init` if the folder is not already a git repository
  2. Run `git remote add origin {url}`
  3. Confirm the remote was set successfully before continuing
- If **no remote is set** and the user was already asked for the URL in Step 0 and said 'skip', do not ask again; skip this step.
- If **no remote is set** and the URL was never asked (the run is a refresh, so Step 0 asked nothing), ask once in plain chat: *"What is the GitHub repo URL for this project? Paste it, or say 'skip'."* then follow the steps above.

Do not proceed to the next step until this is resolved.

## Step 0c — Connect Figma MCP (if applicable)

If `workflow/figma-read-from-mcp`, `workflow/figma-write-to-canvas` or `workflow/generative-video` is in the skills list, the Figma MCP server must be connected before continuing. If more than one of these skills is selected, this only needs to happen once — do not repeat it.

First check whether it's already connected: call `get_metadata` on the file in `.figma-url`, or in `.figma-references-url` if there is no `.figma-url` (or a lightweight `use_figma` read). If real data comes back, the connection already works — skip the walkthrough below.

If it does not work, walk the user through connecting via Figma's own UI. Never write or edit `mcp.json` by hand, never use VS Code's "Add MCP Server" command, and never consider a non-cloud/local server address:

1. Open the Figma desktop app (or figma.com), open the target file, and switch to **Dev Mode**.
2. Open the **MCP** panel and go to **Clients**.
3. Next to **Visual Studio Code**, click **+** / **Get Figma integration**.
4. Figma auto-installs the integration, opens VS Code, and completes the connection automatically — no config file, no copy-pasted URL, no command palette steps.

After the walkthrough, call `get_metadata` again to confirm the connection now works before continuing to Step 1.

## Step 1 — Build the three skill levels

Skills load in three levels, so the agent's context holds only what the current task needs:

1. **Always loaded:** the generated section of `AGENTS.md`. It holds the full text of every `load: always` skill, plus a one-line index of every other skill saying when to read it.
2. **Loaded when a task matches:** each `load: on-demand` skill, installed as `.claude/skills/upskill-{category}-{name}/SKILL.md`. Claude and Copilot also discover these on their own from the `description` line; other harnesses find them through the index in `AGENTS.md`.
3. **Loaded when a level 2 skill says so:** the files in that skill's `references/` folder.

`AGENTS.md` in the project root is the one instruction file every harness reads. It never uses `@` imports: only Claude follows `@` lines, and Copilot, Codex and other harnesses would load nothing but the import lines themselves. Levels 2 and 3 are plain file reads by path, which every harness can do.

### Step 1a — Read each skill

For each skill name, read the corresponding skill file from the extracted snapshot downloaded in Step -2, at `up-skill-main/skills/{skill-name}.md`. If a skill name has no matching file in the snapshot, treat it as a failed fetch for the Step 4 report.

Each skill file starts with YAML frontmatter between two `---` lines, holding:
- `load`: `always` or `on-demand`
- `description`: what the skill covers and when to read it

Split each file into its frontmatter and its body (everything after the closing `---`, with leading blank lines removed). Remove the `## Resources` section from the body, from its heading to the next `## ` heading or the end of the file; it is read by Step 2, not by the agent. If a file has no frontmatter, treat it as `load: always` and use the whole file as the body.

Each on-demand skill's **folder name** is `upskill-` followed by the skill name with `/` replaced by `-`, e.g. `workflow/git` becomes `upskill-workflow-git`.

### Step 1b — Install the on-demand skills

For each `load: on-demand` skill, in `.skills` order:

1. Write `.claude/skills/{folder name}/SKILL.md` with exactly this content:
   ```
   ---
   name: {folder name}
   description: {description from the skill's frontmatter}
   ---

   <!-- Generated by /skill-me-up from up-skill's {skill-name}. Every run replaces this folder; put project notes in AGENTS.md below UP-SKILL:END. -->

   {body}
   ```
2. Copy every file under `up-skill-main/skills/{skill-name}/references/` in the snapshot to `.claude/skills/{folder name}/references/`, keeping relative paths. Most skills have no `references/` folder; skip this for those.
3. Delete any file in `.claude/skills/{folder name}/references/` that the snapshot no longer has.

These folders are generated, like the marked section of `AGENTS.md`, so overwrite them without asking.

Then look for stale folders: every `.claude/skills/upskill-*` folder that no longer matches an on-demand skill (its skill was removed from `.skills`, or switched to `load: always`). If there are any, list them and ask the user before deleting them. Never touch a `.claude/skills/` folder without the `upskill-` prefix: those are `/skill-me-up` itself, slash commands installed by Step 2, or the user's own.

**A failed response looks like:**
- Writing an on-demand skill's body into `AGENTS.md` as well as into its `SKILL.md`
- Copying the up-skill frontmatter (`load:`) into the installed `SKILL.md` instead of the `name`/`description` header above
- Leaving a `## Resources` section in an installed `SKILL.md` or in `AGENTS.md`
- Deleting a `.claude/skills/` folder that doesn't start with `upskill-`

### Step 1c — Write the generated section of AGENTS.md

Build the section from:
1. The bodies of every `load: always` skill, in `.skills` order, with a blank line between each.
2. If there is at least one on-demand skill, this index, with one line per on-demand skill in `.skills` order:
   ```
   ## On-demand skills

   Each skill below is installed in `.claude/skills/`, and its line says when it applies. Before starting any task, check this list. For every skill whose line matches the task, read its `SKILL.md` in full before doing the work, and follow it. Read a skill's `references/` files only when its `SKILL.md` tells you to. Don't read skills that don't match the task. When a skill mentions another skill by name, such as `workflow/docs-style`, find it in this list.

   - `{skill-name}` (`.claude/skills/{folder name}/SKILL.md`): {description}
   ```

Wrap the result in these two marker lines:

```
<!-- UP-SKILL:START — generated by /skill-me-up from .skills. Every run replaces everything between these markers; put project notes below UP-SKILL:END. -->
{always-loaded skill bodies}

{on-demand skill index}
<!-- UP-SKILL:END -->
```

Then write it into `AGENTS.md`:

- **`AGENTS.md` doesn't exist:** create it with the marked section, a blank line, then this project section:
  ```
  # Project-specific instructions

  <!-- Add project-specific notes here — design decisions, constraints, what's
       being tested, known issues, personas, edge cases, anything the AI should
       know about this particular project that isn't covered by the skills above.
       /skill-me-up never changes anything below UP-SKILL:END. -->
  ```
- **`AGENTS.md` has exactly one `UP-SKILL:START` line and one `UP-SKILL:END` line after it:** replace those two lines and everything between them with the new marked section. Leave everything outside the markers exactly as it is.
- **`AGENTS.md` exists with no markers:** its content was written by the user or another tool. Put the marked section and a blank line at the very top, and keep the existing content below it unchanged.
- **The markers are broken** (only one of them, more than one of either, or `END` before `START`): stop, show the user the marker lines you found, and ask how to fix them. Never guess where the generated section ends.

**A failed response looks like:**
- Writing `@` import lines into `AGENTS.md` instead of the skill content
- Writing any skill's frontmatter into `AGENTS.md`
- Leaving an on-demand skill out of the index, or listing it without its `SKILL.md` path
- Changing, reformatting or reordering anything outside the markers
- Overwriting the whole of `AGENTS.md` and losing the project-specific section
- Writing the skills to `master-skills.md`, which is no longer used

## Step 2 — Copy skill-bundled files

For each skill, take the exact skill-file content you already fetched from the Step -2 snapshot in Step 1, and scan *that fetched content* for a `## Resources` section — never a workspace search tool (e.g. grep across the current project), and never a re-fetch. This project's workspace has no `skills/` folder to search, so a workspace-scoped search always finds nothing and silently skips bundling even when the fetched skill file has a `## Resources` section. If a skill's fetched content has no `## Resources` section, skip this step for that skill.

The `## Resources` section contains directory copy mappings, one per line, in the format:

```
source-folder/ -> dest-folder/
```

- `source-folder/` is a path relative to `skill-resources/{skill-name}/` in the up-skill repo
- `dest-folder/` is the destination path relative to this project's root

For each mapping, extract from the snapshot already downloaded in Step -2 (do not download the zip again):
1. Extract only the files whose path within the zip starts with `up-skill-main/skill-resources/{skill-name}/{source-folder}/`
2. Write each extracted file to `{project-root}/{dest-folder}/{relative-path}`, where `relative-path` is the portion after `up-skill-main/skill-resources/{skill-name}/{source-folder}/`. Create any necessary directories.
3. If a file already exists at the destination and its content differs, show the user what changed and ask whether to update it. If they decline, leave the existing file untouched. Never overwrite without asking.

Reuse the single Step -2 snapshot for all resource mappings across all skills.

## Step 3 — Point CLAUDE.md at AGENTS.md and retire the old files

**`CLAUDE.md`** holds a single import, so Claude loads `AGENTS.md`:

```
@AGENTS.md
```

Recent Claude Code reads `AGENTS.md` on its own, but only when there is no `CLAUDE.md` or `CLAUDE.local.md`, and not at all in some sessions (older versions, or the built-in `AGENTS.md` plugin turned off). The import covers every case, and Claude never reads `AGENTS.md` twice because of it. Copilot reads `AGENTS.md` at the project root directly.

- **`CLAUDE.md` doesn't exist:** create it with just that line.
- **`CLAUDE.md` exists:** delete any of these old lines — `@master-skills.md`, `@project-specific-agent-instructions.md` and `Read master-skills.md and project-specific-agent-instructions.md for your operating instructions.` — and put `@AGENTS.md` on the first line if it isn't already there, with anything else in the file below it. If anything else is left in the file, it only reaches Claude: show it to the user and ask whether to move it to the end of the project section in `AGENTS.md`. If yes, move it there and leave `CLAUDE.md` with just `@AGENTS.md`. If no, leave it in place.

Do not create `.github/copilot-instructions.md`. Copilot reads `AGENTS.md` directly.

**Old files from earlier versions of Up-Skill:**

- **`project-specific-agent-instructions.md`:** take everything in it except its `# Project-specific agent instructions` heading and Up-Skill's placeholder comment. If anything is left, add it to the end of the project section of `AGENTS.md` (replacing the placeholder comment there, if that is all the section holds), word for word. Then delete the file.
- **`master-skills.md`:** it was generated, and Step 1 has replaced it. Delete it.

**A failed response looks like:**
- Leaving `@master-skills.md` or `@project-specific-agent-instructions.md` in `CLAUDE.md`, which now point at files that don't exist
- Deleting `project-specific-agent-instructions.md` before its content is in `AGENTS.md`
- Rewording, summarising or reordering the user's project notes while moving them
- Moving extra `CLAUDE.md` content into `AGENTS.md` without asking

## Step 4 — Report

When done, report:
- Which skills were fetched successfully, split into always-loaded skills and on-demand skills
- The line count of the new skills section in `AGENTS.md`
- Which `.claude/skills/upskill-*` folders were installed or updated, how many reference files each has, and which stale folders were deleted or kept
- Any skills that failed to fetch (404 or network error)
- Which bundled files were copied (grouped by skill), and any that were skipped due to conflicts
- Whether `AGENTS.md` and `CLAUDE.md` were created or updated, what was moved into `AGENTS.md` from `project-specific-agent-instructions.md` or `CLAUDE.md`, and which old files were deleted
- If `platform/juce-vst3-plugin` is selected: whether `Input/`, `Output/` and the six project docs (including `presets.md` and `visualizer.md`) were created or already existed
- If `workflow/generative-video` is selected: whether `Output/` and `References/` were created or already existed, and whether both are in `.gitignore`

## Step 4b — VST3 project scaffold (platform/juce-vst3-plugin only)

If `platform/juce-vst3-plugin` is the selected platform skill, scaffold the following now, before the git commit/push question in Step 5, so it's included in that first commit. Skip this step entirely for every other platform.

**Folders:** create empty `Input/` and `Output/` folders at the project root if they don't already exist (`Input/` for source audio test files, `Output/` for rendered/bounced results), and add both to `.gitignore` if not already present; these are local working state, not project source.

**Docs:** create the following six files at the project root if they don't already exist. Never overwrite a file that's already there. These are committed, not gitignored, since they're project documentation rather than working state. Use the actual project name in place of `<Project Name>`, and follow the style rules in `workflow/docs-style` for anything you write into them.

`visualizer.md` is scoped here only because `platform/juce-vst3-plugin` is the only scaffold step that currently exists; the spec it describes (an animated display driven by live app/DSP state) isn't conceptually JUCE-specific, and any project with that kind of display would want it. If a future skill adds its own scaffold step for a non-JUCE platform, move `visualizer.md`'s creation there (or to a shared step) rather than assuming it belongs to JUCE.

Each template starts with an `<!-- UP-SKILL SCAFFOLD PLACEHOLDER -->` marker comment. When real content is later written into one of these files, delete the entire placeholder block (marker comment and all) rather than writing new content above or below it; a file must never contain both the placeholder and real content at once. When linking between these files, use the literal filenames below (`dsp-maths.md`, `nomenclature.md`, `presets.md`, `visualizer.md`), not a remembered name like `maths.md` from a different project's convention. Every heading written into these files must have real content under it before the file is considered done; never leave a trailing heading with nothing underneath. A refresh run creates any of the six that are missing and never overwrites one that exists.

**`readme.md`**
```
<!-- UP-SKILL SCAFFOLD PLACEHOLDER -->
# <Project Name>

## <One-line concept>

<!-- The concept in plain English, the architecture/mechanism overview, and
     how to build and validate the plugin. -->

Point to [dsp-maths.md](dsp-maths.md) for the actual transfer functions;
where the two disagree, the code is unfinished. Point to
[nomenclature.md](nomenclature.md) for what each control means, to
[presets.md](presets.md) for the named presets and to
[visualizer.md](visualizer.md) for the animated display.
```

**`dsp-maths.md`**
```
<!-- UP-SKILL SCAFFOLD PLACEHOLDER -->
# <Project Name>: Mathematical Model

## 1. Purpose

This document defines the mathematical foundations of <Project Name>: the
transfer functions and formulas the prototype and the real-time port both
have to agree with. Add one heading per mechanism/engine as the design
solidifies.

### Central equations

<!-- The key equations as display math ($$ blocks), each with a bold label
     and one plain line. Collected here, with the detail in the numbered
     sections below. -->

## 2. Control maps

<!-- A padded table of the control maps with columns Control, Model value
     and Map. Plain text in the cells, cells of 40 characters or fewer, any
     note in a sentence under the table. -->
```

**`dsp-testing.md`**
```
<!-- UP-SKILL SCAFFOLD PLACEHOLDER -->
# <Project Name>: Testing Specification

## 1. Testing Philosophy

<!-- What layers of testing exist for this project (behavioural prototype
     checks, a numerical comparison harness, a DSP/state/plugin validation
     suite), what each layer can and cannot prove and current known gaps.
     Distinct from the shared workflow/testing.md skill, which is
     general-purpose rather than specific to this plugin. -->
```

**`nomenclature.md`**
```
<!-- UP-SKILL SCAFFOLD PLACEHOLDER -->
Glyphs and transfer functions are in [dsp-maths.md](dsp-maths.md).

### <Group name>

| Glyph | Name |
| ----- | ---- |

<!-- One row per control or quantity, grouped under thematic headings. Pad
     the columns. Add a Status column only if some entries are not
     implemented, abstract or conceptual. -->
<!-- Under each table, one bullet per row written "**NAME:** meaning",
     keeping any note in italics. -->
```

**`presets.md`**
```
<!-- UP-SKILL SCAFFOLD PLACEHOLDER -->
# <Project Name>: Presets

Named starting points for <Project Name>. Control values are positions from
0 to 100 and are tuned by listening, so expect them to change. What each
control means is in [nomenclature.md](nomenclature.md).

<!-- One or two sentences on the idea the set of presets follows and how it
     maps to the sound. -->

## What a preset stores

<!-- Which controls a preset stores, which it never stores (Input and
     Output section controls; Randomise never moves them either), that
     Default comes first as the neutral baseline, and what any shorthand in
     the table means. -->

## Presets

<!-- A padded table: preset name, any choice parameter, then one
     right-aligned numeric column per preset-defining control (separator row
     uses --:). No prose column, cells of 40 characters or fewer, rows no
     wider than 110 characters. Default first. One table per group of
     presets, each under its own heading. -->

## What each one means

<!-- One plain-English bullet per preset, in table order, written as
     "**Name:** description". -->
```

**`visualizer.md`**
```
<!-- UP-SKILL SCAFFOLD PLACEHOLDER -->
# <Project Name>: Visualizer

The spec for the plugin's animated display. Glyphs and transfer functions
are defined in [dsp-maths.md](dsp-maths.md), control meanings are in
[nomenclature.md](nomenclature.md) and the named settings are in
[presets.md](presets.md).

## 1. Scope

<!-- What the display depicts and what it does not claim to simulate. Note
     that the visualizer is a Slow Pulse Studio concept shared across
     plugins, and that this plugin's own mappings are in section 3. -->

## 2. Core principle

The display draws the structure the DSP is actually running, driven by the
same state the audio is driven by. It is an instrument, not an ornament.

A display fed from a free-running frame counter looks right on day one and
drifts out of correspondence with the audio straight away. Every animated
quantity must trace back to a real DSP value: a state that moved, a tap
that fired, a mode that changed pitch or a control the user turned.

**Consequences of this principle:**
* If a control has no visible effect, that is evidence the control may be
  inert. The display doubles as a liveness check.
* If the display and the audio disagree, the display is the bug report.
* Anything that cannot be traced to a DSP value does not get drawn.
* Phases come from states and never from clocks.

## 3. Visual language

### 3.1 Geometry

<!-- The picture and its geometry, with the equations in display math. -->

### 3.2 DSP state to visual state

<!-- A padded table with two columns, DSP source and Drawn as, each cell 40
     characters or fewer and in plain text. One row per quantity that is
     drawn. Under it, one bullet per row written "**DSP source:** full
     description", with any LaTeX there. -->

## 4. Implementation constraints

**Threading.** The audio thread cannot paint, allocate or lock. State
crosses to the UI through a lock-free FIFO and painting happens on the
message thread on a timer.

**Paint cost.** Measure it with an offscreen bench and record milliseconds
per frame and headroom at 60 fps. Do not assume it. Decide on
juce::OpenGLContext only from that measurement.

**Persistence.** The previous frame is kept in a back buffer and faded by a
semi-transparent rectangle. The opacity comes from a DSP value. There is no
hard frame reset.

**Design system.** Every colour, line weight, spacing value and font comes
from the shared design system's tokens and never from a literal. The
background may use juce::Colours::black directly because the palette
carries no pure black; record it as a known deviation.

## 5. Reference images and designs

<!-- Link reference images and Figma frames here as they are produced. When
     a Figma file is used, the URL belongs in .figma-url at the project
     root, and workflow/figma-read-from-mcp needs adding to .skills before
     the design can be read into code. -->

## 6. Open questions

<!-- Decisions still to be made, each as a bullet. -->
```

## Step 4c — Generative video scaffold (workflow/generative-video only)

If `workflow/generative-video` is in the skills list, scaffold the following now, before the git commit/push question in Step 5, so it's included in that first commit. Skip this step entirely if it isn't selected. This runs on every run, initial setup and refresh alike, so a project that is missing either folder gets it back.

**Folders:** always create empty `Output/` and `References/` folders at the project root if they don't already exist (`Output/` for rendered videos, sidecars, contact sheets and cut lists; `References/` for the reference images downloaded from the link in `.figma-references-url`), and add both to `.gitignore` if not already present. These are local working state, not project source. If `Output/` was already created by Step 4b, don't create it again and don't add a second `.gitignore` entry for it.

**A failed response looks like:**
- Leaving `References/` to be created later, when the first reference image is downloaded
- Creating either folder without adding it to `.gitignore` in the same run
- Adding a duplicate `.gitignore` line for a folder that is already listed

## Step 5 — Post-setup actions (ask in order, only if applicable)

Ask the following questions one at a time, only for the skills that are active. Skip any that aren't.

**If `workflow/git` is active:**
Use the run type determined in Step 0 to phrase the question and commit message — never call a refresh an "initial setup":
- **Initial setup run:** *"Would you like me to commit and push this initial setup to GitHub?"* If yes: stage all files, commit with the message `Initial project setup`, and push to origin.
- **Refresh run:** *"Would you like me to commit and push this skills refresh to GitHub?"* If yes: stage all files, commit with the message `Refresh skills via /skill-me-up`, and push to origin.
- If no: skip.

If a push happened, end the whole run (after any Vercel question below) with the one-line `/clear` offer from the "Offer a fresh context after every push" rule in `workflow/git`.

**A failed response looks like:**
- Asking "commit and push this initial setup" on a refresh run where `.skills` already existed before this run

**If `workflow/vercel-publish` is active** (ask after the git question is resolved):
Check whether `.vercel/project.json` exists in the project root.

- **If it exists:** Vercel is already connected — skip this question entirely.
- **If it does not exist:** ask: *"Would you like me to walk you through setting up auto-publish from your GitHub repo to Vercel?"*
  - If yes: guide the user through connecting the repo to Vercel for automatic deploys, one step at a time.
  - If no: skip.
