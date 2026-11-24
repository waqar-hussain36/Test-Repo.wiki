# Residential Address API Changes – FE Guide

Four APIs change. In each, the address moves into one new `residentialAddress` object, and the old address attributes are deprecated: still accepted, but ignored when `residentialAddress` is sent. AUDD's bank needs this format for new accounts from 9 December 2026 (Sandbox) and 16 December 2026 (Production).

## 1. `POST /fiat/kyc/session` (request)

| Attribute | Status | Details |
| --- | --- | --- |
| `residentialAddress` | **New** | Send it instead of the three deprecated attributes below. Its fields are listed at the end. |
| `countryId` (top level) | Deprecated | Moved to `residentialAddress.countryId`. |
| `state` (top level) | Deprecated | Moved to `residentialAddress.state`. |
| `address` | Deprecated | Replaced by `residentialAddress`: `line1` → `streetNumber` + `streetName`, `line2` → `unit` / `level` / `buildingName`, `city` → `city`, `postcode` → `postcode`. |

New payload (other identity fields unchanged):

```json
{
  "currency": "AUD",
  "firstName": "Jane",
  "lastName": "Citizen",
  "email": "jane.citizen@example.com",
  "phoneNumber": "+61412345678",
  "dob": "1990-06-15",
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

## 2. `PUT /fiat/kyc/profile` (request)

Same new and deprecated attributes as `POST /fiat/kyc/session`. Every field is optional here. Send `residentialAddress` only when the address changes, and send all its fields: it replaces the stored address.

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

## 3. `GET /fiat/kyc?view=REQUIREMENTS` (response)

| Attribute | Status | Details |
| --- | --- | --- |
| `residentialAddress.fields` | **New** | One entry per address field: `key`, `label`, `description`, `required`, `type` (`string`, or `integer` for `countryId`), `maxLength`, `example`. Build the form from it. |
| `residentialAddress.replaces` | **New** | The old entries in `fields` that the new block replaces. Hide them. |
| `countryId`, `state`, `address.line1`, `address.line2`, `address.city`, `address.postcode` in `fields` | Deprecated | Still listed for older app versions. |

```json
"residentialAddress": {
  "fields": [
    { "key": "streetName", "label": "Street name", "required": true, "type": "string", "maxLength": 70, "example": "King William Street" },
    { "key": "countryId", "label": "Country", "required": true, "type": "integer", "example": 14 }
  ],
  "replaces": ["countryId", "state", "address.line1", "address.line2", "address.city", "address.postcode"]
}
```

## 4. `GET /fiat/kyc` with `view=STATUS` (response)

| Attribute | Status | Details |
| --- | --- | --- |
| `identity.residentialAddress` | **New** | The stored address as fields, with `countryId`. Use it to prefill the form. |
| `identity.address` | Deprecated | The old `line1` / `line2` / `city` / `state` / `postcode` format. |

```json
"residentialAddress": {
  "unit": "5",
  "streetNumber": "91",
  "streetName": "King William Street",
  "city": "Adelaide",
  "state": "SA",
  "postcode": "5000",
  "countryId": 14
}
```

## `residentialAddress` fields

| Field | Required | Max length | Example |
| --- | --- | --- | --- |
| `unit` | No | 70 | `5` |
| `level` | No | 70 | `4` |
| `buildingName` | No | 35 | `Harbour Tower` |
| `streetNumber` | No | 16 | `91` |
| `streetName` | Yes | 70 | `King William Street` |
| `city` (suburb or town) | Yes | 35 | `Adelaide` |
| `state` | Yes | 35 | `SA` |
| `postcode` | Yes | 16 | `5000` |
| `countryId` (number) | Yes | | `14` |

Allowed characters: letters, digits, spaces and `/ - ? : ( ) . ' +`. Commas become spaces. No PO boxes.

`countryId` is the country's `id` from `GET /geo/countries`, not an ISO code.
