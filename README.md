# DESIGN.md files for 101 real products

A [DESIGN.md](https://lookjar.com/resources/design-md-file) is a plain text file that tells an AI coding tool how an interface should look. This repository has one for 101 products (Stripe, Linear, Vercel, GitHub and Slack among them), each measured on the product's live home page.

The values come from a headless browser that read the computed CSS of every visible element on 28 November 2026: background and text colours, the fill of the main button, font stacks, sizes, weights, tracking, corner radii, shadows, content width. Nothing was guessed from a screenshot or from memory. Each file follows Google's [DESIGN.md format](https://github.com/google-labs-code/design.md) (version alpha) and passes its linter, `npx @google/design.md lint`, with zero errors.

## Use one

Copy a file to the root of your project:

```sh
curl -o DESIGN.md https://raw.githubusercontent.com/kelovapp/design-md/main/brands/linear/DESIGN.md
```

Then tell your tool to read it before it writes interface code:

| Tool | Where the instruction goes |
|---|---|
| Claude Code | `CLAUDE.md`: `Read DESIGN.md before writing any UI code and follow it over your defaults.` |
| Cursor | a rule in `.cursor/rules/` with the same sentence |
| Codex, Jules, Copilot agents | `AGENTS.md` |
| v0, Lovable, Bolt | paste the file into the chat at the start |
| Google Stitch | paste or import the file as the design system |

Our advice: don't ship someone else's look as-is. Take the file closest to the feel you want, then change `primary` and the font family to your own. The spacing, weights and radii are the part worth borrowing.

## What a file contains

- YAML front matter with the tokens: `colors`, `typography` (from `headline-display` down to `label-md`), `rounded`, `spacing` and `components` (`button-primary`, sometimes `button-secondary`, `input-field`, `link`).
- The same values in sentences, in the section order the spec asks for: Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Motion, Components, Do's and Don'ts.
- The font stack exactly as the site serves it, and a note when the font is proprietary.

No logos, images, icons or copy from any brand are in this repository.

## Beyond the look: the 5 states block

A DESIGN.md covers colours, type and spacing. It does not tell the AI to build the empty, loading, error, success and cancelled states, and in our test it skipped them. [`snippets/five-states.md`](snippets/five-states.md) is a nine-line block to paste into your `CLAUDE.md` or `AGENTS.md`, with the before and after of one test.

## Limits

We measured one page per product, the marketing home page, in the light colour scheme at 1440 × 900. A product's app can look different from its website. Hover and focus states were not read. Some brand fonts need a license; the file says so and gives the site's own fallback.

61 of the 162 sites we measured are not here. They failed one of our checks: no readable headline, no filled button to take a primary colour from, a font served under an internal name, or a CSS background that disagreed with our screenshot of the same page. We left those out rather than publish a wrong value.

If a value is wrong, [open an issue](https://github.com/kelovapp/design-md/issues) with the brand, the token and what you see.

## The 101 files

26 of them are dark pages.

| Brand | Category | Headline font | Primary | Page | On Lookjar |
|---|---|---|---|---|---|
| [Airtable](brands/airtable/DESIGN.md) | Productivity | Archivo | `#181D26` | light | [screens](https://lookjar.com/brands/airtable) |
| [Amplitude](brands/amplitude/DESIGN.md) | Analytics | Gellix | `#000000` | light | [screens](https://lookjar.com/brands/amplitude) |
| [Apollo](brands/apollo/DESIGN.md) | CRM & sales | Season Mix | `#EBF212` | light | [screens](https://lookjar.com/brands/apollo) |
| [Asana](brands/asana/DESIGN.md) | Productivity | TWK Lausanne | `#0D0D0D` | light | [screens](https://lookjar.com/brands/asana) |
| [Auth0](brands/auth0/DESIGN.md) | Developer tools | Aeonik | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/auth0) |
| [BambooHR](brands/bamboohr/DESIGN.md) | HR | Fields | `#73C41D` | light | [screens](https://lookjar.com/brands/bamboohr) |
| [beehiiv](brands/beehiiv/DESIGN.md) | Marketing | Clash Grotesk | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/beehiiv) |
| [Brex](brands/brex/DESIGN.md) | Finance | Inter | `#FF3D00` | light | [screens](https://lookjar.com/brands/brex) |
| [Cal.com](brands/cal/DESIGN.md) | Productivity | Cal Sans | `#242424` | light | [screens](https://lookjar.com/brands/cal) |
| [Calendly](brands/calendly/DESIGN.md) | Productivity | Calendly Sans | `#071A31` | light | [screens](https://lookjar.com/brands/calendly) |
| [Clay](brands/clay/DESIGN.md) | CRM & sales | Roobert | `#CBD810` | light | [screens](https://lookjar.com/brands/clay) |
| [Clerk](brands/clerk/DESIGN.md) | Developer tools | Geist | `#42434D` | light | [screens](https://lookjar.com/brands/clerk) |
| [Close](brands/close/DESIGN.md) | CRM & sales | Innovator Grotesk | `#1463FF` | light | [screens](https://lookjar.com/brands/close) |
| [Coda](brands/coda/DESIGN.md) | Productivity | Calibre | `#141413` | light | [screens](https://lookjar.com/brands/coda) |
| [Cohere](brands/cohere/DESIGN.md) | AI | CohereText | `#17171C` | light | [screens](https://lookjar.com/brands/cohere) |
| [Convex](brands/convex/DESIGN.md) | Developer tools | Neue Haas Grotesk Display | `#F3B01C` | light | [screens](https://lookjar.com/brands/convex) |
| [Craft](brands/craft/DESIGN.md) | Productivity | Untitled Serif | `#030302` | light | [screens](https://lookjar.com/brands/craft) |
| [Cursor](brands/cursor/DESIGN.md) | AI | CursorGothic | `#26251E` | light | [screens](https://lookjar.com/brands/cursor) |
| [Databox](brands/databox/DESIGN.md) | Analytics | IBM Plex Serif | `#212123` | light | [screens](https://lookjar.com/brands/databox) |
| [Databricks](brands/databricks/DESIGN.md) | Developer tools | DM Sans | `#EB1600` | light | [screens](https://lookjar.com/brands/databricks) |
| [Datadog](brands/datadog/DESIGN.md) | Developer tools | National | `#632CA6` | light | [screens](https://lookjar.com/brands/datadog) |
| [dbt Labs](brands/dbt/DESIGN.md) | Developer tools | Polymath | `#FE6703` | light | [screens](https://lookjar.com/brands/dbt) |
| [Deel](brands/deel/DESIGN.md) | HR | Bagoss Condensed | `#201148` | light | [screens](https://lookjar.com/brands/deel) |
| [DeepL](brands/deepl/DESIGN.md) | AI | Roboto | `#0F2B46` | light | [screens](https://lookjar.com/brands/deepl) |
| [DigitalOcean](brands/digitalocean/DESIGN.md) | Developer tools | Plus Jakarta Sans | `#6FE0ED` | dark | [screens](https://lookjar.com/brands/digitalocean) |
| [Discord](brands/discord/DESIGN.md) | Social | ABC Ginto Nord | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/discord) |
| [Doppler](brands/doppler/DESIGN.md) | Developer tools | DopplerRepro | `#00F575` | dark | [screens](https://lookjar.com/brands/doppler) |
| [Dropbox](brands/dropbox/DESIGN.md) | Productivity | Sharp Grotesk | `#0061FE` | light | [screens](https://lookjar.com/brands/dropbox) |
| [Elastic](brands/elastic/DESIGN.md) | Developer tools | Geist Mono | `#0B64DD` | light | [screens](https://lookjar.com/brands/elastic) |
| [ElevenLabs](brands/elevenlabs/DESIGN.md) | AI | Waldenburg | `#000000` | light | [screens](https://lookjar.com/brands/elevenlabs) |
| [Expo](brands/expo/DESIGN.md) | Developer tools | Inter | `#000000` | light | [screens](https://lookjar.com/brands/expo) |
| [Fly.io](brands/fly/DESIGN.md) | Developer tools | Mackinac | `#7C3AED` | light | [screens](https://lookjar.com/brands/fly) |
| [Ghost](brands/ghost/DESIGN.md) | Design | Inter | `#FEC137` | light | [screens](https://lookjar.com/brands/ghost) |
| [GitHub](brands/github/DESIGN.md) | Developer tools | Mona Sans | `#08872B` | light | [screens](https://lookjar.com/brands/github) |
| [Grafana](brands/grafana/DESIGN.md) | Developer tools | Poppins | `#1B55F5` | light | [screens](https://lookjar.com/brands/grafana) |
| [Grammarly](brands/grammarly/DESIGN.md) | AI | Matter | `#027E6F` | light | [screens](https://lookjar.com/brands/grammarly) |
| [Granola](brands/granola/DESIGN.md) | AI | Quadrant | `#5B6F00` | light | [screens](https://lookjar.com/brands/granola) |
| [HeyGen](brands/heygen/DESIGN.md) | AI | ABC Solar Display | `#00C3FF` | light | [screens](https://lookjar.com/brands/heygen) |
| [HubSpot](brands/hubspot/DESIGN.md) | Marketing | HubSpot Serif | `#1F1F1F` | light | [screens](https://lookjar.com/brands/hubspot) |
| [Inngest](brands/inngest/DESIGN.md) | Developer tools | Whyte | `#F65C4F` | dark | [screens](https://lookjar.com/brands/inngest) |
| [Intercom](brands/intercom/DESIGN.md) | Communication | Saans | `#111111` | light | [screens](https://lookjar.com/brands/intercom) |
| [Jasper](brands/jasper/DESIGN.md) | AI | Feature | `#00063D` | light | [screens](https://lookjar.com/brands/jasper) |
| [JetBrains](brands/jetbrains/DESIGN.md) | Developer tools | JetBrains Sans | `#19191C` | dark | [screens](https://lookjar.com/brands/jetbrains) |
| [Krea](brands/krea/DESIGN.md) | AI | Suisse Intl | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/krea) |
| [LangChain](brands/langchain/DESIGN.md) | AI | TWK Lausanne | `#E5F4FF` | dark | [screens](https://lookjar.com/brands/langchain) |
| [Later](brands/later/DESIGN.md) | Marketing | Super X sans Display | `#FE3F00` | light | [screens](https://lookjar.com/brands/later) |
| [Lattice](brands/lattice/DESIGN.md) | HR | Matter | `#027653` | light | [screens](https://lookjar.com/brands/lattice) |
| [Linear](brands/linear/DESIGN.md) | Productivity | Inter | `#E5E5E6` | dark | [screens](https://lookjar.com/brands/linear) |
| [Liveblocks](brands/liveblocks/DESIGN.md) | Developer tools | Suisse Intl | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/liveblocks) |
| [Mailchimp](brands/mailchimp/DESIGN.md) | Marketing | Means | `#FFE01B` | light | [screens](https://lookjar.com/brands/mailchimp) |
| [Make](brands/make/DESIGN.md) | Productivity | Satoshi | `#8F4BD2` | light | [screens](https://lookjar.com/brands/make) |
| [Mercury](brands/mercury/DESIGN.md) | Finance | Arcadia Display | `#5266EB` | dark | [screens](https://lookjar.com/brands/mercury) |
| [Miro](brands/miro/DESIGN.md) | Productivity | Apris Regular | `#FDE050` | light | [screens](https://lookjar.com/brands/miro) |
| [Mixpanel](brands/mixpanel/DESIGN.md) | Analytics | Garnett | `#1F2023` | light | [screens](https://lookjar.com/brands/mixpanel) |
| [Modal](brands/modal/DESIGN.md) | Developer tools | ABC Diatype | `#E3E5E1` | dark | [screens](https://lookjar.com/brands/modal) |
| [monday.com](brands/monday/DESIGN.md) | Productivity | Poppins | `#6161FF` | light | [screens](https://lookjar.com/brands/monday) |
| [Monzo](brands/monzo/DESIGN.md) | Finance | Monzo Sans Display | `#091723` | light | [screens](https://lookjar.com/brands/monzo) |
| [Mux](brands/mux/DESIGN.md) | Developer tools | Rotonto | `#E2E4DD` | light | [screens](https://lookjar.com/brands/mux) |
| [n8n](brands/n8n/DESIGN.md) | Productivity | n8n Baumer Uniwidth | `#FFBCCA` | light | [screens](https://lookjar.com/brands/n8n) |
| [Neon](brands/neon/DESIGN.md) | Developer tools | Inter | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/neon) |
| [Netlify](brands/netlify/DESIGN.md) | Developer tools | Systemia | `#01D4E5` | light | [screens](https://lookjar.com/brands/netlify) |
| [Notion](brands/notion/DESIGN.md) | Productivity | Die Grotesk | `#000000` | light | [screens](https://lookjar.com/brands/notion) |
| [Oura](brands/oura/DESIGN.md) | Health & fitness | Editorial New | `#2A72DE` | light | [screens](https://lookjar.com/brands/oura) |
| [Peloton](brands/peloton/DESIGN.md) | Health & fitness | Inter | `#DF1C2F` | light | [screens](https://lookjar.com/brands/peloton) |
| [Personio](brands/personio/DESIGN.md) | HR | Regola Neue | `#000000` | light | [screens](https://lookjar.com/brands/personio) |
| [Pinecone](brands/pinecone/DESIGN.md) | AI | GT Planar | `#1C17FF` | light | [screens](https://lookjar.com/brands/pinecone) |
| [Pitch](brands/pitch/DESIGN.md) | Productivity | Mark Pro | `#5318EB` | light | [screens](https://lookjar.com/brands/pitch) |
| [PostHog](brands/posthog/DESIGN.md) | Developer tools | RoundHog | `#CD8407` | light | [screens](https://lookjar.com/brands/posthog) |
| [Prisma](brands/prisma/DESIGN.md) | Developer tools | Sora | `#151515` | light | [screens](https://lookjar.com/brands/prisma) |
| [Proton](brands/proton/DESIGN.md) | Security | Proton Serif | `#6D4AFF` | light | [screens](https://lookjar.com/brands/proton) |
| [Public](brands/public/DESIGN.md) | Finance | Denton | `#000000` | light | [screens](https://lookjar.com/brands/public) |
| [Railway](brands/railway/DESIGN.md) | Developer tools | IBM Plex Serif | `#59497A` | dark | [screens](https://lookjar.com/brands/railway) |
| [Ramp](brands/ramp/DESIGN.md) | Finance | Lausanne | `#2B2E35` | light | [screens](https://lookjar.com/brands/ramp) |
| [Raycast](brands/raycast/DESIGN.md) | Productivity | Inter | `#E6E6E6` | dark | [screens](https://lookjar.com/brands/raycast) |
| [Render](brands/render/DESIGN.md) | Developer tools | PP Neue Montreal | `#0D0D0D` | light | [screens](https://lookjar.com/brands/render) |
| [Replicate](brands/replicate/DESIGN.md) | AI | Basier Square | `#000000` | light | [screens](https://lookjar.com/brands/replicate) |
| [Rive](brands/rive/DESIGN.md) | Design | Orbitron | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/rive) |
| [Semrush](brands/semrush/DESIGN.md) | Marketing | Lazzer | `#C190FF` | light | [screens](https://lookjar.com/brands/semrush) |
| [Sketch](brands/sketch/DESIGN.md) | Design | Reckless | `#151515` | light | [screens](https://lookjar.com/brands/sketch) |
| [Slack](brands/slack/DESIGN.md) | Communication | Salesforce Avant Garde | `#730394` | light | [screens](https://lookjar.com/brands/slack) |
| [Sourcegraph](brands/sourcegraph/DESIGN.md) | Developer tools | Poly Sans | `#F8F8F8` | dark | [screens](https://lookjar.com/brands/sourcegraph) |
| [Spline](brands/spline/DESIGN.md) | Design | Geist | `#EEEEEE` | dark | [screens](https://lookjar.com/brands/spline) |
| [Sprout Social](brands/sproutsocial/DESIGN.md) | Marketing | Proxima Nova | `#98E58E` | dark | [screens](https://lookjar.com/brands/sproutsocial) |
| [Squarespace](brands/squarespace/DESIGN.md) | Design | Clarkson | `#FFFFFF` | dark | [screens](https://lookjar.com/brands/squarespace) |
| [Stripe](brands/stripe/DESIGN.md) | Finance | Söhne | `#533AFD` | light | [screens](https://lookjar.com/brands/stripe) |
| [Tailscale](brands/tailscale/DESIGN.md) | Developer tools | Inter | `#1F1E1E` | light | [screens](https://lookjar.com/brands/tailscale) |
| [Temporal](brands/temporal/DESIGN.md) | Developer tools | Aeonik | `#4E21B6` | dark | [screens](https://lookjar.com/brands/temporal) |
| [Tinybird](brands/tinybird/DESIGN.md) | Developer tools | Roboto | `#27F795` | dark | [screens](https://lookjar.com/brands/tinybird) |
| [Todoist](brands/todoist/DESIGN.md) | Productivity | Graphik | `#E44232` | light | [screens](https://lookjar.com/brands/todoist) |
| [Together AI](brands/together/DESIGN.md) | AI | The Future | `#000000` | light | [screens](https://lookjar.com/brands/together) |
| [Trello](brands/trello/DESIGN.md) | Productivity | Charlie Display | `#0065FF` | light | [screens](https://lookjar.com/brands/trello) |
| [Trigger.dev](brands/trigger/DESIGN.md) | Developer tools | Satoshi | `#212327` | dark | [screens](https://lookjar.com/brands/trigger) |
| [Turso](brands/turso/DESIGN.md) | Developer tools | Inter | `#4FF8D2` | dark | [screens](https://lookjar.com/brands/turso) |
| [Twilio](brands/twilio/DESIGN.md) | Developer tools | Whitney | `#1866EE` | dark | [screens](https://lookjar.com/brands/twilio) |
| [Upstash](brands/upstash/DESIGN.md) | Developer tools | Inter Tight | `#000000` | light | [screens](https://lookjar.com/brands/upstash) |
| [Vercel](brands/vercel/DESIGN.md) | Developer tools | Geist | `#171717` | light | [screens](https://lookjar.com/brands/vercel) |
| [Warp](brands/warp/DESIGN.md) | Developer tools | Azeret Mono | `#EDF872` | light | [screens](https://lookjar.com/brands/warp) |
| [WorkOS](brands/workos/DESIGN.md) | Developer tools | Untitled Sans | `#6363F1` | light | [screens](https://lookjar.com/brands/workos) |
| [Xero](brands/xero/DESIGN.md) | Finance | National 2 | `#50DCAA` | light | [screens](https://lookjar.com/brands/xero) |
| [Zapier](brands/zapier/DESIGN.md) | Productivity | Degular Display | `#FF4F00` | light | [screens](https://lookjar.com/brands/zapier) |
| [Zoom](brands/zoom/DESIGN.md) | Communication | Newsreader | `#0B5CFF` | light | [screens](https://lookjar.com/brands/zoom) |

## Lookjar

[Lookjar](https://lookjar.com/?utm_source=github) is a library of real screens from real products, sorted by page type, for people who build with AI tools. Every screen copies as a prompt, as code or as Figma layers. The "screens" links above open the pages these values were measured on.

## Lookjar MCP server

The same screens, brands and measured values are available to your AI tool as a remote [MCP](https://modelcontextprotocol.io) server, so it can look up real interfaces while it writes code instead of designing from memory.

- **Server address:** `https://lookjar.com/mcp` (streamable HTTP, no local install)
- **Registry name:** `com.lookjar/lookjar` in the official MCP Registry
- **Sign-in:** OAuth. The first time your tool connects, a Lookjar page opens: sign in, press Authorize, done. No API key to copy.
- **Limit:** 200 calls per day per account. Building one screen from Lookjar usually takes 5 to 10 calls.

### What it can do

| Tool | What it does |
|---|---|
| `search_screens` | Find screens by words, platform (web or iOS), page type, light or dark theme, brand or category |
| `get_screen` | Read one screen as a measured prompt (every screen), or as React, HTML or SwiftUI where the screen has code |
| `get_section` | Read one block of a page: hero, pricing, footer and so on |
| `list_brands` | List the brands in the library |
| `get_brand` | Read one brand: colours, font and button measured on its site, plus its list of screens |

All five tools are read-only. They do not change anything on your machine or on your account.

### Add it to your tool

| Tool | How |
|---|---|
| Claude Code | `claude mcp add --transport http lookjar https://lookjar.com/mcp`, then `/mcp` to sign in |
| Cursor | In `~/.cursor/mcp.json`: `{"mcpServers":{"lookjar":{"url":"https://lookjar.com/mcp"}}}` |
| VS Code | In `.vscode/mcp.json`: `{"servers":{"lookjar":{"type":"http","url":"https://lookjar.com/mcp"}}}` |
| Codex | `codex mcp add lookjar --url https://lookjar.com/mcp` |
| Claude (app and web), ChatGPT | Add a custom connector in the settings and paste the server address |

### Example

Ask your tool: "Use Lookjar to find three pricing pages from developer tools, then build mine with the same spacing and type scale." It searches, reads the measured values and builds from them. Do not copy a brand's logo, photos or text.

More: [lookjar.com/mcp](https://lookjar.com/mcp?utm_source=github). The registry metadata for this server is in [`server.json`](server.json).

## Not affiliated

None of these companies made, reviewed or endorsed these files. Every brand name is a trademark of its owner and is used here only to say which public website was measured. If you represent one of these companies and want your file changed or removed, open an issue and we will do it.

## License

The files are released under the [MIT License](LICENSE). The measurements describe public websites; the names and the designs themselves belong to their owners.
