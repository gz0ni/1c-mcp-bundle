# TODO

Task checklist. The agent maintains this file: creates items, marks them done, keeps it honest. Work from here — do not lose tasks between sessions.

## Format

- `[ ]` pending task — add due date or note if needed
- `[x]` done task — keep for history, do not delete immediately
- `[~]` in progress — who/what is working on it

## Rules

- Add a task the moment it is discovered, even if vague.
- Mark `[x]` only when actually verified done (checks passed), not by intent.
- Review this file at the end of every session: close finished items, add follow-ups.

---

## Open

- [ ] lab2 variant 16 asks for a `Сумма` attribute in `Оплата`; the configuration only shows a computed total.
- [x] lab5 base (2026-12-02): payments 1 and 2 reposted (payment 2 `GrrMonday` type changed to `Рембрант`), write-off movements verified. Payment 3 stays without a write-off by the user's decision. Backup: `lab5/evidence/before-repost-2026-12-02.1CD`.
- [x] lab5 quick access (2026-12-02): favorites panel added on top (`Ext/ClientApplicationInterface.xml`) and register `ОстаткиПроизводств` starred for user `admin`; panel verified after restart. Backup: `lab5/evidence/before-favorites-2026-12-02.1CD`.
- [x] lab5 (2026-12-02): refreshed `lab5/src` and `lab5/lab5-variant16.dt` from the live base; DT restore into a scratch base, `/CheckModules` and config comparison passed. Previous copies: `lab5/src-old-2026-11-11`, `lab5/lab5-variant16-old-2026-11-11.dt`.
- [ ] Start `MCP_Toolkit.epf` inside 1C and confirm `1c-toolkit` connects on port 6003. **Blocked on macOS (2026-11-02):** the EPF's transport add-in is a Windows `PE32+` DLL, so the built-in server cannot load here. Do this on the Windows machine with `tools/MCP_Toolkit.epf`.
- [ ] Add the Windows-MCP server when the Windows machine is set up (deliberately not in this repo yet). Same trip can close the `MCP_Toolkit` item.
- [ ] Dump `lab1` configuration to `lab1/src` if it is going to be edited (no `src/` yet).
- [ ] Confirm the `macos` MCP `Type` tool can enter text into the 1C login dialog (only `Shortcut`/`Click` were exercised).
- [ ] Fill `lab6`–`lab8` when the coursework reaches them; add their PDFs to `labN/src/`.
- [ ] Decide whether to keep `lab1` in the registry without credentials or add a user to the base.

## In Progress

- [ ] (none)

## Done

- [x] lab5 (2026-12-02): removed `РодительПриИзменении` from both catalog item forms so `Группа` stays visible after selection; verified live. The `ЭтоГруппа` checkbox still cannot be clicked and is left as is. Backup: `lab5/evidence/before-group-fix-2026-12-02.1CD`.

- [x] lab5 cleanup (2026-12-02): removed the dead form handlers and `ЭтотОбъект.`, switched totals to `Объект.Копии.TotalСумма`, moved the two constants to the right side of the three document headers, added date-change price refresh in `Оплата`, and fixed the `Студент` role (thin client, window mode, `Цены`, constants). Verified as `Головач Елена` on a copy; checks clean; DT restore matches `lab5/src`. Backup: `lab5/evidence/before-fixes-2026-12-02.1CD`.
- [x] lab5: kept by the user's decision — price lookup and quantity/cost handlers as printed, `СтратегияУчета`/`УчетнаяПолитика` (required by lab2/lab3), no check for back-dated payments.
- [x] Compared lab5 payment write-off with the teacher's `test` configuration (2026-12-02, code comparison plus live client run on scratch copies; real bases not changed). Dumped `test` to `test/src`; the previous dump is kept in `test/src-kinostudia-2026-11-06`.

- [x] Remove the project-local desktop CLI and its bundled skills. Use Codex computer use for Windows desktop input.

- [x] Remove the project-scoped `macos` MCP from Codex (2026-11-18) at the user's request. Use Codex desktop controls for general UI interactions.

- [x] Configure project-scoped Codex MCP servers (2026-11-18): verified scope with `codex mcp list --json` and MCP handshakes for `1c-testpilot` (11 tools) and `macos` (12 tools). Keep the known Windows-only `1c-toolkit` disabled on macOS.
- [x] lab4 report (2026-11-11): created `D:/Homework/3 курс/1/1с/4/1C_ЛР№4_Зуев_Вар16.docx` from the user's lab3 DOCX. Preserved title furniture, student, teacher, styles, section geometry and footer. Replaced body with variant16 goal/domain, actual Configurator and Enterprise screenshots (6 figures), full unchanged form module and conclusions. Native Word render: 10 pages, all inspected. Cover pixels unchanged outside the edited number/subject; preserve-only ZIP parts byte-identical; module listing verified. Work and QA evidence: `lab4/report-work/`. Configurator closed without changes.

- [x] lab4 query navigation (2026-11-11): at the user's explicit request added `DataProcessor.Запрос` to `Subsystem.Заказы`. Verified clicking Orders, the visible Service > Query command, and Execute; current data returned 4200 / 1500 without error. Only `Subsystems/Заказы.xml` changed apart from platform ConfigDumpInfo; processor code is unchanged. Saved `query-navigation.png`, refreshed `query-result.png` and `lab4/lab4-variant16.dt`, stopped the test client.

- [x] lab4 variant 16 (2026-11-11): preserved the existing lab3 configuration in `lab4`; added only processor `Запрос`, form `Форма`, spreadsheet `ТабДокумент`, command `Выполнить`, template `Результат`. Transcribed PDF pp. 19–24, adapted to `МИНИМУМ(ПроизводствоКопии.Стоимость)` per document and descending price per p. 31. Validators clean, `/CheckModules` exit 0, live output 4200 / 1500 / 0 matches all source rows, repeat execution clears output, screenshot checked. Round-trip comparison: 52 pre-existing files unchanged. Backup `lab4/evidence/before-lab4.dt`, final `lab4/lab4-variant16.dt`, verification evidence in `lab4/evidence/`. Test clients stopped. Existing document 00000000003 has date 1900-11-07 and zero prices; left unchanged.

- [x] lab3 filled with lab2 data (2026-11-04): throwaway EPF `ПереносДанных` (scratchpad, not in repo) serialises constants, catalogs and documents of lab2 with `ЗаписатьXML` and reloads them into lab3 with the same refs, then reposts the 6 documents. Verified by re-export (byte-identical to the lab2 export) and by the `Цены` register: 21 records, no orphans. lab2 infobase users were not copied (lab3 keeps `admin`). Gotchas: `Структура`/`ФиксированнаяСтруктура` do not serialise to XML, subordinate registers cannot be cleared without a recorder filter, the EPF security dialog needs a click per fresh build.

- [x] lab3 variant 16 (2026-11-04): copied `lab2/src` to `lab3/src`, added registers `Цены` (Second, recorder-subordinate; `Копия`, `ТипКопий`, resource `Стоимость`) and `УчетнаяПолитика` (Year, independent, resource `СтратегияУчета`), `ОбработкаПроведения` in `УстановкаЦен`/`Производство`/`Оплата` (the last two with `Перечисления.ТипыКопий.ВанГог`), `ТипКопийПриИзменении`, `ПолучитьСтоимость` and the `Копия` handlers per methodichka figs 2.4–2.9. Role UUIDs aligned with the old `lab3` base so its user kept administrator rights; full load with `-UpdateDB`, `/CheckModules` clean, Testpilot: `УстановкаЦен` posted 100,00, `Производство` row picked up `Стоимость` 100,00 and `Сумма` 100,00. The old freehand `lab3` content was replaced (no backup, user's call). Not done: `.dt` for the report, demo data, `ТипКопийПриИзменении` not exercised in the client.

- [x] Move OpenCode MCP servers to Claude Code on Windows (2026-11-04): `context7`, `1c-mcp` in user scope (`gsheets`, `github`, `agentmemory`, `blockbench` dropped by the user); `1c-testpilot` in project `.mcp.json`. Verified with `claude mcp list` and a Testpilot launch/stop on lab1. `macos` MCP not moved — macOS-only.

- [x] lab2 variant 16: build `УчетКопийКартин` in `D:\Work\1C\lab2\src` (3 subsystems, 2 constants, 2 enums, 2 hierarchical catalogs, 3 documents, constants form, 2 roles, users), load with `-UpdateDB`, `cf-validate` + `form-validate` + `role-validate` + `/CheckModules` clean.
- [x] lab2 total not recalculated after deleting a row: `AfterDeleteRow` → `КопииПослеУдаления` (calls `ПересчитатьОбщуюСумму`) in `Производство` and `Оплата`; verified by Testpilot: 150,00 → 50,00 and 70,00 → 0,00 (2026-11-04).
- [x] lab2 fix `Поле объекта не обнаружено (Родитель)` in `Производство`/`Оплата`/`УстановкаЦен` forms (server function `ПолучитьГруппуКопии`), partial load with 8.3.27, verified by Testpilot: picking `GrrMonday` fills `Группа = Рембрант` in all three forms, no client error (2026-11-04).
- [x] lab2 section «Индивидуальный предприниматель» no longer blank (`ФормаКонстант` `UseStandardCommands=true`, constant commands unhidden), reloaded with `-UpdateDB`; sections «Заказы» and «Оплаты» checked by screenshot (2026-11-04).
- [x] lab2 demo documents via EPF `ДемоДанные`: `Контрагенты` (groups `Покупатели`/`Поставщики`, 4 items), 2 `УстановкаЦен`, 2 `Производство`, 2 `Оплата`, all posted with the constants snapshot — verified by `demo.txt` read-back.
- [x] lab2 demo data via EPF `ЗаполнениеДанных`: constants «ЗАО „Тлиз“» / «г. Севастополь, пр. Науки, 5», groups `ВанГог`/`Рембрант` + 11 paintings, users `Администратор`/`Головач Елена` with roles — verified by file read-back.
- [x] lab2 logic verified by EPF `ПроверкаЛогики`: document snapshot of constants on posting, `Группа` column, auto-total 350.00 on the form, catalog form “Группа” field and its hiding for groups, constants form open/save.
- [x] Install 81 `cc-1c-skills` into `.opencode/skills` with manifest and `requirements.txt`.
- [x] Install `pipx`, `uv`, and Python deps `lxml` / `Pillow` / `psutil`.
- [x] Create the `python` shim at `~/.local/bin/python`.
- [x] Install `1c-testpilot` 1.9.1 and configure `macos-mcp`.
- [x] Write `.opencode/opencode.json` (V2 `mcp.servers`) without touching the global config.
- [x] Write `.opencode/1c-testpilot.profiles.yaml` for lab1–lab3.
- [x] Write `.v8-project.json` with `v8path`, three bases, default `lab3`.
- [x] Create platform symlinks `~/.local/1cv8/8.3.27.1606/1cv8` and `1cv8c`.
- [x] Verify `cf-info` on `lab3/src`.
- [x] Verify batch `DESIGNER /DumpConfigToFiles` for lab1, lab2, lab3.
- [x] Diagnose and fix the lab2/lab3 hang (credentials, empty password handling).
- [x] Verify Testpilot `launch_client` and `stop_client` for lab2 and lab3.
- [x] Verify the `db-dump-xml` skill end-to-end on lab3.
- [x] Fix Screen Recording permission for `screencapture`.
- [x] Create `.agents/` journals and root `AGENTS.md`.
- [x] Initialize the git repository and push to `git@github.com:gz0ni/1c-mcp-bundle.git` (`main`).
- [x] Add the methodichka rule (code only from the teacher's PDFs, listings are images).
- [x] Create `lab4`–`lab8` and keep all lab folders out of git.
- [x] Install `agent-desktop` 1.0.2 project-local for the Windows host (`npm run setup` links the native binary) and its two skills into `.agents/skills/`. Verified: `status` reports accessibility granted, snapshot on Calculator returned 56 refs, `click` on `Семь` moved the display to `7`.
- [x] Probe `agent-desktop` on the macOS host. **2026-11-02 — fail, skipped.** Thin client from a bare binary: `ref_count` 3 (Close/Minimize/Full Screen, English names). Thick client from the bundle: `snapshot` → `TIMEOUT` / `global_window_inventory_unstable`, window absent from `list-windows`. 1C publishes no AX tree on macOS, so `macos` MCP stays the input path there.
- [x] Confirm the `agent-desktop` UIA tree for a live 1C client on Windows. 2026-11-02 on the lab1 configurator: 73-99 refs, readable Russian names, menus and the configuration tree are exposed, but tree nodes only advertise `SetFocus` and their `Expand`/`Click` return `E_NOTIMPL`. Semantic clicks work on window chrome; the tree has to be driven with `press` and `--headed` mouse.

## Lab5 variant 16 (2026-11-11)

- [x] Read the methodichka including screenshots and confirm the lab4 baseline in lab5.
- [x] Back up lab5; implement only the methodichka requirements for variant 16.
- [x] Validate XML/modules and exercise the lab5 behavior in the live client; export the final database.


- [x] Lab5 variant16 verified: two accumulation registers and printed posting handlers (PDF pp. 8–12,21); 6 behavioral scenarios PASS, native module check exit0, UI shortage message confirmed. Existing documents reposted: 6 receipt rows / 4 payment rows. Scope comparison: 55 existing files byte-identical, 5 expected existing files changed, 2 registers plus empty generated modules added. Final `lab5/lab5-variant16.dt`; backup and evidence in `lab5/evidence/`. Test clients stopped. See `lab5/evidence/verification.md` for inherited price-handler limitations and the exact lab5 scope.

## Lab5 report (2026-11-11)

- [x] Create variant16 DOCX in the requested Homework/5 folder from the supplied lab4 reference; preserve student, teacher, cover and formatting.
- [x] Capture actual Configurator metadata/code, include verified Enterprise evidence and unchanged module listings.
- [x] Render every page with native Word, inspect and verify source/template fidelity before delivery.


- [x] Lab5 report delivered: `D:/Homework/3 курс/1/1с/5/1C_ЛР№5_Зуев_Вар16.docx`. 13 native-Word-rendered pages, 8 actual screenshots, 2 complete unchanged object modules. Same student/teacher, section geometry, styles and footer; cover pixels unchanged outside lab number/subject. Preserve-only ZIP parts byte-identical, source reference unchanged, delivered hash verified. QA: `lab5/report-work/final-qa.json`. Configurator closed without changes.

## Lab5 copy type dimension (2026-11-21)

- [x] Add the new dimension, populate it during production posting and include it in the payment balance query.
- [x] Back up the original database and fill the type for all six existing movements.
- [x] Verify type separation on the test copy and run the module check and XML round-trip on the live base.

## Lab5 payment copy types (2026-11-21)

- [x] Add the payment row type and remove the fixed type from the form, movements and stock check.
- [x] Back up lab5 and backfill six historical payment rows without reposting.
- [x] Verify mixed-type payment, shortage detection, form validation and live syntax checks.

## Lab5 Designer blank window (2026-11-21)

- [x] Reproduce on independent copies and verify an XML dump.
- [x] Back up the shared layout and verify the live lab5 window after reset.

## Lab5 production stock expense (2026-11-21)

- [x] Add expense postings from payments with a stock check and lot allocation.
- [x] Reproduce and verify the excess-payment scenario and both policy strategies on a copy.
- [x] Back up and update lab5, run the native module check and inspect the live XML export.

## Lab5 payment listing formatting (2026-11-21)

- [x] Match the methodichka comments and query indentation, confirm formatting-only differences, and rerun posting and module checks.

## Lab5 payment comment removal (2026-11-21)

- [x] Remove comments from the payment object module and both query listings, update the project rules, and verify posting and syntax.

## Lab5 expense without FIFO or LIFO (2026-11-21)

- [x] Remove strategy selection and chronological ordering, restore the batch query separator, and verify expense and shortage behavior on a copy.

## Lab5 single payment query (2026-11-21)

- [x] Supply managed locks from payment rows directly, retain the single batch query, and verify posting and syntax.

## Lab6 variant 16 (2026-12-03)

- [x] Implement the managed lock and the average, FIFO and LIFO write-off in `Оплата` (PDF pp. 7, 9, 10, figures 2.1-2.3); add enum value `СтратегияУчета.ПоСредней`.
- [x] Verify on a scratch copy: 28 posting scenarios, figure 2.4 amounts matched, module check clean, `lab6/lab6-variant16.dt` restores.
- [x] Lab6 report delivered 2026-12-04 to `D:/Homework/3 курс/1/1с/6/` (DOCX, 15 pages, 10 screenshots, full `Оплата` module) with a matching `.dt`. The `.dt` holds three demo documents that the live `lab6` base does not. Sources: `lab6/report-work/`.

## Peer review of `test` vs lab4 (2026-12-04)

- [x] Compared a classmate's variant 15 lab4 (loaded into `test`) with `lab4` on scratch copies: dumps, module and config checks, live query run. Real bases not changed; `test/src` still holds the 2026-12-02 dump.
- [ ] lab4 defects found, fix only on request: `Производство` posts an empty `ТипКопий`; role `Студент` has no configuration rights; `УстановкаЦен` form points to a missing `ПриСозданииНаСервере`; `РодительПриИзменении` hides `Группа`. `lab3/src` has the same `Производство` line.
- [x] 2026-12-04: also compared the classmate's lab5 (loaded into `test`) with `lab5` on scratch copies: dump, checks, register lists, shortage refusal in the live client. Real bases not changed.
- [ ] lab5 notes, fix only on request: payment 3 has no `Контрагент` and no write-off; `Оплата` goes beyond the lab5 methodichka (lock, lot write-off); the 2026-11-11 report predates later code changes.

## Lab5 and lab6 single-level write-off loop (2026-12-05)

- [x] Rewrite the lot write-off in `Оплата` after lab6 figure 2.3: totals `ПО Копия`, one `ВыборкаИтоги` loop. Lab6 keeps the user's lock position (average branch only). Module checks clean on both live bases; posting scenarios run on scratch copies. Backups: `labN/evidence/before-single-loop-2026-12-05.1CD`.
- [x] `.dt` exports refreshed later the same day (see below); reports tracked separately.
- [ ] Lab5 methodichka (figures 2.5-2.6) only checks the balance; the lot write-off in lab5 goes beyond it. Cut it only if the user says so.

## Lab5 and lab6 payment as settlement document (2026-12-05)

- [x] Widen the dimension type and write `Ссылка` in expense rows; module checks clean on both live bases.
- [x] Reverted to the lot document at the user's request; lot order verified on scratch copies.

## Lab5 and lab6 dt refresh (2026-12-05)

- [x] Exported `labN-variant16.dt` from the live bases and copied them to the homework folders; restore, module check and module comparison passed. Previous files: `labN/evidence/old-*-2026-12-05.dt`.
- [ ] Reports of lab5 and lab6 are outdated (code listings, code screenshots, lab5 text). The user declined the update for now. The lab6 dt no longer comes from the demo copy used for the report screenshots.
