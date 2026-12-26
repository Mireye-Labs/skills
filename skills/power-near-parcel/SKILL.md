---
name: power-near-parcel
description: Find the power infrastructure near a US parcel, address or coordinate with Mireye. Returns the nearest substation with distance, voltage and status, the nearest transmission line with voltage and owner, the electric utility, the grid operator (ISO/RTO) and the county interconnection queue. Can rank the nearest substations by distance or drive time. Use for "nearest substation to this parcel", "transmission lines near this land", "which utility serves this site" or power checks for solar, storage and data center siting.
---

# Power near a parcel

Report the grid infrastructure around one US site, with sources.

## When to use

- "How far is the nearest substation, and what voltage is it?"
- "Is there a transmission line near this parcel?"
- "Which utility and grid operator cover this site?"
- A list of parcels near power: use `land-search` with a distance filter.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- Tools are named `mireye_*`. If none are listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Fetch uses the account's monthly lookups. Enrich and driving Proximity are charged to the signed-in account. Rates: https://www.mireye.com/pricing

## Steps

1. Coordinate or address, public grid facts: call `mireye_fetch` with the fields in the table. The Fetch preset `grid_interconnect` returns the full grid bundle.
2. A parcel, measured from the parcel: call `mireye_enrich` with the same field names. Put the request in `req`. The Enrich preset is `power`, sent as a list.
   - Read `parcel_match.status` first. Only `matched` returns fields.
   - `transmission_line_distance` is measured from the parcel boundary. The other distances are measured from the parcel's `analysis_point`.
3. Read both substation sources. They can name different stations.
   - `nearest_substation_distance_m` and `nearest_substation_max_voltage_kv` come from federal EIA data, for substations of 69 kV and above.
   - `nearest_osm_substation_name` and `nearest_osm_substation_distance_m` come from OpenStreetMap, any voltage, within 25 km.
   - `nearest_osm_substation_100kv_distance_m` is the nearest mapped substation tagged 100 kV or above.
4. Read both line voltages. `nearest_transmission_line_voltage_kv` is the closest line. `max_transmission_line_voltage_kv_within_radius` is the highest numeric voltage within about 2 km.
5. Rank several substations. Call `mireye_proximity` with `op` set to `nearest` and `set` set to `@substations`.
   - `n` is 1 to 25. The default is 3.
   - `mode` is `driving` or `straightline`.
   - By default only substations rated 115 kV or above are candidates. Change the floor with `filters`, for example `{"min_kv": 69}`. A substation with no published voltage is always left out.
   - Send `filters` explicitly when the answer must state the threshold. `applied_filters` echoes only what you sent.
   - Give the origin as a coordinate or a full street address. Never a place name.
6. Read `notes` on the Proximity response. It says when candidates were dropped.

REST fallback: `POST /v1/fetch` takes the same JSON as the tool. `POST /v1/enrich` and `POST /v1/proximity` take the object inside `req` as the body, with the idempotency key in the `Idempotency-Key` header.

## Fields

| Field | From | Meaning |
|---|---|---|
| `nearest_substation_distance_m` | Fetch, Enrich | Straight-line distance to the nearest substation, meters |
| `nearest_substation_max_voltage_kv` | Fetch, Enrich | Highest voltage at that substation, kV |
| `nearest_substation_status` | Fetch, Enrich | Its status, such as in service or proposed |
| `substations_within_radius_count` | Fetch, Enrich | Substations within 10 km |
| `nearest_osm_substation_name` | Fetch, Enrich | Name of the nearest mapped substation |
| `nearest_osm_substation_distance_m` | Fetch, Enrich | Distance to it, meters, within 25 km |
| `nearest_osm_substation_100kv_distance_m` | Fetch, Enrich | Distance to the nearest mapped substation tagged 100 kV or above |
| `nearest_transmission_line_distance_m` | Fetch, Enrich | Distance to the nearest transmission line, meters |
| `nearest_transmission_line_voltage_kv` | Fetch, Enrich | Voltage of that line, kV |
| `nearest_transmission_line_owner` | Fetch, Enrich | Owner or operator of that line |
| `max_transmission_line_voltage_kv_within_radius` | Fetch, Enrich | Highest numeric line voltage within about 2 km |
| `transmission_line_distance` | Enrich | Distance from the parcel boundary to a transmission line, meters |
| `electric_utility_service_territory` | Fetch, Enrich | Retail electric utility whose territory contains the point |
| `iso_rto` | Fetch, Enrich | Grid operator (ISO/RTO) whose footprint contains the point |
| `interconnection_queue_active_capacity_county_mw` | Fetch, Enrich | Active interconnection queue in the county, MW |

## Example

Question: "How far is the nearest substation from 33.45, -112.07, what voltage is it, and which utility serves the site?"

```json
{
  "name": "mireye_fetch",
  "arguments": {
    "lat": 33.45,
    "lng": -112.07,
    "fields": [
      "nearest_substation_distance_m",
      "nearest_substation_max_voltage_kv",
      "nearest_substation_status",
      "nearest_osm_substation_name",
      "nearest_osm_substation_distance_m",
      "nearest_transmission_line_distance_m",
      "nearest_transmission_line_voltage_kv",
      "electric_utility_service_territory",
      "iso_rto"
    ]
  }
}
```

Follow-up: "List the three nearest substations of 115 kV or more."

```json
{
  "name": "mireye_proximity",
  "arguments": {
    "req": {
      "op": "nearest",
      "origin": "33.45,-112.07",
      "set": "@substations",
      "n": 3,
      "filters": {"min_kv": 115},
      "mode": "straightline"
    },
    "idempotency_key": "power-near-parcel-substations-0001"
  }
}
```

## What the answer should cite

- For each Fetch value: its `source` and `source_url`. For each Enrich value: its `source` and `confidence`.
- Which substation source each number came from: federal EIA data or OpenStreetMap.
- That distances are straight-line unless you used driving mode in Proximity.
- The voltage threshold used for a ranked list.
- The point the distance was measured from: the coordinate, the parcel's `analysis_point` or the parcel boundary.

## Limits

- Distance to a substation says nothing about spare capacity. Mireye has no headroom or hosting-capacity fields.
- These are screening distances. They are not a route for a new line and not a cost.
- The federal substation layer starts at 69 kV. Local distribution lines are not in it.
- A line with no published voltage returns an empty voltage. Empty does not mean low voltage.
- `iso_rto` is empty outside the organized markets. That is a real answer, not an error.
- The county queue number is a county total from an annual snapshot. It is not specific to the site.
- Proximity `nearest` looks within a fixed radius of about 160 km.
- Fetch and parcel data cover US locations.
