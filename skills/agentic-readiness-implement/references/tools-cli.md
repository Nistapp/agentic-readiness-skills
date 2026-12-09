# Tools CLI Reference

The sections of the framework's Tools CLI reference that cover the tools this skill carries.

## Every tool

Every tool follows the tool contract (framework: `audit/tools/README.md`). It prints one JSON envelope on
stdout, uses the exit codes below and answers `--describe`. Its output is bounded, it uses no network, and it checks
for Python 3.11 first. It writes nothing inside the target, with no exception. The explanation is in Tool Contract (framework: `docs/explanation/contributor-deep-dive/01-tool-contract.md`).

| Exit code | Meaning |
|---|---|
| `0` | OK |
| `1` | Usage or input error, including a Python older than 3.11 |
| `2` | The input was read and failed validation |
| `3` | Internal error |

Run a tool as `python3 scripts/tools/<tool>.py`: the path depends on where you run it, the tool does not. Below Python 3.11 a tool prints how to run itself with `uv run --python 3.12`.

---

## engine.py

Runs the deterministic engine (framework: `audit/engine/README.md`) from any directory, writes its JSON report under a name that carries the repository's name, and never replaces a file. The decision to import the engine is ADR 0001 (framework: `audit/docs/architecture/adrs/0001-tools-import-engine.md`); the source is [`engine.py`](../scripts/tools/engine.py).

**Synopsis**

```text
python3 scripts/tools/engine.py <target> [--out-dir DIR] [--repo-label LABEL] [--phase N]
                                           [--exclude GLOB]... [--max-files N]
                                           [--run-gates --allow-probe VERB... [--timeout SECONDS]]
                                           [--emit-baseline] [--no-user-config]
python3 scripts/tools/engine.py --list-checks
python3 scripts/tools/engine.py --describe
```

**Inputs**

| Argument | Meaning |
|---|---|
| `<target>` | The repository to scan. It must exist and be a directory. The engine only reads it. |
| `--out-dir DIR` | Where the report goes. It is created if it does not exist, and it must be outside the target. Default: the current directory, which is refused when it is inside the target. |
| `--repo-label LABEL` | The label in the file name: up to 32 of `a` to `z`, `0` to `9`, dot, underscore and hyphen, starting with a letter or digit. Default: derived from the target's directory name, as in [Output files](schema/SCHEMA.md#output-files). The audit recipe passes the label `report.py init` chose, so the engine report and the draft share one label. |
| `--phase N` | The phase recorded in the report's provenance. The engine implements phase 1 only, so a higher value changes nothing else; the engine's default is 1. |
| `--exclude GLOB` | An extra path pattern to leave out of the audit, matched against the whole path from the target's root, so `vendor-samples/*` covers every file under that directory. It applies to the checks that read git's tracked files as well as to the walk. May be repeated. |
| `--max-files N` | A hard cap on the files the engine inspects. |
| `--run-gates`, `--allow-probe VERB`, `--timeout SECONDS` | Let the engine run the target's own commands. Nothing runs unless `--run-gates` is given and every verb is named in an `--allow-probe`. `--timeout` is the limit per command. |
| `--emit-baseline` | Forwarded to the engine's own `--emit-baseline` (why: the [`CON-04` Pitfalls](checks/08-constraints.md#con-04--draft-allowdeny-emitted)): also writes `do-not-do.draft.md` beside the report, the CON-04 remediation draft. |
| `--no-user-config` | Forwarded to the engine: read no user-level configuration (`$HOME`, XDG), so the `IDX` verdicts do not depend on the machine. The report's `provenance.user_config` says what was read. |
| `--list-checks` | Print the engine's checks and exit. It takes no other argument. |

The engine's `--force`, `--out`, `--format`, `--fail-on` and `--baseline` are not offered, and abbreviations of the options above are refused.

**Outputs**

A scan writes one file, `<label>.engine-report.<stamp>.json`, in the output directory, and, with `--emit-baseline`, `do-not-do.draft.md` beside it. Both are the engine's own output, untouched. The envelope's `data` is:

| Key | Meaning |
|---|---|
| `report` | The path of the file written. |
| `label`, `stamp` | The two parts of the name. The stamp is the UTC launch time as `YYYYMMDDTHHMMSSZ`. |
| `target` | The target's resolved path. |
| `baseline_draft` | The draft's path, when `--emit-baseline` was given; `null` otherwise. |
| `engine` | `version` and `ruleset_revision` of the engine that ran. |

`--list-checks` writes nothing. Its `data` holds `engine` (name, version, ruleset revision and hash), `checks` (the engine's list, one entry per check) and `omitted`, the number of checks left out to stay within the output budget, which is `0` today.

**Exit codes**

| Code | When |
|---|---|
| `0` | The report was written, or the checks were listed. |
| `1` | A bad argument, a missing target, an output directory inside the target, a bad label, or a refusal by the engine, whose reason is in `data.error`. |
| `3` | The engine exited with any other code, raised, or reported success without writing the report or (with `--emit-baseline`) the draft. |

**Errors**

| Message | Fix |
|---|---|
| `refusing to write inside the target` | Pass `--out-dir` with a directory outside the repository, or run from outside it. |
| `the engine refused the run: --run-gates requires at least one --allow-probe VERB` | Name each verb the engine may run with `--allow-probe`. |
| `the engine refused the run: ... exists; nothing was replaced, run the tool again` | Another run took the report's name in the same second, or `do-not-do.draft.md` already exists in `--out-dir` from an earlier `--emit-baseline` run. Run the tool again, or point `--out-dir` elsewhere. |
| `repo_label ... is not allowed` | Use a label that matches the pattern above. |
| `--list-checks takes no other argument` | Run `--list-checks` on its own. |

---

## validate_report.py

Checks an audit report against [its schema](../scripts/schema/audit-report.schema.json) and against the rules a schema cannot express, which are numbered in [`SCHEMA.md`](schema/SCHEMA.md#rules-beyond-the-schema). It reads the report and writes nothing. The source is [`validate_report.py`](../scripts/tools/validate_report.py), and the schema checker it uses is [`_jsonschema_subset.py`](../scripts/tools/_jsonschema_subset.py).

**Synopsis**

```text
python3 scripts/tools/validate_report.py <report> [--target <repo>]
python3 scripts/tools/validate_report.py --describe
```

**Inputs**

| Argument | Meaning |
|---|---|
| `<report>` | The report to check: a JSON file of at most 32 MiB. |
| `--target <repo>` | The audited repository. With it the tool also looks for each cited `file` path and warns about the ones that are missing (rule 12). It asks git whether the commit in `provenance.target.git_sha` holds the path, or looks in the working tree when no commit is recorded. For each `lines` range the agent cited, it also warns when the range runs past the end of the file, or when the `quote` is not in those lines. It never writes to the target. |

**Outputs**

A valid report gives `data` with `valid` (`true`), `report` (the path as given), `schema_version`, `status`, the number of `checks` and `findings`, and `target_checked`. Warnings are in the envelope's `warnings`, bounded like every list; when some were left out, `truncated` is `true` and `data.warnings_omitted` says how many. Warnings come only once a report has no errors.

An invalid report gives `data.error`, which counts the errors and names the stage, and `data.errors`, one string for each error:

```text
rule 6: /checks/6: TOOL-03 overrides the engine's PARTIAL with PASS and gives no override_reason
schema: /checks/1/verdict: expected one of ["PASS", "PARTIAL", "FAIL", "UNKNOWN", "NOT_APPLICABLE"]
```

The tool checks in three stages. The first reads `schema_version`. A report with another version than the schema's gets one plain error that names both versions and what to do: run a new audit (an older report), or update the framework (a newer one). Then it applies the schema, and a report that fails it is returned with its schema errors alone, up to 500. The second applies the rules, only to a report that passed the first, because the rules read fields the schema guarantees. Errors come in rule order, then in the order of the document. An error names the place with a JSON Pointer and never repeats the value it found, so a credential in a quote does not travel into the list.

**Exit codes**

| Code | When |
|---|---|
| `0` | The report is valid. |
| `1` | A bad argument, a report that is missing, not a file or over the size limit, or a target that does not exist. |
| `2` | The report was read and is not valid: it fails the schema or a rule, or the file is not JSON, repeats a key, holds `NaN` or `Infinity`, is not UTF-8, or is nested too deeply. |
| `3` | Internal error. |

**Errors**

| Message | Fix |
|---|---|
| `rule 1: ...` to `rule 12: ...` | The rule is in [Rules beyond the schema](schema/SCHEMA.md#rules-beyond-the-schema). The message says which item to change. |
| `rule 10: /summary/...: the report says X and its checks and findings give Y` | The summary is stale. It is never edited by hand: the report builder, `report.py`, recomputes it on every change, so the report was changed outside the builder. Y is the correct number. |
| `rule 11: ... it looks like a credential` | Shorten the quote or the output tail, or leave it out. The patterns are the engine's, so a line such as `token: abc` is flagged even when it is not a secret. |
| `the report has schema 'X' (made by framework vY); these tools read schema 'Z'. ...` | The report and these tools come from releases with different report schemas. The message says what to do; there is no conversion. |
| `schema: /path: ...` | The pointer names the field. The schema is [`audit-report.schema.json`](../scripts/schema/audit-report.schema.json). |
| `the file is not a report: ...` | The file is not one JSON document that this tool accepts. |

---

## progress.py

`progress.py` and `check_drift.py` import their sibling modules (`_common`, `validate_report`, `_jsonschema_subset`),
so run them as `python3 scripts/tools/<tool>.py`, **without** `python3 -I` (isolated mode drops the script's
folder from the import path and the import of `_common` fails).

Creates the implement recipe's state for a target from a final audit report. It records the SHA-256 of the report
file in `source_reports[].sha256`. It summarises the state, renders its Markdown view, and applies the validated
changes to it: status transitions, skip and defer, preferences and theme progress. It also records the baseline
items. It writes only in the **workspace**: the folder of the report given to `init`, which must be outside the
target. It writes nothing inside
the target (ADR 0004 (framework: `implement/docs/architecture/adrs/0004-implement-state-lives-in-the-audit-workspace.md`)).
`adopt` moves a state that an earlier release kept in the target into a workspace. The source is
[`progress.py`](../scripts/tools/progress.py); the format is
[`readiness-state.schema.json`](../scripts/schema/readiness-state.schema.json), described in [Readiness
state](../../audit/schema/SCHEMA.md#readiness-state); the rules are the [state contract](state.md).

**Synopsis**

```text
python3 scripts/tools/progress.py init --report REPORT --target REPO [--default-branch BRANCH] [--phase PHASE] [--date YYYY-MM-DD] [--framework-rev SHA]
python3 scripts/tools/progress.py adopt --target REPO --workspace DIR --phase PHASE [--label LABEL] [--date YYYY-MM-DD]
python3 scripts/tools/progress.py show --workspace DIR [--label LABEL] [--json]
python3 scripts/tools/progress.py render --workspace DIR [--label LABEL]
python3 scripts/tools/progress.py set-status FINDING|baseline.KEY STATUS --workspace DIR --phase PHASE [--commit SHA] [--verification-command CMD --verification-result TEXT] [--debt what=TEXT,count=N[,baseline=FILE]] [--clear-debt] [--reason TEXT] [--note TEXT] [--by owner|agent] [--date YYYY-MM-DD] [--label LABEL] [--render]
python3 scripts/tools/progress.py skip|defer FINDING --reason TEXT --by owner --workspace DIR --phase PHASE [--render]
python3 scripts/tools/progress.py unskip|undefer FINDING --by owner --workspace DIR --phase PHASE [--reason TEXT] [--render]
python3 scripts/tools/progress.py pref set KEY VALUE --reason TEXT --by owner --workspace DIR --phase PHASE [--render]
python3 scripts/tools/progress.py pref set baseline.KEY apply|skip --reason TEXT --by owner --workspace DIR --phase PHASE [--render]
python3 scripts/tools/progress.py pref unset KEY --reason TEXT --by owner --workspace DIR --phase PHASE [--render]
python3 scripts/tools/progress.py theme THEME --status branch_open|pr_open|merged [--branch B] [--pr N] [--merged-sha SHA] --workspace DIR --phase PHASE [--render]
python3 scripts/tools/progress.py accept-lost THEME --reason TEXT --by owner --workspace DIR --phase PHASE [--render]
python3 scripts/tools/progress.py record-refs --target REPO --workspace DIR --phase PHASE [--label LABEL] [--render]
python3 scripts/tools/progress.py verify-refs --target REPO --workspace DIR [--label LABEL]
python3 scripts/tools/progress.py accept-ref REF --target REPO --reason TEXT --by owner --workspace DIR --phase PHASE [--render]
python3 scripts/tools/progress.py --describe
```

**Inputs**

| Argument | Meaning |
|---|---|
| `--report` | `init`: the final audit report (JSON). Its folder becomes the workspace, so it must be outside the target, and `validate_report.py` must accept it. |
| `--target` | `init`: the audited repository. `adopt`: the checkout whose `docs/agentic-readiness/` holds a state an earlier release wrote; read only. `record-refs`, `verify-refs` and `accept-ref`: the repository whose refs are read, with read-only git. No other command takes it. |
| `--workspace` | Every command but `init`: the folder that holds the state, `<label>-agentic-readiness-state.json`, and its view `<label>-agentic-readiness-STATE.md`. It must be outside the target. `adopt` creates it when it is missing. |
| `--default-branch` | `init`: the branch the theme PRs go into. Default: the report's `provenance.target.branch`, else `main`. |
| `--phase` | `init`: the step recorded in the first log entry. Default: `init`. `adopt` requires it. |
| `--date` | `init`, `adopt` and every write: the date recorded on the items and the log, `YYYY-MM-DD`. Default: today, UTC. |
| `--framework-rev` | `init`: the framework commit to record, cut to 12 digits. Default: the framework checkout's `HEAD`, or null outside one. |
| `--label` | Every command but `init`: which state to use when the folder holds more than one. For `adopt`, the folder is the target's `docs/agentic-readiness/`. |
| `FINDING STATUS` | `set-status`: the item and the status to move it to. The move must be in the state diagram of the [state contract](state.md#item-statuses). `skipped`, `deferred` and the moves back out of them have their own commands. `baseline.KEY` names a [baseline item](state.md#baseline-items) in place of a finding. Its `done` needs the result of its own verification command; `--verification-result` alone records that command. The owner skips it or brings it back with its preference, never with `skip` or `unskip`. |
| `--commit` | `set-status`: a commit SHA to add to the item (repeatable), 7 to 40 digits, stored cut to 12. |
| `--verification-command`, `--verification-result` | `set-status`: the verification and what it gave; given together. `done` needs one. |
| `--debt`, `--clear-debt` | `set-status`: record debt (repeatable; same `what` replaces) or drop it. `partial` needs debt; `done` needs none. |
| `--reason` | The reason. Required by `failed`, `blocked`, `skip`, `defer`, `pref`, `accept-lost` and `accept-ref`. |
| `KEY VALUE` | `pref set`: a lower-case key (letters, digits, dot, underscore, hyphen; at most 64) and its value. The value `none` records that the owner was asked and has no preference. `baseline.KEY` answers a practice of the baseline list (`implement/baseline.json`, ADR 0009 (framework: `implement/docs/architecture/adrs/0009-baseline-practices.md`)) with `apply` or `skip`; the tool refuses a key that is not on the list. `apply` queues a baseline item and `skip` records it as skipped, with the reason. `pref unset` drops an item that is `queued` or `skipped`; once its work has started, the answer stays. `baseline.form` and `baseline.exception.<what>` stay ordinary preferences. |
| `--note` | `set-status`: text appended to the item's notes. When the item already has the given status, this is the only effect (the note and any `--commit` are added and the log says "note added"); without `--note` that case is refused. |
| `--by` | Who decided, `owner` or `agent` (default `agent`). `skip`, `unskip`, `defer`, `undefer`, `pref`, `accept-lost` and `accept-ref` refuse anything but `owner`: the agent relays the owner's answer; the tool cannot see who is typing. |
| `--phase` | Every write: the step recorded in the log entry and on the item or preference. |
| `--render` | Every write: also replace the Markdown view. Without it the tool warns that the view is out of date. |
| `--status`, `--branch`, `--pr`, `--merged-sha` | `theme`: the theme's new status (it only moves forward) and the data that status needs: a branch, then a PR, then the merge SHA (stored cut to 12 digits). |
| `THEME` | `accept-lost`: the theme whose latest `lost` verdict the owner accepts, `T1` to `T8`. |
| `REF` | `accept-ref`: the full ref name `verify-refs` printed, for example `refs/heads/main`. |
| `--json` | `show`: print the state itself instead of the summary. Long lists are cut to fit the output and `truncated` is set; the log keeps its newest entries. |

**Outputs**

`init` writes the JSON and the Markdown beside the report. Its `data` holds their paths, the label, the item count,
the count per status and the `not_queued` count, with `versions` as [`check_drift.py`](#check_driftpy) gives it.
`show` puts the summary in `data`:

- the counts per status and per theme (`items`, and `open`: neither `done` nor `skipped`);
- the skipped finding ids, and the number of preferences, debt entries and log entries;
- `baseline`: the number of baseline items, their count per status, the skipped ones, and `unanswered`, the keys
  `baseline.<key>` of the practices on the list that the owner has not answered yet;
- `versions`: the framework that created the state (`created`), the one that last wrote it (`last`) and these
  tools (`tools`);
- `next`: where a session goes on, worked out from the state alone. `stage` and `step` name a step of
  [`implement/SKILL.md`](../SKILL.md), and `text` says it in one sentence. `theme` is the theme the
  step works on, or `null`. `check_first` lists the themes shown as `branch_open` or `pr_open`; Stage 2, step 1
  checks each for a merge. The first rule that holds decides:

  | The state | `stage`, `step` |
  |---|---|
  | An item is `in_progress` (the lowest finding id is named, then a baseline item) | 3, 4: resume it on its theme's branch |
  | No theme has started and no `ci.pr_by_agent` preference is recorded | 1, 1: triage |
  | No theme has started and a practice of the baseline list has no answer | 1, 1: triage the baseline block |
  | A `branch_open` theme has `queued` items of its own | 3, 4: go on with them |
  | A theme is `branch_open` or `pr_open` | 2, 1: check whether it merged; `theme` is the theme after that |
  | The rule below picks a theme | 2, 2: plan it |
  | Anything else | 5, 1: close out, naming any `queued` item no theme works |

  The next theme is the first `not_started` theme, from T1 to T8, with `queued` items for its own playbooks.
  The themes before it in the recipe's Themes diagram, directly or through another, must each be `merged`. A
  `not_started` one with no item `queued` or `in_progress` counts too. A theme shown as `branch_open` or
  `pr_open` holds back the themes after it. Some items are worked by a playbook of another theme. Today T1 works
  "`EXEC-03` Non-interactive setup path" and "`TST-01` Test verb exists, suite non-empty". T7 works "`EXEC-06`
  Documented commands resolve". Such an item counts for neither test, and is resumed in that playbook's theme. The
  list comes from the catalogue's `playbooks` and `THEMES` in `progress.py`. A playbook belongs to the theme that
  owns most of its checks. A baseline item counts in the theme of its playbook, like an item of that theme.

`adopt` writes both state files into the workspace, and copies each source report and the `.md` beside it there.
It rewrites each `source_reports[].path` to the file name and appends the log entry `State adopted from <path>.`
Its `data` holds `state`, `markdown`, `label`, `adopted_from`, `copied` and `may_remove`. `may_remove` lists the
in-repo files the owner may now remove: the state folder, the report folder and an `AGENTS.md` that names the
state folder. `adopt` writes and deletes nothing in the target.

`show --json` puts the state under `data.state`, with the same `versions` and `next`. `render` writes the Markdown
and puts its path and size in `data`. Every other command checks the changed state whole and appends one log entry. It appends
two when the framework changed since the last write (see `last_framework`). Then it replaces the JSON and puts the
path and the count per status in `data`. A refused command changes nothing, and a refused move says which states
the item may go to. The Markdown view keeps prose lines under 110 columns, so it passes MD013: the item details, and
the full text of a cut preference cell. A preference's value or reason longer than 100 characters is cut in its
table row, and given in full in a list below the table. Each write is atomic. A temporary file that a killed write
left behind is removed, with a warning.

**A lost pass stops the theme**
(ADR 0005 (framework: `implement/docs/architecture/adrs/0005-a-lost-pass-stops-the-theme.md`)).
`check_regressions.py --workspace DIR --theme THEME` writes the theme's verdict,
`<label>-regressions-<theme>.json`, beside the state. While that verdict reads `lost`, two commands are refused
(exit 1): `set-status FINDING done` for an item of that theme, and `theme THEME --status merged`. The owner's
acceptance lifts the refusal: `accept-lost THEME --reason TEXT --by owner` appends the log entry
`theme Tn lost verdict <sha> accepted by owner (<checks>): <reason>`. `<sha>` is the first 12 digits of the
verdict file's SHA-256, so a new `lost` verdict needs a new acceptance. A `clean` verdict passes. So does a theme
with no verdict file: a run that took no base report, or older tools, wrote none. `progress.py` reads the verdict
and never writes it.

**The target's history is guarded**
(ADR 0007 (framework: `implement/docs/architecture/adrs/0007-recorded-ref-tips-guard-the-target-history.md`)).
`init` and `adopt` record the target's ref tips in `<label>-ref-tips.json` beside the state, and give its path in
`data.ref_tips`. They read `git for-each-ref` over `refs/heads`, `refs/tags` and `refs/remotes/origin`, leave out a
symbolic ref such as `origin/HEAD`, and keep 12 digits of each tip. A target that is not the top folder of a git
work tree gets no record: `data.ref_tips` is null and a warning says so. `record-refs` records the tips for a state
that has none, and logs `ref tips recorded for N refs of the target`. No command replaces a record.

`verify-refs` runs at each theme close and writes nothing. It exits 2 when a recorded ref lost history, with one
line per ref in `data.errors` and on stderr:

- `<ref> is gone; it pointed at <tip>`: a deleted branch or tag, or a pruned `origin/*` branch;
- `<ref> no longer contains its recorded tip <tip>; it is now <tip>: ...`: a rebase, an amend, a reset or a forced
  push of a branch (`git merge-base --is-ancestor` fails);
- `<ref> pointed at <tip> and now points at <tip>`: a tag that moved, even forward.

A branch that moved forward passes, and so does a ref the run created, since it was never recorded. Exit 0 gives
`data.status` `clean`, `data.checked` (the recorded refs) and `data.new` (the refs not recorded). With no record,
`verify-refs` exits 1: the history check did not run.

`accept-ref REF --reason TEXT --by owner` takes the ref's current tip as its recorded tip, or drops a ref that is
gone. It appends the log entry `ref <ref> <gone|rewritten|moved> accepted by owner (recorded <tip>, now <tip>):
<reason>`. A later rewrite of the same ref is reported again. It refuses a ref that is not recorded, and one that
still holds its recorded tip.

The check sees refs only. It does not see an `rm -rf` of untracked data, a `git stash drop`, a `docker` stack wipe,
or a remote that was not fetched. It cannot tell a command the person asked for from one they did not; the owner
says so with `accept-ref`.

**Exit codes**

| Code | When |
|---|---|
| `0` | Done. |
| `1` | A bad argument, a missing report or target, a workspace inside the target, a missing workspace, an existing state or ref record for `init` or `adopt`, no state for `show` or `render`, a state file that is a symlink, or, for `adopt`, a listed report missing from the target. For `verify-refs`, `record-refs` and `accept-ref`: no ref record (the history check did not run), an existing one for `record-refs`, or a target that is not the top folder of a git work tree. |
| `2` | The report is invalid, not final, from a newer framework release, or has a finding on a check with no theme; or the state fails the schema or its rules; or, for `adopt`, a report no longer matches its recorded SHA-256; or a theme's verdict file is not one `check_regressions.py` wrote; or the ref record is not one `progress.py` wrote; or, for `verify-refs`, a recorded ref lost history. `data.errors` lists what to fix. |
| `3` | Internal error, including a write the system refused. The old file is left whole. |

**Errors**

| Message | Fix |
|---|---|
| `the report is a draft, not final` | Finalise it with `report.py finalise` and pass the final report. |
| `the report was made by framework vX; these tools are vY. Update the framework ...` | The report is newer than these tools. Install release vX or later of both skills, or run a new audit with vY. |
| `the report's folder is inside the target, and the state is written beside the report: ...` | Keep the report in the audit's output folder, outside the target, and pass that path to `--report`. |
| `a state already exists: ...; init never replaces one` | Use `show`, `render` and the transition commands. |
| `the workspace is inside the target: ...` | `adopt`: pick a folder outside the repository, for example the audit run's output folder. |
| `the workspace already holds a state for L: ...; adopt never replaces one` | Resume from that workspace with `show --workspace`, or adopt into another folder. |
| `the report was edited after init: ... no longer matches the SHA-256 the state recorded` | Restore the report the state was made from (`git log -- <report>`), then run `adopt` again. |
| `the state lists a report that is not in the target: ...` | Adopt from a checkout of the branch that holds the report. |
| `workspace not found: ...` | Pass the folder that holds the final report and its state. |
| `F-nnn is done and done is final` | A regression is a new finding in the next audit. |
| `F-nnn is skipped and only the owner can bring it back` | Ask the owner, then `unskip --by owner`. |
| `F-nnn is queued and must be in_progress before it can be ...` | Move it to `in_progress` first. |
| `F-nnn: ... has its own command` | Use `skip`, `defer`, `unskip` or `undefer` with `--by owner`. |
| `... is an owner decision` | Ask the owner and pass `--by owner`. |
| `F-nnn cannot be done without a verification` / `... still has N debt entries` / `... cannot be partial without debt` | Give the verification, use `partial`, or record the debt. |
| `theme Tn is ... and a theme only moves forward` | Themes go `not_started`, `branch_open`, `pr_open`, `merged`. |
| `... is refused: theme Tn lost a pass (...) and the owner has not decided` | Ask the owner: fix it and compare again, accept it with `accept-lost Tn --reason TEXT --by owner`, or stop the theme. |
| `theme Tn has no verdict to accept` / `... there is no lost pass to accept` | Nothing waits for the owner; go on. |
| `<label>-regressions-Tn.json is not a check_regressions.py verdict for theme Tn` | The file was edited by hand. Run `check_regressions.py` again with `--workspace` and `--theme`. |
| `N recorded refs lost history since <date>: ...` | Stop and ask the owner: restore the ref, accept it with `accept-ref REF --reason TEXT --by owner`, or stop the theme. |
| `no ref tips are recorded for L in ..., so the history check did not run` | Say so. Record them now with `record-refs`; refs are checked from then on. |
| `a ref record already exists: ...; it is never replaced` | Use `verify-refs`. To start a new run, move it aside with the old state files. |
| `REF is not a recorded ref; ...` / `REF still holds its recorded tip ...` | Nothing waits for the owner; go on. |
| `the target is not the top folder of a git work tree: ...` | Pass the repository's root folder to `--target`. |
| `the report has findings on checks with no theme: ...` | Add the checks to `THEMES` in `progress.py`. |
| `baseline.KEY is not on the baseline list` / `baseline.KEY takes apply or skip, not ...` | Answer a practice the list holds; the hint names each key. |
| `no baseline item for baseline.KEY` | The owner answers the practice first: `pref set baseline.KEY apply --by owner`. |
| `baseline.KEY is verified by its own command, not ...` | Run the item's own command and give its result with `--verification-result`. |
| `baseline.KEY is ...: its work has started, so the owner's answer stays` | Finish the item, or end it `failed` or `blocked` with a reason. |
| `... takes a finding; the owner answers the baseline item ... with its preference` | Use `pref set baseline.KEY skip` or `apply` with `--by owner`. |
| `no state in ...` | Run `init` first. |
| `N states in ...; pick one with --label` | Pass `--label`. |
| `the state is not valid: N errors` | Fix each entry in `data.errors`; `schema:` errors come from the schema, `rule:` errors from the rules of the [state contract](state.md). |
| `refusing a state file that is a symlink` | Replace the link with the real file. |

## check_drift.py

Tells which audit findings the target has moved under since the audit. It reads the report's
`provenance.target.git_sha`, compares it with `HEAD` of the target using read-only git, and lists the paths that
changed and the findings whose cited `file` evidence or `remediation.touches` intersect them. A changed path
matches a cited path when they are equal or the changed path is below a cited directory. It judges nothing: a
listed finding is one to re-check before acting on the report's text. It writes nothing. The source is
[`check_drift.py`](../scripts/tools/check_drift.py).

**Synopsis**

```text
python3 scripts/tools/check_drift.py REPORT REPO [--json]
python3 scripts/tools/check_drift.py --describe
```

`--json` is accepted for symmetry; the output is always the JSON envelope.

**Output**

`data.status` is one of:

| Status | Meaning |
|---|---|
| `current` | `HEAD` is the audited commit. |
| `drifted` | `HEAD` differs. `changed_count`, `changed_paths` and `findings` (each with `id`, `check`, `changed_paths`) are set, and `drifted` is `true`. |
| `sha_missing` | The audited commit is not in the target's history (rewritten or not fetched). Nothing is compared; a warning says to re-check every finding. |
| `no_sha` | The report recorded no `git_sha`. A warning says to re-check every finding. |

`audited_sha` and `head_sha` are always present. `audited_sha` is the id as the report records it, usually 12
digits; `head_sha` is the full id. The status compares the full id the short one resolves to. Two more fields never
change the status or the exit code:

- `dirty` is `true` when the target's working tree has uncommitted or untracked changes (`git status --porcelain` is
  not empty), `false` when it is clean, `null` when git could not say. A warning and a line in the text output say so
  when it is `true`, so the recipe does not ask the agent to run `git status` by hand.
- `report_changed` compares the report file's SHA-256 with `source_reports[].sha256` in the state beside the
  report, in the workspace (`progress.py init` records it). `true` means the report was edited since the state was
  created: a warning says not to trust its text until the owner confirms the change. `false` means it matches.
  `null` means there is nothing to compare: the report's folder holds no state, or the state does not list this
  report.

- `versions` compares the framework release and commit that made the report with these tools'. It holds
  `report` and `tools`, each with `release` and `revision` (12 digits, or `null` outside a checkout), and
  `relation`: `same`, `older` or `newer`. `older` gives a warning that verdicts can differ between releases, and a
  note in the text output. With the same release at two known commits, a warning names both. A `newer` report stops
  the tool with exit 2: these tools may not know its checks.

When the audited commit is not an ancestor of `HEAD`, the diff is
between the two trees and a warning says so. Long lists are bounded: `changed_paths_omitted` and
`findings_omitted` count what was left out, and `truncated` is `true`.

**Exit codes**

| Code | When |
|---|---|
| `0` | Done, whatever the status. Read `data.status`. |
| `1` | A bad argument, a missing report or target, or a target that is not a git repository. |
| `2` | The report is not valid, or it comes from a newer framework release than these tools; `data.error` says what to do. |
| `3` | Internal error. |

## compare_reports.py

Compares two audit reports of one repository, normally the report the implementation started from and the
re-audit after it. It writes nothing. Both reports must validate (exit 2 otherwise). The source is
[`compare_reports.py`](../scripts/tools/compare_reports.py).

**Synopsis**

```text
python3 scripts/tools/compare_reports.py BEFORE AFTER [--state STATE] [--json]
python3 scripts/tools/compare_reports.py --describe
```

**How it compares**

- A check is matched by id. `improved` and `regressed` follow FAIL < PARTIAL < PASS. A move to or from `UNKNOWN`
  or `NOT_APPLICABLE` is `changed`, because no order exists. A check in one report only is `added` or `removed`.
- A finding is matched by its `key`. A key only in `BEFORE` is `closed`, only in `AFTER` is `new`, in both is
  `moved` when the severity differs and `unchanged` otherwise. Findings with disposition `rejected` were never
  confirmed gaps and are left out on both sides; their number is `summary.rejected_ignored`.
- With `--state`, every move gets a `label`. The state's items name findings of the `BEFORE` report; an item whose
  check disagrees with that report is ignored with a warning. A closed finding, or an improved check, is
  `explained:done` or `explained:partial` when an item reached that status. Everything else is `unexplained`
  (a closed finding adds the item's status, for example `unexplained:in_progress`, or none when no item exists).
  A regression and a new finding are always `unexplained`. Without `--state` the label is `-`.
- A real run to read: the worked example (framework: `audit/schema/examples/server-worked-example/README.md`) holds a
  comparison this tool wrote for the Server (draft, annotated by hand).
- It does not know which audit-engine defects distorted a verdict. The caller annotates a result that an open
  `audit-engine` issue explains.

**Output**

By default `data` holds `summary` and `markdown`. The Markdown is the deterministic report: summary lines, checks
that moved, findings that moved, and findings still open. With `--json` it holds `summary`, `checks` and `findings`
as rows instead. `summary` has the two reports' file names, commits and scores, the counts per move, `rejected_ignored`,
and `unexplained`. `before` and `after` also hold each report's `framework` (`release`, `revision`) and
`catalogue_version`. A warning is raised when the reports name different repositories. `version_warnings` holds one
when they come from different releases, from the same release at two commits, or from different catalogues: a
verdict can move for that reason alone. Each is also a warning and a line in the Markdown. Long lists are bounded:
`truncated` is `true`, and the Markdown (or `data.omitted`) says how many rows were left out.

**Exit codes**

| Code | When |
|---|---|
| `0` | Done. A comparison with moves is not an error. |
| `1` | A bad argument, or a missing report or state file. |
| `2` | A report or the state is not valid; `data.errors` lists what to fix. |
| `3` | Internal error. |

## check_regressions.py

Compares two engine reports of one theme worktree. The base report is taken before the theme's first change, the
close report at theme close. It names each check that was `PASS` at the base and is not at close, so the
implement recipe can stop the theme and ask the owner. It writes nothing, unless `--workspace` is given (see
[The verdict file](#the-verdict-file)). Both files are the engine's own JSON reports from `engine.py`, not audit
reports. The source is
[`check_regressions.py`](../scripts/tools/check_regressions.py).

### Synopsis

```text
python3 scripts/tools/check_regressions.py BASE CLOSE [--changed-from WORKTREE [--base SHA] [--base-target DIR]] [--workspace DIR --theme THEME [--label LABEL]]
python3 scripts/tools/check_regressions.py --describe
```

### How it compares

Checks are matched by id. A check in the report's `not_applicable` list has the verdict `NOT_APPLICABLE`. Each check
gets one class:

| Class | When | Effect |
|---|---|---|
| `lost_pass` | `PASS` at the base, anything else at close, or missing at close | Stops the theme |
| `regressed` | `PARTIAL` at the base, `FAIL` at close | Stops the theme |
| `improved` | A move up along FAIL < PARTIAL < PASS | Reported |
| `changed` | Any other verdict move, for example `UNKNOWN` to `FAIL` | Reported |
| `added`, `removed` | The check is missing at the base, or missing at close and was not `PASS` | Reported |
| `evidence` | The same verdict, but the evidence differs | Reported |
| `unchanged` | The same verdict and the same evidence | Counted only |

The evidence of a check is its `summary`, its `data` payload and its findings. A changed part is named `summary`,
`data.<key>` (`data` when the payload is not an object), or `finding <id> added`, `removed` or `changed`. The
comparison is the one `dev/docindex/evidence.py` makes; a parity test in `dev/tests/` holds the two in step.

### Read attribution

`--changed-from` names the theme worktree, which must be the reports' target. The tool lists the paths changed
since `--base` with read-only git. The default base is the base report's `git_sha`. The list holds the tracked
changes up to the working tree, and the untracked files that git does not ignore. Each listed row then gets
`reads_hit`: the places of the check's read declaration that a changed path meets. The declarations come from the
engine's `audit.rules.reads`, which the tool loads through `engine.py`. A place read by an upstream step carries
`via`. A row with no hit has `unattributed: true`. That is reported, never a stop: it may show a gap in the
declarations. `declared` is `false` for a check with no declaration. `named_by_text` is `true` when the check also
reads paths that the target's own text names.

`--base-target DIR` (with `--changed-from`) accepts a base report taken on another checkout of the theme's base
commit. The implement recipe makes one, a temporary detached worktree, when a resumed theme has no base report
([Resume without a base report](theme-checks.md#resume-without-a-base-report)). The base report's
target must then be `DIR`, and the folder may be gone. The base report must record its commit, and the changed
paths are listed from it; a `--base` that names another commit is a usage error.

A place matches a changed path as the consistency map's schema states its scope:

| Scope | Matches |
|---|---|
| `root` | The exact path from the root; a wildcard stays inside one folder |
| `any-depth` | The base name, in any folder |
| `repository-level` | The base name at the root, or directly in `.github/`, `.gitlab/` or `docs/` |
| `glob` | A glob from the root: `*`, `?` and `[...]` stay inside one folder; `**` matches any number of folders, none included |

So `docs/**/*.md` matches `docs/a.md`. A place with case `fold` is matched in lower case.

### The verdict file

`--workspace DIR --theme THEME` (always together) also writes the verdict to `<label>-regressions-<theme>.json` in
`DIR`. `DIR` is the implement workspace: the folder that holds the state `progress.py` keeps
(ADR 0004 (framework: `implement/docs/architecture/adrs/0004-implement-state-lives-in-the-audit-workspace.md`)). It
must hold that state, and lie outside the reports' target. `--label` picks the state when `DIR` holds more than one.
The file holds `tool`, `theme`, `status`, `base`, `close`, `counts` and every row of `stops`, unbounded. It replaces
the theme's earlier verdict atomically, and `data.verdict` gives its path. A refused pair (exit 2) writes nothing
and leaves the earlier verdict. [`progress.py`](#progresspy) reads the file: it refuses `done` and `merged` for the
theme while the verdict reads `lost` and the owner has not accepted it.

### Output

`data.status` is `lost` when at least one check is `lost_pass` or `regressed`, and `clean` otherwise. `data.base`
and `data.close` hold each report's file name, commit, dirty flag, scan time and engine version. `data.counts` has
one count per class. `data.stops`, `data.moves` and `data.evidence_changes` list the rows; each row has `check`,
`class`, `base`, `close` and `evidence`. With `--changed-from`, `data.changes` holds `base_sha`, `changed_count`,
`changed_paths` and the number of `unattributed` rows. A warning is raised when the engine versions differ, when the
close report was taken on a dirty tree, and when a row is unattributed. A warning is also raised when this engine's
ruleset hash is not the reports' hash. Long lists are bounded: `data.omitted` counts what was left out, and
`truncated` is `true`.

### Exit codes

| Code | When |
|---|---|
| `0` | Done, whatever the status. Read `data.status`. |
| `1` | A bad argument or a missing file. With `--workspace`: no `--theme`, a missing workspace, a workspace with no state, or a workspace inside the target. With `--changed-from`: a worktree that is not the reports' target, a close report whose target is a label (the engine's `--target-label`) and not a path, a base commit not in its history, or git that cannot list the changes. With `--base-target`: no `--changed-from`, a base report with no commit, or a `--base` that is not that commit. |
| `2` | Refused. A file is not an engine report, or the two reports differ in ruleset hash, target, phase, user-config setting, probes or allowed probe verbs. With `--base-target`, the base report's target must be `DIR` instead. The close report may also be no newer than the base. `data.errors` has one line per reason. |
| `3` | Internal error. |

## check_gates.py

Reads the diff of a theme branch and names each weakened gate and each dependency the owner did not approve. It
checks two hard rules of the implement recipe at theme close. One is "Never weaken a gate" (boundary B-03). The
other is "Never install a dependency the owner did not approve" (boundary B-11). It reads the worktree with
read-only git and writes nothing. The source is [`check_gates.py`](../scripts/tools/check_gates.py); the
decision is ADR 0006 (framework: `implement/docs/architecture/adrs/0006-a-weakened-gate-stops-the-theme.md`).

### Synopsis

```text
python3 scripts/tools/check_gates.py WORKTREE --base SHA [--theme REF] [--state FILE]
python3 scripts/tools/check_gates.py --describe
```

`--base` is the commit the theme started from. `--theme` is its last commit, `HEAD` by default; uncommitted changes
are not read, and a dirty worktree gets a warning. `--state` is the implement state, the
`<label>-agentic-readiness-state.json` file in the workspace.

### What it reports

The tool lists the changed paths with `git diff --name-status -M <base> <theme>`, so a renamed file is one change.
It reads both sides of each changed file with `git cat-file`. A binary file, or one over 2 MiB, is not read.

| Finding | Boundary | When |
|---|---|---|
| `test-deleted` | B-03 gates | A test file is deleted, or renamed to a path that is not a test file. A test file is one the engine's `TST-03` census counts. |
| `skip-added` | B-03 gates | A test file holds more skip, ignore or expected-failure markers than at the base. The markers are the engine's `TST-03` table, loaded through `engine.py`. A JavaScript file is counted with each runner's table, and the largest count is used. |
| `suppression-added` | B-03 gates | A source file holds more inline suppressions than at the base: `# noqa`, `# type: ignore`, `# pragma: no cover`, `eslint-disable`, `@ts-ignore`, `//nolint`, `#[allow(`, `@SuppressWarnings` and the like. Markdown is not read. |
| `floor-lowered`, `floor-removed` | B-03 gates | A coverage floor (`fail_under`, `--cov-fail-under`, a Jest, Vitest, nyc or c8 threshold) is lower than at the base, or gone. Floors are pooled over the changed files, so a floor moved to another file is still compared. |
| `limit-raised` | B-03 gates | A `--max-warnings` number, or a number in a `*baseline*.json` or `*ratchet*.json` file, is higher than at the base. |
| `gate-removed` | B-03 gates | A gate command (`pytest`, `mypy`, `ruff`, `eslint`, `go test` and others) that a gate file ran at the base is in no gate file now. Or a gate target of a Makefile (`check`, `test`, `lint`...) or a gate script of a `package.json` is gone. |
| `gate-loosened` | B-03 gates | More lines of a gate file run a gate command and then `\|\| true`, `\|\| :` or `\|\| exit 0`. |
| `dependency-added` | B-11 installs | A dependency name is declared at the theme and not at the base, and `dependencies.approved` does not list it. |
| `lockfile-changed` | B-11 installs | A lockfile changed, and no approved dependency was added in its ecosystem. |

A gate file is one of these:

- a command runner (`Makefile`, `justfile`, `Taskfile.yml`, `*.mk`) or a shell script;
- a `package.json`, of which only the scripts are read;
- a hook (`.husky/`, `.githooks/`, `lefthook.yml`, `.pre-commit-config.yaml`);
- a CI file (`.github/workflows/`, `.gitlab-ci.yml` and the like).

The manifests read are `package.json`, `pyproject.toml` (PEP 621, dependency groups, Poetry, uv and PDM),
`requirements*.txt`, `Pipfile`, `go.mod`, `Cargo.toml`, `Gemfile` and `composer.json`. Names are compared in
lower case, with each run of `-`, `_` and `.` as one `-`.

### The owner's choices

Two preferences in the state record what the owner chose. Their values are lists, separated by commas or white
space; the value `none` is an empty list.

| Key | Holds | Effect |
|---|---|---|
| `dependencies.approved` | Dependency names | An added name on the list passes, and so does a lockfile change in its ecosystem. |
| `gates.accepted` | Path globs (`fnmatch`; `*` crosses `/`) | A gate finding (B-03) on a matching path moves to `data.accepted` and does not stop the theme. It never approves a dependency. |

Without `--state`, no name is approved and no finding is accepted; a warning says so.

### Output

With no finding left, `data.status` is `clean`. `data.base` and `data.theme` are the two commits, and
`data.changed_count` is the number of changed paths. `data.accepted` lists the findings the owner accepted, each
with `boundary`, `kind`, `path` and `detail`. `data.approved_added` lists the approved names the theme added.
A manifest that does not parse gets a warning, and its dependencies are not compared.

On a finding the tool exits 2, and `data.errors` has one line per finding: `<boundary> <kind>: <path>: <detail>`.

### What it does not see

A weakened assertion inside a kept test, or a test removed from a kept file. A rule turned off in a config file, and
a config format it does not parse. A gate command removed from one file but still run in another, and a step made
report-only with `continue-on-error`. A version bump of a declared dependency. A global or one-off install (`npm -g`,
`npx`, `uvx`) that leaves no trace in the branch.

### Exit codes

| Code | When |
|---|---|
| `0` | No finding, or only findings the owner accepted. |
| `1` | A bad argument: a worktree that is not a folder, a base or theme that is not a commit, git that cannot list the changes, or a missing state file. |
| `2` | One finding or more; `data.errors` has one line each. The state may also be invalid. |
| `3` | Internal error. |

## render_template.py

Fills the slots of a greenfield template with the owner's values, so an agent copies the text and never rewrites
it. The implement recipe uses it for the communication rules: the
[`adapt-agents-md`](playbooks/adapt-agents-md.md) playbook renders the file into the workspace
and copies it into the target. The [`add-repo-hygiene`](playbooks/add-repo-hygiene.md) playbook
uses it the same way for the release-process page and the pull request template. The source is
[`render_template.py`](../scripts/tools/render_template.py).

### Synopsis

```text
python3 scripts/tools/render_template.py TEMPLATE [--set NAME=VALUE ...] [--drop-section HEADING ...]
    [--drop-item TEXT ...] [--out PATH --target REPO]
python3 scripts/tools/render_template.py --describe
```

`TEMPLATE` is a template name. There are three:

| Template | File in `greenfield/templates/` |
|---|---|
| `communication-rules` | `docs/COMMUNICATION_RULES.md`, which `dev/build_templates.py` writes from `docs/COMMUNICATION_RULES.md` (framework: `docs/COMMUNICATION_RULES.md`) |
| `release-process` | `RELEASE_PROCESS.md` |
| `pull-request-template` | `github/PULL_REQUEST_TEMPLATE.md` |

In the implement skill bundle the tool reads the copy in `scripts/templates/`.

Each `--set NAME=VALUE` fills the slot `NAME`. The communication rules have seven slots the owner fills, each a
token `<NAME>`:

| Slot | What it holds |
|---|---|
| `reader_persona` | The default reader, for example "a new engineer who knows Go, but not this repository or its terms" |
| `check_command` | The command that runs the gate, for example `make check` |
| `glossary_links` | A Markdown link to the glossary, relative to the file's folder, or a plain phrase |
| `example_codes` | Two short codes a new reader would not know, each in a code span |
| `example_code_names` | The same codes with their names, each in quotes |
| `mermaid_check` | How to validate a Mermaid block |
| `scratch_folder` | The folder for temporary notes and plans |

The tool fills `<framework_version>` itself with the release of the tools, so the file's source stamp names the
framework release that wrote it. A value is written as given and never read again.

A slot of the two hygiene templates is a piece of the template's text. The value replaces that text:

| Template | Slot | The text it replaces |
|---|---|---|
| `release-process` | `github_owner` | `<org>` |
| `release-process` | `repository_name` | `<project>` |
| `release-process` | `package_name` | `<package-name>` |
| `pull-request-template` | `check_command` | `npm run check`, inside its code span |
| `pull-request-template` | `security_command` | `npm run security`, inside its code span |
| `pull-request-template` | `style_guide_path` | `docs/STYLE_GUIDE.md`, inside its code span |
| `pull-request-template` | `adr_policy_path` | `docs/ADR_POLICY.md`, inside its code span |
| `pull-request-template` | `adr_index_path` | `docs/architecture/README.md`, inside its code span |

A value for a slot inside a code span may not hold a backtick. The release-process page names other values of its
own stack, such as a workflow name; the tool does not fill them.

A hygiene template keeps only the parts that apply. Both options repeat, and the tool never rewords the text that
stays. The communication rules are rendered whole and refuse both options.

- `--drop-section HEADING` removes the section under the heading with exactly that text, with its subsections, up
  to the next heading of its level or higher. A line in a fenced code block is never a heading.
- `--drop-item TEXT` removes the one list item whose text, after its bullet and any checkbox, starts with `TEXT`,
  with its continuation lines.

A slot inside a removed part needs no value.

### Output

Without `--out`, `data.text` holds the rendered text and the tool writes nothing. With `--out PATH --target REPO`,
the tool writes the text to `PATH`, a new file, and `data.out` names it. It refuses a `PATH` inside `REPO`, also
through a symlink, and a `PATH` that exists. Render into the workspace, the folder of the audit report, then copy the
file. `data` also holds `template`, `source` (the template file read), `framework_version`, `filled` (the slots
given with `--set`), `dropped_sections` and `dropped_items`.

### Exit codes

| Code | When |
|---|---|
| `0` | Every slot is filled. |
| `1` | A bad argument: an unknown template, a `--set` that is not `NAME=VALUE`, an unknown or repeated slot, an empty value or one that holds a slot token (or a backtick, for a slot in a code span), `--set framework_version`, a `--drop-section` or `--drop-item` that matches no part or more than one, is empty or is given twice, a drop on the communication rules, `--out` without `--target`, or an `--out` path inside the target, in a missing folder or already there. |
| `2` | A slot has no value. `data.errors` names each one, and nothing is written. |
| `3` | Internal error. |
