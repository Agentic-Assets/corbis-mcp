# Corbis plugin

[![skills.sh](https://skills.sh/b/agentic-assets/corbis-mcp)](https://skills.sh/agentic-assets/corbis-mcp)

Corbis is a research workspace for finance, real estate, and economics from Agentic Assets. This plugin connects a compatible AI workspace to the Corbis research connector and adds skills that turn Corbis tools into cited research workflows. Where the host exposes Corbis app entrypoints, you can also open a research workspace, search papers, inspect sources, and export citations. Surface availability depends on the host and account. The skills instruct the model to cite only papers and data that Corbis returns in the conversation or that you supply, so each claim can be traced to a source.

## Skills

Install the skills for a supported coding agent with the [Skills CLI](https://skills.sh/):

```bash
npx skills add Agentic-Assets/corbis-mcp
```

The command installs skill instructions; it does not configure the Corbis connector. Connect and sign in separately as described in [Connect](#connect). Corbis tool calls use credits; see [plans and pricing](https://www.corbis.ai/pricing).

Browse the [Corbis collection](https://skills.sh/agentic-assets/corbis-mcp) or an individual skill on skills.sh:

- [onboarding](https://skills.sh/agentic-assets/corbis-mcp/onboarding) (`/corbis:onboarding` where the host exposes skill commands): connect Corbis, inspect a first paper, and choose a research workflow.
- [real-estate-investment-brief](https://skills.sh/agentic-assets/corbis-mcp/real-estate-investment-brief) (`/corbis:real-estate-investment-brief`): translate research into a CRE investment decision brief, including core versus noncore, sector and geographic diversification, and listed versus private property exposure.
- [investment-allocation-brief](https://skills.sh/agentic-assets/corbis-mcp/investment-allocation-brief) (`/corbis:investment-allocation-brief`): compare cross-asset allocation and implementation choices, including private assets, active versus passive management, factor exposures, and liquidity tradeoffs.
- [literature-review](https://skills.sh/agentic-assets/corbis-mcp/literature-review) (`/corbis:literature-review`): cited literature reviews, "what does research say about" questions, claim checks against published papers, and positioning a paper against related work.
- [citations](https://skills.sh/agentic-assets/corbis-mcp/citations) (`/corbis:citations`): verify and correct BibTeX, flag references that cannot be matched, format citations in APA, MLA, Chicago, or Harvard style, and export BibTeX, Markdown, or JSON.
- [paper-review](https://skills.sh/agentic-assets/corbis-mcp/paper-review) (`/corbis:paper-review`): referee-style reports and technical audits of a manuscript you provide, with literature positioning and missing-reference checks. It can also verify a report you already wrote against the manuscript and tighten it without rewriting.

Use the investment briefs for practitioner decisions: state investor constraints, distinguish source findings from interpretation, and identify diligence questions. Keep a CRE strategy comparison in real-estate-investment-brief; use investment-allocation-brief when the decision spans the broader portfolio. Use literature-review for an academic synthesis and paper-review for a supplied manuscript. The briefs provide research and conditional scenarios; they do not optimize portfolios, forecast returns, or execute trades.

Narrow questions get a quick answer that uses at most five Corbis tool calls, followed by an offer to run the full workflow. Ask for a full brief, memo, review, report, or audit to run the complete procedure.

## Connect

This plugin packages the same Corbis connector and skills for Claude, Codex, Cursor, and OpenAI plugin hosts. Skill loading and native UI depend on the host. Ordinary Corbis tools remain available through compatible remote MCP connections.

- **Claude (claude.ai and Cowork):** install the [official Corbis plugin from the Claude directory](https://claude.ai/customize/plugins/id/c8d4be38-e8ed-459a-a79a-605e809a384f%40anthropic-plugin-directory), open its Connectors tab, connect Corbis, and sign in with your Corbis account. No API key is needed. On Team and Enterprise plans, an Owner may need to allow the plugin and add its connector first. Watch the [42-second silent walkthrough](https://youtu.be/-XH1-YHGkjg) to see its skills and tools in Claude. If you cannot install the plugin, add a [custom connector](https://claude.ai/customize/connectors?modal=add-custom-connector) named `Corbis` with the URL `https://www.corbis.ai/api/mcp/universal` and OAuth. Claude Free allows one custom connector. On Team and Enterprise plans, an Owner adds it for the organization, then each member signs in.
- **Claude Science:** Claude Science now runs inside Claude on paid plans and works alongside the connectors and skills already in your account. Turn it on at [claude.ai/science](https://claude.ai/science) (on Team and Enterprise plans, an Owner turns it on first), then add Corbis to Claude as described above. Access to the standalone desktop app ended on December 16, 2026 (January 8, 2027 on Enterprise). To move your work, see the [migration FAQ](https://claude.com/docs/claude-science/migration-faq).
- **Claude Code:** if you added the plugin on claude.ai with the same account, it syncs to Claude Code. Otherwise, install it from your shell:

  ```bash
  claude plugin install corbis@anthropic-plugin-directory
  ```

  Start Claude Code, run `/mcp`, choose the Corbis entry, and complete the browser sign-in. To connect the tools without the plugin's skills, run this instead, then sign in through `/mcp`:

  ```bash
  claude mcp add --transport http --scope user corbis https://www.corbis.ai/api/mcp/universal
  ```

  `--scope user` makes Corbis available in every project. No API key is needed. For scripts and other non-interactive sessions, create a personal MCP API key in Corbis Settings and follow the Claude Code steps in the [Corbis MCP guide](https://www.corbis.ai/docs/mcp-guide). Use this instead of the plugin's connection, not alongside it. Send the key only in an `Authorization` header, never in the URL, and keep it out of shell history and shared files.
- **Codex:** if your workspace or a configured marketplace lists Corbis, install it there and sign in when prompted. This repository is a single plugin, not a marketplace, so `codex plugin marketplace add` does not accept it. Otherwise, connect the tools from your shell and approve the browser sign-in that Codex opens:

  ```bash
  codex mcp add corbis --url https://www.corbis.ai/api/mcp/universal
  ```

  To sign in again later, run `codex mcp login corbis`. On a machine without a browser, press Ctrl+C when `add` waits for sign-in (the server is already saved), then run `codex mcp login corbis --no-browser`, open the printed URL on any device, and paste the full callback URL back into the terminal (the input is hidden). Install the skills separately with the [Skills CLI](#skills).
- **Cursor (now Grok Build):** add this to `~/.cursor/mcp.json`, then complete the browser sign-in; if it does not open, find Corbis under **Customize** in the sidebar. If the file already lists servers, add only the `corbis` entry inside `mcpServers`. No API key is needed. Install the skills separately with the [Skills CLI](#skills).

  ```json
  { "mcpServers": { "corbis": { "url": "https://www.corbis.ai/api/mcp/universal" } } }
  ```
- **ChatGPT:** open [ChatGPT Plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**. Name it `Corbis`, enter `https://www.corbis.ai/api/mcp/universal` as the server URL, choose OAuth, confirm the notice, and select **Create as a plugin**. Install the new plugin and sign in when prompted, then start a new chat, type `@`, and select Corbis. This connects the tools, not the packaged skills. Workspace policy may restrict custom servers.
- **Other OpenAI plugin hosts:** where your host offers the portable Corbis plugin, install it and connect your Corbis account when prompted. Availability differs by host, plan, and workspace policy; see the [OpenAI extensions guide](https://developers.openai.com/plugins/build/extensions).

If Corbis is already connected another way, such as a custom connector or a manual server entry, keep one connection. Some clients show the same tools twice. Claude Code uses only one entry, and a manual entry replaces the plugin's.

If a connected client asks you to connect Corbis again, sign in again. Corbis needs a first and last name on the account before tools run. The sign-in page asks for them if they are missing; if you use an API key, add them in your account at [www.corbis.ai](https://www.corbis.ai).

## First prompts

Paste one of these into a connected client. The client may ask you to approve the Corbis tool the first time.

- **Academic papers:** "Use Corbis to find three academic papers on commercial real estate cap rates. Include a DOI or source link for each paper."
- **Economic data:** "Use Corbis to pull the FRED 10-year Treasury yield and year-over-year CPI inflation, monthly for the past five years. Describe how the gap between them has changed and link each series."
- **Commercial real estate market:** "Use Corbis to get the current office market snapshot for Austin, Texas. Report the cap rate, occupancy, and asking rent with the sample size and date behind each figure."

## Plans

Every skill works on standard Corbis plans. A few optional steps (managed literature search and grouping, scored claim verification, and scored referee and audit evaluations) use premium tools that are available on enterprise plans. On paid plans, paper-review 0.5.4 and later also uses the Corbis referee and technical-audit procedures; a directory listing can carry an earlier version. When a tool or procedure is not available on your plan, the skill says so once and finishes with the standard tools. Tool calls use Corbis credits. Current plans and credit costs: https://www.corbis.ai/pricing

## Data and privacy

The package contains instructions and connector metadata. It runs no hooks, scripts, or local servers. The research workspace is served by the Corbis connector at www.corbis.ai and uses that connection for research calls. Research questions, manuscript excerpts or summaries a tool call needs, and BibTeX entries you ask it to verify are sent to your Corbis account. Workspace preferences apply to the current session; account preferences remain in [Corbis Settings](https://www.corbis.ai/settings). Privacy policy: https://www.corbis.ai/privacy

The workspace candidate uses one **Task** selector for Find sources, Paper review, Technical audit, Literature review, and Citation check. You can start a conversation task directly, optionally find supporting sources and return with the same session evidence. Fullscreen is the evidence workbench; inline shows a focused card with at most two actions and readable guidance when expansion or messaging is unavailable. **Help and preferences** holds setup and session information. These refinements and launchers require release and host acceptance before being treated as installed behavior.

The appearance candidate shows the Corbis wordmark in fullscreen and leaves app branding to the host inline. Under **Help and preferences → Workspace preferences**, **Appearance** defaults to **Follow ChatGPT**, using the host's current theme and falling back to the device theme when the host supplies none. **Light** and **Dark** change this workspace's colors until it closes. Returning to Follow ChatGPT restores the latest host appearance; changing appearance preserves the open session's research. These controls require release and host acceptance before being treated as installed behavior.

Paper selections stay in the workspace until you choose **Compare in conversation** or **Start in conversation**. Compare requires messaging and model-context updates to share selected evidence; Start requires messaging and attaches selections only when context updates are supported, otherwise tells the conversation they were not attached. Search results and metadata do not establish that a claim is supported by the paper's full text. The conversation collects your manuscript, question or reference list, performs the reasoning, and returns the report. A sent request is not a completed analysis. Selections are local memory, not proof of attached context, a saved project, or access to conversation history; removing a host attachment does not update the local selection. Managed website workflows, subscription-token reuse, native plugin settings and file editing are not included.

## Scope and limits

Corbis is strongest in finance, real estate, economics, and adjacent business research. Outputs are research aids: check the cited sources before relying on them, and treat the results as inputs to your own judgment, not as investment, legal, or tax advice.

## Support and license

Support: see [SUPPORT.md](SUPPORT.md). To report a security issue privately, follow [SECURITY.md](SECURITY.md).

The plugin files in this repository are MIT licensed. The Corbis service is proprietary and governed by its terms: https://www.corbis.ai/terms

## Source

Agentic Assets publishes this repository from its internal source, and each release replaces its contents. To report a problem or suggest a change, open an issue here or [contact Corbis](https://www.corbis.ai/contact); changes are made in the source and arrive in the next release.
