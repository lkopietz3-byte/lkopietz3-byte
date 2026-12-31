# Lucas Kopietz

I build AI tools and test them before I trust them. I've spent nine years at one B2B software company, from customer support to payments, where I built AI tools for the payments team. I also teach colleagues to use Claude.

My work is AI enablement, AI operations and product operations. Site: [lucaskopietz.com](https://www.lucaskopietz.com). LinkedIn: [lucaskopietz](https://www.linkedin.com/in/lucaskopietz).

## What I built in the open

15 small TypeScript libraries. Most check what an AI product claims, and a few guard how it runs. An MCP server runs them as tools. The kits are MIT licensed and have no runtime dependencies, and every package on npm carries signed build provenance. [Try them in your browser](https://honestykits.com).

Start with these three:

- [number-trace-kit](https://github.com/lkopietz3-byte/number-trace-kit): does every number in an AI answer appear in its source? On a 150-answer holdout it flagged 71 of 75 answers with an unsupported number; a plain regex flagged 74. It raised fewer false alarms on clean answers: 11 of 75 against 22. One test set, not a general accuracy rate. The benchmark reruns from the repo.
- [accuracy-claim-kit](https://github.com/lkopietz3-byte/accuracy-claim-kit): do the counts behind "99% accurate" carry the figure? Its tests require a match with statsmodels, scipy, scikit-learn and irrCAC within 1e-12. To rerun its benchmark, clone it with Python 3 installed, run npm ci, then npm run bench.
- [honesty-mcp](https://github.com/lkopietz3-byte/honesty-mcp): runs the checks as tools in Claude Code and other MCP clients that can start a local server. It is listed in the official MCP registry. `claude mcp add honesty-mcp -- npx -y honesty-mcp`

Also: [agent-receipt-kit](https://github.com/lkopietz3-byte/agent-receipt-kit) compares an AI agent's report with its allowed actions and cited evidence ([the AI review on its 0.3.0 release pull request](https://github.com/lkopietz3-byte/agent-receipt-kit/pull/14)). The other kits are listed in [honesty-kits](https://github.com/lkopietz3-byte/honesty-kits).

The code for Stopped Trials, Expert Findings and LaunchPlanr isn't public. Their pages on my site show how they work and where they stop. The [renewal call list](https://www.lucaskopietz.com/work/account-worklist) is a sample on made-up accounts that ranks the week's calls and shows why. To run something, try the [code sample](https://www.lucaskopietz.com/work/build-proof/sample): a small decision rule with no dependencies. Run `npm run verify`. I also built [Dangerous Path](https://www.lucaskopietz.com/work/dangerous-path), a 26-week learning app for myself, to understand the code my agents write. Its page has a demo you can try.

## How I teach

If you're getting a team started with Claude, read [Your team's first Claude session](https://www.lucaskopietz.com/work/first-claude-session). It's a 45-minute plan for a fictional library team, with three exercises and a one-page handout. I haven't run it as written. The [AI enablement starter kit](https://www.lucaskopietz.com/work/enablement-kit) covers what AI may decide and what a person confirms.

## How I work

- AI coding agents write most of the code here, and the commits say so. I write the brief, read the diff and watch a test fail before I trust a fix.
- The rules I give the agents are in AGENTS.md, for example [in honesty-mcp](https://github.com/lkopietz3-byte/honesty-mcp/blob/main/AGENTS.md).
- A second AI from a different vendor reviews important changes, and never its own work.
- Every kit says what it does not check.
