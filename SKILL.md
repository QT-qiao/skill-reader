---
name: skill-reader
description: Reverse-engineer an existing Claude Code skill back into a structured prompt and generate reverse prompts for every supporting file (scripts→input/output/function/workflow, templates→purpose/structure/key-elements). Use when the user wants to decompile, reverse, or extract the "recipe" from a skill, understand how a skill was built, migrate or backup a skill, or reproduce a skill via skill-creator. Trigger when user says 反推 skill, skill 还原, 逆向 skill, decompile skill, reverse engineer a skill, or points at a skill directory and asks to analyze/extract/reproduce it.
---

# Skill Reader

Reverse-engineer an existing skill into a complete, reproducible prompt + all supporting files — the inverse of skill-creator.

## Core principle: read-only, no omissions

This skill is a **pure read operation**. Never modify the skill being analyzed — not its SKILL.md, not its scripts, not its references, not any file or directory within it. All output goes to a separate output directory.

The output must be complete enough that skill-creator can reproduce the original skill. Every file, every rule, every workflow step must be captured. When in doubt, include it.

## Language detection

Before starting, detect the language the user is using:
- **Chinese input** → all generated prompts in Chinese
- **English input** → all generated prompts in English
- **Mixed/ambiguous** → ask, or default to the language of the most recent message

## Step 1: Locate and scan the target skill

1. Identify the target skill — user may provide a path, a skill name, or a directory reference
2. Verify `SKILL.md` exists in the target directory. If not, refuse and tell the user this is not a valid skill directory
3. Read `SKILL.md` in full — frontmatter and body. Do not skim, do not summarize prematurely
4. Recursively scan the **entire directory tree** using `find` or equivalent. Do not assume the skill only contains `scripts/`, `references/`, `assets/`, `evals/`, or `agents/` — it may have custom directories like `eval-viewer/`, or root-level files like `LICENSE.txt`. Everything matters

## Step 2: Output file structure and ask for granularity (blocking gate)

After scanning, output the file structure tree to the user in a clear, readable format. Then **ask the user to choose the analysis granularity**. This is a blocking gate — do not proceed until the user answers.

Present these options:

1. **仅主 SKILL.md** — Analyze only SKILL.md and generate the main reverse prompt. No supporting files are processed. Fastest, captures the core workflow and rules.
2. **主 SKILL.md + 参考文档 (.md)** — Analyze SKILL.md + all `.md` reference/agent files under `references/`, `agents/`, and root-level `.md` files. Each gets a dual-track `-prompt.md`.
3. **主 SKILL.md + 参考文档 + 脚本** — Above + all scripts (`.py`, `.sh`, `.js`, `.ts`, `.R`, etc.). Script reverse prompts include input/output/function/workflow.
4. **完整分析（全部文件）** — Full dual-track for every file: SKILL.md, all `.md` references/agents, all scripts, all assets (images, templates, data files, etc.), all config files, all evaluators. The complete round-trip package.

Also ask: **"输出目录名称？"** — default is `{skill-name}-prompt/` under the current working directory. User may override the name or path.

Wait for the user's answers before proceeding. Do not generate any output files until granularity and output path are confirmed.

## Step 3: Create output directory and build the main reverse prompt

1. Create the output directory at the confirmed path
2. Create `{skill-name}-prompt.md` inside it

Create `{skill-name}-prompt.md` covering at minimum these 7 chapters (from the skill creation template):

1. **基本信息 / Basic Information** — name, one-line description, trigger scenarios
2. **目标用户 & 使用场景 / Target Users & Use Cases** — who uses this, typical scenarios
3. **核心功能 / Core Features** — input, output, core workflow steps, key capabilities
4. **规则与约束 / Rules & Constraints** — must-follow rules, prohibited behaviors, style, quality, boundary limits
5. **工具与依赖 / Tools & Dependencies** — required tools/libraries, environment, fallback
6. **参考示例 / Reference Examples** — ideal output, counter-examples, usage examples
7. **特殊考虑 / Special Considerations** — relationship to other skills, persistent memory, other notes

The 7 chapters are a **floor, not a ceiling**. If SKILL.md contains details that don't fit neatly into these chapters — platform-specific instructions (e.g., Claude.ai vs Cowork differences), specialized agent definitions, unusual workflow patterns — include them anyway. Create additional sections as needed. The rule is: **nothing from SKILL.md gets dropped**.

When extracting from SKILL.md:
- Preserve the exact workflow steps, not a summary
- Keep all rules and constraints verbatim where possible
- Infer design intent: why was this rule written? What problem does it solve?
- Mark inferences with `（推断）` / `(inferred)`
- Mark genuinely unknown information as `[无对应内容]` / `[Not covered]`

## Step 4: Process supporting files according to granularity (dual-track)

Process only the files that fall within the user's chosen granularity level. For each selected file (except SKILL.md itself), produce two outputs side by side:

**Granularity 1 (仅主 SKILL.md):** Skip this step entirely — no supporting files are processed.

**Granularity 2 (主 SKILL.md + 参考文档):** Process only `.md` files in `references/`, `agents/`, and root-level `.md` files (like `README.md`). Skip scripts, assets, images, and other file types.

**Granularity 3 (主 SKILL.md + 参考文档 + 脚本):** Process all `.md` reference/agent files + all script files (`.py`, `.sh`, `.js`, `.ts`, `.R`, etc.). Skip assets, images, and other non-code files.

**Granularity 4 (完整分析):** Process **every file** in the skill directory (except SKILL.md itself).

### Track A: Copy the original file verbatim

Preserve the exact directory structure. Never modify file contents.

### Track B: Generate a reverse prompt

Place `{filename}-prompt.md` next to each original file. Content depends on file type:

**Scripts** (`.py`, `.sh`, `.js`, `.ts`, etc.):
Read the source code, then write a prompt that covers at minimum:
- **输入 / Input**: What arguments, stdin, files, or environment does it expect?
- **输出 / Output**: What does it produce? Files, stdout, return values, side effects?
- **功能描述 / Function Description**: What does the script do? Why does it exist?
- **工作流程 / Workflow**: Step-by-step logic — what happens from start to finish?

The prompt should be detailed enough that skill-creator could generate an equivalent script from it. Don't just describe the function signatures — describe the logic, the edge cases handled, the design decisions.

**Markdown references/agents** (`.md`):
- Core content summary (not just the title — cover key sections, rules, patterns)
- When and why the skill loads this file (loading trigger)
- How it relates to the main SKILL.md workflow

**HTML, templates, assets** (`.html`, `.json` templates, etc.):
- **用途 / Purpose**: What role does this file play in the skill?
- **结构描述 / Structure Description**: Key sections, components, data flow
- **关键元素 / Key Elements**: Important patterns, placeholders, dynamic parts
- How it interacts with scripts or the main skill workflow

**Other files** (`LICENSE.txt`, etc.):
- Purpose and role in the skill
- Any relevant context

### Directory structure after dual-track processing

```
{skill-name}-prompt/
├── {skill-name}-prompt.md          # Main reverse prompt
├── manifest.md                     # Complete file inventory
├── scripts/
│   ├── some_script.py              # Original (Track A)
│   ├── some_script-prompt.md       # Reverse prompt (Track B)
│   └── ...
├── references/
│   ├── some_doc.md                 # Original
│   ├── some_doc-prompt.md          # Reverse prompt
│   └── ...
├── agents/                         # Same pattern
├── eval-viewer/                    # Custom dirs — same pattern
├── assets/                         # Same pattern
├── LICENSE.txt                     # Root-level file — same pattern
├── LICENSE-prompt.md               # Root-level reverse prompt
└── ...                             # Everything else
```

## Step 5: Generate manifest.md

Create `manifest.md` listing every file in the output with:
- Relative path
- Type (script / reference / template / asset / other)
- Purpose (one line — what it does in the original skill)
- Loading trigger (for .md references — when does the skill read this?)
- Whether the reverse prompt is complete or has gaps

The manifest serves as a verification checklist: count of original files should equal count of `-prompt.md` files.

## Prohibited actions

- **Modifying the analyzed skill in any way** — no edits to SKILL.md, scripts, references, assets, directories, file permissions. skill-reader is pure read-only. All output goes elsewhere
- Summarizing or simplifying SKILL.md content
- Dropping details because they don't fit the 7-chapter template
- Using a preset directory-name whitelist — scan everything
- Generating only the copy without the reverse prompt (dual-track is mandatory for selected files)
- Producing a script reverse prompt missing any of: input, output, function description, workflow
- Flattening nested directories into a single file
- Outputting prompts in a different language than the user's request
- Creating extra copies of any output file outside the `{skill-name}-prompt/` directory — all output stays inside the folder
- Proceeding with analysis before the user confirms granularity and output path

## Verification: the round-trip test

After generating the output, mentally verify: if someone fed the main prompt + all reverse prompts + all original files into skill-creator, would they get back a skill functionally equivalent to the original?

Check:
- [ ] Every original file is present in the output
- [ ] Every original file has a corresponding `-prompt.md`
- [ ] Main prompt covers all 7 chapters + extra details
- [ ] Script prompts have all four required sections
- [ ] Language matches user's language
- [ ] Evaluators, custom directories, and root-level files are all included

## Post-processing

After verification:
1. Report to the user: how many files processed, directory structure summary, what granularity was used
2. All output is already inside the `{skill-name}-prompt/` output directory — no extra copies outside it are needed

## When to refuse

- Target directory has no SKILL.md → "This is not a valid skill directory (no SKILL.md found)"
- Target path doesn't exist → "Directory not found"
- User asks to modify the skill during analysis → refuse; remind them skill-reader is read-only
