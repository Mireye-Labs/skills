---
name: llc-owner
description: Trace a property owner that is an LLC, trust or other entity using Mireye parcel records. Gets the owner of record, the care-of name and the tax mailing address, then finds other parcels tied to the same mailing address and adjacent parcels under the same owner. Use for "who is behind this LLC", "who owns this LLC property", "true owner of this parcel", "what else does this LLC own" or property owner research where the deed names a company.
---

# LLC owner

Build the property-record side of an LLC ownership trace.

## When to use

- A property owner lookup returned a company, a trust or another entity.
- The user asks who is behind it, or what else it holds.
- For a plain owner-of-record question use `property-owner-lookup`.

## What Mireye gives you, and what it does not

- Mireye returns the owner of record, the care-of name and the mailing address from county records.
- Mireye finds other parcels with that mailing address, one state at a time.
- Mireye does not return LLC members, managers, officers or registered agents. Those are in state business filings. Look them up with another tool and cite them separately.

## Connect

- MCP server: `https://api.mireye.com/mcp`. The user signs in with a Mireye account in the browser. The server does not take API keys.
- Tools are named `mireye_*`. If none are listed, ask the user to connect: https://docs.mireye.com/mcp/installation
- No MCP: call the HTTP API at `https://api.mireye.com` with the key in the `X-API-Key` header. Read the key from the `MIREYE_API_TOKEN` environment variable. Never print it.
- Enrich and Search are charged to the signed-in account. Rates: https://www.mireye.com/pricing

## Steps

1. Get the record. Call `mireye_enrich` with the address, the coordinate or the `parcel_id`, and the fields in the table below.
2. Read `parcel_match.status`. Only `matched` returns fields. For `several`, ask which parcel. For anything else, follow `parcel_match.next`.
3. Confirm it is an entity. Read `owner`, `owntype` and `lbcs_ownership_desc`. Report the name from `unmodified_owner` when the exact legal name matters.
4. Collect the leads the record holds:
   - `careof`: often a person or a management company.
   - `mailadd`, `mail_city`, `mail_state2`, `mail_zip`: where tax notices go.
   - `owner2`: a second recorded owner.
   - `previous_owner`: the grantor on the last recorded transfer.
5. Find the rest of the holdings. Call `mireye_search` with one `state2` filter and a `mailadd` filter that uses `match`. Put the ZIP in the value or add `mail_zip` with `eq`. Ask for `owner` in `fields`.
   - Run one search per state. Start with the property's state and the mailing state.
   - Leave the suite out of the value to match every suite at that street address.
   - Keep paging while `next_cursor` is not `null`. Read `remarks` on every page.
6. Group the results by `owner`. Several entity names at one mailing address can share a sponsor. Say "shares a mailing address". Do not say "same owner" unless a filing shows it.
7. Adjacent land: ask Enrich for `owner_assemblage`. It lists adjacent parcels under the same owner.
8. Take the entity name, the care-of name and the mailing address to the state business registry with another tool. Report those findings under their own source.

REST fallback: `POST /v1/enrich` and `POST /v1/search`. Send the object inside `req` as the body. Send the idempotency key in the `Idempotency-Key` header.

## Fields

| Field | From | Meaning |
|---|---|---|
| `owner` | Enrich, Search | Primary recorded owner |
| `unmodified_owner` | Enrich, Search | Owner string as recorded |
| `owner2` | Enrich, Search | Second recorded owner |
| `owntype` | Enrich, Search | County ownership-type classification |
| `lbcs_ownership_desc` | Enrich, Search | Standard ownership class, for example "Businesses and commercial entities" |
| `careof` | Enrich, Search | Care-of recipient on the mailing address |
| `mailadd` | Enrich, Search | Mailing street address |
| `mail_city` | Enrich, Search | Mailing city |
| `mail_state2` | Enrich, Search | Mailing state |
| `mail_zip` | Enrich, Search | Mailing ZIP |
| `previous_owner` | Enrich, Search | Previously recorded owner or grantor |
| `last_ownership_transfer_date` | Enrich, Search | Latest ownership transfer |
| `owner_assemblage` | Enrich, Search | Adjacent parcels under the same owner, with count and acres |
| `parcelnumb` | Enrich, Search | County parcel number (APN) |

## Example

Question: "Who is behind the owner of the parcel at 33.45, -112.07, and what else is held at the same mailing address?"

Step 1, the record:

```json
{
  "name": "mireye_enrich",
  "arguments": {
    "req": {
      "lat": 33.45,
      "lng": -112.07,
      "fields": ["owner", "unmodified_owner", "owner2", "owntype", "lbcs_ownership_desc", "careof", "mailadd", "mail_city", "mail_state2", "mail_zip", "previous_owner", "owner_assemblage", "parcelnumb"]
    },
    "idempotency_key": "llc-owner-record-0001"
  }
}
```

Step 2, other parcels at the mailing address. The address and state below show the format. Use the mailing address step 1 returned, and run one search per state.

```json
{
  "name": "mireye_search",
  "arguments": {
    "req": {
      "filters": [
        {"field": "state2", "op": "eq", "value": "TX"},
        {"field": "mailadd", "op": "match", "value": "13141 Northwest Fwy, Houston, TX 77040"}
      ],
      "fields": ["owner", "careof", "usedesc"],
      "limit": 50
    },
    "idempotency_key": "llc-owner-mailing-tx-0001"
  }
}
```

## What the answer should cite

- The entity name as recorded, with parcel number, county and state.
- The `source` and `confidence` Enrich returns for the owner and mailing fields.
- For each related parcel: its parcel number, county, recorded owner and the shared mailing address.
- Which states you searched. Parcels in other states are not covered by the answer.
- Any person or officer name: the state filing or other source it came from. Mireye is not that source.

## Limits

- Mireye does not hold business-registry filings. It cannot name members, managers or registered agents.
- The field catalogs have no phone number or email fields.
- A shared mailing address is a lead, not proof. It can belong to a law firm, a registered agent or a property manager.
- `owner` filters are exact. Name variants of one entity are missed. Use the mailing address.
- `owner_assemblage` covers adjacent parcels only. A missing value does not prove there are none.
- Each Search covers one state. Search returns the first matches found, not a ranking.
- Parcels cover the 50 US states and DC.
