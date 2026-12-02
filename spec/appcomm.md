# AppComm

The modern PERDIS front end: a JSON service behind the "PERDIS mobile" smartphone app. INIT
publishes the app, not its interface, so the endpoints and field names below are a **sensible
default, not a fact**. An operator's service may use other paths and other keys; a client should
make the paths configurable and read answers tolerantly.

Related fixture: [`../fixtures/appcomm_roster.json`](../fixtures/appcomm_roster.json).

## 1. Endpoints

All relative to the base address. Defaults:

| Kind | Default path | Required |
| --- | --- | --- |
| login | `api/auth/login` | yes |
| roster | `api/roster` | yes |
| balances | `api/accounts` | no |
| weekend points | `api/weekend-points` | no |

A client should let the user override each path, because the real ones only become known per
operator. Send `Accept: application/json` on every request.

## 2. Signing in

`POST {login}` with a JSON body:

```json
{ "username": "<personnel number>", "password": "<password>" }
```

Read the authentication out of the answer, tolerating the usual shapes:

- a **token** under any of `token`, `access_token`, `accessToken`, `jwt`, `sessionToken`,
  `authToken`, `bearer` → send it on later requests as `Authorization: Bearer <token>`;
- or a **session cookie**, when the service sets one instead → keep a cookie jar.

Status mapping:

| Status | Meaning |
| --- | --- |
| `200` + JSON | signed in |
| `400` / `401` / `403` | wrong user name or password |
| `404` | no login at this path → wrong address or wrong path |
| `200` but not JSON | not an AppComm service (likely a WebComm portal) |

If a later data request answers `401`/`403`, the session expired: sign in again once and retry
that request.

## 3. Reading the roster

`GET {roster}` with the period as query parameters:

```
GET api/roster?from=2026-11-23&to=2026-12-31
```

The answer carries the days somewhere inside it; a client should locate the day list rather than
assume a fixed envelope (seen: `data.days`, also a bare top-level list). Each day is read
**tolerantly** — the same meaning appears under different keys across operators.
From the fixture:

```json
{
  "employee": { "id": "4711" },
  "data": { "days": [
    { "datum": "2026-11-23", "dienstNr": "4711", "beginn": "05:12", "ende": "13:40",
      "ort": "Betriebshof", "linien": ["705", "U79"], "paidMinutes": 478 },
    { "datum": "2026-11-24", "code": "R" },
    { "datum": "2026-11-25", "dutyNumber": "6020",
      "startTime": "2026-11-25T21:30:00+01:00", "endTime": "2026-11-26T02:05:00+01:00",
      "lines": "N1" },
    { "datum": "2026-11-26", "code": "U", "absenceType": "Urlaub" }
  ] }
}
```

Field aliases a client should accept (first one present wins):

| Meaning | Keys seen |
| --- | --- |
| date | `datum`, `date`, `day` |
| duty number | `dienstNr`, `dutyNumber`, `duty`, `number` |
| start time | `beginn` (`HH:MM`), `startTime` (ISO-8601) |
| end time | `ende` (`HH:MM`), `endTime` (ISO-8601) |
| reporting point | `ort`, `location`, `start_location` |
| lines | `linien` / `lines` — a list **or** a comma-separated string |
| paid minutes | `paidMinutes`, `paid_minutes`, `bezMinuten` |
| non-working code | `code` (`R`, `U`, …) |
| absence text | `absenceType`, `absence`, `abwesenheit` |

Notes:

- Times come either as `HH:MM` (needs the day's date and the local zone to become a timestamp,
  with hours ≥ 24 rolling over) **or** as a full ISO-8601 instant that already states the offset.
- `lines` may be an array or a single comma-separated string — accept both.
- A day with only a `code` is a non-working day; map the code to a duty type exactly as on the
  WebComm side (see [webcomm.md](webcomm.md#7-day-codes)).
- The app service already returns full shift times, so it needs no separate detail fetch.

## 4. Accounts and weekend points

`GET {balances}` and `GET {weekend_points}` when configured. Both are optional: a failure here is
logged and skipped, it does not fail the refresh. Their JSON maps onto the same `Balances` and
`WeekendPoints` model as the WebComm pages do; because the shapes vary, a client keeps the raw
label/value pairs and recognises the well-known figures (overtime, target/actual, vacation,
weekend points, group average) by key or wording.

## 5. Robustness checklist

- Make every path configurable; assume nothing about the envelope.
- Accept token **or** cookie auth; re-login once on `401`/`403`.
- Read each day field through its alias set, not a single fixed key.
- Handle `HH:MM` and ISO-8601 times; `lines` as list or string.
- Optional answers must never fail the roster refresh.
- A value the service did not report stays absent, never a made-up zero.
