# LeadReef MCP tool reference

Canonical page: https://leadreef.ai/mcp/docs
Last updated: 2026-12-23 · Server v1.4.0 · MCP 2025-11-25
Changes by version: [CHANGELOG.md](../CHANGELOG.md)
Setup guides: https://leadreef.ai/mcp#setup

## Connection

- **Server URL:** https://api.leadreef.ai/mcp
- **Transport:** Streamable HTTP. Remote server, nothing to install. Stateless: every request is a POST and gets a JSON response; there are no sessions and no server-sent event stream.
- **Protocol:** MCP 2025-11-25. Clients on 2025-06-18, 2025-03-26 and 2024-11-05 are also accepted.
- **Capabilities:** Tools, plus one MCP App view: the `choose_style` picker (`ui://leadreef/style-picker.html`), served as a resource to hosts that support MCP Apps (`io.modelcontextprotocol/ui`). Hosts without MCP Apps get the same choices as numbered text. No prompts or sampling.
- **Cannot:** Send messages, delete leads or change billing. Publishing sites needs the separate sites:publish permission, and goes to your own Vercel account.

## Authorization

OAuth 2.1 with PKCE (S256). The user signs in on leadreef.ai and approves the client there; the client never sees the password. Unauthenticated requests get 401 with a WWW-Authenticate header pointing to the resource metadata.

- **Resource metadata:** https://api.leadreef.ai/.well-known/oauth-protected-resource/mcp
- **Server metadata:** https://api.leadreef.ai/.well-known/oauth-authorization-server/api/auth
- **Client registration:** Client ID Metadata Documents (an HTTPS URL as client_id), or Dynamic Client Registration (RFC 7591). No pre-registration needed.
- **Tokens:** Bearer access tokens in the Authorization header (never in the URL), with refresh tokens through offline_access. Access stops at once when the user disconnects the app in Settings → Connected apps.

### Scopes

- `leads:read`: Read searches, leads, contacts and account. Required by every lead and account tool except start_search.
- `leads:search`: Run searches, which spend credits. Required by start_search.
- `sites:write`: Build and edit websites for your leads and for businesses you add, read your sites, find photos for them (AI images use credits). Required by every site tool except deploy_site, connect_domain and verify_domain.
- `sites:publish`: Publish your sites to your own Vercel account and connect domains. Required by deploy_site, connect_domain and verify_domain.

## Rate limits

Per user, across all connected apps. Over a tool limit, the call returns RATE_LIMITED with the seconds to wait.

- 60 / min: All tool calls
- 10 / min: start_search, and 100 a day
- 300 / hour: get_lead_contacts
- 120 / min: HTTP requests to /mcp

## Tools (32)

Reading leads, contacts, the account and sites is free; start_search spends search credits, and building sites follows the plan's monthly sites and credits.

How the site tools run together, from picking a style to the preview link: https://leadreef.ai/mcp/website-builder

### Leads and account

Find leads and read them. Only start_search spends credits.

| Tool | What it does | Parameters | Returns | Scope | Cost |
| --- | --- | --- | --- | --- | --- |
| `get_account` | Returns your plan, credit balance and, on the free plan, how many free searches are left today. | None | plan, credits_balance, free_search (limit, used, remaining, resets_at), can_use_extended_search, pricing_url | leads:read | Free |
| `list_supported_free_searches` | Lists the business type + city pairs the free plan can search. | country (ISO-2, optional), business_type (optional filter) | combos (business_type, location, country), total | leads:read | Free |
| `estimate_search` | Shows what a search would cost and whether your account can run it, without starting it or charging anything. | Same as start_search, without idempotency_key | mode (free \| paid), cost_min, cost_max, credits_balance, can_run, blocked_reason, message | leads:read | Free |
| `start_search` | Starts a search for local businesses with no website or a weak one. Returns a search_id right away. | business_type, country, location (required on Free), sources (maps \| recent_ads \| open_web, any combination) or depth (standard = Google Maps, extended = all three), idempotency_key | search_id, status (pending), mode, credits_charged, credits_balance, free_search_remaining, next_step | leads:search | Free plan: the daily free search. Paid plans: 2-2.5 credits with Google Maps, up to 7.3-8.8 credits with Google Maps, Recent Ads and Open Web (Recent Ads and Open Web on Pro and Scale) |
| `get_search` | Returns the status of a search and the leads found so far, best opportunities first. Waits up to 25 seconds for it to finish. Optional filters narrow the leads; progress always counts the whole search. | search_id, wait_seconds (0-25), page, per_page (up to 25), include_images, filters: query, problem (no_website \| weak_website \| site_not_working \| site_ok \| cant_assess, any combination), has_email, has_phone, min_score (0-100) | status (pending \| collecting \| analyzing \| done \| done_empty), query, progress, a page of leads ranked by opportunity, total_leads, next_page, credits_charged, credits_refunded, incomplete, sources_unavailable, poll_again_after_seconds | leads:read | Free |
| `list_searches` | Lists your lead searches, newest first, with optional filters. | status (running \| done \| failed, any combination), query (business type or location), mode (free \| paid), page, per_page (up to 25) | searches (search_id, business_type, location, status, lead_count, mode, created_at), total, next_page | leads:read | Free |
| `list_leads` | Without search_id: your saved leads across all searches, as on the Leads page (ranked by opportunity, unscored first, leads whose website is fine left out). With search_id: every lead of that search, as get_search returns it. Same filters as get_search. | search_id, query, problem (no_website \| weak_website \| site_not_working \| site_ok \| cant_assess, any combination), has_email, has_phone, min_score (0-100), page, per_page (up to 25) | leads (business, city, website, problem, top issue, opportunity score, rating), total, page, next_page | leads:read | Free |
| `get_lead` | One lead's full card: what is wrong with its website, the issues worth pitching, screenshots and any drafted outreach. | lead_id, include_images | the lead card plus explanation, pitchable_signals (issue + pitch), screenshots, existing_drafts, has_built_site | leads:read | Free |
| `get_lead_contacts` | One lead's phone, email, address and social profiles, as shown in the app. | lead_id | phone, email, address, hours, contact_page_url, socials, website_url, maps_url, app_url | leads:read | Free |

### Build and edit sites

Styles, the build kit, photos, saving, editing, checks and the pitch. New sites count toward the plan's monthly sites (Free includes 3 a month, Starter 20, Pro 60, Scale unlimited); on paid plans saves, edits and AI images also use credits.

| Tool | What it does | Parameters | Returns | Scope | Cost |
| --- | --- | --- | --- | --- | --- |
| `list_styles` | Lists the style library as data: curated reference websites a new site can take its look from. With lead_id the first styles for that business type come first (a business from add_business gets a fixed set across business types). Styles marked locked are not on the current plan. To let the user pick visually, use choose_style. | lead_id, query, theme (light \| dark), include_locked, include_images, page, per_page (up to 30) | styles (id, name, mood, tags, locked, thumbnail), total, page | sites:write | Free |
| `choose_style` | Opens a picker right in the chat (an interactive MCP App in Claude and ChatGPT). With lead_id it shows the reference styles that fit that lead; without it the user first picks one of their leads, then the style. The pick (with optional notes and stock or AI images) packs the build brief; the AI then fetches it with get_build_brief. In apps without interactive views, the AI lists the leads or styles by number instead. | lead_id (optional), search_id, query, page | step (lead \| style), leads, lead, styles (locked flags), open_on_plan, lock_note (e.g. "10 styles on Starter. Pro opens all 159."), unlocks_with (plan name) | sites:write | Free |
| `add_business` | Starts a site for any business you describe, yours or a client's, not only a lead from a search. The AI asks you for the facts (name, type, city, phone or email, address, hours, services, about, real reviews with names, opening year, website and socials), calls add_business, and gets a business_id plus the questions still worth asking. Call it again with business_id to add facts, then pick a style with choose_style (lead_id = business_id) and build as usual. An optional link to the business on Maps imports the business's listing (rating, reviews, hours, contacts, description). The business never appears in your Leads; its site shows in Sites. Starter, Pro and Scale; on Free, sites are built for leads from start_search. | business_id, name, business_type, city, address, phone, email, website, description, opening_year, hours, services, socials, reviews (author, text, rating), google_maps_url | business_id, created, name, business_type, city, facts, missing (field, ask), google (status, listing_name, credits_charged), credits_balance, next_step | sites:write | Free to add; importing the Google listing: 1 credit (Starter and up) |
| `create_build_brief` | Starts a website build for one of your leads: records the style the user picked and their wishes, and returns a build_id. Without notes, the brief is composed from the lead's facts. If the lead already has a site, saving creates a new version of it. Every plan but Scale has a monthly limit of new sites. | lead_id, style_id (the style the user picked), notes, brand_colors (up to 5, #rrggbb), reference_links (up to 5) | build_id, brief code (lr_xxxxxx), style, next_step | sites:write | Free (up to 3 new sites a month on Free) |
| `get_build_brief` | Returns everything LeadReef knows for a build: business facts and reviews, the user's brief, and the reference style the user picked: its whole full-page screenshot in readable parts, and its design tokens. The AI designs and writes the site itself. Also the truth rules, hosting facts and workflow. Accepts the brief code you pasted, the build_id, a lead_id (that lead's newest brief), or nothing (the brief you just packed, e.g. in choose_style). | code (lr_xxxxxx), build_id or lead_id (or none), include_images | business facts, reviews, brief, reference (full-page screenshot, tokens, sections), rules, workflow, existing site (redesign or edit) | sites:write | Free |
| `get_style_components` | Optional: the reference's own markup per section (text removed) and its button/input/card styling, when the AI wants the exact structure. Ask for the sections you need now, or all of them. | build_id or style_id, kinds, include_atoms | reference markup per section, style atoms | sites:write | Free |
| `get_brand_assets` | Reads the business's current website and returns its logo, brand colors, fonts and real photos, so the new site keeps what the owner already uses. | lead_id, include_images | logo, colors, fonts, photos | sites:write | Free |
| `search_photos` | Finds stock photos for the site and returns permanent image URLs hosted by LeadReef, ready for an img tag. | query, count (up to 12), orientation (horizontal \| vertical \| any), kind (photo \| illustration), include_images | photos (url, description, width, height) | sites:write | Free |
| `generate_image` | Generates one photo-realistic image for the site with an AI image model and returns a permanent URL. Images never contain text. | prompt, aspect_ratio (16:9 \| 4:3 \| 1:1 \| 3:4 \| 9:16), quality (standard \| high), lead_id | url, description, credits_charged, credits_balance | sites:write | About 0.3-0.5 credits per image |
| `import_image` | Copies an image from a public URL (for example a photo you linked) into LeadReef storage and returns a permanent URL to use on the site. | url | url | sites:write | Free |
| `save_site` | Saves the website files the AI wrote, as a new site or a new version of an existing one. LeadReef hosts the files as written. It only adds a robots noindex tag (taken out when the site is published on Pro and Scale) and, on Free and Starter, a one-line LeadReef note after the footer. It copies images to permanent storage, checks facts and basics (contrast, alt text, form labels) and returns a private preview URL. Nothing goes live until deploy_site. | build_id, site_id or lead_id (exactly one), files (index.html required), note | site_id, version, preview URL, audit | sites:write | Paid plans: 2.5 credits for a new site, 1 for a new version. Free plan: free (up to 3 new sites a month) |
| `edit_site` | Changes a site by exact text replacement in its files and saves a new version. An edit can also create or delete a file. All edits apply together or none do. | site_id, edits (old_text, new_text, replace_all, create_file, delete_file), note | site_id, version, preview URL, audit | sites:write | Paid plans: 0.1 credits per edit. Free plan: free |
| `read_site_file` | Returns one file of a site as the AI wrote it (the current version unless version is given). Use offset and limit to page through long files. | site_id, path, version, offset, limit (up to 5000 lines), output | the file text with line numbers | sites:write | Free |
| `get_site` | Returns one site: preview and live URLs, version, files, whether the live site is behind the latest version, the latest audit, the custom domain and its DNS records, and the build it came from. | site_id | site card (urls, version, files, audit, domain, dns_records, build) | sites:write | Free |
| `list_sites` | Lists your sites (one per lead), newest first: built in an AI app (source mcp) or in the LeadReef studio (source studio). | source (mcp \| studio), query, page, per_page (up to 25) | sites, total, page | sites:write | Free |
| `list_site_versions` | Lists the saved versions of a site, newest first, with what changed in each. | site_id | current, versions (number, note, created_at) | sites:write | Free |
| `restore_site_version` | Brings back an older version of a site as a new latest version. Nothing is deleted. Deploy again to put it live. | site_id, version | site_id, version, preview URL | sites:write | Free |
| `check_site` | Opens the saved site in a real browser on desktop and on a phone and returns screenshots of both plus checks: overflow, broken images, console errors, small text, tap targets, tap-to-call, headings, alt text, dead links, page weight. | site_id, path, devices (desktop \| mobile), full_page | screenshots, checks (id, level, title, detail) | sites:write | Free |
| `render_mockup` | Makes a picture of the site for the pitch: a device mockup (by default a laptop with an iPhone in front of it, each showing its own layout; or one laptop, browser window, iPhone or Android phone), or a before and after with the business's old website next to the new one. | site_id, kind (device \| before_after), frame (laptop_phone \| laptop \| desktop \| iphone \| android), background | PNG image and a permanent URL | sites:write | Free |
| `save_outreach` | Stores a cold email (and optional SMS) for a lead in LeadReef, where you send it from. It shows on the lead and next to the site. Replaces the lead's previous draft. Nothing is sent. | lead_id, subject, body, sms | saved draft | sites:write | Free |

### Publish

Publish to the user's own Vercel and connect a domain. Pro and Scale, behind the separate sites:publish permission.

| Tool | What it does | Parameters | Returns | Scope | Cost |
| --- | --- | --- | --- | --- | --- |
| `deploy_site` | Publishes the latest version of a site to your own Vercel account and returns the live URL. Publishing is on the Pro and Scale plans. The Vercel token is saved in LeadReef settings and never passes through chat. Re-running it publishes the latest version to the same URL. | site_id, custom_domain | live URL, deployment status, DNS records (when a domain is attached) | sites:publish | Free |
| `connect_domain` | Attaches a custom domain to a published site on your Vercel and returns the DNS records the owner must add. Then call verify_domain. | site_id, domain | domain, dns_records | sites:publish | Free |
| `verify_domain` | Checks whether the site's custom domain DNS is set up and the domain serves the site. | site_id | verified, domain, dns_records | sites:publish | Free |

## Errors

Auth and transport failures are HTTP status codes. Everything else is a tool result with isError: true and a body with code, message, retryable and request_id.

| Where | Code | Meaning |
| --- | --- | --- |
| 401 | `invalid_token` | Missing, expired or revoked token, or the app was disconnected. The client should start the OAuth flow again. |
| 403 | `insufficient_scope` | The token lacks a scope the call needs, for example leads:search for start_search. |
| 403 | `account_suspended` | The LeadReef account is suspended. |
| 429 | `rate_limited` | Over the HTTP request limit. Retry-After gives the seconds to wait. |
| tool | `VALIDATION_ERROR` | A parameter is missing or out of range. The message names the problem. |
| tool | `NOT_FOUND` | The search_id or lead_id does not exist or belongs to another account. |
| tool | `INSUFFICIENT_CREDITS` | Not enough credits for this search. Nothing was charged. Check with estimate_search first. |
| tool | `PAYMENT_FAILED` | The last subscription payment failed, so credits are paused until it is paid. Nothing was charged; the user updates the payment method in Settings → Subscription. |
| tool | `FREE_QUOTA_EXHAUSTED` | The free plan's daily search is already used. resets_at says when the next one is available (midnight US Eastern). |
| tool | `PLAN_REQUIRED` | The free plan only searches the pairs from list_supported_free_searches; the recent_ads and open_web sources and publishing a site live (deploy_site) need Pro or Scale. add_business, and building a new site for a business added with it, need Starter or higher (required_plan "starter"). required_plan names the plan. |
| tool | `SITE_QUOTA_EXHAUSTED` | This month's new sites on the user's plan are used. Editing existing sites still works. resets_at says when it resets; required_plan names the plan that raises the limit. |
| tool | `STYLE_LOCKED` | That style is not on the current plan for this business, also when a brief's style closed after a plan change. Pick another with choose_style, or ask the user to upgrade (required_plan names the plan). |
| tool | `STYLE_UNAVAILABLE` | The brief's style is no longer in the style library. Pick another with choose_style; that packs a new brief. |
| tool | `VERCEL_TOKEN_MISSING` | No Vercel token is saved on the account. The user adds one in LeadReef → Settings → Integrations; it is never shared with AI apps. |
| tool | `VERCEL_TOKEN_INVALID` | Vercel rejected the saved token (expired, revoked or without access to the team). The user saves a new one in LeadReef → Settings → Integrations. |
| tool | `DEPLOY_FAILED` | Vercel did not accept the deploy. The message says why; check the Vercel token in Settings → Integrations, then deploy again. |
| tool | `CONFLICT` | The site is busy with another change. Retry in a moment. |
| tool | `DISPOSABLE_EMAIL` | Free searches are not available on accounts with a disposable email address. |
| tool | `RATE_LIMITED` | Over a tool rate limit. retry_after_seconds gives the seconds to wait. |
| tool | `SEARCH_FAILED` | The search failed. Any credits it charged were returned; starting a new search may work. |
| tool | `TEMPORARILY_UNAVAILABLE` | LeadReef is briefly unavailable. Retry in a moment. |
| tool | `INTERNAL` | Unexpected error on LeadReef's side. Retry once. |

## Client setup guides

- [Claude](https://leadreef.ai/mcp/claude): step-by-step guide
- [ChatGPT](https://leadreef.ai/mcp/chatgpt): step-by-step guide
- [Cursor](https://leadreef.ai/mcp/cursor): step-by-step guide
- Every other app, step by step: [clients.md](clients.md)

## Changelog

Every version since 1.0.0: [CHANGELOG.md](../CHANGELOG.md).

Source: [leadreef.ai/mcp/docs](https://leadreef.ai/mcp/docs).
