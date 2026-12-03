# Release provenance

Claude 1.3.3 is 1.3.2 with GovTribe Inc. named as the plugin author in the manifest. 1.3.2 was 1.3.1 with a contact data section added to the README. 1.3.1 was
1.3.0 with the plugin's display name corrected to GovTribe. The skill files are
unchanged from 1.3.0, which updated 1.2.1 with the current shared skill text.

Web source: `f5b79b0c41b5358031b06a3905405562cdad6a1f`. Portable digest:
`a9b1161cc138aaff61b7f422096db5a6032806b34fc120cc0ff6212f01f09f10`.

All 104 skill files match the generated, structurally validated Claude candidate
exactly. `skill-source.json` records their hashes. Twenty-seven files changed from
1.2.1; none were added or removed. The root manifest retains the repository's
explicit skills declaration, Apache-2.0 license and directory listing fields. No
skill adaptations were made here.

The manifest names the plugin GovTribe. The generated candidate still labels the
package "GovTribe Skills" in its manifest and in a hidden first-line comment of 39
generated documentation references. This repository overrides the manifest name
and leaves the comment as generated; the generator is being corrected separately.

The Claude build leaves out the template library: the 15 Office template masters,
their previews, the template catalog and the Python helpers. The template guides
detect that the library is absent and describe each document's sections instead.
ChatGPT and GovTribe AI keep the library.

Strict Claude structural validation passes, and the file-type check finds only
text files and PNG images.

The repository's 13 synthetic evaluation cases were run once each against 1.3.0
and against 1.2.1. 1.3.0 passed 6 and 1.2.1 passed 7. Most failures on both
versions are prompts Claude answered correctly without loading a skill; the skill
descriptions that decide loading are identical in the two versions. In the one case
where 1.3.0 loaded a skill and failed, `proposal-state-local`, both versions then
passed three of three repeat runs. The suite does not pass in full on either
version.

An uploaded copy of the release ZIP was tried in Claude web chat. The skills loaded,
live GovTribe tools answered a market research request, and a proposal request
produced a compliance workbook without the template library. This was an informal
check of two requests, not an acceptance case.

GovTribe's internal analyst benchmark was not run, and no installed-host acceptance
case was run. This release follows the release owner's explicit integrity-only
authorization and does not claim every acceptance case passed.

Workbook formulas, validations and formatting are rebuilt by Claude rather than
copied from a master, so complex workbooks are simpler than GovTribe's templates.
The listing icon is a 512-pixel copy of the 1.2.1 image. No production tools,
hosted skills or defaults are changed by this release.
