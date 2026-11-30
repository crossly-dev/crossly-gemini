# Crossly extension for Gemini CLI

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Docs](https://img.shields.io/badge/docs-crossly.net-0a7cff.svg)](https://crossly.net/docs/mcp-agent)

Run a reselling business from [Gemini CLI](https://github.com/google-gemini/gemini-cli). This extension connects Gemini to [Crossly](https://crossly.net), the crosslisting platform for resellers, through Crossly's official MCP server [`@crossly/mcp`](https://www.npmjs.com/package/@crossly/mcp).

```bash
gemini extensions install https://github.com/crossly-dev/crossly-gemini
```

Gemini asks for your **Crossly personal access token** during install and keeps it in your system keychain. Create one at crossly.net → **Settings → API & developers → Personal Access Tokens** with only the scopes you need (read-only: `inventory:read`, `listings:read`, `orders:read`, `sales:read`, `analytics:read`; add `listings:write`/`inventory:write` to crosspost and edit, `orders:write` for tracking). Change it later with `gemini extensions config crossly`.

Requires Node.js 20+ (for `npx`).

## Use it

Ask in plain English:

- "List my Levi's 501s on eBay, Poshmark and Mercari for $48."
- "What sold this week and what was my profit after fees?"
- "Add tracking 1Z999AA10123456784 to my latest Poshmark order."

Or use the commands:

| Command | Does |
|---|---|
| `/crossly:sales [period]` | Sales, revenue, fees and net profit by marketplace (default: last 7 days) |
| `/crossly:stale [age]` | Listings with no sale for a while, with suggested price drops (applies nothing until you confirm) |
| `/crossly:crosspost <item>` | Create a listing and crosspost it, then report each marketplace's result |

## What's inside

| File | Purpose |
|---|---|
| `gemini-extension.json` | Runs `npx -y @crossly/mcp`; your token is passed as `CROSSLY_PAT` |
| `GEMINI.md` | Working rules for the model (read first, confirm destructive actions, async crossposting) |
| `commands/crossly/*.toml` | The slash commands above |
| `skills/` | Crosspost and orders/sales playbooks |

## Privacy and security

- The MCP server runs on your machine and talks only to the Crossly API (`https://crossly.net/api`) with your token. Nothing goes to third parties.
- The token is stored in your system keychain by Gemini CLI. Revoke it any time in Crossly's settings.
- Privacy policy: https://crossly.net/legal/privacy · Terms: https://crossly.net/legal/terms

## Support

support@crossly.net · Docs: https://crossly.net/docs/mcp-agent · Issues: https://github.com/crossly-dev/crossly-gemini/issues

## Links

- [Create a free Crossly account](https://crossly.net/register)
- [MCP and AI agent guide](https://crossly.net/docs/mcp-agent)
- [All Crossly developer tools](https://github.com/crossly-dev)

## License

[MIT](LICENSE)
