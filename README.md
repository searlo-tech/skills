# Searlo agent skills

Skills that teach a coding agent to use [Searlo](https://searlo.tech), a live data API: search results pages, news, maps, shopping, images and scholar results as JSON, and what ChatGPT, Gemini and Copilot answer, with their sources.

| Skill | What the agent learns |
|---|---|
| [`searlo-search`](skills/searlo-search/SKILL.md) | Which call fits which question, how to name a site when a link is only a redirect, how to tell an AI Overview that was not shown from one that was only partly read, and what each error means |

One Markdown file. No script, nothing that runs by itself.

## Add it

```bash
npx skills add searlo-tech/skills
```

The [skills CLI](https://github.com/vercel-labs/skills) asks for which agents to add it. By hand: copy the folder `skills/searlo-search` into the skills folder of your agent.

## Connect Searlo

Pick one. The skill works with both.

- **API key.** Create a key in the [dashboard](https://dashboard.searlo.tech) under API Keys and set it in your terminal: `export SEARLO_API_KEY="sk_..."`. The agent calls the API with `curl`.
- **MCP server.** Address `https://api.searlo.tech/api/v1/mcp`, Streamable HTTP, your key in an `X-API-Key` header. Setup for each client: [searlo.tech/mcp](https://searlo.tech/mcp).

Searlo is a paid service. New accounts get free credits, and no card is needed for them. Current prices: [searlo.tech/pricing](https://searlo.tech/pricing).

## Ask in plain words

- "Which ten sites come up for *project management software* in Germany?"
- "What did the press write about electric ferries this week? Group it by story."
- "Does an AI Overview show for *best running shoes* in the UK, and does it cite example.com?"
- "Ask ChatGPT, Gemini and Copilot five times each for the best CRM for a small agency. How often is our brand named?"

## What leaves your machine

Your key and your queries go to `api.searlo.tech`. Searlo sends the query on to the search engine, or to the AI assistant asked, to get the answer. The skill tells the agent to keep keys, file contents and private details out of queries. Privacy policy: [searlo.tech/privacy](https://searlo.tech/privacy).

## Help

Documentation: [searlo.tech/docs](https://searlo.tech/docs) (as one Markdown file: [full.md](https://searlo.tech/docs/full.md)). Something wrong in the skill? Open an issue here, or write to hello@searlo.tech.

Searlo is an independent service, not affiliated with any search engine or AI provider named here.

MIT License.
