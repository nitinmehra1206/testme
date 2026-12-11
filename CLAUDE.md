# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repo is in its early stages. It has no application code, build system, linter, or test suite yet. Right now it holds:

- `templates/design_document_template.md`: the template for writing design documents / specs.
- `specs/`: finished design documents written from the template. Save new specs here as `specs/<snake_case_name>_design.md`.
  - `specs/igcse_question_bank_design.md`: design for the planned `qbank` Python tool. It reads IGCSE question papers (Physics, Chemistry, Maths, Biology) and builds topic-wise question banks. The pipeline is: ingest → layout → segment (Claude) → assets → validate → classify (Claude) → dedupe → SQLite store → export. Read this before writing any `qbank` code, and follow its Implementation Phases.
- `.venv/`: a local Python 3.12 virtualenv with only pip installed. It is untracked and has no `requirements.txt` or `pyproject.toml` yet. Activate it with `source .venv/bin/activate`.

When build, lint, or test tooling gets added, update this file with the commands.

## Writing design documents from the template

When asked to write a spec or design doc, save it under `specs/` and copy the structure of `templates/design_document_template.md` and replace each `\<...\>` placeholder with real content. Things to keep:

- **YAML front matter** (`title`, `description`, `published`, `date`, `tags`, `editor: markdown`, `dateCreated`). The format looks like a wiki/publishing system's front matter, so keep the fields and use ISO-8601 timestamps.
- **Section order:** Authors (optional), Introduction, Requirements, High-level Design, Low-level Design, Test Plan, Implementation Phases (optional).
- **High-level Design** needs a Mermaid architecture diagram (multi-colored is preferred) and a **Storyline** subsection that walks through the control flow between components.
- **Low-level Design** first describes the APIs at component boundaries and any shared operational state (e.g. schemas). Then it has one subsection per component from the high-level diagram, written inline or linked to a separate design doc for that component.
- **Test Plan** covers the key scenarios, split into unit vs. integration tests. Keep it short and don't list every minor test.
- **Implementation Phases:** Phase 1 builds the APIs and shared state. Middle phases build the component logic and tests. The final phase makes sure the Test Plan is fully covered and code coverage is above 80%.
