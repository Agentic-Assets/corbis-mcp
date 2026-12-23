# Corbis

Corbis is a research workspace for finance, real estate, and economics from Agentic Assets. This plugin connects Claude to the Corbis research connector and adds skills that turn its tools into cited research work. The skills tell Claude to cite only papers and data that Corbis returns in the conversation or that you supply, so each claim can be traced to a source.

## Skills

- **onboarding**: connect Corbis, inspect a first paper, and choose a research workflow.
- **real-estate-investment-brief**: turn research into a commercial real estate decision brief, including core versus noncore, sector and geographic diversification, and listed versus private property exposure.
- **investment-allocation-brief**: compare allocation choices across asset classes, including private assets, active versus passive management, factor exposures, and liquidity tradeoffs.
- **literature-review**: write cited literature reviews, answer what the research says about a question, check a claim against published papers, and position a paper against related work.
- **citations**: verify and correct BibTeX, flag references that cannot be matched, format citations in APA, MLA, Chicago, or Harvard style, and export them.
- **paper-review**: write a referee report or technical audit of a manuscript you provide, or check a report you already wrote against the manuscript.

A narrow question gets a quick answer that uses at most five Corbis tool calls, then an offer to run the full workflow. Ask for a full brief, review, report, or audit to run the complete procedure. The investment briefs provide research and conditional scenarios. They do not optimize portfolios, forecast returns, or execute trades.

## Connect

Open the plugin in Claude, connect Corbis, and sign in with your Corbis account in the browser. On Team and Enterprise plans, an owner may need to allow the plugin and add its connector first. If Corbis is already connected another way, keep one connection, because a second one can show every tool twice.

Corbis needs a first and last name on the account before its tools run. If Claude asks you to connect again, sign in again. The [Corbis connection guide](https://www.corbis.ai/docs/mcp-guide) covers other clients.

## First prompts

- "Use Corbis to find three academic papers on commercial real estate cap rates. Include a DOI or source link for each paper."
- "Use Corbis to pull the FRED 10-year Treasury yield and year-over-year CPI inflation, monthly for the past five years. Describe how the gap between them has changed."
- "Use Corbis to get the current office market snapshot for Austin, Texas. Report the cap rate, occupancy, and asking rent with the sample size and date behind each figure."

## Plans

Every skill works on standard Corbis plans. Some optional steps use tools that need a paid or enterprise plan. When one is not available to you, the skill says so once and finishes with the standard tools. Research tool calls use Corbis credits. See [plans and pricing](https://www.corbis.ai/pricing).

## Data and privacy

The plugin contains written instructions and the address of the Corbis connector, https://www.corbis.ai/api/mcp/universal. It contains no code and sends data only to Corbis. When Claude calls a Corbis tool, your research question or claim, the abstract, excerpts or summaries of a manuscript that step needs, and any BibTeX you ask it to check are sent to Corbis under your account. A scored evaluation of a review also sends its findings with short manuscript quotes, and runs only if you agree. When you ask for files, paper-review has Claude save new versions beside yours and leave your originals unchanged.

Most Corbis tools look things up. Some can change your Corbis account. When you ask, Claude can link or unlink your public research identity. Other tools manage papers you post on Corbis and your researcher page. Those work only if you turn on that permission when you connect. It starts turned off, and publishing a paper needs your approval on the Corbis website. No skill in this plugin uses any of these tools.

Read the [privacy policy](https://www.corbis.ai/privacy) and [terms](https://www.corbis.ai/terms).

## Scope and limits

Corbis is strongest in finance, real estate, economics, and adjacent business research. Results are research aids. Check the cited sources before relying on them, and treat the results as inputs to your own judgment, not as investment, legal, or tax advice.

## Support

[Contact Corbis](https://www.corbis.ai/contact) for help. Report a security issue privately to security@agenticassets.ai. The plugin files are MIT licensed. The Corbis service is proprietary and governed by its terms.
