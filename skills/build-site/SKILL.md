---
name: build-site
description: Build a prototype website for a LeadReef lead or a client's business through the LeadReef MCP server, from picking a reference style to a checked private preview, a mockup and the pitch. Use when the user asks to build, redesign, edit, mock up or publish a site for a business.
---

# Build a prototype site with LeadReef

Use this skill when the user wants a website for a business: "build a site for the top lead", "redesign Bella Vista's site", "make a site for my client in Leeds", "move the booking button", "publish it".

It needs the LeadReef MCP server (`https://api.leadreef.ai/mcp`) with the `sites:write` permission (and `sites:publish` to publish). If the tools are missing, tell the user to connect it: https://leadreef.ai/mcp.

You design and write the site yourself. LeadReef supplies the business's real facts, reviews and photos plus the reference style the user picks, then checks and hosts what you write.

## 1. Pick the business

- **A lead from a search:** use its `lead_id`. If the user has not said which lead, call `choose_style` without `lead_id`: the picker lists their leads first. Do not call `list_leads` for this.
- **A business that is not a lead** (theirs, or a client's): Starter, Pro and Scale only. Ask for the name, business type, city, phone or email, address, hours, services, a short about, real reviews with names, the opening year, website and socials, or its Google Maps link. Call `add_business`, then ask the user what it reports in `missing`. Its `business_id` works as `lead_id` from here on. Importing the Google listing costs 1 credit, only when it is found.
- On Free, `add_business` returns `PLAN_REQUIRED`: sites are built for leads found with `start_search`.

## 2. Pick the style

- Call `choose_style` with `lead_id`. In Claude and ChatGPT a picker opens in the chat with the reference styles that fit the business type; the user's pick (with notes and stock or AI images) packs the build brief. In other apps you get the styles as a numbered list; ask the user to choose.
- If the user already named a style, call `create_build_brief` with `lead_id`, `style_id` and their wishes in `notes` instead.
- Locked styles are not on the user's plan. `lock_note` and `unlocks_with` say what opens them. Do not pick a locked style.

## 3. Read the brief

- Call `get_build_brief`: with the brief code if one arrived (`lr_xxxxxx`), otherwise with no arguments right after the pick.
- It returns the business facts and reviews, the user's brief, the reference's full-page screenshot in readable parts and its design tokens, the truth rules, hosting facts and the workflow. Follow the rules.
- Optional: `get_style_components` for the reference's exact section markup, `get_brand_assets` for the business's logo, colors, fonts and real photos.
- Photos: prefer the business's own (`get_brand_assets`). Then `search_photos` (free stock, permanent URLs) or `generate_image` (one AI image, about 0.3 to 0.5 credits). `import_image` copies a photo the user linked.

## 4. Write and save

- Write the site as files with `index.html` required. Use only facts from the brief: never invent reviews, prices, awards, years or contacts. If a fact is missing, leave the section out or ask.
- Optional motion: the brief's Motion section lists three presets (Subtle, Lively, Cinematic). Add the `data-mk` attributes it gives per section and `data-mk-preset` on `body`; LeadReef adds the script on save. Without them nothing is added.
- Call `save_site` with the `build_id`. It returns a private preview URL and an audit. Fix what the audit reports.
- A brief for a lead that already has a site saves as a new version of it (a redesign).

## 5. Check and edit

- Call `check_site` for desktop and mobile screenshots and checks (overflow, broken images, small text, tap targets, tap-to-call, dead links). Look at the screenshots before telling the user the site is ready.
- For changes, use `edit_site` (exact text replacement, 0.1 credits per edit on paid plans) instead of a full `save_site` (1 credit). Read the current file first with `read_site_file`.
- `list_site_versions` and `restore_site_version` roll back. Nothing is ever deleted.

## 6. Pitch

- `render_mockup` makes a laptop and phone mockup, or a before and after next to the business's old site.
- Write the cold email from `get_lead` and `get_lead_contacts` facts plus the preview link, under 90 words, ending with a question. `save_outreach` stores it on the lead. Nothing is sent; the user sends it.

## 7. Publish (Pro and Scale)

- Only when the user asks. Call `deploy_site`; it publishes the latest version to the user's own Vercel account and returns the live URL. Published sites on Pro and Scale have no LeadReef note and no noindex tag.
- For the client's domain: `connect_domain` returns the DNS records the owner must add, then `verify_domain`.
- The Vercel token lives in LeadReef settings and never passes through the chat.

## Costs and limits

- Every plan but Scale has a number of new sites a month, shared with sites built in the LeadReef app: Free 3, Starter 20, Pro 60. New versions, edits and restores never count. `get_account` shows what is left.
- On paid plans: 2.5 credits for a new site, 1 for a new version with `save_site`, 0.1 per `edit_site`. On Free, saves and edits use no credits.
- Styles per business: Free 1 (the best match), Starter 10, Pro and Scale all.

## Errors

- `SITE_QUOTA_EXHAUSTED`: this month's new sites are used. Edits still work. Give `resets_at` and `required_plan`.
- `STYLE_LOCKED`: the style is not on the plan. Offer another with `choose_style`, or name `required_plan`.
- `STYLE_UNAVAILABLE`: the style left the library. Pick another with `choose_style`; that packs a new brief.
- `PLAN_REQUIRED`: `add_business` needs Starter; `deploy_site` needs Pro or Scale.
- `VERCEL_TOKEN_MISSING` or `VERCEL_TOKEN_INVALID`: the user saves a Vercel token in LeadReef → Settings → Integrations.
- `DEPLOY_FAILED`: Vercel refused; the message says why. Check the token, then deploy again.
- `CONFLICT`: the site is busy with another change. Retry in a moment.
- `INSUFFICIENT_CREDITS`: nothing was charged. Link https://leadreef.ai/pricing.
