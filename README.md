# Mireye skills

Agent skills for US land and property data. Each skill tells an AI agent which Mireye tools to call, in what order, which field names to ask for, what to cite and what the data cannot answer. The skills cover parcels, property owners, zoning, flood zones, wetlands, building permits and power infrastructure such as substations and transmission lines. They use the Mireye MCP server at `https://api.mireye.com/mcp`, or the Mireye HTTP API as a fallback.

## Install

### Any agent, with the skills CLI

```bash
npx skills add Mireye-Labs/skills
```

One skill, for one agent:

```bash
npx skills add Mireye-Labs/skills --skill parcel-lookup -a claude-code
```

Then connect the Mireye MCP server (next section). The skills CLI installs the skill files only.

### Claude Code plugin

The plugin installs all eight skills and adds the MCP server.

```bash
claude plugin marketplace add Mireye-Labs/skills
claude plugin install mireye@mireye-skills
```

Then sign in: type `/mcp` in Claude Code, pick `mireye-earth` and choose Authenticate.

### Gemini CLI extension

The extension installs the skills and adds the MCP server.

```bash
gemini extensions install https://github.com/Mireye-Labs/skills
```

## Connect the Mireye MCP server

One URL. Nothing to install.

```text
https://api.mireye.com/mcp
```

- You sign in with a Mireye account in the browser. No account yet: https://www.mireye.com/signup
- The MCP URL does not take API keys.

| App | How to add it |
|---|---|
| Claude Code | `claude mcp add --transport http --scope user mireye-earth https://api.mireye.com/mcp` then `claude mcp login mireye-earth` |
| Codex | `codex mcp add mireye-earth --url https://api.mireye.com/mcp` then `codex mcp login mireye-earth` |
| Gemini CLI | `gemini mcp add --transport http mireye-earth https://api.mireye.com/mcp` |
| Cursor | In `~/.cursor/mcp.json`, under `mcpServers`, add `"mireye-earth": {"url": "https://api.mireye.com/mcp"}` |
| Claude, ChatGPT, Perplexity | Add a custom connector or MCP server with the URL above and choose OAuth |

Full steps for each app: https://docs.mireye.com/mcp/installation

### No MCP: the HTTP API

Code that runs with nobody there to sign in uses the HTTP API.

- Base URL: `https://api.mireye.com`
- Send an API key in the `X-API-Key` header. Create one in the dashboard: https://www.mireye.com/dashboard/keys
- Each skill names the REST call that matches its MCP tool.

## Skills

| Skill | Use it for | Main tools |
|---|---|---|
| [parcel-lookup](skills/parcel-lookup/SKILL.md) | One parcel by address, coordinate or parcel number (APN): acreage, boundary, zoning, value, last sale | `mireye_enrich`, `mireye_search` |
| [property-owner-lookup](skills/property-owner-lookup/SKILL.md) | The property owner of record and mailing address, and other parcels at that mailing address | `mireye_enrich`, `mireye_search` |
| [llc-owner](skills/llc-owner/SKILL.md) | The property-record side of tracing an LLC or trust owner | `mireye_enrich`, `mireye_search` |
| [land-search](skills/land-search/SKILL.md) | A list of parcels by state, county, acreage, zoning, owner, flood, slope or distance to power | `mireye_search`, `mireye_list_fields` |
| [flood-and-wetlands-check](skills/flood-and-wetlands-check/SKILL.md) | FEMA flood zone and mapped wetlands at a point or across a parcel | `mireye_fetch`, `mireye_enrich` |
| [building-permit-history](skills/building-permit-history/SKILL.md) | Building permits for a property, city, county, ZIP or contractor, where Mireye has the city's records | `mireye_permits_search`, `mireye_permits_get`, `mireye_permits_stats`, `mireye_permits_parcels` |
| [site-screen](skills/site-screen/SKILL.md) | A first-pass screen of one site: zoning, flood, wetlands, slope, power, water and sewer, environmental flags | `mireye_geocode`, `mireye_enrich`, `mireye_fetch`, `mireye_proximity` |
| [power-near-parcel](skills/power-near-parcel/SKILL.md) | Nearest substation and transmission line, voltage, utility and grid operator | `mireye_fetch`, `mireye_enrich`, `mireye_proximity` |

## Good to know

- Parcel data covers the 50 US states and DC.
- Building permit coverage is partial. Permit answers carry a coverage label. Check which offices are collected in a state with `GET https://api.mireye.com/v1/permits/coverage?state=TX`. It needs no key.
- Some calls are charged to your Mireye account. See https://www.mireye.com/pricing
- Field names change over time. The current lists are public and need no key:
  - `GET https://api.mireye.com/v1/meta/fields` (Fetch)
  - `GET https://api.mireye.com/v1/enrich/fields` (Enrich)
  - `GET https://api.mireye.com/v1/search/fields` (Search)

## Links

- Docs: https://docs.mireye.com
- MCP tools: https://docs.mireye.com/mcp/tools
- Privacy: https://www.mireye.com/privacy
- Terms: https://www.mireye.com/terms

## License

MIT. See [LICENSE](LICENSE).
