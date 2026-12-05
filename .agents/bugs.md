# Bugs

Known bugs found in this project and how they were fixed, so they do not reappear. Logged at the end of every session. Status: `open` / `fixed` / `won't fix`.

## Format

```
### <Short bug title> (YYYY-MM-DD) — status

- Symptom
- Root cause
- Fix applied
- How to prevent recurrence
```

---

<!-- New entries go here, newest first. -->

### Lab4 query processor was absent from section menus (2026-11-11) — fixed

- Symptom: the user could only open the query processor through a navigation link, not by clicking a visible section command.
- Root cause: the processor was not included in any subsystem.
- Fix: at the user's request added the existing processor to `Заказы`; its standard Open command appears under Service.
- Verification: clicked Orders > Service > Query > Execute in Testpilot; output and screenshot checked. Only subsystem membership changed; no application code or data changed.

### Lab4 generated spreadsheet had narrow columns and full-row borders (2026-11-11) — fixed

- Symptom: correct query values were clipped and cell borders continued across unused columns.
- Root cause: MXL DSL widths are absolute units; `rowStyle` formats the entire row.
- Fix: explicit 352/100 column widths and borders on the two cells only.
- Prevention: inspect the live Enterprise screenshot; XML/module validation alone cannot prove layout. Final screenshot and text-fit check passed.

### lab2/lab3 hang in designer and test client (2026-10-24) — fixed

- Symptom: `DESIGNER /F.../lab2` and `launch_client(profile="lab3")` never returned; no window, ~1% CPU, `1Cv8.1CD` held open. A copy of lab3 in a temp directory behaved the same, so it was not a path or lock issue.
- Root cause: both bases require authentication, and 1C was sitting on an invisible login dialog. Credentials differ per base: lab3 `admin` (Latin), lab2 `админ` (Cyrillic), both empty passwords.
- Fix: pass `/N admin` / `/N админ` with no `/P`; added `user` / `password` to `.v8-project.json` and the Testpilot profiles.
- Prevent: check credentials before blaming the platform. See `.agents/gotchas.md` entries 1–3.

### `screencapture` returned "could not create image from display" (2026-10-24) — fixed

- Symptom: screen capture failed despite Screen Recording being granted to OpenCode.
- Root cause: TCC caches the permission decision for the lifetime of the responsible process; the grant happened after OpenCode had started.
- Fix: restarted OpenCode; capture now returns a valid 2940×1912 PNG.
- Prevent: after changing TCC permissions, fully quit and relaunch the app.

### Testpilot rejected the platform executable (2026-10-24) — fixed

- Symptom: `only 1cv8, 1cv8c may be launched`.
- Root cause: Testpilot validates the executable basename; the training build ships `1cv8t` / `1cv8ct`.
- Fix: symlinks in `~/.local/1cv8/8.3.27.1606/` with the required names.
- Prevent: always point configs at the symlinks.

### `1c-toolkit` MCP never connects (2026-10-24) — open

- Symptom: `opencode mcp list` → `1c-toolkit failed: ECONNREFUSED`.
- Root cause: the HTTP MCP server on port 6003 is provided by `MCP_Toolkit.epf`, which is not running.
- Fix applied: none; this is a manual step.
- Prevent: document the requirement; do not change the URL.

### `macos` MCP AppleScript mode fails with -25211 (2026-10-24) — won't fix

- Symptom: `Shell(mode="osascript")` → "Упрощенный доступ для osascript не разрешены (-25211)".
- Root cause: Accessibility is granted to the MCP server's uv-managed Python; `osascript` is a separate binary without its own grant.
- Fix applied: use native MCP tools (`Snapshot`, `Click`, `Type`, `Shortcut`) instead.
- Prevent: do not rely on AppleScript through the MCP server.

### `db-dump-xml.py` does not resolve the base from the registry (2026-10-24) — won't fix

- Symptom: running the script with only `-ConfigDir` fails with `specify -InfoBasePath or -InfoBaseServer + -InfoBaseRef`.
- Root cause: by design the script only reads `v8path` / `v8args` from `.v8-project.json`; base selection is the agent's job per `SKILL.md`.
- Fix applied: none; pass `-InfoBasePath` and `-UserName` explicitly.
- Prevent: read `.v8-project.json` first and build the arguments from it.

### Inherited price handler rejects duplicate copies in successful payment (2026-11-11) — open

- A payment with two rows for the same copy can fail with duplicate keys in `Цены` (period, copy, copy type).
- The original handler writes each document row directly; this behavior exists before lab5. The new shortage check correctly aggregates requested quantities, but does not replace the price handler.
- Preserved to respect the methodichka-only scope. Successful demonstrations use one row per copy. Any deduplication change needs a methodichka-backed requirement or explicit user scope expansion.

### Production price movements used the enumeration manager (2026-11-21)

- Status: fixed in lab5. The production posting handler now assigns the selected row value to the price register dimension. Posting verified with two types of the same copy in one production document.

### Blank macOS Designer window (2026-11-21)

- Status: fixed. The shared Designer layout file caused the blank window across multiple bases. Menus and the configuration tree were verified in a live lab5 window after the layout reset.

### Payment left stock available for repeated posting (2026-11-21)

- Status: fixed for new and reposted payments in lab5. A regression test reproduced successful posting of a third unit after payment for both available units. The same test now checks the shortage refusal and lot movements.

## Same copy with two types in one payment is under-written-off (2026-12-05, open, accepted)

- Lab5 and lab6 FIFO/LIFO with totals `ПО Копия`: only one type is expensed, no message. See `project-decisions.md`.
