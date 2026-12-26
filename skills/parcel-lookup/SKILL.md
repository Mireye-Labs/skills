---
name: parcel-lookup
description: Look up one US parcel by street address, coordinate or parcel number (APN) with Mireye. Returns the parcel number, acreage, boundary, zoning, land use, assessed value and last sale from county records, each with its source. Use for "what parcel is this", "what is the APN", "how many acres is this lot", "what is the zoning" or any property record question about a single US property.
---

# Parcel lookup

Find one US parcel and read its county record.

## When to use

- The user names one property: a street address, a coordinate or a parcel number (APN).
- They want record facts: parcel number, acreage, boundary, zoning, use, value, last sale.
- Owner questions: use `property-owner-lookup`.
- A list of parcels that meet criteria: use `land-search`.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- Tools are named `mireye_*`. If none are listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Enrich and Search are charged to the signed-in account. Rates: https://www.mireye.com/pricing

## Steps

1. Address or coordinate: call `mireye_enrich`. Put the request in `req`. Send exactly one of `address`, `lat` with `lng`, or `parcel_id`.
2. Choose what to return.
   - `preset` is a list of bundle names. `parcel` and `zoning` cover identity, acreage, boundary and zoning. `valuation` adds value and last sale.
   - Or name fields one by one in `fields`. Fewer fields make a shorter answer.
3. Read `parcel_match.status` before anything else.
   - `matched`: the values are in `fields`.
   - `several`: 2 to 5 parcels share the address. Each one is in `parcels`. Do not merge them. Ask the user which one.
   - `ambiguous`, `no_match`, `too_many_candidates`, `unavailable`: no fields come back. This does not mean the facts are absent.
   - Without one matched parcel, read `parcel_match.next`. Act on each note's `code`: `send_street_address`, `send_house_number`, `send_point`, `pick_parcel` or `send_unit`. Never choose a parcel for the user.
4. Parcel number (APN) only: Enrich does not take an APN. Call `mireye_search` with three filters: `state2`, `county` and `parcelnumb`. If the formatted number finds nothing, try `parcelnumb_no_formatting`.
5. Unsure of a field name: call `mireye_list_fields` with `endpoint` set to `enrich` or `search`.

REST fallback: `POST /v1/enrich` and `POST /v1/search`. Send the object inside `req` as the body. Send the idempotency key in the `Idempotency-Key` header.

## Fields

| Field | From | Meaning |
|---|---|---|
| `parcelnumb` | Enrich, Search | County assessor parcel number (APN) |
| `address` | Enrich, Search | Parcel site address |
| `county` | Enrich, Search | County of the parcel |
| `state2` | Enrich, Search | Two-letter state |
| `pvd_gisacre` | Enrich, Search | Acres computed from the parcel boundary |
| `gisacre` | Enrich, Search | Acres as the county reports them |
| `geometry` | Enrich, Search | Parcel boundary, WGS84 polygon |
| `zoning` | Enrich, Search | Local zoning code |
| `zoning_description` | Enrich, Search | Description of the zoning code |
| `usedesc` | Enrich, Search | The county's own property-use label |
| `parval` | Enrich, Search | County total property value, USD |
| `landval` | Enrich, Search | County land value, USD |
| `improvval` | Enrich, Search | County improvement value, USD |
| `saledate` | Enrich, Search | Recorded date of the last sale |
| `saleprice` | Enrich, Search | Reported last sale amount, USD |
| `yearbuilt` | Enrich, Search | Year built |
| `legaldesc` | Enrich, Search | Recorded legal description |
| `sourceurl` | Enrich, Search | County webpage for the parcel record |

## Example

Question: "What parcel is at 350 5th Ave, New York, NY 10118? Give the parcel number, acreage and zoning."

```json
{
  "name": "mireye_enrich",
  "arguments": {
    "req": {
      "address": "350 5th Ave, New York, NY 10118",
      "fields": ["parcelnumb", "pvd_gisacre", "zoning", "zoning_description", "usedesc"]
    },
    "idempotency_key": "parcel-lookup-350-5th-ave-0001"
  }
}
```

The same lookup when the user gives only a parcel number. The number below shows the format. It is not a real record.

```json
{
  "name": "mireye_search",
  "arguments": {
    "req": {
      "filters": [
        {"field": "state2", "op": "eq", "value": "AZ"},
        {"field": "county", "op": "eq", "value": "04013"},
        {"field": "parcelnumb", "op": "eq", "value": "501-12-004A"}
      ],
      "fields": ["zoning", "usedesc"],
      "limit": 1
    },
    "idempotency_key": "parcel-lookup-apn-0001"
  }
}
```

## What the answer should cite

- The parcel number together with its county and state. Parcel numbers repeat across counties.
- The match status. Say so when the parcel came from `several` and the user picked it.
- For each value from Enrich: its `source` and `confidence`.
- Which acreage you used. `pvd_gisacre` is computed from the boundary. `gisacre` is the county's number.
- Search returns plain values with no source. Call Enrich on the parcel when the user needs a source.

## Limits

- Parcels cover the 50 US states and DC.
- Enrich takes an address, a coordinate or a `parcel_id`. It does not take an APN.
- An address must geocode to the rooftop. Otherwise the result is `no_match` with a reason.
- A field left out of the response is unknown. It is not zero and not "none".
- Some parcel records have no zoning value. `zoning` is the code on record, not a ruling on what can be built.
- The field catalogs have no lien, mortgage or deed-chain fields.
- Search needs one state per call and returns the first matches found, not a ranking.
