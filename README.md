# UK House Hunt (n8n)

An [n8n](https://n8n.io) workflow that searches **Rightmove, OnTheMarket and Zoopla** for houses in the UK postcodes you choose and sends every new listing, and every price change, to Telegram. Each alert says whether the house sits in an Environment Agency flood area.

You set the postcodes, price range, bedrooms, bathrooms, minimum size and property types, and it checks every two hours. Listings that appear on more than one site are merged, so each house arrives once, largest first.

![Workflow](screenshots/workflow.png)

<p align="center"><img src="screenshots/example-alert.png" width="480" alt="Example Telegram alerts"></p>

## What it does

- **Searches three sites** for each postcode: Rightmove and OnTheMarket directly, plus Zoopla through [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) if you run it.
- **Works from plain postcodes.** Enter `LN6`, `SW11` or `NG24 1AB` and it looks up each site's location ID and the area's centre point ([postcodes.io](https://postcodes.io)), then drops anything more than `MAX_MILES` away.
- **Filters** by price, bedrooms, bathrooms, floor area (read from the listing text where it's given), property type and leasehold or shared ownership.
- **Merges duplicates** across sites by matching beds, price and street name.
- **Alerts only on what's new**: new listings and price changes, remembered in an n8n data table.
- **Checks flood risk** with the Environment Agency's [flood monitoring API](https://environment.data.gov.uk/flood-monitoring/doc/reference):
  - 🌊 the house is inside an EA Flood Warning Area or Flood Alert Area;
  - 🚨 a flood warning or alert is in force now, at the house or within 1 km;
  - ❔ the check couldn't be done, so more research is needed;
  - nothing extra when no risk is found, so messages stay short.
- **Sends to Telegram** with a photo, the key details and a "View on Rightmove" button.

## Setup

1. **Import** `workflow.json` into n8n: *Workflows → Import from file*.
2. **Create a data table** called `house_hunt_seen`, then select it in **New or price-changed only** and **Mark as seen**. It needs these columns:

   | column | type |
   |---|---|
   | listing_key | text |
   | match_key | text |
   | property_id | number |
   | price | number |
   | address | text |
   | url | text |

3. **Telegram:** create a bot with [@BotFather](https://t.me/BotFather), add it as a *Telegram* credential in both Telegram nodes, and put your chat ID in **Settings**. [@userinfobot](https://t.me/userinfobot) tells you your ID.
4. **Edit Settings** (below), run the workflow once by hand to check the results, then activate it.

### Settings

Everything you'd want to change is in the **Settings** node:

| setting | meaning |
|---|---|
| `AREAS` | Postcode districts or full postcodes to search, e.g. `['LN6', 'NG24']` |
| `MAX_MILES` | Drop listings further than this from the nearest area's centre |
| `MIN_PRICE`, `MAX_PRICE` | Price range |
| `TARGET_PRICE` | Tie-break when ranking: listings nearest this price come first |
| `MIN_BEDS`, `MAX_BEDS` | Bedrooms (`MAX_BEDS: null` means no limit) |
| `MIN_BATHS` | Minimum bathrooms (listings that don't say are kept) |
| `MIN_SQFT` | Minimum floor area (listings that don't say are kept) |
| `PROPERTY_TYPES` | Rightmove types: `detached`, `semi-detached`, `terraced`, `flat`, `bungalow`… |
| `EXCLUDE_TYPES` | Types to skip on every site (a regular expression) |
| `EXCLUDE_LEASEHOLD` | Skip leasehold and shared ownership |
| `RIGHTMOVE_PAGES` | Result pages per area (24 listings each) |
| `FLARESOLVERR_URL` | e.g. `http://flaresolverr:8191` to include Zoopla; leave blank to skip it |
| `FLOOD_CHECK` | Environment Agency flood check (England only; turn off elsewhere) |
| `TELEGRAM_CHAT_ID` | Where alerts go |

The schedule (every 2 hours, 12pm–10pm) is set in the trigger node, and the timezone in *Workflow settings*.

### Optional: Zoopla

Zoopla is behind Cloudflare. Run FlareSolverr next to n8n:

```bash
docker run -d --name flaresolverr -p 8191:8191 ghcr.io/flaresolverr/flaresolverr:latest
```

Then set `FLARESOLVERR_URL` to `http://flaresolverr:8191` if it's on n8n's Docker network, or `http://localhost:8191` otherwise.

## Limitations

- **The sites have no public APIs.** This workflow reads the same data their web pages load, so a site redesign can break a source. When that happens, the error appears in `sourceErrors`, and the other sources keep working.
- **Scrape gently.** Each run makes only a handful of requests per area, with random pauses. Keep it that way and respect each site's terms.
- **Flood data covers England only.** No flood line means the house isn't in an area the Environment Agency covers, not that it can never flood. For a house you're serious about, check [long-term flood risk](https://check-long-term-flood-risk.service.gov.uk/), which also covers surface water.

## License

MIT
