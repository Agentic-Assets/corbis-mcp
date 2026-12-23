# Changelog

All notable changes to this plugin are documented here.

## 0.5.6

- citations, literature-review, and paper-review: name the DOIs and ask before looking them up in Crossref. Earlier versions looked them up without asking.
- paper-review: say what a scored evaluation sends to Corbis, and run it only when the user agrees.
- Skills: when Corbis is not connected, ask the user to reconnect instead of retrying through another connection.
- Skills: plainer wording for connecting Corbis, text extraction, and parallel reviewers.
- onboarding: remove a maintainer note about how one client imports skills.
- The Claude directory listing now has its own smaller package and README. It leaves out the procedures served by Corbis and the Crossref check.

## 0.5.5

- README: correct the setup steps for Claude, Claude Science, Claude Code, Codex, Cursor, and ChatGPT; link the Claude directory listing; add three first prompts; explain what to do when a client asks you to connect again; and clarify which steps depend on your plan.

## 0.5.4

- paper-review: on paid plans, a technical audit follows the Corbis technical-audit procedure (`technical_audit_procedure`) on your own model, with adversarial verification of every finding, and is checked with `technical_audit_check` before delivery. Without a paid plan the skill uses its phase file as before.

## 0.5.3

- paper-review: on paid plans, a referee report follows the Corbis referee procedure (`referee_report_procedure`) on your own model, contribution first, and is checked with `referee_report_check` before delivery. Without a paid plan the skill uses its phase file as before.

## 0.5.2

- paper-review: verifying a draft report that is already present is full mode, so the 5-call cap does not apply. A bare verify or double-check request without that report stays on its own path.
- paper-review and the MCP workflow evaluators: sealed referee and technical-audit markdown stays an extra artifact beside the local report, and dropped-finding reasons stay out of it.

## 0.5.1

- Add Skills CLI installation guidance, links to the individual public skill pages, and skills.sh repository-page groupings.
- Clarify that installing skill instructions and connecting Corbis are separate steps.

## 0.5.0

- paper-review: add a mode that verifies an existing referee report against the manuscript, with a claim ledger, recomputed numbers, full-text checks of absence claims, and a verification log. This release raises the plugin from 0.4.0 to 0.5.0.
- paper-review: run a verification and calibration pass on every report before delivery, credit caveats the authors already state, and keep process notes out of the report the editor forwards.
- paper-review: use an editor-facing report template with a confidential note to the editor and a source appendix.
- citations, literature-review, and paper-review: allow one Crossref lookup per cited paper, labeled "confirmed by Crossref", when a user-supplied or Corbis DOI looks wrong or the record is missing.

## 0.4.0

- Add real-estate-investment-brief and investment-allocation-brief for cited practitioner decision briefs, with domain-specific evidence checks and conditional investment implications.
- Add realistic evaluation cases for investment-style comparisons, geographic diversification, illiquid allocations, and factor strategies.

## 0.3.2

- Route public support through the canonical Corbis contact page and raise all four manifest versions together.

## 0.3.1

- Added a 512 px PNG of the Corbis mark for directory listings and replaced the 48 px Codex and Cursor icon with it. The file landed in-tree at 6a0f512f4 while the manifest was 0.3.0 and was already in this package. It is not a 0.4.0 or 0.5.0 change.
- Add OpenAI listing copy, conversation starters, review cases and release notes, with all-supported-countries targeting.
- Link the synthetic reference-audit PDF and BibTeX fixtures used by the review case.
- Keep the Codex interface aligned and raise compatible host manifest versions together.

## 0.3.0 - 2026-10-02

- Added a portable OpenAI plugin manifest and Streamable HTTP connection descriptor alongside the existing client manifests.
- Added onboarding that guides account connection, source inspection, and workflow selection.
- Added metadata for a hosted Corbis research workspace with sidebar and conversation entrypoints and paper mentions on compatible hosts.
- Kept research authorization and account permissions in the Corbis connector. Workspace preferences apply to the current session.
- Clarified host support, source inspection, and the distinction between a direct MCP connection and an installed plugin.

## 0.2.0 - 2026-09-29

- Added three skills (`literature-review`, `citations`, `paper-review`) that turn the
  Corbis connector into cited research workflows for finance, real estate, and
  economics.
- Added Codex and Cursor manifests alongside the existing Claude manifest, all three
  pointing at one shared `.mcp.json` (server key `corbis`, production endpoint).
- Consolidated the plugin under a single name and repository: `corbis` at
  `Agentic-Assets/corbis-mcp`. The prior Claude-only `corbis-research-skills`
  plugin and its separate repository are retired; neither was ever listed in a
  directory.
- Bumped all client descriptors to `0.2.0`.

## 0.1.6 and earlier (connector-only, pre-skills)

- Declared the public privacy policy, terms, license, and logo metadata each client
  descriptor requires for a directory listing.
- Declared `https://www.corbis.ai` as the canonical homepage in every client
  descriptor.
- Set the Corbis icon through each client's supported icon field.
- Distinguished the human-facing `Corbis` display label from the MCP server
  identifier used in client settings.
- Added the initial Claude Code, Codex, and Cursor descriptors for the Corbis
  remote MCP endpoint, static package validation, an opt-in metadata smoke
  check, and MIT license, security-reporting, and support documents.
