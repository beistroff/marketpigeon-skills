# marketpigeon-skills

Skills that turn an ordinary AI chat into a crypto analyst. A skill is a folder of plain text files the AI reads; there is no program to run and nothing to host.

## crypto-analyst

Ask "Should I buy SOL now?" and get one clear call: buy, buy if, wait or sell, with a size, price levels, a rough chance and what speaks against it. It looks at Bitcoin first, then the coin, the news and the mood of the market. It covers spot buying only, no leverage, and it never trades for you.

On the first question it asks how to get market data:

1. **With the `pigeon` CLI (recommended).** [marketpigeon](https://github.com/beistroff/marketpigeon) is a free tool that runs on your computer. It adds exact trend, RSI, averages, price levels, funding and fresh headlines, and can keep your real trades in a file on your computer. It needs no key. Two free keys are optional: CoinMarketCap (recommended, for market-wide scans) and NewsAPI (most-read news of the last days).
2. **The AI looks it up itself.** Nothing to install, but it sees less.

## Install

Download this repository and use the `crypto-analyst` folder.

| Where | What to do |
| --- | --- |
| Claude Code | Copy the folder to `~/.claude/skills/` |
| Codex, Gemini CLI, Antigravity | Copy the folder to `~/.agents/skills/` |
| Claude (web, desktop) | Turn on code execution in the settings and zip the folder. In the sidebar open "Plugins", "Add", "Upload plugin"; if you see "Customize" instead: "Skills", "+", "Create skill", "Upload a skill" |
| ChatGPT | Attach `SKILL.md` and `portfolio.md` with "+", then ask |
| Gemini, DeepSeek and other chats | Paste the text of `SKILL.md`, then ask. Add `portfolio.md` when you want to talk about your own coins |

A chat that cannot run commands gives you the command and waits for its output, or choose option 2.

Never paste an API key into a chat: the skill explains where to save it.

## Not financial advice

The answers are an AI's analysis and can be wrong. You decide, and you carry the risk.
