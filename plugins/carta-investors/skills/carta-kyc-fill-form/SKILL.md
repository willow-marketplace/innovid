---
name: carta-kyc-fill-form
description: Fills in the user's own Carta KYC forms from their documents, an investor's task or a GP's fund KYC, from a Carta Workhub KYC card or when asked. Use for "help me fill in my KYC form", "what does my KYC form still need", "complete my identity verification from these documents", "fill in all my KYC forms", "fill in our fund's KYC" or "submit my KYC". NOT FOR firm Documents uploads, configuring an LP KYC form, or Carta's own KYC review.
---

<!-- carta:plugin-version -->
<carta-plugin>carta-investors:7.102.3</carta-plugin>

> **If this plugin's files can't be found:** a path that still shows an unreplaced `${…}` variable, or a "not found" when you read or run one of this skill's files, means the skill loaded before this session's computer link was ready. Invoke this skill once more with the Skill tool and use the paths that copy gives. If they're still unreplaced, tell the user Carta's plugin files aren't available in this session yet (link your computer, then ask again) and stop. Don't search the disk for them.

# Fill in a Carta KYC form

Read `${CLAUDE_PLUGIN_ROOT}/skills/carta-kyc-fill-form/references/kyc-fill-form.md` (this skill's
own `references/`; read it by that exact path, don't search for it) and follow it.
This plugin's root is `${CLAUDE_PLUGIN_ROOT}`: wherever that file writes `<plugin_root>`, write
this path out in full. Its send script is `${CLAUDE_PLUGIN_ROOT}/scripts/send_to_storage.py`. When
this skill was installed over MCP, `<plugin_root>` is instead the skill's own installed folder, and
the send script is `scripts/send_to_storage.py` in it.