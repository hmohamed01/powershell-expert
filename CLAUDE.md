# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Claude Code skill for PowerShell development. The skill provides templates, best practices, and reference documentation for writing PowerShell scripts, tools, modules, and GUIs.

## Build Commands

```bash
# Install the pre-commit hook (once per clone) - repacks the .skill archive
./.githooks/install.sh

# Package the skill manually (the hook does this automatically on commit)
zip -rX powershell-expert.skill powershell-expert -x "*.DS_Store"

# Install to Claude Code skills directory
cp -r powershell-expert ~/.claude/skills/
```

## Packaging

`powershell-expert.skill` is a committed binary that must stay in sync with `powershell-expert/`.
The `.githooks/pre-commit` hook repacks it automatically when skill sources are staged, and
packs from the git index so the archive matches the commit even under partial staging.

Do not repack manually in a commit the hook will also touch, and do not edit the archive
directly — it is generated. If the hook is not installed in this clone
(`git config core.hooksPath` is empty), run `./.githooks/install.sh`.

## Architecture

This is a Claude Code skill following the standard skill structure:

- `powershell-expert/SKILL.md` - Main skill definition with frontmatter (name, description) and core workflow. This is what Claude loads when the skill triggers.
- `powershell-expert/references/` - Detailed documentation loaded on-demand to keep context efficient:
  - `best-practices.md` - Naming conventions, parameter design, pipeline patterns, error handling
  - `gui-development.md` - Windows Forms and WPF patterns, control examples, event handling
  - `powershellget.md` - PowerShell Gallery cmdlets (PSResourceGet)
  - `doc-sources.md` - Documentation routing: raw markdown URL templates, Learn-only Windows modules, version selection, 404 triage
- `powershell-expert/scripts/` - Helper scripts that can be executed:
  - `Search-Gallery.ps1` - Enhanced wrapper for Find-PSResource

## Skill Design Principles

- SKILL.md should stay under 500 lines; detailed content goes in references/
- Reference files are loaded only when needed (progressive disclosure)
- Scripts can be executed without loading into context
- The description in SKILL.md frontmatter determines when the skill triggers
