# fixtures

A golden corpus of real-shaped portal answers. Both clients point their parser tests at these
exact files, so "correct" has one definition instead of two that drift apart. When a new portal
quirk appears, add the fixture that captures it here first, then make each client pass it.

All data is shaped like a real portal answer but invented — no real personnel numbers, names or
rosters.

## AppComm

| File | What it exercises |
| --- | --- |
| `appcomm_roster.json` | the tolerant day shapes: `HH:MM` vs ISO times, `linien` list vs `lines` string, `dienstNr` vs `dutyNumber`, a `code`-only day, an absence day |
| `appcomm_balances.json` | the accounts answer: overtime/target/actual minutes and vacation days under a `balances` envelope |
| `appcomm_weekend_points.json` | the weekend-points answer: total, group average, free weekends and the per-day ledger |

## WebComm — session & login

| File | What it exercises |
| --- | --- |
| `webcomm_login.html` | the ASP.NET login control, hidden state fields, the error element |
| `webcomm_menu.html` | a normal post-login menu |
| `webcomm_menu_roster_aspx.html` | menu that links the roster as `roster.aspx` |
| `webcomm_menu_roster_only.html` | menu with only the roster link (all other pages absent) |

## WebComm — roster

| File | What it exercises |
| --- | --- |
| `webcomm_roster_november.html` | a full month incl. a split shift, a past-midnight night shift, day-off and vacation codes |
| `webcomm_roster_december.html` | a second month, for paging / look-ahead |
| `webcomm_roster_day_24.html` | a shift whose end crosses midnight (hours ≥ 24) |
| `webcomm_roster_calendar.html` | the calendar-style roster layout |
| `webcomm_roster_calendar_codes.html` | calendar layout with absence codes |
| `webcomm_roster_calendar_dropped.html` | a dropped / removed entry |
| `webcomm_roster_calendar_gap.html` | a gap in the period |
| `webcomm_roster_calendar_live.html` | a richer live-shaped calendar sample |
| `webcomm_roster_calendar_tooltip.html` | details carried in a cell tooltip |
| `webcomm_roster_dutch_headerless.html` | a Dutch portal without a recognised header row |

## WebComm — shift detail

| File | What it exercises |
| --- | --- |
| `webcomm_shift_detail.html` | a shift broken into legs with relief markers (`+ / -`) |
| `webcomm_shift_absent.html` | a day whose detail page has no leg table |

## WebComm — accounts

| File | What it exercises |
| --- | --- |
| `webcomm_balances.html` | the accounts/time balances table |
| `webcomm_balances_accounts.html` | balances with `HH:MM` and German-decimal day values |
| `webcomm_daily_values.html` | the day-by-day account breakdown ("Tageswerte") |
| `webcomm_holidays.html` | the vacation / leave page |
| `webcomm_weekend_points.html` | weekend points incl. group average and free weekends |

## WebComm — duty swap

| File | What it exercises |
| --- | --- |
| `webcomm_dutyswap.html` | swap offers/requests with ids, status and the swap window |
