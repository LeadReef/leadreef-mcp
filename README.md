<p align="center">
  <a href="https://leadreef.ai/mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.svg">
      <img src="assets/logo.svg" alt="LeadReef" height="48">
    </picture>
  </a>
</p>

<h1 align="center">LeadReef MCP Server</h1>

<p align="center">
  Find local businesses with no website or a weak one, read their contacts, then build each lead a prototype site and draft the pitch, from Claude, ChatGPT, Cursor and any other MCP client.
</p>

<p align="center">
  <a href="https://leadreef.ai/mcp">Website</a> ·
  <a href="https://leadreef.ai/mcp/docs">Technical reference</a> ·
  <a href="https://leadreef.ai/mcp/website-builder">Website builder</a> ·
  <a href="docs/clients.md">Setup for every app</a> ·
  <a href="docs/tools.md">Tools</a> ·
  <a href="https://leadreef.ai/pricing">Pricing</a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=leadreef&config=eyJ1cmwiOiJodHRwczovL2FwaS5sZWFkcmVlZi5haS9tY3AifQ=="><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add LeadReef to Cursor" height="32"></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=leadreef&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.leadreef.ai%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_LeadReef-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white" alt="Install in VS Code" height="32"></a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/ai.leadreef/leadreef"><img src="https://glama.ai/mcp/connectors/ai.leadreef/leadreef/badges/score.svg" alt="LeadReef MCP connector on Glama"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.leadreef"><img src="https://img.shields.io/badge/MCP_Registry-ai.leadreef%2Fleadreef-14201B?style=flat-square" alt="Official MCP Registry: ai.leadreef/leadreef"></a>
  <img src="https://img.shields.io/badge/server-v1.4.0-D4316A?style=flat-square" alt="Server v1.4.0">
</p>

---

**LeadReef MCP** is the official remote [Model Context Protocol](https://modelcontextprotocol.io) server for [LeadReef](https://leadreef.ai), a lead finder for web designers and agencies. Connect it once, and your AI app can scan a city for local businesses that have no website or a weak one, rank them by how much they need a new site, and pull the phone, email and address. Then it can take the full pipeline: build the lead a prototype site in a style you pick, check it on desktop and phone, host a private preview, make a mockup and draft the cold email.

```
https://api.leadreef.ai/mcp
```

- **Nothing to install.** Remote server over Streamable HTTP. Paste the URL into your app.
- **Sign in with OAuth.** You sign in on leadreef.ai and click Allow. The AI app never sees your password.
- **Free to connect.** Works on every LeadReef plan, including Free (1 search a day and 3 new sites a month). Reading leads, contacts, sites and your balance costs nothing.
- **Your AI writes the site.** LeadReef supplies the business's real facts, reviews and photos plus the reference style you pick. Claude, ChatGPT or Cursor designs and writes the site on its own model; LeadReef checks it and hosts it.
- **You stay in control.** LeadReef never sends messages. Publishing a site live is a separate permission and goes to your own Vercel account.

## Quick start

| App | How to connect |
| --- | --- |
| **Claude** (web and desktop) | Customize → Connectors → + Add → *Add custom connector* → paste the URL. [Guide](https://leadreef.ai/mcp/claude) |
| **ChatGPT** (web) | chatgpt.com/plugins → + → *Add custom MCP server* → paste the URL, choose OAuth. [Guide](https://leadreef.ai/mcp/chatgpt) |
| **Claude Code** | `claude mcp add --transport http leadreef https://api.leadreef.ai/mcp`, then `/mcp` → Authenticate |
| **Cursor** | Click *Add to Cursor* above, or paste [`configs/cursor-mcp.json`](configs/cursor-mcp.json) into `~/.cursor/mcp.json`. [Guide](https://leadreef.ai/mcp/cursor) |
| **VS Code** (Copilot agent mode) | Click *Install in VS Code* above, or use [`configs/vscode-mcp.json`](configs/vscode-mcp.json) |
| **Gemini CLI** | `gemini extensions install https://github.com/LeadReef/leadreef-mcp`, then `/mcp auth leadreef` |
| **Codex** | Add [`configs/codex-config.toml`](configs/codex-config.toml) to `~/.codex/config.toml`, then `codex mcp login leadreef` |
| **Devin Desktop** | `devin mcp add leadreef https://api.leadreef.ai/mcp`, then `devin mcp login leadreef` |
| **Mistral Vibe** | Work → Connectors → + Add Connector → *Custom MCP Connector* → paste the URL |

Step-by-step instructions for each app: [docs/clients.md](docs/clients.md).

### Claude Code plugin

This repository is also a Claude Code plugin with the server and two workflow skills, [find-leads](skills/find-leads/SKILL.md) and [build-site](skills/build-site/SKILL.md):

```
/plugin marketplace add LeadReef/leadreef-mcp
/plugin install leadreef@leadreef
```

## What you can ask

**Find leads**
- "Find dentists in Austin with no website or a weak one and rank them by how much they need a new site."
- "Which of my saved leads have 4.5+ stars on Google but no site?"
- "Get the email and phone for Bella Vista Trattoria."

**Build the prototype site**
- "Build a site for the top lead from my Austin dentists search."
- "Show me styles for Bella Vista Trattoria and build it in the warmest one."
- "Build a site for my client Oak & Ivy Florist in Leeds. Here is the link to their Google Maps listing." (Starter and up)
- "On the Bella Vista site, move the booking button above the menu."

**Pitch and publish**
- "Make a phone mockup of the new site and write a 3-line cold email to go with it."
- "Publish the Bella Vista site to my Vercel and connect bellavista.co.uk." (Pro and Scale)

More, with the tools each prompt uses: [docs/examples.md](docs/examples.md).

## Tools

32 tools in three groups. Reading leads, contacts, the account and sites is free. `start_search` spends search credits; building sites follows the plan's monthly sites and credits. Full parameters, return fields and errors: [docs/tools.md](docs/tools.md).

### Leads and account (9)

| Tool | What it does | Cost |
| --- | --- | --- |
| `get_account` | Your plan, credit balance and free searches left today | Free |
| `list_supported_free_searches` | Business type and city pairs the Free plan can search | Free |
| `estimate_search` | What a search would cost and whether your account can run it | Free |
| `start_search` | Starts a search for businesses with no website or a weak one, on Google Maps, Recent Ads and Open Web | Credits, or the daily free search |
| `get_search` | Status of a search and its leads, best opportunities first, with filters | Free |
| `list_searches` | Your past searches, newest first | Free |
| `list_leads` | Saved leads across searches, filtered by problem, email, phone or score | Free |
| `get_lead` | One lead's card: what is wrong with its site and what to pitch | Free |
| `get_lead_contacts` | One lead's phone, email, address and social profiles | Free |

### Build and edit sites (20)

| Tool | What it does | Cost |
| --- | --- | --- |
| `choose_style` | Opens a picker in the chat: the user's leads, then the reference styles that fit one. The pick packs the build brief | Free |
| `list_styles` | The style library as data, best matches for a lead first | Free |
| `add_business` | Starts a site for any business you describe, yours or a client's (Starter and up) | Free; Google listing import 1 credit |
| `create_build_brief` | Starts a build for a lead with a named style and the user's wishes | Free |
| `get_build_brief` | Business facts, reviews, the brief and the reference style (full-page screenshot and design tokens) | Free |
| `get_style_components` | Optional: the reference's markup per section and its button, input and card styling | Free |
| `get_brand_assets` | Logo, brand colors, fonts and real photos from the business's current site | Free |
| `search_photos` | Stock photos as permanent LeadReef-hosted URLs | Free |
| `generate_image` | One photo-realistic AI image as a permanent URL | About 0.3 to 0.5 credits |
| `import_image` | Copies an image from a public URL into LeadReef storage | Free |
| `save_site` | Saves the files the AI wrote as a new site or version; returns a private preview URL and an audit | Paid plans: 2.5 credits new, 1 per new version |
| `edit_site` | Exact text edits to a site's files, saved as a new version | Paid plans: 0.1 credits per edit |
| `read_site_file` | One file of a site as the AI wrote it | Free |
| `get_site` | Preview and live URLs, version, files, audit, domain and DNS records | Free |
| `list_sites` | Your sites, built in an AI app or in the LeadReef studio | Free |
| `list_site_versions` | Saved versions of a site with what changed | Free |
| `restore_site_version` | Brings back an older version as the new latest one | Free |
| `check_site` | Opens the site in a real browser on desktop and phone: screenshots plus checks | Free |
| `render_mockup` | A device mockup or a before and after picture for the pitch | Free |
| `save_outreach` | Stores a cold email and optional SMS on the lead. Nothing is sent | Free |

### Publish (3, Pro and Scale)

| Tool | What it does | Cost |
| --- | --- | --- |
| `deploy_site` | Publishes the latest version to your own Vercel account and returns the live URL | Free |
| `connect_domain` | Attaches a custom domain and returns the DNS records to add | Free |
| `verify_domain` | Checks the domain's DNS and that it serves the site | Free |

How the site tools run together, from picking a style to the preview link: [leadreef.ai/mcp/website-builder](https://leadreef.ai/mcp/website-builder).

## Pricing

The MCP server is included in every LeadReef plan. Searches and sites use the same credits and monthly limits as the LeadReef app, from the same balance.

| Plan | Price | Leads | Sites |
| --- | --- | --- | --- |
| Free | $0 | 1 search a day, up to 10 leads, 10 business types × 10 cities | Up to 3 new sites a month, the best-matching style for each business, private previews |
| Starter | $14/month | 60 credits, Google Maps, any city | Up to 20 new sites a month, 10 styles per business type, sites for your own clients |
| Pro | $49/month | 250 credits, adds Recent Ads and Open Web | Up to 60 new sites a month, every style, publish to your own Vercel with your client's domain, no LeadReef note |
| Scale | $99/month | 600 credits | Unlimited new sites while your credits last, priority AI generation |

- A standard search costs from 2 credits.
- On paid plans a new site costs 2.5 credits, a new version 1 credit and an edit 0.1 credits. On Free, saves and edits use no credits.
- New sites count once against the monthly limit, which is shared with sites built in the LeadReef app. Edits, new versions and restores never count.

Current prices: [leadreef.ai/pricing](https://leadreef.ai/pricing).

## Security and privacy

- **OAuth 2.1 with PKCE.** You sign in on leadreef.ai and approve the app there. Tokens go in the `Authorization` header, never in the URL.
- **Four scopes.** `leads:read` reads searches, leads, contacts and the account. `leads:search` runs searches, which spend credits. `sites:write` builds, edits and reads your sites. `sites:publish` publishes sites to your own Vercel and connects domains.
- **Your Vercel token stays in LeadReef.** You save it in LeadReef settings. It never passes through the chat.
- **Previews stay private.** Preview links carry a robots noindex tag. Nothing goes live until you publish.
- **No outbound actions.** LeadReef never sends emails or SMS. `save_outreach` only stores a draft; you send every message yourself.
- **Disconnect in one click.** Settings → Connected apps in LeadReef lists every app with its last use. Disconnect ends access at once.

Report a security issue: see [SECURITY.md](SECURITY.md). Privacy policy: [leadreef.ai/privacy](https://leadreef.ai/privacy).

## FAQ

**What is the LeadReef MCP server?**
A remote MCP server that lets AI apps use LeadReef: search a city for local businesses with no website or a weak one, read the leads and their contacts, and build each lead a prototype site with a private preview, a mockup and a drafted cold email. You connect it with one URL and sign in on leadreef.ai.

**Do I need to install anything?**
No. It is a hosted server at `https://api.leadreef.ai/mcp`. There is no package to run, no API key to copy and nothing to self-host.

**Is it free?**
Connecting is free on every plan. Reading leads, contacts, sites and your balance is free. A search uses credits, or the daily free search on the Free plan. Free includes 3 new sites a month; on paid plans sites use credits when saved.

**Can Claude or ChatGPT build a website with it?**
Yes. Ask for a site for a lead. A style picker opens in the chat, your AI app gets the business's facts, reviews and photos plus the reference style, and writes the site itself. LeadReef checks it on desktop and phone and returns a private preview link.

**Can I build a site for a business that is not one of my leads?**
On Starter, Pro and Scale, yes. Describe the business or paste its Google Maps link, and `add_business` adds it before the build. On Free, sites are built for leads found with `start_search`.

**Can the AI send emails or publish without me?**
It cannot send anything: LeadReef has no sending tools. Publishing needs the separate `sites:publish` permission, a Pro or Scale plan and your own Vercel token saved in LeadReef.

**Which apps work with it?**
Claude, ChatGPT, Claude Code, Cursor, VS Code with Copilot, Gemini CLI, Codex, Devin Desktop, Mistral Vibe, and any other client that supports remote MCP servers with OAuth sign-in. In Claude and ChatGPT the style picker opens as an interactive view; other apps get the same choices as a numbered list.

**Which countries and business types can I search?**
Paid plans search any business type in any city across 54 countries, including the US, Canada, the UK, most of Europe, Australia and India. The Free plan searches a fixed list of 10 business types × 10 cities; ask the AI to run `list_supported_free_searches` to see them.

**Is this repository the server source code?**
No. The server is hosted by LeadReef. This repository holds the public documentation, client configs, a Claude Code plugin, a Gemini CLI extension and registry metadata.

## About this repository

| Path | What it is |
| --- | --- |
| [`server.json`](server.json) | Entry for the [Official MCP Registry](https://registry.modelcontextprotocol.io) |
| [`.mcp.json`](.mcp.json) | MCP config for Claude Code and the plugin |
| [`.claude-plugin/`](.claude-plugin) | Claude Code plugin and marketplace manifest |
| [`gemini-extension.json`](gemini-extension.json), [`GEMINI.md`](GEMINI.md) | Gemini CLI extension |
| [`AGENTS.md`](AGENTS.md) | Instructions for Codex and other agents that read AGENTS.md |
| [`skills/find-leads/`](skills/find-leads/SKILL.md) | Workflow skill: estimate, search, review leads, write the pitch |
| [`skills/build-site/`](skills/build-site/SKILL.md) | Workflow skill: pick a style, build, check, edit, mockup and publish |
| [`configs/`](configs) | Ready-to-paste configs for Cursor, VS Code, Codex, Gemini CLI and Devin |
| [`docs/`](docs) | Setup guides, tool reference and example prompts |
| [`CHANGELOG.md`](CHANGELOG.md) | Server changes by version |
| [`glama.json`](glama.json) | Maintainer metadata for Glama |

## Support

- Email: [support@leadreef.ai](mailto:support@leadreef.ai)
- Issues with the docs or configs in this repository: [open an issue](https://github.com/LeadReef/leadreef-mcp/issues)
- Free AI skills for web designers: [leadreef.ai/ai-tools](https://leadreef.ai/ai-tools)
- Free tools for web designers: [leadreef.ai/tools](https://leadreef.ai/tools)

## License

The documentation and configuration files in this repository are released under the [MIT License](LICENSE). The LeadReef service is covered by the [LeadReef Terms](https://leadreef.ai/terms).
