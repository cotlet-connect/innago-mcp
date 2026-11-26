# Innago API integration and MCP server: connect Innago to ChatGPT, Claude and any AI agent

**Innago API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Innago account.** Innago has no official MCP server and no ChatGPT or Claude app; its Open API access goes through the Innago team (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Innago account to any AI agent, so you ask in plain words and the AI helps you handle rent, maintenance, leases and reports.

## What you can ask

> On the 2nd, list tenants with unpaid invoices in Innago, the amount and late fees, and draft a reminder to each. Send nothing yet.

> Pull this year's income and expenses per property from Innago for my Schedule E and list 1099 vendors.

> List open maintenance tickets by property and age, flag the urgent ones and draft an update to each tenant.

> Which leases end in the next 60 days? Draft a renewal for each with the new rent after my OK.

> Compare this week's applications and screening results and list what is missing for each applicant.

## What landlords ask their AI to do in Innago

From landlords' posts on Reddit, forums, review sites and the Innago help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Late rent follow-up | "On the 2nd, list tenants with unpaid invoices in Innago, the amount and late fees, and draft a reminder to each. Send nothing yet." | Monthly |
| Tax season reports | "Pull this year's income and expenses per property from Innago for my Schedule E and list 1099 vendors." | Yearly |
| Maintenance tickets in one list | "List open maintenance tickets by property and age, flag the urgent ones and draft an update to each tenant." | Daily |
| Lease renewals | "Which leases end in the next 60 days? Draft a renewal for each with the new rent after my OK." | Monthly |
| Screen and compare applicants | "Compare this week's applications and screening results and list what is missing for each applicant." | When applications arrive |
| Rent ledger to a sheet | "Put every invoice and payment from last month in a sheet by property and tenant." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Innago API

Innago documents an Open API, and access goes through the Innago team; no self-serve key was found (checked 26 Nov 2026). With Cotlet.dev you build your own Innago API: show your AI agent a job once in your signed-in Innago account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/innago

Endpoints you can build in a few minutes (none of them exists until you build it):

- `unpaid-invoices`: Tenant, property, amount and days late
- `schedule-e-totals`: Income and expenses per property for the year
- `open-tickets`: Tickets by property, age and urgency
- `leases-ending`: Tenant, rent and end date for the period you name
- `rent-ledger`: Invoices and payments for a month by property and tenant
- `update-ticket`: A new status on the ticket you name

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/unpaid-invoices`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Innago tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"innago":{"command":"uvx","args":["innago-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t innago-mcp .
docker run -i --rm -e COTLET_API_KEY innago-mcp
```

Tools: `innago_guide`, `innago_status`, `innago_open`, `innago_read`, `innago_click`, `innago_type`, `innago_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install innago-mcp        # or run it once: uvx innago-mcp connect
innago-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 innago_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 innago_agent.py status    # is Innago ready in your Cotlet.dev account
python3 innago_agent.py guide     # Innago screens and sign-in link
python3 innago_agent.py read      # open Innago, read the page, close the browser
python3 innago_agent.py tools     # list Cotlet.dev tools
python3 innago_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from Innago users

**Does Innago have an API?**

Innago documents an Open API, and access goes through the Innago team; no self-serve key was found (checked 26 Nov 2026). With Cotlet.dev you build your own Innago API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/innago

**How do I connect Innago to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Innago once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Innago API key.

**Is there a way to use Claude with Innago?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Innago account.

**Is there a Innago MCP server?**

Innago has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Innago account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can AI chase late rent in Innago for me?**

Yes. Your AI reads unpaid invoices and late fees in your signed-in Innago account and drafts a reminder for each tenant. It sends them only after your OK.

**Does Innago have an API I can use without a developer?**

Innago has an Open API with public docs, but access goes through Innago's team (checked 26 Nov 2026). Without a developer, your AI works in your own Innago account and puts invoices, payments and tickets in a sheet.

## Find it on

- [Innago on Cotlet.dev](https://cotlet.dev/integrations/mcp/innago?utm_source=github&utm_medium=readme&utm_campaign=innago&utm_content=find)
- [PyPI package innago-mcp](https://pypi.org/project/innago-mcp/)
- [Odel](https://odel.app/modules/cotlet/innago)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/innago/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/innago?utm_source=github&utm_medium=readme&utm_campaign=innago

Start free: https://cotlet.dev/signup?app=innago&utm_source=github&utm_medium=readme&utm_campaign=innago
