# RestoSignals

Use the `restosignals` MCP server when the user wants restaurants, bars or cafés in the US that are about to open (1-6 months out), or wants to check a liquor license.

- Call `coverage` first. It's free, needs no sign-in, and lists the live states with venue and hot-lead counts. States not listed return nothing.
- `new_openings {state, min_score, limit}` returns venues ranked by `opening_score` (0-100), fused from liquor-license, food-permit and new-business filings. 1 credit per returned lead. Subscribers see the owner contact from the filings; trial accounts see `contact.locked`.
- `lookup_liquor_license {state, q}` searches TX, CA, NY, VA, FL, OR, CO and the City of Chicago by business name, owner, address or license number.
- `venue_signals {venue_id}` shows the raw filings behind one venue.
- `watch_area` registers a webhook for new matches (paid accounts only).

The first call that costs credits opens an OAuth sign-in in the browser. Out of credits returns an upgrade link: hand it to the user, since payment needs a person.

Data is public government records. Never invent venues; an empty result means there's no data for that state or filter.
