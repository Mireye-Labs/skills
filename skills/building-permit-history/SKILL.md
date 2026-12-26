---
name: building-permit-history
description: Look up building permits for a US property, city, county, ZIP or contractor with Mireye, where Mireye has the city's records. Returns permit number, type, description, status, filed, issued and finaled dates, declared value, contractor and work tags such as solar, roof or new building, with a coverage label on every answer. Use for "building permits at this address", "permit history", "recent solar permits in this county", "what work was permitted here" or contractor permit research.
---

# Building permit history

Read building permit records from public permit offices, and say how complete they are.

## When to use

- "What building permits are on file for this address?"
- "Solar permits issued in Fort Bend County since 2025."
- "How many roof permits per month in this city?"
- "Which permits name this contractor?"

## Coverage comes first

- US permits are issued by thousands of local offices. Mireye collects them office by office.
- Coverage is partial. Some offices are not collected yet.
- Every answer carries `coverage`: `complete`, `partial`, `not_collected` or `null`.
- With anything other than `complete`, a count is a lower bound. A `0` is not proof that no permits exist.
- A search by point, polygon, parcel or ZIP is never `complete`.
- Which offices are collected in a state: `GET https://api.mireye.com/v1/permits/coverage?state=TX`. It needs no key.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- The permit tools are `mireye_permits_search`, `mireye_permits_get`, `mireye_permits_stats` and `mireye_permits_parcels`. If they are not listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Counts are free. Returned permits are charged to the signed-in account. Rates: https://www.mireye.com/pricing

## Steps

1. Pick the place. `where` takes exactly one shape:
   - One property: `parcel`, holding one of `address`, `lat` with `lng`, or `parcel_id`.
   - An area: `state` with `county_fips`, `state` with `city`, `state` alone, `zip`, a point with `radius_m`, or a `geojson` polygon.
   - One office: `authority_id` from the coverage endpoint.
2. Count first. Call `mireye_permits_search` with `"limit": 0`. It returns `total`, `coverage` and `note` with no permits.
3. Read `coverage` and `note`. Tell the user if the area is `partial` or `not_collected` before you go on.
4. Get the records. Call again with a `limit` of 1 to 100. Keep paging while `next_cursor` is not `null`. Send it as `cursor` inside `req`. Use a new `idempotency_key` for each page.
5. Narrow with `filters`:
   - `work_tags`: for example `solar`, `roof`, `new_building`, `electrical`, `plumbing`, `hvac`, `demolition`. A parent tag matches its children: `electrical` matches `solar`.
   - `date_field` is `filed`, `issued`, `finaled` or `earliest`. Bound it with `date_from` and `date_to`.
   - `status`: `in_review`, `active`, `final`, `inactive` or `unknown`.
   - `contractor`: text in the contractor name.
   - The full list of values: `GET https://api.mireye.com/v1/permits/vocabulary`. It needs no key.
6. For a property address, the answer has a `parcel` block. If its `status` is not `matched`, no permits come back. Follow `parcel.next`. Do not pick a parcel for the user.
7. Other tools:
   - `mireye_permits_get`: 1 to 50 permits by `permit_id`. Its arguments are top level, not inside `req`.
   - `mireye_permits_stats`: counts grouped by `month`, `tag`, `category` or `office`.
   - `mireye_permits_parcels`: one row per parcel with permits, in one county.

REST fallback: `POST /v1/permits/search`, `GET /v1/permits`, `POST /v1/permits/stats`, `POST /v1/permits/parcels`. `GET /v1/permits?id=…` takes the permit ids in the query string. The other three take the object inside `req` as the body. Send the idempotency key in the `Idempotency-Key` header.

## Permit record keys

These are keys on a permit record. They are not parcel field names.

| Key | Meaning |
|---|---|
| `permit_id` | Mireye's id for the permit |
| `permit_number` | The office's permit number |
| `office_name` | The permit office that issued it |
| `permit_type` | The type as the source writes it |
| `description` | The source's description of the work |
| `status` | `in_review`, `active`, `final`, `inactive` or `unknown` |
| `filed_date`, `issued_date`, `finaled_date` | The three milestones |
| `date_precision` | `day`, `month`, `year` or `null` |
| `valuation_usd` | Declared value of the work, US dollars |
| `work_tags` | Work tags assigned by Mireye from the permit text |
| `work_tag_confidence` | Measured share correct per tag. `null` means not measured |
| `contractor_name` | The contractor |
| `address` | The permit's address |
| `apn` | The parcel number as the source writes it |

## Example

Question: "Show solar permits issued in Fort Bend County, Texas since January 1, 2025."

Count first:

```json
{
  "name": "mireye_permits_search",
  "arguments": {
    "req": {
      "where": {"state": "TX", "county_fips": "48157"},
      "filters": {"date_field": "issued", "date_from": "2025-01-01", "work_tags": ["solar"]},
      "limit": 0
    },
    "idempotency_key": "permits-tx-48157-solar-count-0001"
  }
}
```

Then read a page:

```json
{
  "name": "mireye_permits_search",
  "arguments": {
    "req": {
      "where": {"state": "TX", "county_fips": "48157"},
      "filters": {"date_field": "issued", "date_from": "2025-01-01", "work_tags": ["solar"]},
      "limit": 25
    },
    "idempotency_key": "permits-tx-48157-solar-page-0001"
  }
}
```

One property. The address below shows the format.

```json
{
  "name": "mireye_permits_search",
  "arguments": {
    "req": {
      "where": {"parcel": {"address": "1 Main St, Austin, TX 78701"}},
      "limit": 25
    },
    "idempotency_key": "permits-one-property-0001"
  }
}
```

## What the answer should cite

- The `coverage` word and the `note`, in plain words, next to every count.
- For each permit: `permit_number`, `office_name`, the dates and the `status`.
- `total`, and how many permits you actually read.
- That work tags are assigned by Mireye and can be wrong. Give `work_tag_confidence` when it matters.
- For a property search: the matched parcel, and that permits not tied to a parcel can be missing.

## Limits

- Mireye does not have every city's records. Check the coverage endpoint before you promise an answer.
- Never report a `0` as "no permits" unless `coverage` is `complete`.
- Some offices never record a given tag. The `note` says so. A `0` for that tag is unknown.
- A valuation range leaves out permits with no declared value. The `note` counts them.
- Permits with no date are left out unless `include_undated` is true.
- There is no MCP tool for the vocabulary or the coverage list. Call those two HTTPS endpoints directly.
- US only.
