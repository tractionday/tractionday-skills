# traction.day agent skills

[![skills.sh](https://skills.sh/b/tractionday/tractionday-skills)](https://skills.sh/tractionday/tractionday-skills)

Agent skills for [traction.day](https://traction.day), the daily public leaderboard where products
climb by reporting real signups and purchases.

| Skill                                                             | What it does                                                                                                                                           |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`publish-on-tractionday`](skills/publish-on-tractionday)         | Lists a product on traction.day from a private draft, with its images and logo, after the owner approves a preview; edits a live listing the same way. |
| [`integrate-with-tractionday`](skills/integrate-with-tractionday) | Sets a listing up to earn points from the product's own code: the website badge, an API key kept on the server, and signup and purchase events.        |

## Install

```bash
npx skills add tractionday/tractionday-skills
```

Or one skill only:

```bash
npx skills add tractionday/tractionday-skills --skill publish-on-tractionday
```

## Connect the traction.day MCP server

The skills work best with the traction.day MCP server connected, so your assistant can draft,
publish and manage listings for you after you sign in:

```text
https://traction.day/mcp
```

Setup for Claude Code, Codex, Cursor, VS Code, ChatGPT and other tools:
[traction.day/mcp-server](https://traction.day/mcp-server).

The same skills are also served at `https://traction.day/skills/<name>/SKILL.md` and over the MCP
server.
