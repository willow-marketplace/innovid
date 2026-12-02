# Proposal Compliance & Control

Use after selecting `proposal-control-workbook`. If `template-library.md` is not beside this guide, no template is installed: build the sheets in the [sheet and field map](proposal-control-workbook-schema.md) natively with live formulas and dropdowns, and ignore instructions to inspect or copy a template.

1. **Read the workbook first.** Inspect Start Here, each working sheet's instructions, headers and dropdowns. The template explains its controls; the [sheet and field map](proposal-control-workbook-schema.md) locates them.
2. **Reuse the requirements.** Start with the current source inventory, requirement register and amendments. For missing or changed requirements, use **Solicitation Intelligence and Compliance Extraction** (`govtribe-proposal-workflows` → `references/solicitation-intelligence-and-compliance-extraction.md`, from that skill's installed root).
3. **Populate connected controls.** Fill Sources and Opportunity Setup, then the requirements, evaluation, submission, pricing/deliverables, questions and amendment tabs. Keep source and requirement IDs stable and propagate changes across linked controls. Record actual owners, evidence and response locations; distinguish compliance from drafting progress using the existing dropdowns.
4. **Check and deliver.** Recalculate and reconcile Dashboard counts with the working rows. Preserve formulas, validations and print panels. When extending print ranges, update their matching `PrintEnd*` defined names so Dashboard's print-coverage check stays accurate. Use [Template adaptation and revision checks](template-adaptation-and-revisions.md) for selected revisions, saved-sheet inspection and delivery.

Where `template-library.md` is installed, it covers the optional structure check and retained-layout row sizing. Otherwise use native spreadsheet checks and row sizing, then inspect the affected print panels.

## Layout for proposal managers and writers

Keep the buyer's returnable schedule in its prescribed format. Put internal owners, review notes and compliance judgments in the team's working matrix. Preserve the selected workbook's columns, formulas and controls on revisions.

For a new internal matrix, keep the requirement ID and column headings visible while scrolling. Give the buyer's exact wording and source locator room beside the team's response action. Use filterable rows and text labels so a writer can find their open assignments and a reviewer can distinguish a finished draft from verified compliance. Size wrapped rows against the longest actual requirement. Use an existing Dashboard to surface unresolved items and the working tabs where the team can resolve them. A simple matrix can serve the same purpose with one filtered sheet.

Before handoff, filter a populated row by owner or status. Trace it to its source and check that the response location or open assignment is visible. If print or PDF is requested, inspect the longest row and repeated headings in the intended print panels at readable scale. Preserve the live controls in the editable workbook.
