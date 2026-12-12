<p align="center"><img src="assets/logo-400.png" width="120" alt="Trvlrr"></p>

# Trvlrr MCP server

**Your travel journal in any AI assistant.** Connect [Trvlrr](https://trvlrr.app) to Claude,
ChatGPT, Muse, Cursor or any app that speaks the
[Model Context Protocol](https://modelcontextprotocol.io). Tell it where you've been and it
saves each trip; ask about every trip you've taken and the ones you're planning (flights,
trains, stays, activities and expenses); see your lifetime travel stats; find photos by
describing them; add a booking by pasting it; or bring a whole trip across from another app.

```
https://trvlrr.app/mcp
```

A hosted, remote server (Streamable HTTP). There's nothing to install and no API key: the first
time a tool is used you sign in to your own Trvlrr account in the browser and approve the
connection. You can disconnect it any time from **Profile → Connected apps** in Trvlrr.

> This repository holds connection instructions and configuration only. The Trvlrr service and
> its server code are not here.

## Try asking

New to Trvlrr? Start with **"Add my last three trips to Trvlrr."** The assistant asks where you
went, roughly when and who with, and saves each one as a trip.

- "Which countries have I been to, and how many trips have I taken?"
- "Where are we staying in Kyoto, and when do we fly home?"
- "Add this hotel confirmation to my Japan trip."
- "Find my photo of the Rialto Bridge." *(Trvlrr Plus)*
- "Plan a relaxed day in Hakone around what we've booked."
- "Bring this itinerary across from my notes."

## Connect it

| App | How |
|---|---|
| **Claude** | Listed in Claude's connector directory: Settings → Connectors → Discover → **Trvlrr** ([listing](https://claude.ai/directory/connectors/trvlrr)). |
| **ChatGPT** | Listed in ChatGPT's plugin directory: Plugins → **Trvlrr** → Install plugin ([listing](https://chatgpt.com/plugins/plugin_asdk_app_6abdce2e03748191ac9e9e811c69d576)). |
| **Muse** | Listed in Muse's connectors: Settings → Connectors → **Trvlrr** → Connect, or ask Muse to "connect Trvlrr". |
| **Claude Code** | `claude mcp add --transport http trvlrr https://trvlrr.app/mcp` |
| **Cursor** | Settings → MCP → Add server, or add `mcp.json` from this repo to `~/.cursor/mcp.json`. |
| **VS Code** | Command palette → *MCP: Add Server* → HTTP → `https://trvlrr.app/mcp` |
| **Gemini CLI** | `gemini extensions install https://github.com/sanjaybhagia/trvlrr-mcp` |
| **Raycast** | In the *Model Context Protocol Registry* extension, under official servers. |
| **Anything else** | Point it at `https://trvlrr.app/mcp`; for stdio-only apps use `npx -y mcp-remote https://trvlrr.app/mcp` (see [llms-install.md](llms-install.md)). |

Step-by-step guides, with screenshots of where each setting lives: **[trvlrr.app/assistants](https://trvlrr.app/assistants)**.

## Tools

| Tool | What it does |
|---|---|
| `list_trips` | Every trip, newest first: dates, status, places, travellers, photo count. |
| `get_trip` | One trip in full — transport, stays, activities, documents; optionally costs, packing list and photos. |
| `get_stats` | Lifetime numbers over trips that have happened: countries, cities, flights, distance, days away. |
| `search_photos` | Find photos by describing them. *Trvlrr Plus.* |
| `get_file` | Open a photo or a trip document such as an e-ticket. |
| `get_story` | A trip's written story, with its photos. |
| `import_trip` | Bring in a whole trip with its transport, stays, activities and expenses. |
| `save_items` | Add or update transport, stays, activities, expenses, packing items or places. |
| `save_story` | Write or replace a trip's story. Sharing it is chosen in the app, never by the tool. |
| `update_trip` | Change a trip's details, merge two trips, settle flagged cancellations. |
| `update_profile` | The travel profile, the homes you've lived in, and the people you travel with. |
| `delete_items` | Permanently delete trips or items, after the person confirms. |

Every tool has annotations (read-only or destructive) and an output schema. Trvlrr can't book
or pay for travel, check anyone in, or sign in to airline, hotel or email accounts.

## Plans

Connecting is free, and so are reading your trips, adding bookings and importing. The free
plan keeps up to 10 trips, through an assistant as in the app;
[Trvlrr Plus](https://trvlrr.app/pricing) keeps every trip and adds photo search and packing
lists. A connection can also be **read only**: choose it when you approve, and the assistant
gets only the reading tools.

## Auth details

- OAuth 2.1, PKCE (S256), public clients; scopes `trvlrr`, `trvlrr.read` (read only) and
  `offline_access`
- Dynamic client registration at `https://trvlrr.app/oauth/register`, and client ID metadata
  documents
- Discovery: `https://trvlrr.app/.well-known/oauth-protected-resource` and
  `https://trvlrr.app/.well-known/oauth-authorization-server`
- Access tokens last an hour; refresh tokens rotate and last 90 days
- Official MCP Registry name: `app.trvlrr/trvlrr` ([server.json](server.json))

## Links

[trvlrr.app](https://trvlrr.app) · [Claude & ChatGPT](https://trvlrr.app/features/ai-assistant) ·
[Privacy](https://trvlrr.app/privacy) · [Terms](https://trvlrr.app/terms) ·
[Support](https://trvlrr.app/support) · support@trvlrr.app · Trvlrr for
[iPhone](https://apps.apple.com/app/id6807719584) and
[Android](https://play.google.com/store/apps/details?id=com.arigato.travelog)

Made in Sydney by Arigato Consulting Pty Ltd. The files in this repository are MIT licensed;
see [LICENSE](LICENSE).
