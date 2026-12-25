# Example prompts

Each prompt works in any connected app. The tools listed are the ones the AI usually calls. Reading is always free; `start_search` spends search credits, and saving sites follows the plan's monthly sites and credits.

## Find new leads

**"Find dentists in Austin with no website or a weak one and rank them by how much they need a new site."**
`get_account` → `estimate_search` → `start_search` → `get_search`. Costs 1 search.

**"From that search, show only the ones whose website is weak, not missing."**
`get_search` with `problem: ["weak_website"]`. Free. (Searches always return both kinds; filters narrow the list.)

**"I'm on the free plan. What can I search today?"**
`get_account` → `list_supported_free_searches`. Free.

**"How much would a search for roofers in Phoenix cost with Google Maps, Recent Ads and Open Web?"**
`estimate_search` with `sources: ["maps", "recent_ads", "open_web"]`. Free; nothing is started. Recent Ads and Open Web need Pro or Scale.

## Work your saved leads

**"From my Austin search, show leads with an email and a score above 70."**
`list_leads` with `has_email` and `min_score`. Free.

**"Show my leads from the Lisbon search that have a phone number."**
`list_searches` → `list_leads` with `has_phone`. Free.

**"Which of my saved leads have 4.5+ stars on Google but no site?"**
`list_leads` with `problem: ["no_website"]`. Free.

**"What is wrong with Oak Street Dental's website?"**
`list_leads` (query) → `get_lead`. Free.

## Build the prototype site

**"Build a site for the top lead from my Austin dentists search."**
`choose_style` (with the lead's `lead_id`) → the user picks a style in the chat → `get_build_brief` → the AI writes the site → `save_site` → `check_site`. Counts as 1 new site; on paid plans, 2.5 credits.

**"I want to build a site for one of my leads, show me what I have."**
`choose_style` without `lead_id`: the picker lists the user's leads first, then the styles for the chosen one. Free until the site is saved.

**"Show me dark styles for Bella Vista Trattoria."**
`list_styles` with `lead_id` and `theme: "dark"`, or `choose_style` for the visual picker. Free.

**"Build it in the Warm editorial style, keep their logo and colors."**
`create_build_brief` with `style_id` → `get_brand_assets` → `get_build_brief` → `save_site`. Counts as 1 new site.

**"Use their real photos, and add a stock photo of a pasta dish for the menu section."**
`get_brand_assets` → `search_photos`. Free. `generate_image` makes an AI image instead (about 0.3 to 0.5 credits).

**"Build a site for my client Oak & Ivy Florist in Leeds. Here is their Google Maps link."** (Starter and up)
`add_business` with `google_maps_url` → the AI asks what is still missing → `choose_style` with `lead_id` set to the `business_id` → build as above. Importing the listing costs 1 credit.

## Edit and check

**"On the Bella Vista site, move the booking button above the menu."**
`read_site_file` → `edit_site`. Edits never count as new sites; 0.1 credits per edit on paid plans.

**"Check the site on a phone. Anything broken?"**
`check_site` with `devices: ["mobile"]`. Free.

**"That last change was worse, go back one version."**
`list_site_versions` → `restore_site_version`. Free.

## Pitch and publish

**"Make a phone mockup of the new site and write a 3-line cold email to go with it."**
`render_mockup` → `get_lead_contacts` → the AI writes the email → `save_outreach`. Free. LeadReef stores the draft; it never sends it.

**"Show the old site next to the new one."**
`render_mockup` with `kind: "before_after"`. Free.

**"Publish the Bella Vista site to my Vercel and connect bellavista.co.uk."** (Pro and Scale)
`deploy_site` → `connect_domain` → the owner adds the DNS records → `verify_domain`. Free. Needs the `sites:publish` permission and a Vercel token saved in LeadReef settings.

## Account

**"How many credits and new sites do I have left this month?"**
`get_account`. Free.
