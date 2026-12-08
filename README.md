# Shikayat MCP server

Complaint help for India inside Claude, ChatGPT and other AI assistants: where to complain, by when, and in what words.

**Server:** `https://api.shikayat.co/mcp` (Streamable HTTP, OAuth sign-in with your Shikayat account, free)
**Docs:** https://shikayat.co/mcp/

## Connect
- **Claude:** Settings → Connectors → Add custom connector, paste the server address.
- **ChatGPT:** turn on developer mode, then add a connector with the address.
- **Cursor, VS Code and others:** add a remote MCP server with the address.

```json
{ "mcpServers": { "shikayat": { "url": "https://api.shikayat.co/mcp" } } }
```

## Tools
| Tool | What it does |
|---|---|
| `list_categories` | Complaint categories |
| `get_action_plan` | Where to complain, in what order |
| `get_authority` | An authority, portal or helpline |
| `check_time_limit` | Indicative last dates |
| `search_guides` | Advocate-reviewed guides |
| `get_template` | Sample complaint and notice formats |
| `get_pricing` | Optional paid services |
| `create_case` | Open a case in your account, after you confirm |
| `list_my_cases`, `get_case_status` | Your own cases |

Nothing is sent or filed from the assistant, and it takes no payments.

## Privacy and support
[Privacy](https://shikayat.co/privacy) · [Terms](https://shikayat.co/terms) · abystechdev@gmail.com

Published by Wizdoor Technologies Private Limited. Shikayat is not a law firm; nothing here is legal advice.

This repository holds the listing information only; the server source is not public.
