---
name: property-owner-lookup
description: Find the property owner of record for a US address, coordinate or parcel with Mireye. Returns the owner name, owner type, mailing address, previous owner and last sale date from county records, and can list other parcels that share the owner's mailing address. Use for "who owns this property", "property owner lookup", "find the owner of this land", "owner mailing address" or "what else does this owner hold".
---

# Property owner lookup

Find who owns one US property, according to county records.

## When to use

- "Who owns 123 Main St?" or "Who owns the parcel at this coordinate?"
- "What is the owner's mailing address?"
- "What else does this owner hold in this state?"
- The owner is an LLC or a trust and the user wants the people behind it: use `llc-owner`.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- Tools are named `mireye_*`. If none are listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Enrich and Search are charged to the signed-in account. Rates: https://www.mireye.com/pricing

## Steps

1. Call `mireye_enrich`. Put the request in `req`. Send exactly one of `address`, `lat` with `lng`, or `parcel_id`. Name the owner fields in `fields`.
2. Read `parcel_match.status` first.
   - `matched`: the values are in `fields`.
   - `several`: 2 to 5 parcels share the address, for example condo units. Each is in `parcels` with its own owner. Do not merge them. Ask which one.
   - Anything else returns no fields. Read `parcel_match.next` and act on each note's `code`. Do not pick a parcel for the user.
3. Report the owner exactly as returned. `owner` is normalized. `unmodified_owner` is the string as recorded.
4. Other parcels with the same owner mailing address: call `mireye_search`.
   - One `state2` filter is required. Each Search covers one state.
   - Filter `mailadd` with the `match` operator and the full mailing address. Include the ZIP in the value, or add a `mail_zip` filter with `eq`.
   - `match` treats Street and St, Suite and Ste, North and N as the same. A different house or suite number does not match.
   - Keep paging while `next_cursor` is not `null`. Read `remarks` on every page.
5. An exact owner name also works as a filter: `owner` with `eq` or `in`. It is an exact match, so spelling variants are missed. The mailing address is the more reliable key.

REST fallback: `POST /v1/enrich` and `POST /v1/search`. Send the object inside `req` as the body. Send the idempotency key in the `Idempotency-Key` header.

## Fields

| Field | From | Meaning |
|---|---|---|
| `owner` | Enrich, Search | Primary recorded owner |
| `unmodified_owner` | Enrich, Search | Owner string as recorded, before normalization |
| `owner2` | Enrich, Search | Second recorded owner |
| `owntype` | Enrich, Search | County ownership-type classification |
| `lbcs_ownership_desc` | Enrich, Search | Standard ownership class, for example a business or a private trust |
| `mailadd` | Enrich, Search | Mailing street address for the owner or tax notices |
| `mail_city` | Enrich, Search | Mailing city |
| `mail_state2` | Enrich, Search | Mailing state |
| `mail_zip` | Enrich, Search | Mailing ZIP |
| `careof` | Enrich, Search | Care-of recipient on the mailing address |
| `previous_owner` | Enrich, Search | Previously recorded owner or grantor |
| `saledate` | Enrich, Search | Recorded date of the last sale |
| `last_ownership_transfer_date` | Enrich, Search | Latest ownership transfer. It can be later than the last sale |
| `reviseddate` | Enrich, Search | Date the county last revised the record |
| `parcelnumb` | Enrich, Search | County parcel number (APN) |

## Example

Question: "Who owns the parcel at 350 5th Ave, New York, NY, and what mailing address is on record?"

```json
{
  "name": "mireye_enrich",
  "arguments": {
    "req": {
      "address": "350 5th Ave, New York, NY 10118",
      "fields": ["owner", "unmodified_owner", "owntype", "mailadd", "mail_city", "mail_state2", "mail_zip", "careof", "saledate", "parcelnumb"]
    },
    "idempotency_key": "owner-lookup-350-5th-ave-0001"
  }
}
```

Follow-up: "What else is held at that mailing address in Texas?" The address below shows the format. Use the `mailadd`, city, state and ZIP that step 1 returned.

```json
{
  "name": "mireye_search",
  "arguments": {
    "req": {
      "filters": [
        {"field": "state2", "op": "eq", "value": "TX"},
        {"field": "mailadd", "op": "match", "value": "13141 Northwest Fwy Ste 300, Houston, TX 77040"}
      ],
      "fields": ["owner", "usedesc"],
      "limit": 25
    },
    "idempotency_key": "owner-lookup-same-mailing-tx-0001"
  }
}
```

## What the answer should cite

- The owner name as returned, with the parcel number, county and state.
- The `source` and `confidence` that Enrich returns for each field. Owner fields come from county records.
- `saledate` or `last_ownership_transfer_date`, and `reviseddate`, so the reader can judge how current the record is.
- For the portfolio list: say it is "parcels with the same mailing address in this state". It is not proof of common ownership.

## Limits

- This is the owner of record. It does not name the people behind an LLC or a trust.
- The field catalogs have no phone number or email fields.
- `owner` filters in Search are exact. Only `mailadd` supports `match`.
- A mailing address can belong to a property manager, a law firm or a registered agent. Many unrelated owners can share one.
- Each Search covers one state. Run one search per state and combine the results.
- Parcels cover the 50 US states and DC.
- A field left out of the response is unknown, not empty.
