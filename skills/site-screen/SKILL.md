---
name: site-screen
description: Screen one US site or parcel for development with Mireye. Pulls parcel identity and owner, zoning and land use, FEMA flood zone and wetlands, slope, nearest substation and transmission line, water and sewer service, protected land, critical habitat, Superfund and brownfield distance, and clear acres, each with its source. Use for "screen this site", "site due diligence", "land feasibility first pass", "site selection check" or an environmental and zoning first pass on a property.
---

# Site screen

A first-pass screen of one US site, from cited records.

## When to use

- The user has one site: an address, a coordinate or a parcel.
- They want a go or no-go first pass across zoning, flood, wetlands, terrain, power, utilities and environmental flags.
- Flood and wetlands only: use `flood-and-wetlands-check`.
- Power only: use `power-near-parcel`.
- Many candidate sites: use `land-search` first, then screen the shortlist.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- Tools are named `mireye_*`. If none are listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Enrich, Permits and driving Proximity are charged to the signed-in account. Fetch uses the account's monthly lookups. Rates: https://www.mireye.com/pricing

## Steps

1. Resolve the site. With an address, call `mireye_geocode` and check `accuracy_type`. `rooftop` is on the property. `range_interpolation` is an estimate along the street. Ask for a coordinate when the match is weak.
2. Screen the parcel. Call `mireye_enrich` with the fields in the table. Put the request in `req`.
   - Read `parcel_match.status` first. Only `matched` returns fields.
   - `several`: ask which parcel. Do not merge them.
   - For more depth, `preset` takes a list of bundles: `parcel`, `zoning`, `hazards`, `environment`, `power`, `water`, `terrain`, `constraints`. A bundle returns many fields. Ask for one only when the user wants that section in full.
3. No parcel needed, public facts at a coordinate only: call `mireye_fetch` with the preset `site_selection`.
4. Access. For drive time to a place the user names, call `mireye_proximity` with `op` set to `distance`. For the closest airport, port, rail or hospital, use `op` set to `nearest` with a `set`.
   - Give places as a coordinate or a full street address. Never a place name.
5. Permits on the parcel: see `building-permit-history`. Read the coverage word before you report a count.
6. Write the report in this order: identity, zoning and use, flood and wetlands, terrain, power, water and sewer, environmental flags, constraints, unknowns.
7. List every field that did not come back under "unknowns". Do not fill gaps with guesses.

If the app lists MCP prompts, `mireye_site_report` lays out a similar cited report.

REST fallback: `POST /v1/geocode`, `POST /v1/enrich`, `POST /v1/fetch`, `POST /v1/proximity`. For Enrich and Proximity, send the object inside `req` as the body and the idempotency key in the `Idempotency-Key` header.

## Fields

| Field | From | Meaning |
|---|---|---|
| `parcelnumb` | Enrich | County parcel number (APN) |
| `owner` | Enrich | Primary recorded owner |
| `pvd_gisacre` | Enrich | Acres computed from the parcel boundary |
| `zoning` | Enrich | Local zoning code |
| `zoning_description` | Enrich | Description of the zoning code |
| `usedesc` | Enrich | The county's own property-use label |
| `fema_flood_zone` | Enrich | FEMA summary zone on the parcel record |
| `parcel_flood_sfha_fraction` | Enrich | Share of the parcel in the FEMA Special Flood Hazard Area, 0 to 1 |
| `wetland_fraction_of_parcel` | Enrich | Share of the parcel covered by mapped wetlands, 0 to 1 |
| `parcel_slope_pct_mean` | Enrich | Mean slope of the parcel, percent grade |
| `developable_acres_proxy` | Enrich | Parcel acres minus mapped wetland acres. A screening number, not a survey |
| `parcel_constraint_clear_acres` | Enrich | Acres left after flood, wetland, slope and other screens |
| `nearest_substation_distance_m` | Enrich, Fetch | Distance to the nearest substation, meters |
| `nearest_substation_max_voltage_kv` | Enrich, Fetch | Highest voltage at that substation, kV |
| `nearest_transmission_line_distance_m` | Enrich, Fetch | Distance to the nearest transmission line, meters |
| `electric_utility_service_territory` | Enrich, Fetch | Retail electric utility at the point |
| `within_water_service_area` | Enrich, Fetch | True inside a mapped public water service area |
| `within_sewer_service_area` | Enrich, Fetch | True inside a mapped sewer service area |
| `intersects_protected_area` | Enrich, Fetch | True on protected land |
| `intersects_critical_habitat` | Enrich, Fetch | True on designated critical habitat |
| `nearest_superfund_distance_m` | Enrich, Fetch | Distance to the nearest Superfund-inventory site within 8 km |
| `nearest_brownfield_distance_m` | Enrich, Fetch | Distance to the nearest EPA brownfield site within 8 km |

## Example

Question: "Screen the parcel at 33.45, -112.07 for zoning, flood, wetlands, slope, power, and water and sewer service."

```json
{
  "name": "mireye_enrich",
  "arguments": {
    "req": {
      "lat": 33.45,
      "lng": -112.07,
      "fields": [
        "parcelnumb", "owner", "pvd_gisacre",
        "zoning", "zoning_description", "usedesc",
        "fema_flood_zone", "parcel_flood_sfha_fraction", "wetland_fraction_of_parcel",
        "parcel_slope_pct_mean", "developable_acres_proxy", "parcel_constraint_clear_acres",
        "nearest_substation_distance_m", "nearest_substation_max_voltage_kv",
        "nearest_transmission_line_distance_m", "electric_utility_service_territory",
        "within_water_service_area", "within_sewer_service_area",
        "intersects_protected_area", "intersects_critical_habitat",
        "nearest_superfund_distance_m", "nearest_brownfield_distance_m"
      ]
    },
    "idempotency_key": "site-screen-33.45-112.07-0001"
  }
}
```

Access, the three nearest public airports by drive time:

```json
{
  "name": "mireye_proximity",
  "arguments": {
    "req": {"op": "nearest", "origin": "33.45,-112.07", "set": "@airports", "n": 3, "mode": "driving"},
    "idempotency_key": "site-screen-airports-0001"
  }
}
```

## What the answer should cite

- The parcel number with county and state, and the match status.
- For each value: its `source` and `confidence`. Pass on the `interpretation_hints` that change how a value should be read.
- Point or parcel. Distances and service-area flags are measured at the parcel's `analysis_point`. Shares and acres cover the whole boundary.
- For Proximity: the `notes` on the response. Drive times reflect typical traffic, not live conditions.
- A list of fields that were asked for and not returned.

## Limits

- This is a desktop screen. It is not a survey, a wetland delineation, a Phase I environmental assessment or a title search.
- `zoning` is the code on record. It does not say what a use permit or rezoning would allow.
- `parcel_constraint_clear_acres` is clear relative to this screen only. It is not buildable acreage.
- A service-area flag is not a will-serve commitment from the utility.
- A substation nearby does not mean it has spare capacity.
- A field left out of the response is unknown, not a pass.
- Parcels cover the 50 US states and DC.
