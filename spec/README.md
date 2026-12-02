# spec

How each PERDIS front end is reached and read. Start here before writing or changing a client.

- **[webcomm.md](webcomm.md)** — the classic ASP.NET browser portal: URL normalisation, the cookie
  check, the login form, finding pages by menu wording or canonical filename, and how the roster,
  shift detail, accounts and duty-swap pages are laid out.
- **[appcomm.md](appcomm.md)** — the JSON service behind the "PERDIS mobile" app: endpoints, token
  or cookie auth, and the tolerant field aliases of the roster answer.

Both map their inputs onto the shared **[domain model](../model/domain-model.md)**. Every claim in
these documents is backed by a file in [`../fixtures/`](../fixtures/); when the two disagree, the
fixture wins and the spec is wrong.
