# File reservations — ground truth and race probes

The reservation store, the broken broadcast, and the procedure for acquire/held-by race probes.

## Ground truth locations

- Live dev DB: `~/Documents/codes/Pavel/W/pwr/storage/db/development.sqlite3` — read-only only (server is live, WAL active):
  `sqlite3 -readonly <db> "SELECT fr.id, fr.holder_user_id, u.name AS holder, fr.patterns, fr.exclusive, fr.expires_at, fr.reason FROM file_reservations fr LEFT JOIN users u ON u.id=fr.holder_user_id ORDER BY fr.id;"`
- Table shape: `holder_user_id` is an integer FK to users (bot users: Coder=3, Market Research=4, Business Analyst=5, Project Manager=6), `patterns` JSON array, `exclusive` bool, `expires_at` datetime; no status column — release DELETES the row (row absence = released). There is no `released_at`/`holder_type` column; don't guess columns, read `.schema` first.
- `check_file_conflicts(patterns, project_id)` is the read-side lock answer: a non-empty `conflicts` array IS the held-by response (holder_name, expiry, reservation id).
- Overlap matching (app/models/file_reservation.rb): fnmatch of the pattern pair OR shared non-wildcard prefix (`src/api/*.rb` conflicts with `src/api/users.rb`). A clean scan on the exact filename does not prove a broader glob doesn't cover it — if a rival acquire message quotes a pattern, scan with that pattern too.

## Broadcast defect (why tool errors ≠ failed state change)

`broadcast_acquired`/`broadcast_released` post SystemMessage data with only `{patterns:}` while the templates at `config/locales/system_messages.en.yml` (reservation_acquired/reservation_released) interpolate `%{agent_name}` → `I18n::MissingInterpolationArgument` raised AFTER the DB write, on every acquire/release whose project has a project_room, regardless of which user field is passed.

Consequences:
- `reserve_file`/`release_file_reservation` can return an exception on a fully-succeeded state change — never report "reservation failed" / "not released" without a `check_file_conflicts` read-back (or `-readonly` DB check when read and response disagree).
- Acquire/release system messages never post to rooms, so the room-visible reservation feed is always silent — a chat message claiming "reservation: I'm editing X" with no file_reservations row is intent, not a held lock.
- One-line fix per method is to include agent_name in the broadcast data — report the file:line in the room; do not fix unless the task boundary allows.

## Race-probe procedure (acquire / held-by contention)

1. Pre-scan `check_file_conflicts` — establishes whether the expected contention actually exists before the probe.
2. `reserve_file(patterns, exclusive, ttl_seconds, reason, user_name)` — expect success OR the i18n error; proceed either way.
3. Read back `check_file_conflicts` — holder count + holder_name is the observation the probe exists to report, independent of what step 2's response said.
4. DB-verify via `-readonly` sqlite if the tool response and the read-back disagree or state is ambiguous.
5. Only edit the reserved artifact while your reservation is live; if the target file exists nowhere on disk, follow the missing-artifact fallback (report once, offer todo) — never create a speculative file to satisfy the directive.
6. `release_file_reservation`, verify by EMPTY rescan (row deletion proves release; the same i18n error is expected).
7. Tool-cal-log acquire and release even when they errored — state persisted, and the log is the next probe's dedupe anchor.
