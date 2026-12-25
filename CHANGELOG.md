# Changelog

Changes to the LeadReef MCP server (`https://api.leadreef.ai/mcp`). The server is hosted, so every client gets a new version as soon as it ships; this file tracks what changed for tool callers. Breaking changes are marked.

## 1.4.0 (2026-12-24)

- Builds can use LeadReef's motion presets, the same scroll animations the LeadReef studio builds with. `get_build_brief` has a Motion section: three presets (Subtle, Lively, Cinematic) with the `data-mk` attributes to add per section and `data-mk-preset` to put on `body`.
- When a saved page uses those attributes, `save_site` and `edit_site` add the motion script that runs them; `read_site_file` shows your source without it. Without `data-mk` attributes nothing is added, and your own CSS or JS animations are kept as written.
- Plan limits: Pro now includes up to 60 new sites a month (was 100). Free 3, Starter 20 and Scale unlimited are unchanged.

## 1.3.0 (2026-12-19)

- New tool `add_business`: build a site for any business you describe, yours or a client's, not only a lead from a search. Starter, Pro and Scale; on Free it returns `PLAN_REQUIRED` with `required_plan: "starter"`.
- `add_business` returns a `business_id` and the questions still worth asking. An optional `google_maps_url` imports the business's Google listing for 1 credit, charged only when the listing is found and was not imported before.
- Custom businesses stay out of your Leads. Their sites show in Sites and count toward the plan's new sites a month.
- Styles: a found lead opens the first N styles for its business type (Free 1, Starter 10, Pro and Scale all). A custom business opens a fixed set across business types (Starter 10, Pro and Scale all).
- `choose_style` adds `lock_note` and `unlocks_with`.

## 1.2.3 (2026-12-19)

- New sites a month apply on every plan, with one counter shared with sites built inside LeadReef. Edits and new versions never count. (Limits at this version: Free 3, Starter 20, Pro 100, Scale unlimited; Pro changed to 60 in 1.4.0.)
- Styles per business: Free 1, Starter 10, Pro and Scale all.
- `SITE_QUOTA_EXHAUSTED` and `STYLE_LOCKED` carry `required_plan`.

## 1.2.2 (2026-12-17)

- `choose_style` can start one step earlier: without `lead_id` the picker shows the user's leads first, then the styles for the chosen one. With `lead_id` it opens straight on the styles. The picker also sets stock or AI images.
- `get_build_brief` with no arguments returns the brief the user just packed, attaches the reference's whole full-page screenshot in readable parts, and fails with `STYLE_LOCKED` or the new `STYLE_UNAVAILABLE` when the brief's style is no longer open, instead of switching styles.
- A brief for a lead that already has a site is a redesign, saved as its new version.
- On Pro and Scale, published and exported sites no longer carry the robots noindex tag; previews still do.
- The Free plan opens one style for each business, the best match for its type.

## 1.2.1 (2026-12-16)

- New tool `choose_style`: a style picker that opens inside Claude and ChatGPT as an MCP App (`ui://leadreef/style-picker.html`). Pick a look from a gallery in the chat and the build brief is created for you, so the whole flow (find leads, pick a style, build) stays in one conversation.
- Your AI app designs and writes the site itself, from the business facts, reviews and the style you picked. LeadReef no longer adds its own layout, motion or form code.
- The only things LeadReef adds to a saved site are a robots noindex tag and, on Free and Starter, a one-line LeadReef note after the footer.

## 1.2.0 (2026-12-15)

- Site building: 20 tools to build, check, edit and publish websites for your leads (`list_styles` through `verify_domain`), behind two new scopes, `sites:write` and `sites:publish`.
- Searches always return every business found, with no website or a weak one.
- `get_search` adds `incomplete` and `sources_unavailable`: when a source could not be searched, the results may be incomplete and that source's credits are returned.
- **Breaking:** `estimate_search` and `start_search` no longer take `website_status` or `contacts_filter`, and `get_search` no longer returns them in `query`. Sending them is rejected as an unknown argument. To narrow results, use the `get_search` and `list_leads` filters (`problem`, `has_email`, `has_phone`, `min_score`).

## 1.1.0 (2026-11-20)

- `start_search` and `estimate_search` take `sources`: Google Maps, Recent Ads and Open Web, in any combination.
- `get_search` and `list_leads` filter leads by text, problem, email, phone and minimum score. `list_searches` filters by status, text and free or paid.
- `start_search` is marked destructive because it spends credits, so clients ask before each paid search.
- Refresh tokens are advertised through `offline_access`.
- `top_issue` is the main website problem in plain words (for example "Slow to load"), and `get_lead` returns it too.
- **Breaking:** unknown arguments are rejected instead of ignored; plan errors return `plans_url` instead of `upgrade_url`; `list_leads` drops the `status` filter and, without `search_id`, is ranked by opportunity; `get_lead` returns each pitchable issue as `{ issue, pitch }` and no longer returns `other_signals`.

## 1.0.0 (2026-11-06)

First public release of the LeadReef MCP server.

- Nine tools: `get_account`, `list_supported_free_searches`, `estimate_search`, `start_search`, `get_search`, `list_searches`, `list_leads`, `get_lead`, `get_lead_contacts`.
- OAuth 2.1 with PKCE, Client ID Metadata Documents and Dynamic Client Registration.
- Streamable HTTP transport, MCP 2025-11-25 (2025-06-18, 2025-03-26 and 2024-11-05 also accepted).
