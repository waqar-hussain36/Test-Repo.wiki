# Residential Address API Changes – FE Guide

Last updated: 2026-11-24

The KYC address now goes in one nested `residentialAddress` object, and `countryId` has moved inside it. Top-level `countryId`, top-level `state` and the old `address` fields are deprecated: they still work, but only when `residentialAddress` is not sent.

## Why this changed

AUDD's banking partner, Banking Circle, stops accepting free-text address lines on new deposit accounts from **9 December 2026 (Sandbox)** and **16 December 2026 (Production)**. New accounts need a structured address (ISO 20022): street number, street name, unit, level, building, suburb, state, postcode and country, each in its own field.

So the app now sends the address as named parts in `residentialAddress`, and the backend maps them to each provider's format. The parts are provider-neutral: the FE never sends AUDD field names, and the same form will work for future providers.

## APIs changed

Four APIs need FE work: two request bodies and two responses. The rest are listed so nobody has to check them.

| API | What changed | FE action |
| --- | --- | --- |
| `POST /fiat/kyc/session` | Body takes `residentialAddress`, with `countryId` and `state` inside it. Top-level `countryId`, top-level `state` and `address` are deprecated. | Send `residentialAddress`. Stop sending the three deprecated fields. |
| `PUT /fiat/kyc/profile` | Same body change. Every field stays optional, but a `residentialAddress` that is sent must be complete, `countryId` included. | When the address changes, send the whole `residentialAddress`, prefilled from `view=STATUS`. |
| `GET /fiat/kyc?view=REQUIREMENTS` | New `residentialAddress` block: `fields` (one entry per part, each with `type`, `required`, `maxLength`) and `replaces` (the old entries it stands in for, now including `countryId`). | Build the address form from `residentialAddress.fields`. Hide every entry named in `replaces` from `fields` and `optionalFields`. |
| `GET /fiat/kyc` (`view=STATUS`, the default) | New `identity.residentialAddress`: the stored address as parts, with `countryId`. `identity.address` is deprecated. | Prefill the address form from `identity.residentialAddress`. |
| `GET /geo/countries` | No change. It is the source of `countryId` values. | Send the country's `id` from this list, not its ISO code. |
| `PUT /fiat/kyc/session` | Same body change, but the endpoint itself is deprecated and AUDD does not support it. | None. Do not adopt it. |
| `POST /fiat/accounts` | No body change. The bank account is now opened with the country on the KYC address. | None. |

## New attributes

### Request: `residentialAddress` object

Sent on `POST /fiat/kyc/session` and `PUT /fiat/kyc/profile`. Five parts are required; `countryId` and `state` now live here instead of at the top level.

| Attribute | Type | Required | Max length | Example | Notes |
| --- | --- | --- | --- | --- | --- |
| `unit` | string | No | 70 | `"5"` | Unit, apartment, suite or flat number. |
| `level` | string | No | 70 | `"4"` | Level or floor. |
| `buildingName` | string | No | 35 | `"Harbour Tower"` | Only if the address has one. |
| `streetNumber` | string | No | 16 | `"91"` | Send whenever the address has one: `"91"`, `"12-18"`, `"91A"`. |
| `streetName` | string | Yes | 70 | `"King William Street"` | Street name with its type. Not a PO box. |
| `city` | string | Yes | 35 | `"Adelaide"` | Suburb or town, not the wider city. |
| `state` | string | Yes | 35 | `"SA"` | State, territory or province. Moved from the top level. |
| `postcode` | string | Yes | 16 | `"5000"` | |
| `countryId` | integer | Yes | | `14` | Our internal `id` from `GET /geo/countries`, not an ISO code. Moved from the top level. |

### Responses

| API | Attribute | Type | Meaning |
| --- | --- | --- | --- |
| `view=REQUIREMENTS` | `residentialAddress.fields` | array | One entry per part above, in form order: `key`, `label`, `description`, `required`, `type`, `maxLength`, `example`. |
| `view=REQUIREMENTS` | `residentialAddress.fields[].type` | `"string"` or `"integer"` | `integer` only for `countryId`: show a country picker, not a text box. `maxLength` is absent for it. |
| `view=REQUIREMENTS` | `residentialAddress.replaces` | string[] | The old entries in `fields`/`optionalFields` this block replaces: `countryId`, `state`, `address.line1`, `address.line2`, `address.city`, `address.postcode`. |
| `view=STATUS` | `identity.residentialAddress` | object or `null` | The stored address as parts, with `countryId`. `null` when no address is stored. |

For a provider with a hosted KYC flow, `residentialAddress.fields` and `replaces` are both empty: there is no address to collect.

## Deprecated attributes

Nothing is removed yet, so older app versions keep working. Request fields below are used only when `residentialAddress` is not sent; when it is sent they are ignored and not validated.

| Deprecated attribute | Where | Replaced by |
| --- | --- | --- |
| `countryId` (top level) | `POST /fiat/kyc/session`, `PUT /fiat/kyc/profile` | `residentialAddress.countryId` |
| `state` (top level) | `POST /fiat/kyc/session`, `PUT /fiat/kyc/profile` | `residentialAddress.state` |
| `address` (object) | `POST /fiat/kyc/session`, `PUT /fiat/kyc/profile` | `residentialAddress` |
| `address.line1` | inside `address` | `residentialAddress.streetNumber` + `streetName` |
| `address.line2` | inside `address` | `residentialAddress.unit`, `level`, `buildingName` |
| `address.city` | inside `address` | `residentialAddress.city` |
| `address.postcode` | inside `address` | `residentialAddress.postcode` |
| `identity.address` (response) | `GET /fiat/kyc` (`view=STATUS`) | `identity.residentialAddress` |
| `countryId`, `state`, `address.*` entries in `fields` | `GET /fiat/kyc?view=REQUIREMENTS` | `residentialAddress.fields` (the old entries are named in `replaces`) |

`identity.address` is still returned for older app versions; for an address saved in the new format it is built from the parts. No removal date is set yet.

## Rules

### Which value wins

1. `residentialAddress` is sent: its own `countryId` and `state` are used. Top-level `countryId`, `state` and `address` in the same request are ignored.
2. Only the old format is sent: top-level `countryId`, `state` and `address` are used, as before.
3. No address is sent (for example a phone number edit on `PUT /fiat/kyc/profile`): the stored address and its country are kept.

Send one format per request, never both.

### Partial updates on `PUT /fiat/kyc/profile`

- Leave `residentialAddress` out to keep the stored address.
- When you send it, send every part. It replaces the stored address whole, so a left-out `unit` or `level` is removed.
- A missing `countryId` inside `residentialAddress` is now a `400`, on this endpoint too.

### Allowed characters

- Letters, digits, spaces and `/ - ? : ( ) . ' +` only, starting with a letter or digit. No accents, `&`, `#` or `@`.
- Commas are turned into spaces, and extra spaces are trimmed, so `"Unit 12, 145 Cleveland St"` is accepted.
- An empty optional part (`""`) counts as not sent.
- `countryId` must be a positive whole number, and an enabled country in `GET /geo/countries`.

### AUDD (Banking Circle) checks

These run on the KYC request, so the user fixes the address on the form instead of failing at account opening.

- No PO box, GPO box, locked bag or private bag in `unit`, `level`, `buildingName` or `streetName`.
- `unit`, `level`, `buildingName`, `streetNumber` and `streetName` together must fit two 70-character lines (141 characters with the joining space).

### Address country and account country

The address `countryId` may differ from the country on the user's account. The bank account is opened with the address country; the provider (corridor) is still chosen by the account country.

## Errors

Four address errors are new or changed. Nothing is stored or sent to the provider when any of them is returned.

| Status | Message (example) | When | FE should |
| --- | --- | --- | --- |
| `400` | `residentialAddress.countryId should not be empty` (the response lists every failed check, each prefixed with its field path) | A required part is missing, too long, the wrong type, or uses a character not allowed. | Mark the named field on the form. |
| `422` | `FIAT_PROVIDER_VALIDATION_FAILED: Please check your street name.` | AUDD would refuse the address: a PO box, or too long for two lines. When too long, it adds: `The address is too long: shorten it, for example "St" instead of "Street".` | Show the text after the colon. It names the form field in plain words. |
| `406` | `FIAT_COUNTRY_NOT_FOUND: 99 is not a known, enabled country` | `countryId` is not an enabled country. Also on a profile edit with no address, if the stored address's country has since been disabled. | Ask the user to pick the country again from `GET /geo/countries`. |
| `406` | `FIAT_COUNTRY_NOT_FOUND: the country on your residential address (99) is not a known country` | On `POST /fiat/accounts`, when the stored address's country no longer exists. Rare. | Ask the user to update their address with `PUT /fiat/kyc/profile`. |

## Examples

`countryId` `14` below is an example; always send the `id` from `GET /geo/countries`.

### New: `POST /fiat/kyc/session`

With an `IdempotencyKey` header, as before.

```json
{
  "currency": "AUD",
  "firstName": "Jane",
  "middleName": "Anne",
  "lastName": "Citizen",
  "email": "jane.citizen@example.com",
  "phoneNumber": "+61412345678",
  "dob": "1990-06-15",
  "residentialAddress": {
    "level": "4",
    "streetNumber": "1",
    "streetName": "George Street",
    "city": "Sydney",
    "state": "NSW",
    "postcode": "2000",
    "countryId": 14
  }
}
```

### New: `PUT /fiat/kyc/profile` (address change)

Send only what changed, but the address goes whole.

```json
{
  "currency": "AUD",
  "residentialAddress": {
    "unit": "5",
    "streetNumber": "91",
    "streetName": "King William Street",
    "city": "Adelaide",
    "state": "SA",
    "postcode": "5000",
    "countryId": 14
  }
}
```

### Deprecated: the old address fields (still accepted)

```json
{
  "currency": "AUD",
  "countryId": 14,
  "state": "NSW",
  "address": {
    "line1": "1 George Street",
    "line2": "Level 4",
    "city": "Sydney",
    "postcode": "2000"
  }
}
```

### Response: `GET /fiat/kyc` (`view=STATUS`), `identity` excerpt

```json
{
  "address": {
    "line1": "1 George Street",
    "line2": "Level 4",
    "city": "Sydney",
    "state": "NSW",
    "postcode": "2000"
  },
  "residentialAddress": {
    "level": "4",
    "streetNumber": "1",
    "streetName": "George Street",
    "city": "Sydney",
    "state": "NSW",
    "postcode": "2000",
    "countryId": 14
  }
}
```

`address` is the deprecated copy. For an address saved in the old format, `residentialAddress` is worked out from the lines, so a part may be missing: let the user complete it before sending.

### Response: `GET /fiat/kyc?view=REQUIREMENTS`, `residentialAddress` excerpt

```json
{
  "fields": [
    { "key": "streetName", "label": "Street name", "required": true, "type": "string", "maxLength": 70, "example": "King William Street", "description": "…" },
    { "key": "countryId", "label": "Country", "required": true, "type": "integer", "example": 14, "description": "…" }
  ],
  "replaces": ["countryId", "state", "address.line1", "address.line2", "address.city", "address.postcode"]
}
```

The real `fields` list has all nine parts, in form order.

## FE migration checklist

- [ ] Build the address form from `residentialAddress.fields` in `GET /fiat/kyc?view=REQUIREMENTS`: labels, required flags, max lengths, examples.
- [ ] Hide every entry named in `residentialAddress.replaces` from the old `fields` / `optionalFields` form.
- [ ] Show a country picker for `countryId` (`type: "integer"`), filled from `GET /geo/countries`, and send the country's `id`.
- [ ] On `POST /fiat/kyc/session`, send `residentialAddress`. Drop top-level `countryId`, `state` and `address`.
- [ ] On `PUT /fiat/kyc/profile`, send the whole `residentialAddress` only when the address changes, prefilled from `identity.residentialAddress`.
- [ ] Read `identity.residentialAddress` from `view=STATUS`, not `identity.address`.
- [ ] Check on the client: max lengths, allowed characters, and no PO boxes.
- [ ] Handle `400` per field, `422 FIAT_PROVIDER_VALIDATION_FAILED` (show the text after the colon) and `406 FIAT_COUNTRY_NOT_FOUND`.
- [ ] Test end to end on Sandbox before 9 December 2026, when Banking Circle stops accepting free-text lines there.
