# Changelog

All notable changes to Sencif will be documented in this file.

## [1.0.0] - 2026-11-30

Initial public release of Sencif, a lightweight, intention-driven software development framework with AI agents and document-based traceability.

### Added

- Document-based development workflow governed by `AGENTS.md` and `.agents/index.md`, independent of programming language, application architecture and AI provider.
- Project definition and intention templates, with a SimpleCalc example and architecture diagram in PlantUML and SVG formats.
- Iteration configuration with optional prior plan approval or continuous execution.
- Per-iteration work plans, technical task records and validation reports, preserving identifiers, evidence and unfinished work.
- AI agent participation records in work plans and validation reports, including agent, provider, model, activities and date.
- Cumulative code map linking requirements, use cases, technical tasks and implementation elements through navigable references.
- Stable requirement anchors and navigable links across plans, tasks, validation reports and the cumulative code map.
- Component and sequence diagrams for completed tasks, with PlantUML sources, SVG representations and links to implementation files.
- Documentation language independent of the framework distribution language.
- Five supporting skills: `project-definition`, `environment`, `intention`, `documentation` and `trace`.
- Requirements and traceability reporting in Markdown, CSV and PDF through the `documentation` skill.
- Read-only, bidirectional natural-language traceability queries through `trace`, prioritizing the code map and selective document retrieval over unnecessary source-code inspection.
- Installation instructions, usage guide and a first-iteration tutorial.
- MIT license and separate brand policy.
