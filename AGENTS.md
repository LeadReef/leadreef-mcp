# LeadReef

The `leadreef` MCP server finds local businesses with no website or a weak one, returns their contacts, and builds each lead a prototype site with a private preview.

- Connect the server at https://api.leadreef.ai/mcp and sign in when asked (Codex: `codex mcp login leadreef`).
- Searches: only `start_search` spends anything (credits, or the daily free search on the Free plan). Reading leads, contacts, sites and the account is free.
- Before `start_search`, call `get_account` and `estimate_search`, tell the user the cost and wait for a yes. Do not pass `website_status` or `contacts_filter`; filter results with `get_search` or `list_leads` instead.
- After `start_search`, call `get_search` with `wait_seconds: 25` until the status is `done` or `done_empty`.
- Sites: call `choose_style` (with `lead_id`, or without it to let the user pick a lead), then `get_build_brief`. You design and write the site from the brief facts only, then `save_site`, `check_site`, and `edit_site` for changes. New sites count toward the plan's monthly limit; on paid plans saves and edits use credits.
- Publish with `deploy_site` only when the user asks (Pro and Scale, to their own Vercel).
- Write pitches only from facts returned by `get_lead` and `get_lead_contacts`. LeadReef never sends messages; `save_outreach` stores a draft and the user sends it.

Workflows: skills/find-leads/SKILL.md and skills/build-site/SKILL.md. Tool reference: https://leadreef.ai/mcp/docs
