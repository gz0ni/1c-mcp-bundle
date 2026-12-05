# Project Decisions

Recorded decisions and the reasoning behind them, so future work does not silently contradict them. Add an entry whenever a non-trivial choice is made. Latest first.

## Format

```
### <Decision title> (YYYY-MM-DD)

- Decision: <what was chosen, one sentence>
- Reason: <why this and not the alternatives>
- Alternatives considered: <what was rejected and why>
- Consequences: <what this decision affects>
```

---

<!-- New entries go here, newest first. -->

### Lab6 report and its dt come from a demo copy of the base (2026-12-04)

- Decision: build the report from the lab5 DOCX; take screenshots on a copy of `lab6` with two production lots and one payment of `Ледовое Побоище`; export the submitted `.dt` from that copy.
- Reason: comparing the three strategies needs two lots, and the submitted base must match the screenshots. The live base stays unchanged.
- Consequences: `lab6/lab6-variant16.dt` is the live base without demo documents; the homework `.dt` includes them, with policy `ФИФО`. Register list screenshots hide four columns.

### Lab6 payment follows figures 2.1-2.3 with the copy type (2026-12-03)

- Decision: replace the lab5 expense code in `Оплата` with the printed lock, average branch and FIFO/LIFO branch; keep the `ТипыКопии` dimension in the lock, joins, grouping and totals.
- Reason: variant 16 (PDF p. 19) requires all three strategies. Enum value `ПоСредней` was added because the variant and figure 2.2 need it.
- Deviations: `ЕСТЬNULL` on the balance quantity in the FIFO/LIFO query so a missing balance reports a shortage; no BSL comments.
- Known behaviour of the printed code: average write-offs use an empty settlement document, so FIFO/LIFO posted after them for the same copy produces a negative expense row. Totals stay correct. Left as printed.
- Evidence: `lab6/evidence/behavior-results.txt`, `lab6/evidence/live-data-results.txt`. Existing documents were not reposted. Backup: `lab6/evidence/before-lab6.1CD`.

### Preserve the user's lab3 DOCX layout for the lab4 report (2026-11-11)

- Decision: use the supplied lab3 report as the layout authority; replace only its lab number, subject and body content.
- Reason: the user explicitly asked to retain the student, teacher and report formatting. Generic thesis numbering/layout rules do not override that request.
- Consequences: title text boxes, margins, styles and footer convention remain unchanged. New actual screenshots are cropped with native Word picture formatting for legibility; source screenshot bytes are retained. Native Word PDF export provides visual QA because LibreOffice is unavailable on this host.

### Expose the existing lab4 processor in Orders (2026-11-11)

- Decision: add `DataProcessor.Запрос` to the existing `Заказы` subsystem.
- Reason: the user explicitly requires opening and running the processor through visible buttons instead of entering navigation links.
- Consequences: the verified path is Orders > Service > Query > Execute. This supersedes the initial decision to leave section membership unchanged; no new objects or query logic were introduced.

### Lab4 continues the supplied lab3 base (2026-11-11)

- Decision: preserve all existing lab4 objects and data; add only the query processor from PDF pp. 19–24 and variant 16 on p. 31.
- Reason: p. 26 explicitly requires the previous labs' result, so restoring lab2 is unnecessary.
- Consequences: the variant's price uses the existing `Стоимость` attribute, output alias `Цена`; aggregation is minimum per document, sorted descending. Earlier lab code and pre-existing test data are outside this change.

### Desktop automation on macOS stays with the `macos` MCP (2026-11-02)

- Decision: skip `agent-desktop` on the macOS host; 1C desktop input continues through `macos` MCP (Snapshot/Click/Type/Shortcut) plus screenshots.
- Reason: the probe failed on both launch paths — 3 refs for the thin client (window buttons only), a `TIMEOUT` for the bundle-launched thick client. 1C publishes no AX tree on macOS, so agent-desktop has nothing to read.
- Alternatives considered: installing it anyway (adds a permission grant and a second GUI path that sees nothing), retrying with different `--app` values (the app was found; the tree is empty, so the target is not the problem).
- Consequences: `agent-desktop` stays a Windows-host tool; `.agents/skills/agent-desktop` documents Windows behaviour only in practice. Numbers and commands are in `.agents/gotchas.md` and `.agents/commands.md`.

### `MCP_Toolkit` / `1c-toolkit` is a Windows-host task (2026-11-02)

- Decision: `tools/MCP_Toolkit.epf` is only useful on Windows; do not expect port 6003 on the Mac.
- Reason: the built-in server is a native add-in shipped as `PE32+ DLL x86-64` inside the EPF, so 1C on macOS cannot load it, and the helper component chain (`MCPHttp`, `ToonConverter`, `SyntaxHelpReader`, `ScreenCapture`) is Windows-only too.
- Alternatives considered: proxy mode (needs an external MCP server to point at, nothing to run here), rebuilding the add-in for macOS (no sources for the native part).
- Consequences: `1c-toolkit` in `.opencode/opencode.json` keeps failing with `ECONNREFUSED` on this machine and that is expected; the todo item waits for the Windows machine.

### agent-desktop on macOS is deferred until the AX tree is proven (2026-11-02)

- Decision: do not install `agent-desktop` on the macOS host yet; probe the live 1C accessibility tree first and install only if it is usable.
- Reason: on macOS it reads the same Accessibility API as the `macos` MCP, so it adds no new capability, only refs and targeted `find`/`is`/`get` instead of a full snapshot. That is worth a TCC Accessibility grant and a second GUI path only if 1C exposes a real tree. The recorded "no AX" finding came from launching the bare binary, and 1C is used as a `.app` bundle, so the premise needs re-checking.
- Alternatives considered: installing anyway (adds a grant, a duplicate path, and a false expectation), skipping outright (loses a possible 10x token saving on verification steps).
- Consequences: probe commands and the pass/fail rule live in `.agents/todo.md`; `agent-desktop-macos` is not installed; on macOS the desktop input path stays `macos` MCP until the probe fails or passes.
- Outcome (2026-11-02): the probe failed on both launch paths (3 refs for the thin client, `TIMEOUT` for the bundle-launched thick client). Kept as history; the decision below records the final verdict.

### agent-desktop installed project-local for the Windows host (2026-11-02)

- Decision: `npm install agent-desktop` in the repo root (`node_modules/`, gitignored) plus its two skills from `npx skills add` into `.agents/skills/`.
- Reason: the Windows host had no desktop input tool at all — no `macos` MCP (darwin-only), and `1c-testpilot` drives the 1C protocol, not the GUI. agent-desktop gives UIA snapshots with refs, headless clicks, window and clipboard control, and needs no permission grant on Windows.
- Alternatives considered: raw `Add-Type` + Win32 P/Invoke (write it ourselves, no snapshot semantics), Windows-MCP server (extra MCP process, unverified), coordinate clicking off screenshots (kept only as the fallback when the UIA tree is flat).
- Consequences: repo root is now an npm package (`package.json`, `package-lock.json`, `skills-lock.json` versioned; `node_modules/` ignored). `npm run setup` is required after `npm install` because the postinstall hook is blocked. The macOS toolchain is untouched: `macos` MCP stays the input path there.

### Methodichka is the baseline; variant-driven edits are allowed (2026-10-24)

- Decision: start from the code printed in the teacher's PDF; permit only changes the variant requires (renames of procedures/functions/variables, literals, small fixes to make it run).
- Reason: the teacher penalizes unauthorized additions, but the variant itself requires adaptation. Pure copying would fail the assignment.
- Alternatives considered: exact transcription only (rejected — breaks variant requirements), free-form idiomatic 1C (rejected — penalized).
- Consequences: every implementation task starts by reading the relevant PDF page as an image; deviations are justified by the variant, never by taste. Missing steps are escalated to the user.

### Repository is a toolchain bundle, not a coursework archive (2026-10-24)

- Decision: `lab1`–`lab8` and `test` are gitignored entirely; only `.agents/`, `.opencode/skills`, configs, and docs are versioned.
- Reason: the user asked not to commit the infobases; they are large binary files that change constantly.
- Alternatives considered: committing `lab*/src` XML dumps (rejected by the user), committing `.dt` archives (large, opaque).
- Consequences: methodichka PDFs, which live in `labN/src/`, are not in the repository either. They stay local.

### Machine-specific configs are shipped as examples (2026-10-24)

- Decision: commit `*.example.*` files; keep `.v8-project.json`, `.opencode/opencode.json`, and `.opencode/1c-testpilot.profiles.yaml` out of git.
- Reason: they contain absolute paths and credentials, and the OpenCode config carries the `macos` MCP server, which must not be published.
- Alternatives considered: committing them with placeholders (leaks credentials on every edit), environment variables only (OpenCode does not merge partial configs).
- Consequences: a fresh clone needs three files copied from the examples and filled in.

### Credentials live in the registry and the profiles file (2026-10-24)

- Decision: store `user` / `password` per database in both `.v8-project.json` and `.opencode/1c-testpilot.profiles.yaml`.
- Reason: every batch operation and every client launch needs them; duplicating two fields is cheaper than remembering them per call.
- Alternatives considered: passing `/N` on every command (error-prone, caused hours of hanging), environment variables (Testpilot supports `password_env`, but the bases use empty passwords).
- Consequences: both files are secrets-bearing. Do not commit them if this ever becomes a git repo; add them to `.gitignore`.

### All three MCP servers enabled at once (2026-10-24)

- Decision: `1c-testpilot`, `1c-toolkit`, and `macos` are all declared in `.opencode/opencode.json`.
- Reason: the user asked for all three; a failing remote server does not block the others (`opencode mcp list` shows it as failed and continues).
- Alternatives considered: enabling `1c-toolkit` later (adds a manual step every session).
- Consequences: `opencode mcp list` always shows one red line until the EPF runs. That is expected.

### Project-scoped OpenCode config instead of editing the global one (2026-10-24)

- Decision: create `.opencode/opencode.json` using the V2 `mcp.servers` schema; leave `~/.config/opencode/opencode.json` untouched.
- Reason: the toolchain belongs to this workspace; global config is shared with other projects and uses the older V1 shape.
- Alternatives considered: appending to the global file (risks breaking unrelated projects), per-server CLI flags (not persistent).
- Consequences: the servers load only when OpenCode runs from this directory. Verified that global V1 servers still load alongside.

### Testpilot installed with pipx, macos-mcp run through uvx (2026-10-24)

- Decision: `pipx install --python /opt/homebrew/bin/python3.13 git+https://github.com/ROCTUP/1c-testpilot.git` and `uvx macos-mcp serve`.
- Reason: both isolate their dependencies; pipx gives a stable `~/.local/bin/1c-testpilot`, uvx needs no install step.
- Alternatives considered: plain `pip install --break-system-packages` (pollutes the global interpreter), cloning and running from source (no version pinning).
- Consequences: Testpilot upgrades need `pipx upgrade`; uvx resolves the MCP server on every start.

### Python port branch of cc-1c-skills (2026-10-24)

- Decision: use branch `port-opencode-py`, not `port-opencode`.
- Reason: there is no `pwsh` on macOS, so every PowerShell script is dead weight; the Python branch is the only runnable one.
- Alternatives considered: `port-opencode` (PowerShell, unusable), upstream Windows branch (same problem).
- Consequences: `.ps1` files still ship in each skill directory; ignore them.

### Symlinks to satisfy Testpilot's filename validation (2026-10-24)

- Decision: `~/.local/1cv8/8.3.27.1606/1cv8` → `/opt/1cv8t/8.3.27.1606/1cv8t`, `1cv8c` → `1cv8ct`.
- Reason: Testpilot rejects any executable whose basename is not exactly `1cv8` or `1cv8c`; the training build uses `1cv8t` / `1cv8ct`.
- Alternatives considered: copying binaries (breaks updates and signatures), patching Testpilot (maintenance burden).
- Consequences: all configs point at the symlinks, not at `/opt`. If the platform is reinstalled, recreate the links.

### Registry default is lab3 (2026-10-24)

- Decision: `.v8-project.json` has `"default": "lab3"`.
- Reason: lab3 is the active coursework base and the one with the fullest XML source dump.
- Alternatives considered: lab1 (no `src/`, no users), no default (agent must ask every time).
- Consequences: skills that fall back to the default will target lab3.

### Do not modify the global OpenCode config (2026-10-24)

- Decision: keep `~/.config/opencode/opencode.json` and `~/.config/opencode/AGENTS.md` as they are.
- Reason: shared across all projects; the user explicitly asked not to touch them.
- Alternatives considered: none.
- Consequences: workspace-specific rules must live in this repo's `AGENTS.md` / `.agents/`.

### Lab5 follows the printed register and posting algorithm (2026-11-11)

- Decision: use existing lab4 in lab5; add only `ОстаткиПроизводств` and `Оплаты`, receipt movements, grouped stock check and turnover movements from PDF figures 2.1–2.9 and variant16 on p.21.
- Reason: screenshots place quantity/amount under Resources, despite the prose calling them attributes. No expense movements or FIFO/LIFO algorithm is printed in this lab, so no such functionality was invented.
- Preserved all existing forms, role IDs and inherited code, including the user-added copy-type column. Reposted the two existing production/payment documents to populate new registers. No lab3 import.
- Verification and limitations: `lab5/evidence/verification.md`; final DT `lab5/lab5-variant16.dt`.

### Preserve the supplied lab4 report for lab5 (2026-11-11)

- Decision: derive the lab5 DOCX from the user-supplied lab4 DOCX, preserving student, teacher, cover layout, direct paragraph formatting, styles, section geometry and footer.
- Reason: the user explicitly requested the same example, student and teacher. Two-line lab5 subject replaces the previous subject plus its blank line, preserving cover height.
- Evidence: native Word render, 13 inspected pages, 8 genuine screenshots, exact source module listings and package/pixel fidelity checks in `lab5/report-work/`. Only final DOCX copied to the requested Homework/5 folder.

### Lab5 balances include the copy type (2026-11-21)

- Decision: add `ТипыКопии` to `ОстаткиПроизводств` using `EnumRef.ТипыКопий`. Populate the dimension from the production row and use it in the balance filter, join and grouping. Payment uses its existing `ВанГог` type.
- Reason: the user requested a separate balance dimension and corresponding join. The existing payment price selection already determines the type.
- Evidence: six historical movements updated from source rows. The test database refused payment for three Van Gogh copies when two Van Gogh and ten Rembrandt copies were in stock. Payment for two passed. Final live module check passed.

### Payment copy type comes from each row (2026-11-21)

- Decision: add required `ТипКопий` to `Оплата.Копии`, bind it to the form, use it for price lookup and price movements, and filter and join balances by the copy/type pair.
- Reason: the user requested removing the constant payment type from posting and the balance query. Backfill the six historical rows with the former fixed type to preserve their meaning without reposting.
- Evidence: a mixed-type payment posted on a test copy with distinct price movements; a shortage was reported for the insufficient type only. The live migration, form validation, module check and configuration round-trip passed.

### Reset only the shared Designer layout to recover the interface (2026-11-21)

- Decision: preserve `1cv8cmn.pfl` under a backup name and let 1C load its default layout.
- Reason: independent base copies showed the same blank window while Designer could still read the configuration. A live restart confirmed that the layout reset restored the interface.

### Lab5 payment consumes production lots (2026-11-21)

- Decision: adapt lab6 figures 2.1 and 2.3 for expense postings by copy and type. Lock the requested pairs, check balances at the payment moment, and consume lot quantities and amounts in the accounting policy order. FIFO is the default when no strategy is set.
- Scope: existing posted payments were not reposted. The change updates the payment object module and its register list.
- Evidence: red/green client test on a temporary database. Two out of two posted, the next one was refused, and FIFO, LIFO, separate types, repost and unpost passed. Live module check and export confirmed the changes.

### Lab5 expense no longer applies an accounting policy (2026-11-21)

- Decision: remove the policy lookup and chronological ordering from payment posting. Keep the expense allocation against available production lots and the shortage check by copy and type.
- Reason: the user requested stock expense without FIFO or LIFO. Preserve the batch query separator and omit BSL comments.
- Evidence: the client test refused an extra payment, preserved lot selection when the policy changed, and verified reposting and unposting. The live module check passed.

## Lab5 type dimension is mandatory (2026-12-04)

- Fact from the user: the balance register needs a third, type dimension (`ТипыКопии` for variant 16). It is required, not an addition beyond the methodichka, and applies to other variants too (variant 15 analog: `Звездность`).
- `Отчет1` in lab5 was added at the teacher's request as a check; do not flag or remove it.

## Write-off loop follows lab6 figure 2.3 literally (2026-12-05)

- Decision: totals `ПО Копия`, a single `ВыборкаИтоги` loop and the printed shortage message in lab5 and lab6 `Оплата`; no nested grouping by `ТипыКопии`.
- Reason: the user rejected the nested loop and asked for the methodichka form.
- Consequence: if one payment holds the same copy with two types, FIFO/LIFO (lab6) and the lab5 write-off expense only `МАКСИМУМ(Количество)` of one type (3 of 6 in the scratch run). The average branch is correct.
- Lab6 lock stays where the user moved it: average branch only, so FIFO/LIFO runs without a lock.

## Expense rows record the payment as settlement document (2026-12-05)

- Decision (user's request, lab5 and lab6): dimension `ОстаткиПроизводств.ДокументВзаиморасчетов` is `ДокументСсылка` (any document); the lot write-off writes `Ссылка`. The lab6 average branch still writes an empty `Производство` reference.
- Consequence, shown on scratch copies: production lots are never reduced per document. A second FIFO payment (and lab5) takes the first lot again at its price; a second LIFO payment produces a negative expense row. Total balance and the shortage check stay correct.
- Deviation from lab6 figure 2.3, which writes `ВыборкаДетали.ДокументВзаиморасчетов`.
- Existing documents were not reposted. Backups: `labN/evidence/before-ref-dimension-2026-12-05.1CD`.

## Expense rows go back to the lot document (2026-12-05)

- Decision: the user reverted `Движение.ДокументВзаиморасчетов` to `ВыборкаДетали.ДокументВзаиморасчетов` in lab5 and lab6. The dimension type stays `ДокументСсылка`.
- Evidence: scratch-copy run gave FIFO 20 then 40, LIFO 40 then 20. Supersedes the previous entry.

## Lab6: user set `Ссылка` in both expense branches (2026-12-05)

- The user edited lab6 `Оплата` in the Designer: average and FIFO/LIFO rows write `Ссылка`. Keep it; do not revert unless asked. `lab6/src` still holds the previous module.
- A scratch-copy run repeats the earlier result: lots are not reduced (second FIFO payment costs 20 instead of 40, LIFO writes a negative row). Lab5 still writes the lot document.

## Lab6: `Ссылка` in the average branch only (2026-12-05)

- Decision (user): the average write-off writes `Ссылка`; FIFO/LIFO writes `ВыборкаДетали.ДокументВзаиморасчетов`. Supersedes the previous entry; `lab6/src` matches the base.
- Scratch-copy run: FIFO 20 then 40, LIFO 40 then 20, average 30 and 30. Backup: `lab6/evidence/before-fifo-lot-2026-12-05.1CD`.

## Lab6: the lock is in both write-off branches (2026-12-05)

- Decision (user): FIFO/LIFO gets the same lock block as the average branch, right before reading the balance. Required by variant 16, item 1 (methodichka 6, p. 19). Supersedes the earlier note that FIFO/LIFO runs without a lock.
- Scratch-copy run unchanged; module check clean. Backup: `lab6/evidence/before-fifo-lock-2026-12-05.1CD`.
