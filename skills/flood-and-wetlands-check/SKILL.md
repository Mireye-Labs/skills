---
name: flood-and-wetlands-check
description: Check the FEMA flood zone and mapped wetlands for a US address, coordinate or parcel with Mireye. Returns the flood zone code, whether the point is in the 100-year floodplain, base flood elevation, coastal high-hazard status, wetland type and distance, and for a parcel the share of its area in the floodplain and in wetlands. Use for "is this property in a flood zone", "FEMA flood zone lookup", "are there wetlands on this land" or environmental screening of a site.
---

# Flood and wetlands check

Report flood zone and wetland facts for one US location, with sources.

## When to use

- "Is this address in a flood zone?"
- "Are there wetlands on this parcel? How much of it?"
- A wider screen with power, slope and zoning: use `site-screen`.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- Tools are named `mireye_*`. If none are listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Fetch uses the account's monthly lookups. Enrich is charged to the signed-in account. Rates: https://www.mireye.com/pricing

## Point or parcel

Two tools answer two different questions. Say which one you used.

- `mireye_fetch` answers at one point: "what is the flood zone here?"
- `mireye_enrich` answers for a whole parcel: "how much of this lot is in the floodplain or in wetlands?"

A point outside the floodplain does not clear the rest of the parcel.

## Steps

1. Point check. Call `mireye_fetch` with `lat` and `lng`, or with `address`. Never both. Name the fields in `fields`.
   - With an address, the response has a `geocode` block. Check `accuracy_type`. `rooftop` is on the property. `range_interpolation` is an estimate along the street and can be on a neighbor's lot.
2. Read each field's `status`.
   - `ok`: a value came back.
   - `absent`: no value at this location. Do not turn it into zero or "none".
   - `failed`: the lookup failed. It is not "no data". Retry when it is marked retryable.
3. Parcel check. Call `mireye_enrich` with the same location and the parcel fields in the table. Put the request in `req`.
   - Read `parcel_match.status` first. Only `matched` returns fields.
   - A field left out of the response is unknown, not zero.
4. Read the two together. Example: `within_floodplain_polygon` is false at the point, and `parcel_flood_sfha_fraction` is 0.3 for the parcel. Report both.
5. Unsure of a field name: call `mireye_list_fields` with `endpoint` set to `fetch` or `enrich`, and a `query` word such as flood or wetland.

REST fallback: `POST /v1/fetch` takes the same JSON as the tool. `POST /v1/enrich` takes the object inside `req` as the body, with the idempotency key in the `Idempotency-Key` header.

## Fields

| Field | From | Meaning |
|---|---|---|
| `nfhl_flood_zone` | Fetch | FEMA flood zone code at the point, such as AE, VE or X |
| `flood_zone_subtype` | Fetch | FEMA zone subtype, such as floodway or 0.2 percent annual chance |
| `within_floodplain_polygon` | Fetch, Enrich | True if the point is in a FEMA Special Flood Hazard Area (the 100-year floodplain) |
| `fema_base_flood_elevation` | Fetch, Enrich | FEMA base flood elevation at the point, feet, when the map carries one |
| `coastal_high_hazard` | Fetch, Enrich | True in a V-family zone with wave action |
| `elevation` | Fetch | Ground elevation at the point, meters |
| `coast_distance_m` | Fetch, Enrich | Distance to the shoreline, meters |
| `intersects_wetland` | Fetch, Enrich | True if the point is inside a National Wetlands Inventory polygon |
| `wetland_type` | Fetch, Enrich | Type of the wetland at or nearest to the point |
| `nearest_wetland_distance_m` | Fetch, Enrich | Meters to the nearest mapped wetland within 500 m. 0 if on one |
| `wetlands_within_100m_count` | Fetch, Enrich | Count of mapped wetlands within 100 m |
| `fema_flood_zone` | Enrich | FEMA summary zone on the parcel record |
| `fema_flood_zone_subtype` | Enrich | FEMA zone subtype on the parcel record |
| `parcel_flood_sfha_fraction` | Enrich | Share of the parcel area in the FEMA Special Flood Hazard Area, 0 to 1 |
| `wetland_fraction_of_parcel` | Enrich | Share of the parcel boundary covered by mapped wetlands, 0 to 1 |
| `wetland_acres_on_parcel` | Enrich | Acres of mapped wetland inside the parcel boundary |

The Fetch preset `flood_risk` bundles elevation, coast distance, floodplain and wetland fields. Send it as `preset` in place of `fields`.

## Example

Question: "What's the flood zone and elevation at 2201 Seawall Blvd, Galveston, TX? Is it on a mapped wetland?"

```json
{
  "name": "mireye_fetch",
  "arguments": {
    "address": "2201 Seawall Blvd, Galveston, TX",
    "fields": [
      "nfhl_flood_zone",
      "flood_zone_subtype",
      "within_floodplain_polygon",
      "fema_base_flood_elevation",
      "coastal_high_hazard",
      "elevation",
      "intersects_wetland",
      "wetland_type",
      "nearest_wetland_distance_m"
    ]
  }
}
```

Follow-up: "How much of the lot is in the floodplain and in wetlands?"

```json
{
  "name": "mireye_enrich",
  "arguments": {
    "req": {
      "address": "2201 Seawall Blvd, Galveston, TX",
      "fields": ["fema_flood_zone", "fema_flood_zone_subtype", "parcel_flood_sfha_fraction", "wetland_fraction_of_parcel", "wetland_acres_on_parcel"]
    },
    "idempotency_key": "flood-wetlands-2201-seawall-0001"
  }
}
```

## What the answer should cite

- For each Fetch value: its `source` and `source_url`, and the `status`.
- For each Enrich value: its `source` and `confidence`.
- Whether each fact is at a point or for the whole parcel.
- The location you used: the coordinate, or the geocoded address with its `accuracy_type`.
- Flood facts come from FEMA flood maps. Wetland facts come from the US Fish and Wildlife Service National Wetlands Inventory. Name them.

## Limits

- This is a screen. It is not a flood determination, an elevation certificate or a wetland delineation.
- The National Wetlands Inventory is a biological map. It is not a jurisdictional finding. Do not say a permit is or is not required from it.
- `fema_base_flood_elevation` is often empty in Zone A and in river zones with variable elevations.
- `nearest_wetland_distance_m` looks within 500 m only. Empty means none within 500 m.
- `absent` and a missing field mean unknown. They do not mean no flood risk.
- Fetch has no parcel fields. Parcel shares come from Enrich only.
- US locations only.
