# Changelog

## 1.3.3

- Name GovTribe Inc. as the plugin author in the manifest. Earlier versions named its parent company, Government Executive Media Group LLC.
- Keep the 1.3.2 README, skills, MCP endpoint, account permissions and other listing metadata unchanged.

## 1.3.2

- Add a README section on contact data: where it comes from, the basis for holding it and how to opt out.
- Keep the 1.3.1 skills, MCP endpoint, account permissions and listing metadata unchanged.

## 1.3.1

- Name the plugin GovTribe in its manifest again. Versions 1.2.1 and 1.3.0 called it "GovTribe Skills".
- Keep the 1.3.0 skills, MCP endpoint, account permissions and other listing metadata unchanged.

## 1.3.0

- Update the search guidance for GovTribe's Auto search mode, relevance ordering inside a date range, and solicitation attachments found from a notice's GovTribe ID.
- Describe the new aggregation controls: top lists of up to 50 groups, paging through every group, and exact rankings.
- Explain how saved searches and `Search_GovTribe` hand off to the matching search tool.
- Add layout guidance for proposal control workbooks, and stop the workbook guide from pointing at a helper script this plugin does not ship.
- Replace the 1000-pixel listing icon with a 512-pixel copy of the same image.
- Keep the existing MCP endpoint, account permissions and listing metadata.

## 1.2.1

- Ship text and images only, so the plugin meets the Claude directory's file policy. The 15 Office template masters, their previews, the template catalog and all Python helpers are removed.
- Give every file template guide a path for hosts without the template library, with section outlines for the Opportunity Brief and Past Performance Narrative.
- Carry the current shared skill text, including a new acquisition regulations reference for proposal workflows.
- Remove the repository's Python validation and packaging scripts; CI now runs strict Claude plugin validation and a file-type check.
- Keep the existing MCP endpoint, account permissions and listing metadata.

## 1.2.0 — not published

The directory's file policy refused this version because it bundled Office files and Python scripts.

- Import the seven shared GovTribe skills, curated Docs and 15 unchanged template masters.
- Consolidate Deep Dive into Market Intelligence and use native editing for document revisions.
- Add concrete research workflows, direct documentation routing and current template guidance.
- Keep the existing MCP endpoint and account permissions. No publication is performed by this branch.
- Declare the privacy policy and a conforming directory icon; make the optional MCP diagnostic credential-free.

## 1.1.0

- Add GovCon file templates, document-editing workflows, and GovCon writing guidance.
- Refresh research, capture, pricing, deep-dive, and proposal workflows for current MCP capabilities.
- Keep state and local pricing research tied to the selected procurement records.
- Preserve source references, selected document revisions, and useful fallbacks when a client cannot retrieve, create, or render a file.
- Keep source IDs, hashes, dates, and other populated fields visible when preparing proposal workbooks for PDF output.
- Link directly to the public Claude plugin directory listing.

## 1.0.1 — 2026-09-16

- Improve discovery of connected GovTribe tools in Claude Code.
- Resolve relative documentation citations to full GovTribe URLs.
- Document direct Claude Code OAuth sign-in and reuse of existing Claude.ai connections.

## 1.0.0

- Bundle five GovTribe research, capture, pricing, deep-dive, and proposal skills.
- Connect the standard GovTribe remote MCP server.
- Include a marketplace, uploadable plugin package, setup instructions, and validation tools.
