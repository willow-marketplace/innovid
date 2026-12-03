# Directory review notes

The plugin declares one remote MCP connection to GovTribe. Users authorize it
through their Claude client's OAuth flow. It has no install hooks or local MCP
server and does not read credentials from the user's environment.

From 1.2.1 the plugin folder contains only Markdown, JSON, YAML and text files
plus two PNG images. It ships no scripts, Office files or other binaries. The
template guides in `govtribe-file-templates` describe document structure in
Markdown; Claude creates files with its own tools.

The pinned Claude CLI commands in the GitHub Actions workflow validate the
repository in CI; they are not plugin installation or runtime commands.

The manifest declares the GovExec privacy policy, the support page and a 512-pixel
GovTribe PNG icon. From 1.3.0 the icon is a smaller copy of the earlier 1000-pixel
image; it holds image data only, with no text or metadata chunks. Directory listing
fields are ignored by Claude Code at runtime.

From 1.3.2 the README has a contact data section. It says where the business
contact details returned by GovTribe tools come from, the basis for holding them,
and how a listed person opts out.

See [Anthropic's pre-submission checklist](https://claude.com/docs/plugins/pre-submission-checklist)
and [directory manifest fields](https://code.claude.com/docs/en/plugins-reference#directory-listing-fields).
