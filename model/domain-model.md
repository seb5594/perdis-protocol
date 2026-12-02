# Domain model

The portal-independent shape both clients produce. The WebComm parser and the AppComm parser read
very different inputs but must end up with the **same** model, so the rest of each client — sensors,
cards, notifications, calendar — never has to know which portal the data came from.

This is a language-neutral reference. The Python integration expresses it as dataclasses; the
Android app expresses it as Kotlin data classes. Field names here are the canonical ones; each
client may follow its own naming conventions as long as the meaning matches.

## Guiding rules

- **Absent beats wrong.** A value the portal did not report is left unset (null/None), never a
  made-up `0`. A consumer shows "unknown" rather than a false number.
- **Real timestamps.** Operating days cross midnight, so a shift's start and end are full points in
  time, not clock strings. `22:30`–`26:05` becomes `…T22:30` to the next day's `…T02:05`.
- **Everything round-trips.** Every type can be written to a plain map and read back, so a client
  can cache the last snapshot and keep showing it while the portal is unreachable.

## Types

### DutyType (enum)

What kind of day a roster entry is:

`work` · `reserve` · `training` · `free` · `vacation` · `compensation` · `sick` · `unknown`

Groupings used by the logic:

- **working** = { work, reserve, training }
- **off** = { free, vacation, compensation }

### Duty

One operating day of the roster.

| Field | Type | Notes |
| --- | --- | --- |
| `day` | date | the calendar day the entry belongs to |
| `duty_type` | DutyType | defaults to `unknown` |
| `code` | string | duty number, or the portal's absence code |
| `start`, `end` | timestamp? | real instants; `end` may fall on the next day |
| `start_location`, `end_location` | string? | reporting / sign-off point |
| `lines` | string[] | serviced lines |
| `paid_minutes` | int? | paid ("bezahlte") time |
| `break_minutes` | int? | unpaid break inside the shift |
| `split` | bool | the day has more than one part |
| `remark` | string? | the portal's free-text note |
| `segments` | DutySegment[] | the legs, when a detail page was read |

Derived:

- `is_working` / `is_off` — from `duty_type`.
- `has_times` — both `start` and `end` set.
- `label` — `code`, else the duty type.
- `worked_minutes` — `paid_minutes` if known, else the span minus breaks (never below 0).
- `fingerprint` — `(duty_type, code, start, end, start_location)`. A difference between two
  refreshes is what counts as a **roster change** worth notifying.

### DutySegment

One leg of a shift, from the detail page.

| Field | Type | Notes |
| --- | --- | --- |
| `start`, `end` | timestamp | the leg's real times |
| `start_location`, `end_location` | string? | |
| `line` | string? | |
| `course` | string? | the `Kurs`/run on the line |
| `kind` | string | the portal's short activity code (`Vz`, `Lei`, `ÜZ`, …) |
| `is_break` | bool | |
| `relief` | string | handover marker, e.g. `+ / -` (take over at start, hand over at end) |

### Balances

Time and leave accounts. `raw` keeps every label/value pair the portal showed; the typed fields
are the recognised ones.

`overtime_minutes?` · `target_minutes?` · `actual_minutes?` · `vacation_remaining_days?` ·
`vacation_planned_days?` · `vacation_entitlement_days?` · `raw: map<string,string>`

(Day values are floats because portals report half-days.)

### DailyValue / DailyValues

The day-by-day breakdown of the time account ("Tageswerte").

- **DailyValue**: `day`, `target_minutes?` (Soll), `actual_minutes?` (Ist), `balance_minutes?`
  (the day's +/−), `cumulative_minutes?` (running total), `cells: map` (every column verbatim).
- **DailyValues**: `entries: DailyValue[]`, `columns: string[]` (the page's own headers).
  `current(today)` picks today's row, else the most recent day up to today.

### WeekendPointEntry / WeekendPoints

The fairness account for weekend duties ("WE-Punkte").

- **WeekendPointEntry**: `day`, `category`, `points`.
- **WeekendPoints**: `points?`, `group_average?`, `free_weekends?`, `free_weekends_target?`,
  `entries: WeekendPointEntry[]`.

### DutySwap

One shift-swap offer or request.

`swap_id` · `day?` · `end_day?` · `duty` · `time` (as printed) · `partner` · `status` · `kind` ·
`fields: map` (every column, for a detail view).

### Snapshot

Everything one refresh read.

| Field | Type |
| --- | --- |
| `fetched_at` | timestamp |
| `duties` | Duty[] |
| `balances` | Balances |
| `daily_values` | DailyValues |
| `weekend_points` | WeekendPoints |
| `employee_name` | string? |
| `swaps` | DutySwap[] |
| `swap_window` | (date, date)? |

`duty_on(day)` returns the duty for a given day, if any.

## Derived insights (built on top, not stored here)

The model above is raw data. Each client derives the driver-facing numbers from it the same way,
so they should be documented and tested alongside the model as the clients implement them:

- **wake-up** = next shift start − commute − personal lead time
- **leave-home** = next shift start − commute
- **rest** between two shifts, flagged when below the configured minimum (default 11 h, per EU
  Regulation 561/2006)
- shift classification (early / day / late / night / split) from the start time and `split`
- days off ahead, working days in a row, next free weekend, free-weekend count
- planned hours this week / month, per shift type
