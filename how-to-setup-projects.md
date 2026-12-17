# How to set up a new project with Up-Skill

---

## What this does

Up-Skill is a library of AI instruction files. When you start a new project, you pick the ones that apply. Rules that matter for every task go into `AGENTS.md`, the one file every AI assistant reads; the rest are installed as skills the AI reads only when a task needs them. From that point on the AI knows your rules.

---

## Step 1 — Fetch `/skill-me-up`

Open your new project's folder in VS Code (an empty folder is fine) and paste this into the chat panel (Copilot or Claude):

```
Run `mkdir -p .claude/skills/skill-me-up && curl -sL https://raw.githubusercontent.com/slowpulsestudio/up-skill/main/.claude/skills/skill-me-up/SKILL.md -o .claude/skills/skill-me-up/SKILL.md` in this project. Use curl, not a fetch tool — a fetch tool returns a summary, not the exact file. When it's done, tell me to open a NEW chat and run `/skill-me-up` there. Do not run it in this chat.
```

This always pulls the latest version straight from GitHub — no need to clone or copy this repo.

> **⚠️ Stop here and open a new chat before Step 2.** Slash commands are only registered when a chat starts. `/skill-me-up` was installed during this chat, so typing it here fails with *"The command isn't registered in this session"*.

---

## Step 2 — Run "Skill me up"

In a **new chat** (not the one from Step 1), type:

```
/skill-me-up
```

This always pulls the latest versions from GitHub, so any improvements made to Up-Skill will be included.

---

## Step 3 — Question time

The AI asks every choice from a fixed list as real interactive questions (buttons/checkboxes), and typed answers as plain chat questions. The question box shows 4 options at a time, so the choices come in three rounds:

**Round 1**
1. Project type (single-select): App or script, Web, Audio/Video

**Round 2**
2. The exact platform within the project type (single-select)
3. Which recommended skills you want (`git`, `testing`, `docs-style`; tick the ones to include)

**Round 3**
4. Checkboxes for each skill group that fits the platform (see the table below), each with a "None" option. A group with more than 3 skills is split into two questions, and if more than 4 questions apply they continue in a further round. Groups that don't fit the platform are not asked.

`workflow/general` and `workflow/architecture` are always included and never asked.

**Follow-ups**
- **`workflow/image-generation`** — which provider (buttons: OpenAI, Replicate, Stability AI)
- Then one chat message for any typed values that apply:
  - **`workflow/git`** — GitHub repo URL
  - **`workflow/figma-read-from-mcp`** or **`workflow/figma-write-to-canvas`** — Figma file URL
  - **`workflow/generative-video`** — Figma link to the reference images, saved to `.figma-references-url`

**Platforms — pick one:**

```
platform/ios
platform/chrome-extension
platform/python-mac
platform/python-website
platform/python-cli
platform/juce-vst3-plugin
platform/after-effects
platform/max-for-live
```

**Optional workflow skills, asked as checkboxes in groups, only for the platforms each group fits:**

| Group | Asked for | Skills |
|---|---|---|
| Design (two questions: Figma, Design) | `ios`, `python-mac`, `chrome-extension`, `python-website`, `juce-vst3-plugin`, `max-for-live` | `workflow/figma-read-from-mcp`, `workflow/figma-write-to-canvas`, `workflow/design-system-gallery`, `workflow/prototyping` |
| Web (two questions: Deploy, Web) | `python-cli`, `chrome-extension`, `python-website` | `workflow/vercel-publish`, `workflow/vercel-password`, `workflow/web-scraper`, `workflow/deep-linking` |
| Audio | `juce-vst3-plugin` (all three), `max-for-live` (all but `juce-ui-rendering`) | `workflow/dsp-prototyping`, `workflow/vst-midi-synth`, `workflow/juce-ui-rendering` |
| Visual & AI | `python-mac`, `python-cli`, `python-website`, `after-effects` | `workflow/image-generation`, `workflow/generative-video`, `workflow/footage-analysis` |

| Skill | When to include |
|---|---|
| `platform/ios` | Swift iOS app |
| `platform/chrome-extension` | Chrome browser extension |
| `platform/python-mac` | Python desktop app for Mac |
| `platform/python-website` | Python web app (FastAPI etc.) |
| `platform/python-cli` | Python local script/CLI tool |
| `platform/juce-vst3-plugin` | Building a VST3 audio plugin (JUCE/C++) |
| `platform/after-effects` | After Effects script panel or effect rig (ExtendScript) |
| `platform/max-for-live` | Ableton Max for Live device (Max/MSP, Gen~, MIDI or Live API) |
| `workflow/general` | Core execution rules — always included |
| `workflow/architecture` | General code structure rules — always included |
| `workflow/git` | Source control rules — included when ticked |
| `workflow/testing` | Testing standards — included when ticked |
| `workflow/docs-style` | Writing style rules for project docs; included when ticked |
| `workflow/figma-read-from-mcp` | If the project uses Figma for design (design → code) |
| `workflow/figma-write-to-canvas` | If the project uses Figma write-to-canvas / code → canvas skills |
| `workflow/vercel-publish` | If the project deploys to Vercel |
| `workflow/vercel-password` | Password gate for Vercel preview deployments |
| `workflow/image-generation` | If the project calls an AI image-generation API |
| `workflow/web-scraper` | If the project scrapes data from websites |
| `workflow/deep-linking` | If the project has tree navigation where every node must be linkable by URL |
| `workflow/prototyping` | If the project builds prototypes for UX research sessions |
| `workflow/dsp-prototyping` | If the project involves tuning audio/DSP algorithms before a real-time port |
| `workflow/generative-video` | If the project renders procedural or generative animation to video files |
| `workflow/design-system-gallery` | If the project is a component gallery for a shared design system |
| `workflow/juce-ui-rendering` | If the project implements Figma artwork as JUCE painting code (building the design system library itself, not consuming it) |
| `workflow/vst-midi-synth` | If the plugin is a played MIDI instrument (synth) rather than an effect |
| `workflow/footage-analysis` | If the tool scans footage for coloured or moving regions and draws graphics from them |

---

## Done

The agent will now:
1. Fetch the latest version of each skill. The always-loaded ones (`workflow/general`, `workflow/architecture`) go in full into the Up-Skill section at the top of `AGENTS.md`, with a one-line index of the others saying when to read each
2. Install every other selected skill into `.claude/skills/upskill-{category}-{name}/`, with any reference files it has
3. Copy any bundled files into the project (e.g. a UI component library)
4. Create `CLAUDE.md` containing just `@AGENTS.md`, so Claude reads the same file as Copilot and every other harness

That's it. Put any notes about this particular project in `AGENTS.md`, below the line that says `UP-SKILL:END`. `/skill-me-up` never changes anything there. Don't edit the `.claude/skills/upskill-*` folders: every run replaces them.

---

## Updating later

Whenever Up-Skill is updated with new or improved skills, just run `/skill-me-up` again. It will re-fetch everything, replace the Up-Skill section of `AGENTS.md` and reinstall the `.claude/skills/upskill-*` folders with the latest versions, leaving your project notes below the section alone. It asks before deleting the folder of a skill you've removed from `.skills`. Projects set up before `AGENTS.md` still have `master-skills.md` and `project-specific-agent-instructions.md`: the next run moves your notes into `AGENTS.md`, points `CLAUDE.md` at it and deletes both old files. Bundled files that already exist in your project will not be overwritten — you'll be warned about any conflicts so you can resolve them manually.

Some skills bundle their own extra slash commands alongside their other resource files — for example, `platform/juce-vst3-plugin` bundles `/build-vst3`, `/adopt-design-system` and `/system-my-design`. These are only installed in projects that selected that skill, the same way as any other bundled file.

---

## Upgrading a project set up before October 2026

Older projects keep their slash commands in `.github/prompts/`, which the Copilot harness ignores. Open the project in VS Code and paste this into the chat panel (Copilot or Claude), once:

```
Run `curl -sL https://raw.githubusercontent.com/slowpulsestudio/up-skill/main/migrate-to-skills.md` and follow the instructions it prints in this project. Use curl, not a fetch tool — a fetch tool returns a summary, not the exact file.
```

It removes the old prompt files, installs the new `/skill-me-up` and rebuilds the skills into `AGENTS.md`, moving any project notes across. Commit or stash any changes first. After that, run `/skill-me-up` as normal.

---

For skill authors, see [how-to-create-skills.md](how-to-create-skills.md).
