# Changelog

All notable changes to the powershell-expert skill are documented in this file.

## [1.2.2] - 2026-12-13

### Added
- Windows Compatibility And Encoding section in Quick Reference for scripts that may be launched from a `.bat` file: test them with Windows PowerShell 5.1 (`powershell.exe`), not only PowerShell 7 (`pwsh`)
- Rule that `.ps1` files containing non-ASCII text are saved as UTF-8 with BOM — without the BOM, 5.1 decodes the file as ANSI, and the resulting parser errors (`Missing expression after ','`, repeated `Unexpected token '}'`) point at syntax, sending you to a line far from the actual cause, which stays invisible in the editor
- Warning against PowerShell 7-only syntax when 5.1 must still work, with `$value = if (...) { ... }` as the example
- `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` for non-ASCII console output, and explicit `-Encoding UTF8` on reads, searches, and writes instead of defaults that differ between 5.1 and 7
- `New-Item -ItemType Junction` as the normal-user replacement for `-ItemType SymbolicLink`, which needs administrator privileges or Developer Mode

### Fixed
- `powershell-expert.skill` repacked from the committed sources. The archive on `main` predated the 1.2.1 source edits, so all six files inside it — including `SKILL.md` itself — lagged behind the repository, and installing from the packaged archive gave an older skill than the source tree

## [1.2.1] - 2026-12-05

### Fixed
- Windows-only modules (`Get-ADUser`, `Get-DnsServerZone`, `Get-MpComputerStatus`) routed to `MicrosoftDocs/windows-powershell-docs`, which no longer exists — every raw, API, and repository URL returned 404. They now route to `learn.microsoft.com/en-us/powershell/module/{module}/{cmdlet}?view=windowsserver{year}-ps`, the only remaining source
- Version policy defaulted to PowerShell 7.5 and mapped LTS requests to 7.4; both reached end of support on 10 November 2026. The default is now 7.6, the current LTS release
- `ThreadJob` module folder renamed to `Microsoft.PowerShell.ThreadJob` from 7.6 onward; raw URLs built with the old name returned 404
- README raw documentation links pointed at folders on the `live` branch and returned 404; replaced with browsable `main` branch links
- Case-sensitivity and directory-discovery examples pointed at the deleted repository; replaced with verified `PowerShell-Docs` 7.6 examples

### Added
- Warning that an unsupported `?view=` value silently returns the Windows Server 2025 page instead of failing
- `doc-sources.md` entry in CLAUDE.md architecture list
- Versioned `.githooks/pre-commit` hook that repacks `powershell-expert.skill` from the git index whenever skill sources are staged, plus `.githooks/install.sh` to enable it per clone. Both are identical to the hooks in the sibling skill repositories

## [1.2.0] - 2026-09-12

### Added
- `references/doc-sources.md` — routing map covering all four MicrosoftDocs repositories, with verified URL templates, module inventories, case-sensitivity rules, and a 404 troubleshooting table
- Raw markdown sources for `MicrosoftDocs/PowerShell-Docs` (core cmdlets and `about_*` topics), `MicrosoftDocs/windows-powershell-docs` (143 Windows-only modules), and `MicrosoftDocs/PowerShell-Docs-Modules` (PSScriptAnalyzer, SecretManagement, Crescendo, PlatyPS)
- Version-selection policy: pin the edition from context, and with no signal fetch both `7.5` and `5.1` and state parameter differences
- Documented cross-edition deltas (`-SkipHttpErrorCheck`, `-EnumsAsStrings`, `-AsHashtable`) verified against live docs
- GitHub contents API as the directory-discovery step, replacing WebSearch for unknown folder names
- PSResourceGet cmdlets with no legacy equivalent (`Compress-PSResource`, `Import-PSGetRepository`, `Reset-PSResourceRepository`, `Update-PSModuleManifest`, the `*-PSScriptFileInfo` set)

### Changed
- Live Verification reworked into Documentation Lookup: raw markdown via WebFetch is now the default first step, with a five-stage fallback chain that reaches WebSearch only when a path cannot be derived
- Repository branch references moved from `live` to `main` throughout
- Reference files and scripts now listed in tables at the end of SKILL.md

### Fixed
- Removed three raw GitHub directory URLs that returned 404 — `raw.githubusercontent.com` serves blobs only and has no directory-listing endpoint
- `Save-PSResource -IncludeXml` was documented as including dependencies; it includes the PSGetModuleInfo.xml metadata file
- `Search-Gallery.ps1` passed `-Type` and `-Prerelease` to `Find-Module`, which accepts neither; the legacy path now uses `Find-Script` for scripts and `-AllowPrerelease`
- `Search-Gallery.ps1` left `$useLegacy` unassigned when PSResourceGet was present, failing under `Set-StrictMode`
- `Ensure-Module` example renamed to `Initialize-RequiredModule` — `Ensure` is not an approved verb

## [1.1.0] - 2026-04-12

### Changed
- Module Recommendations table now requires verification via Live Verification workflow before recommending
- Documentation Resources URLs replaced with raw GitHub markdown equivalents for direct WebFetch parsing
- PSResourceGet docs link updated to raw `MicrosoftDocs/powershell-docs-psget` repository URL
- Gallery Status link (`aka.ms/psgallery-status`) replaced with raw GitHub URL to eliminate redirect
- Gallery Issues link (`aka.ms/psgallery-issues`) replaced with direct GitHub Issues URL

### Added
- Raw GitHub URL pattern for PSResourceGet cmdlet docs in Live Verification Step 2
- Raw PSResourceGet docs URL in `powershellget.md` useful links

## [1.0.0] - 2026-04-11

### Added
- Initial skill with SKILL.md, references, and scripts
- Best practices reference (naming, parameters, pipeline, error handling)
- GUI development reference (Windows Forms, WPF, controls, templates)
- PowerShellGet & Gallery reference (PSResourceGet cmdlets)
- Search-Gallery.ps1 helper script
- Live verification workflow with WebFetch/WebSearch tool instructions
- Fallback strategies for offline verification
