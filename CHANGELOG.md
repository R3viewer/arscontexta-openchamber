# Changelog

All notable changes to this project will be documented in this file.

## [0.9.0] - 2026-11-30

### Added
- **OpenChamber Extension & OpenCode V2 Plugin**: Packaged as a native OpenChamber extension (`package.json` `openchamber` manifest) bundling the cross-platform OpenCode V2 server plugin (`plugin/`), 10 plugin skills (`skills/`), and 16 generated vault templates (`skill-sources/`).
- **Native Cross-Platform Hooks & Kernel Tool**: Implemented JavaScript ESM hooks (`session-orient`, `write-validate`, `auto-commit`, `session-capture`), per-vault serialized git auto-commit queue, `/arscontexta:*` slash commands, and the `arscontexta_validate_kernel` tool with chat card rendering.
- **OpenChamber UI Surfaces**: Added the 3-tab mobile-ready vault rail panel (`Pulse`, `Maps & Notes`, `Inbox`), `Vault Status` work status widget, and background quick actions (`Save to Vault Inbox`, `Process with Pipeline`, `Capture to Vault Inbox`).
- **OpenChamber Workflow, Knowledge & Render Integration**: Integrated `openchamber_workflow` (saved workflows `process-queue.js` and `vault-health-audit.js`), `openchamber_knowledge`, `openchamber_render`, and Lead-aware session behavior across skills and generators.
- **Professional Preset**: Added the `professional` preset (`presets/professional/`) for consulting, leadership, and multi-client work with `deliverables/` workspace, engagement/responsibility/expertise/network maps, and aligned vocabulary.

### Fixed
- **Session Mining Signals**: Count only unmined archived sessions when surfacing session mining maintenance signals (`plugin/hooks/session-orient.mjs`, `plugin/session-metadata.mjs`, `panel/vault-client.ts`).
