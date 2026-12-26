---
name: land-search
description: Search US land and parcels by criteria with Mireye. Filter by state, county, acreage, zoning, land use, owner, sale date, flood zone, wetlands, slope and distance to a substation or transmission line, or draw a polygon. Returns matching parcels with parcel number, address, acreage, owner and any fields you choose. Use for "find land", "find parcels over 20 acres", "land near a substation", "parcels in this county by zoning" or any list of properties that meet requirements.
---

# Land search

Find US parcels that meet a set of requirements.

## When to use

- The user has criteria, not one location: "parcels of 100 to 500 acres in Pinal County, Arizona".
- They want a list with the same fields for every parcel.
- One address or coordinate: use `parcel-lookup`.
- A full write-up of one site: use `site-screen`.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- Tools are named `mireye_*`. If none are listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Search is charged to the signed-in account per page, including an empty page, and per result past the first 10 on a page. Rates: https://www.mireye.com/pricing

## Steps

1. Turn the request into filters. Call `mireye_list_fields` with `endpoint` set to `search` and a `query` word when you are unsure of a name. Do not guess names.
2. Call `mireye_search`. Put the request in `req`.
   - `filters` is a list of `{field, op, value}`. Every filter is required (AND).
   - Exactly one `state2` filter with `eq`. One state per search.
   - Add `county` when you can. It takes a county name or a five-digit FIPS string such as `"04013"`.
   - `fields` lists what to return for each match. It takes any Search or Enrich field name.
   - `limit` is 1 to 100. The default is 10.
3. Use the right operator.
   - Text and booleans: `eq`, `ne`, `in`.
   - Numbers and dates: those, plus `lt`, `lte`, `gt`, `gte`, `between`.
   - `geometry`: `intersects` or `within`, with a GeoJSON Polygon or MultiPolygon. Positions are longitude, latitude.
   - Send JSON numbers and booleans, not strings. Dates are `YYYY-MM-DD`.
   - `mireye_list_fields` gives each field's operators.
4. Hard-filter only on fields that are filled for most parcels: `state2`, `county`, `pvd_gisacre`.
   - A parcel with no value for a filtered field never matches, even with `ne`.
   - For fields that are often empty, such as `zoning` or `fema_flood_zone`, ask for them in `fields` and filter the results yourself.
5. Read the response.
   - `matches` are the first parcels found. They are not ranked.
   - Read `remarks` on every page. `time_limit_reached`, `source_unavailable` and `candidates_not_checked` mean matches may be missing. `field_unavailable` means a requested field is `null` for some matches.
   - Keep paging while `next_cursor` is not `null`. Send it as `cursor` with the same `filters` and `fields`. Use a new `idempotency_key` for each page.
6. `search_query_too_broad`: narrow the search with a county or a tighter acreage range.
7. Several steps in a row, such as search, then owners, then drive times: if `mireye_chat` is listed, give it the task in plain words.

REST fallback: `POST /v1/search`. Send the object inside `req` as the body. Send the idempotency key in the `Idempotency-Key` header. Allow 630 seconds.

## Fields

| Field | From | Meaning |
|---|---|---|
| `state2` | Search | Two-letter state. Required, one per search |
| `county` | Search | County name or five-digit FIPS |
| `pvd_gisacre` | Search | Acres computed from the parcel boundary |
| `geometry` | Search | Polygon filter: `intersects` or `within` |
| `zoning` | Search | Local zoning code |
| `zoning_type` | Search | Standardized broad zoning category |
| `usedesc` | Search | The county's own property-use label. Wording differs by county |
| `lbcs_function_desc` | Search | Standard land-use label. Same wording in every county |
| `lbcs_site_desc` | Search | Standard site-development label |
| `owner` | Search | Primary recorded owner |
| `saledate` | Search | Recorded date of the last sale |
| `fema_flood_zone` | Search | Parcel FEMA flood zone |
| `parcel_flood_sfha_fraction` | Search | Share of the parcel in the FEMA Special Flood Hazard Area. Output only |
| `wetland_fraction_of_parcel` | Search | Share of the parcel covered by mapped wetlands |
| `slope_degrees` | Search | Slope at the parcel's analysis point |
| `nearest_substation_distance_m` | Search | Distance to the nearest substation, meters |
| `nearest_transmission_line_distance_m` | Search | Distance to the nearest transmission line, meters |
| `parcel_boundary_geojson` | Search | Parcel boundary as GeoJSON. Output only |

## Example

Question: "Find parcels of 100 to 500 acres in Pinal County, Arizona, within 5 km of a substation. Include the owner, zoning and flood zone."

```json
{
  "name": "mireye_search",
  "arguments": {
    "req": {
      "filters": [
        {"field": "state2", "op": "eq", "value": "AZ"},
        {"field": "county", "op": "eq", "value": "Pinal"},
        {"field": "pvd_gisacre", "op": "between", "value": [100, 500]},
        {"field": "nearest_substation_distance_m", "op": "lte", "value": 5000}
      ],
      "fields": ["owner", "zoning", "fema_flood_zone", "parcel_flood_sfha_fraction"],
      "limit": 10
    },
    "idempotency_key": "land-search-pinal-100-500-0001"
  }
}
```

Each match carries `parcelnumb`, `address`, `state2`, `county`, `scity`, `szip5`, `pvd_gisacre` and `analysis_point`, plus a `fields` map with the values you asked for.

## What the answer should cite

- For each parcel: the parcel number with county and state, and the acreage.
- The filters you used, in words, so the reader can repeat the search.
- How many pages you read, and whether `next_cursor` was `null` at the end. If not, say more parcels may match.
- Every remark code that came back, and what it means for completeness.
- Search values carry no source. For a value's source and confidence, call Enrich on that parcel.

## Limits

- One state per search. Run one search per state for a wider area.
- Results are the first matches found, in stored order. There is no ranking or sort.
- Do not say "no parcels match" until `next_cursor` is `null` and no remark reports missing candidates.
- Point fields describe the parcel's `analysis_point`, which can lie outside the boundary. Whole-parcel fields describe the boundary.
- A `null` value is unknown, not zero.
- Search does not know what is for sale. The field catalogs have no listing fields.
- Parcels cover the 50 US states and DC.
