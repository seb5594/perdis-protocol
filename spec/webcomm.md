# WebComm

The classic PERDIS front end: an ASP.NET WebForms application a driver opens in the browser.
Nothing here is documented by INIT. The behaviour below was pieced together from the public login
pages of several operators and from the pages a signed-in driver sees. A client should read these
pages the way a browser does and never rely on fixed element ids — the ones shown here are
examples, and operators run different versions.

Related fixtures live in [`../fixtures/`](../fixtures/) (every `webcomm_*` file).

## 1. Where the portal lives

The application sits in a folder, almost always `/WebComm/`. A client is given a base address and
should normalise it to that folder:

- `perdis.example.org` → `https://perdis.example.org/WebComm/`
- `https://perdis.example.org/WebComm/default.aspx?TestingCookie=1` → `https://perdis.example.org/WebComm/`

Rules that make a pasted address usable:

- add `https://` when no scheme is present;
- drop a trailing `*.aspx` / `*.htm(l)` file, keep the folder;
- drop cookieless-session segments in the path, e.g. `/(X(1)S(abc))/`;
- append the `WebComm` folder when it is not already the last path segment (case-insensitive).

## 2. Keeping a session (cookies)

Opening the folder redirects through a cookie check before showing anything:

1. `.../default.aspx?AspxAutoDetectCookieSupport=1`
2. `.../default.aspx?TestingCookie=1`

ASP.NET is confirming the client stores cookies. A client therefore needs a **cookie jar** and
must follow these redirects. The session cookie is `WebComm-SID`.

## 3. Signing in

The login is a standard ASP.NET login control inside the single page `<form>`, guarded by hidden
state fields. From [`webcomm_login.html`](../fixtures/webcomm_login.html):

| Field (name attribute) | Meaning |
| --- | --- |
| `__VIEWSTATE` | opaque state, echoed back unchanged |
| `__VIEWSTATEGENERATOR` | opaque state, echoed back unchanged |
| `__EVENTVALIDATION` | opaque state, echoed back unchanged |
| `ctl00$cntMainBody$lgnView$lgnLogin$UserName` | the driver's personnel number |
| `ctl00$cntMainBody$lgnView$lgnLogin$Password` | the password |
| `ctl00$cntMainBody$lgnView$lgnLogin$LoginButton` | the submit button's value |

The `ctl00$...` prefixes vary between operators, so a client should locate the login control by
its structure (a form with a password input), read the real field names out of that form, and
post them back together with every hidden field the page carried. The post target is the form's
`action` (e.g. `./default.aspx?TestingCookie=1`).

**Outcome:**

- Success → the response is the menu (no password field, a greeting, roster/account links).
- Wrong credentials → the login form comes back, usually with an error element
  (ids seen in the wild: `errorMessage`, `FailureText`, `lblError`, `lblMessage`, `meldung`).
- A locked account tends to say so in that same element (`gesperrt`, `locked`, `geblokkeerd`,
  `blocked`).

## 4. Reading the employee name

The signed-in pages (menu and most others) carry the driver's name in a header element — worth
capturing because it is the natural title for an account on the client side (e.g. `"12345 –
Mustermann"`). See [`../fixtures/webcomm_menu.html`](../fixtures/webcomm_menu.html), which has
the canonical shape:

```html
<header><span id="ctl00_lblUserName">Max Mustermann (4711)</span></header>
```

### Where to find it

The element carries an `id` that a client matches **case-insensitively** against a small set of
substrings. Operators ship different ASP.NET WebForms skins, so an exact id is fragile; this set
has carried across every portal seen so far:

| Substring in `id=…` | Notes |
| --- | --- |
| `lblUserName` | the overwhelming default (`id="ctl00_lblUserName"`) |
| `lblName`, `lblMitarbeiter`, `lblBenutzer` | older or renamed skins |
| `mitarbeitername`, `username`, `employee` | occasional bare ids outside the `ctl00_` tree |

A concise matcher is `(lbl(user|name|mitarbeiter|benutzer)|mitarbeitername|username|employee)`,
case-insensitive. Restrict it to display elements — skip `<input>` and `<label>` — so the match
never lands on the login form or its field label.

Container tags vary: most often `<span>`, sometimes `<div>` or `<td>`. The useful content is the
element's text (trimmed), not its attributes.

### Parsing the name

The text comes in a few shapes. All three have been seen in the wild:

| Example | Meaning |
| --- | --- |
| `Max Mustermann` | first name, then surname |
| `Mustermann, Max` | surname first, comma, given name |
| `Mustermann, Max (4711)` | as above, with the personnel number in brackets |
| `12345 Mustermann, Max` | personnel number as a leading token, then the name |

Pulling out the **surname** is enough for a client that already knows the personnel number (the
sign-in input). A tolerant rule:

1. Drop a leading run of digits (and the separator after it), if any — that is the personnel
   number repeated by the portal.
2. Drop a trailing parenthesised group `(…)` — also the personnel number.
3. If the remainder contains a comma, the surname is the text before it.
4. Otherwise the surname is the last word.

Keep the raw text too, so a client that prefers "first name last name" or wants to display the
full greeting can do so without re-fetching.

### When the name is missing

Not every skin renders the header on every page. A client should:

- read the name once from the first signed-in page it sees (usually the menu),
- cache it on the account entry and reuse it for the title,
- fall back to the personnel number alone when no element matches.

The absence of the name is **not** an error — the roster, accounts and other pages work the same
without it.

## 5. Finding the pages

After login, `default.aspx` is the menu. Its entries differ per operator and language, so a
client finds each page in two passes:

1. **By menu wording** — match the words in menu links against a keyword set per page kind
   (German, English and Dutch). The kinds and sample keywords:

   | Kind | Keywords (excerpt) |
   | --- | --- |
   | `roster` | dienstplan, monatsplan, meine dienste, duty, roster, schedule, rooster |
   | `balances` | salden, konten, zeitkonten, balances, accounts, saldi |
   | `daily_values` | tageswerte, tagesbilanz, daily values, dagwaarden |
   | `vacation` | urlaub, resturlaub, leave, vacation, verlof |
   | `weekend_points` | we-punkte, wochenendpunkte, weekend points, weekendpunten |
   | `dutyswap` | diensttausch, tauschen, swap, duty swap, dienstruil |

2. **By canonical filename** — when the menu reveals no page of a kind, try the filename WebComm
   uses regardless of menu language: `roster.aspx`, `balances.aspx`, `dailybal.aspx`,
   `holidays.aspx`, `wepunkte.aspx`, `dutyswap.aspx`. (Operators also ship the roster under
   `Dienstplan.aspx`; match case-insensitively.)

Only `roster` is required. Everything else is optional — a portal that does not serve a kind
simply yields no data for it, which must not fail the refresh.

## 6. Reading the roster (`roster.aspx` / `Dienstplan.aspx`)

See [`webcomm_roster_november.html`](../fixtures/webcomm_roster_november.html). The page shows one
period (a month, sometimes a week) as a table. Columns, in the order seen:

`Datum · Tag · Dienst · Beginn · Ende · Ort · Endort · Linie · Bez. Zeit · Bemerkung`

Per row:

- **Datum** `DD.MM.YYYY`. More than one row for the same date ⇒ a **split shift**; merge them into
  one duty with multiple segments.
- **Dienst** is the duty number for a working day, or a short **code** for a non-working day
  (`R` = Ruhetag/day off, `U` = Urlaub/vacation, and operator-specific codes — see
  [day codes](#7-day-codes)).
- **Beginn / Ende** `HH:MM`. Operating days cross midnight: an end past `24:00` (e.g. `26:05`)
  means `02:05` on the **next** calendar day. Resolve both into real timestamps.
- **Ort / Endort** reporting point and sign-off point.
- **Linie** one or more lines, comma-separated (`705, U79`).
- **Bez. Zeit** paid ("bezahlte") time as `HH:MM`.
- **Bemerkung** free text (`geteilter Dienst`, `Ruhetag`, `Erholungsurlaub`, …).

### Paging the period

The period navigates with submit buttons inside the form — `ctl00$cntMainBody$btnPrev` /
`btnNext`, values `<` / `>` — driven by `__EVENTTARGET`/`__EVENTARGUMENT` postbacks. The current
period is labelled in a `<span>` (e.g. `November 2026`). The roster also accepts the month as a
query string: `roster.aspx?2026-11-01`. A client reads the current period plus a few "next"
periods (the integration caps at four) to look ahead, and may step back a little for recent
history.

## 7. Per-shift detail (`shift.aspx?YYYY-MM-DD`)

Optional, and only worth fetching for days the driver actually works. See
[`webcomm_shift_detail.html`](../fixtures/webcomm_shift_detail.html). The detail table
(`lstDienstinfo`) breaks a shift into **legs**:

`Dienst · Von · Ort · Bis · Ort · Abw. · Linie · Kurs · Umlauf · Tätig.-Art`

- Each data row is one leg with real `HH:MM` times, a line, a `Kurs` (which run on the line) and a
  `Umlauf`/course.
- `Tätig.-Art` is the portal's own short code: `Vz` (preparation), `Lei` (service drive), `ÜZ`
  (transition), a break, …
- A row that carries **only** a marker like `+ / -` or `- / -` is the **relief marker** for the
  leg above it: whether the driver takes a vehicle over at the start (`+`) and hands it over at the
  end (`-`). It is not a leg of its own; attach it to the preceding leg.
- When a working day's detail page serves no leg table, the portal simply has no breakdown for it.
  Stop probing after a couple of such misses so a refresh does not fetch a detail page for every
  working day every time.

## 8. Day codes

The `Dienst` column of a non-working day is a short code. A client maps it to a duty type; the
`Bemerkung` and any absence column help disambiguate. Common mappings:

| Type | Examples |
| --- | --- |
| day off | `R` (Ruhetag), free |
| vacation | `U` (Urlaub), `Erholungsurlaub` |
| compensation | time-off-in-lieu codes |
| sick | sickness codes |
| reserve / standby | `Res`, standby codes |
| training | course / school codes |

Treat an unknown code as `unknown` rather than guessing a number.

## 9. Accounts (`balances.aspx`)

See [`webcomm_balances_accounts.html`](../fixtures/webcomm_balances_accounts.html). A table
(`lstSalden`) of account rows: `Konto · Von · Bis · Wert`. Values come in two shapes and both
occur on the same page:

- **time** as signed `HH:MM`, e.g. `-10:17` → −617 minutes;
- **days** as a German decimal, e.g. `1,00` or `0,00` (comma is the decimal separator).

Account labels are operator wording (`Differenz Verf. J`, `Abfeiern Üstd.`, `Guthaben (Tage)`, …).
Keep every label/value pair verbatim and, on top of that, recognise the well-known ones (overtime
balance, target vs actual time, vacation remaining/planned/entitlement) by their wording.

The daily-values page (`dailybal.aspx`), vacation page (`holidays.aspx`) and weekend-points page
(`wepunkte.aspx`) follow the same idea — a titled table of rows — and feed the
`DailyValues`, vacation and `WeekendPoints` parts of the model. The weekend-points page also
reports a group average and the number of free weekends.

## 10. Duty swap (`dutyswap.aspx`)

See [`webcomm_dutyswap.html`](../fixtures/webcomm_dutyswap.html). A table of swap offers and
requests; each row carries an id the portal uses to accept/reject/withdraw it, the shift's date and
time, a partner, a status (`offen`, `angeboten`, `angenommen`) and a type. The page also states the
window of dates the portal currently accepts swap requests for. Read-only clients can surface these;
acting on them is a write the portal guards with its own postbacks.

## 11. Robustness checklist

- Follow the cookie-check redirects; keep the `WebComm-SID` cookie.
- Echo back **every** hidden field (`__VIEWSTATE`, `__EVENTVALIDATION`, generators) on each post.
- Locate controls by structure/wording, not fixed ids.
- Parse dates as `DD.MM.YYYY` and times as `HH:MM`, with hours ≥ 24 rolling into the next day.
- German decimals use a comma.
- Treat every page except the roster as optional.
- A value the portal did not report stays absent, never a made-up zero.
- Read the employee name once, from any signed-in page, and fall back to the personnel number when no header element matches.
