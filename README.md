# Geloky plugin for Claude Code

This plugin connects Claude Code to [Geloky](https://geloky.com)'s MCP server. Ask for the coordinates of a list of
addresses, the street address at a point, the road distance between two places, a route through several stops, the
nearest of your stores for each customer, or the US ZIP codes within a radius of a place, and Claude calls Geloky's
tools. Every lookup is paid from your Geloky API wallet, $0.001 each.

## What it adds

**Geloky's MCP server**, `https://geloky.com/mcp`, with nine tools:

| Tool | What it does | Cost |
| --- | --- | --- |
| `geocode` | The coordinates of one address, place or postal code | $0.001, found or not |
| `batch_geocode` | The coordinates of up to 50 addresses in one call | $0.001 per address, found or not |
| `reverse_geocode` | The street address at a latitude/longitude point | $0.001 |
| `batch_reverse_geocode` | The street addresses of up to 50 points in one call | $0.001 per point |
| `distance` | Road distance and travel time between two places, or the straight line | $0.001, plus $0.001 per address looked up |
| `route` | A road route through 2 to 25 stops in order, with every leg and the total | $0.001 per leg, plus $0.001 per address |
| `nearest_location` | The nearest of up to 500 locations for each of up to 50 customers | $0.003 per customer by road, $0.001 in a straight line, plus $0.001 per address |
| `zip_codes_within_radius` | Every US ZIP code within up to 100 miles of each of up to 50 places (ZIP codes, addresses or points), nearest first, with city, state, distance and population; up to 500 a place | $0.001 per place found, plus $0.001 per address |
| `account_balance` | What is left in your API wallet | Free |

With `extra_columns`, the four geocoding tools also return the time zone and, in the US, the county, census tract,
block group and congressional district, for $0.001 more per lookup.

**A skill**, `/geloky:geocode-list`, for a list of addresses pasted in the chat or in a CSV file. Claude checks your
balance first, tells you the cost before a long run, sends 50 addresses a call, and writes a copy of your file with
`latitude`, `longitude` and `matched_address` columns. You can also just ask, for example "Find the coordinates of
the addresses in customers.csv".

## Get an API key

1. Sign up at [geloky.com/sign-up](https://geloky.com/sign-up).
2. Copy your key from the API tab of your dashboard: [geloky.com/dashboard/tab/api](https://geloky.com/dashboard/tab/api).
3. Top up the wallet on the same tab, from $5 to $500. The first top-up gets a $10 bonus.

## Install

In Claude Code, add this repository as a plugin marketplace and install the plugin:

```text
/plugin marketplace add geloky/geloky-plugin
/plugin install geloky@geloky
```

Claude Code asks for your API key during the install and keeps it in its secure storage, not in `settings.json`. To
change the key later, for example after pressing Change on the API tab, open `/plugin`, choose geloky and then
Configure.

## Prices

- $0.001 per lookup: each address, point, distance and route leg. `nearest_location` costs $0.003 per customer by
  road, because it compares the 3 closest locations by road.
- `zip_codes_within_radius` costs $0.001 per place, however many ZIP codes are in its radius, plus $0.001 for each
  different address it looks up. A ZIP code or a point needs no lookup.
- An address that `geocode` or `batch_geocode` doesn't find still costs $0.001. In `distance`, `route`,
  `nearest_location` and `zip_codes_within_radius`, nothing is charged for a place that isn't found.
- A call fails at no charge when the wallet can't pay for all of it. `account_balance` is free.
- No monthly fee. The full price list is at [geloky.com/price-api](https://geloky.com/price-api).

## What the plugin sends

- Only HTTPS requests to `https://geloky.com/mcp`: when Claude Code starts and lists the tools, and each time Claude
  calls one of them.
- Each request carries your API key in the `Authorization` header and the tool's arguments: the addresses, points and
  options of that lookup.
- Nothing else. The plugin has no hooks, scripts or other servers, and runs nothing on your computer. When you ask
  Claude to geocode a file, Claude Code reads and writes it with its own tools, under your permission settings.
- What Geloky keeps is in its [privacy policy](https://geloky.com/privacy).

## Where it works

In Claude Code: the terminal, the IDE extensions and the Code tab of the Claude desktop app. claude.ai chat and
Cowork can't send a plugin's key to its server, so the Geloky tools work in Claude Code only for now.

## Cursor

The same folder is a Cursor plugin too: `.cursor-plugin/plugin.json` asks Cursor for the key as `GELOKY_API_KEY`, and
`mcp.json` sends it to the same server. The Claude files are `.claude-plugin/` and `.mcp.json`.

## Help

- Documentation: [geloky.com/help-api#mcp](https://geloky.com/help-api#mcp)
- Support: hello@geloky.com or [geloky.com/contact](https://geloky.com/contact)

## License

MIT, see [LICENSE](LICENSE).
