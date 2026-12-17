# Changelog

All notable changes to MyOS Dispatch are documented here.

## v4.4.0-rc.9.4 - 2026-12-21

All Sorted customer line: v4.4.0-rc.9.3 plus the goal owner fix, below.

- Goal labels no longer name a worker that does not exist. At Goal Scale 3 and 4 the continuation owner is `active_session`, and the route line says the goal stops when the session does. Outside Codex, `persistenceOwner` is `none`, and the ultragoal skill's own file record is allowed, so a later session can carry on.

## v4.4.0-rc.9 - 2026-11-06

All Sorted customer line: v4.4.0-rc.8 plus work-order proposals, below.

- Long-running goals: Dispatch can propose an Orchestrator work order, writing a small proposal file and a short pointer. It never submits one, and it stays silent when the Orchestrator work-order tools are not installed.

## v4.4.0-rc.8 - 2026-11-05

All Sorted customer line: v4.4.0-rc.7 plus owner LLM defaults, below.

- Owners choose their orchestrating LLM and working LLM in `<install root>/config/llm-defaults.json`. The file sits outside this checkout, so changing it is never a local change to Dispatch. Missing, broken or unknown values mean no preference.
- Foreground text calls try signed-in Claude first when `orchestratingLLM` is `claude`, `MYOS_OAUTH_PROVIDER=claude` is set (process or workspace `.env`), or a call asks for it. An explicit provider, pinned provider or other preference still wins. With none of these, Codex still goes first.
- The prompt hook names the owner's defaults in one line when they are set. `workingLLM` is guidance to the agent, not hard routing.

## v4.4.0-rc.7 - 2026-11-03

All Sorted customer line: v4.4.0-rc.6 plus the routing fixes found on a customer install, below. It does not include later main-branch provider and writer routing work.

- The projects folder resolves the same way for every hook surface, so an install whose workspace links its projects folder elsewhere still routes project prompts.
- Capability index entries whose status is missing, retired, archive or archived are never routed to.
- Phrase matching respects word boundaries in any script, not only ASCII.
- "git" alone names a tool, not the Git Manager: "explain git rebase" is a question; "start a git manager task" still routes to it.
- Questions about a person ("who is X", "when did I last talk to X") are reads and prefer the contacts and CRM owners. Money and nudge verbs keep a relationship prompt off "read", and only the person's name is blanked in the write check.

## v4.4.0-rc.6 - 2026-11-01

All Sorted customer line: v4.4.0-rc.5 plus the support #17/#18 fixes below. It does not include later main-branch provider and writer routing work.

- Owner-invocation routing tests carry their own read-only Doctor manifests. The "yields to a worker capability" test no longer passes for the wrong reason in a clean home, and a new test runs the router with `MYOS_HOME_ROOT` on an install whose workspace has conflicting, mutating Doctor manifests (the customer refresh environment): the manifests beside the explicit index still win.
- A missing local model catalog ("Model catalog not found", "the model catalog does not exist", a missing `models_cache.json`) is never read as a model refusal: one call, no retry, no quarantine. A real refusal in the same output still retries the next model, including OpenAI's quoted wording (``The model `x` does not exist``) and "is not supported when using Codex". "does not support this model feature" or "the selected model's tools" is not a refusal.
- Data sources resolve through one function, `resolveDataSourcesConfig`, which also reports the chosen file and why (option, `MYOS_DATA_SOURCES_CONFIG`, home, checkout, example). New `scripts/check-data-sources-config.js` rebuilds the Claude hook and Codex hook environments from their saved registrations and fails when they read different data, or when one config resolves its sources to different places. It prints paths, origins and hashes only.

## v4.4.0-rc.5 - 2026-10-31

All Sorted customer line: v4.4.0-rc.4 plus the support report fixes below. It does not include later main-branch provider and writer routing work.

- A provider reply that the account "does not support this model", or that the model "does not exist", is classified as an unsupported model, so the next model is tried and the refused one is quarantined. A missing local model catalog stays terminal: no retry and no quarantine.
- Codex and Claude hooks read the same data sources. Without an explicit `MYOS_DATA_SOURCES_CONFIG`, the Dispatch home's `config/data-sources.json` (from `MYOS_HOME_ROOT` or the resolved home) comes before the checkout's own file. An explicit override, including `none`, still wins.
- Jev sees the install's own local recipes (`<Dispatch home>/local/recipes`, from `MYOS_HOME_ROOT`, else `~/.myos`; added last, never replacing a workspace recipe id, and only when the folder belongs to this user), which the Organizer indexes and the capability router already routes.

## v4.4.0-rc.4 - 2026-10-27

All Sorted customer line: v4.4.0-rc.3-allsorted-8.56 plus the owner-invocation umbrella fix (8.61) and the fixes below. It does not include later main-branch provider and writer routing work.

- Let interactive OAuth runs prefer signed-in Claude models before Codex when `MYOS_OAUTH_PROVIDER=claude` or per-call `providerPreference: "claude"` is set; `codex`, empty, unset, or any other value keeps the default Codex-first order, explicit provider pins still win, and unknown failures still stop rather than fall through.
- Customer refresh no longer rolls back on the owner-invocation test: recipe manifests resolve beside an explicit capability index (then the workspace), so a clean qualification home routes "run the doctor" to the Doctor's read-only recipes.
- A fast path needs a meaningful match (score 12, i.e. one 12+ character term or two terms, or any multi-word phrase; `MYOS_FASTPATH_MIN_SCORE` or the fastpaths file's `policy.min_match_score` override it). Stop-after-match is never emitted without a scope, and the hook prints the taken fast path's intent, target, cli and stop rule.
- Intent Horizon is off by default. Opt in with `MYOS_INTENT_HORIZON_ENABLED=1` or `~/.myos-dispatch/config/orchestration-features.json` `{"intentHorizon":{"enabled":true}}`.
- `npm test` runs `scripts/run-tests.js`: full suite, bounded concurrency, one serial retry of timeout-class failures only. Runner timeout tests and the replay-corpus test no longer depend on machine speed or a shared HOME.

### Included from the issue #8 customer install fixes

- Owner invocation ("check dispatch health with doctor") is no longer vetoed by the invoked owner's own umbrella capability (`agent:doctor`), which scores on the owner name the invocation matched; a different capability that clearly outscores the recipe still keeps the request. An explicit agent invocation also outranks a project that matched only on an alias ("health" -> personal); a project named by slug, name or path still owns the request.
- Find the Codex and Claude CLIs without relying on PATH. Hooks run with a minimal PATH, and on macOS both CLIs often ship only inside ChatGPT.app/Codex.app or the Claude desktop app. Discovery, sign-in probes, the model report and execution now search overrides (`MYOS_CODEX_BIN`, `MYOS_CLAUDE_BIN`), PATH, common install directories and the app bundles. `MYOS_PROVIDER_SEARCH=path` restores PATH-only lookup.
- Select OAuth models by ranked family (luna/terra/sol/astra; haiku/sonnet/opus/fable) over the live discovered list instead of a frozen ID table, so gpt-6.1-sol, gpt-6-sol and gpt-6-luna route as soon as they are discovered. Add an optional class policy file (`~/.myos-dispatch/oauth-class-policy.json` or `MYOS_OAUTH_CLASS_POLICY`). Fit effort to the levels a model reports.
- Resolve Claude aliases to current exact IDs from the Anthropic catalog and route Claude on all five text classes. A never-invoked subscription model is offered as a first call; add `myos-oauth-doctor unlock` to make those first calls deliberately and learn the exact ID from the alias when a catalog ID is rejected. `status` now prints CLI paths and the per-class routes.
- Update the Anthropic catalog to Claude Fable 5.1, Opus 5.5, Sonnet 5.5 and Haiku 5.5; previous generations stay for explicit pins as `legacy`.
- The installer model report explains the Codex/Claude subscription path, assigns text classes from it when signed in, and says why a CLI was not detected.
- Hook registration replaces older Dispatch hook entries (no `--surface` flag, flags before `--surface`, the `.js` entrypoint, an npm-bin shim) instead of appending a second one. Foreign hooks and private `agents/shared` hooks are preserved.

## v4.4.0-rc.3 - 2026-10-16

- Preserve prompt authority in the lean desktop startup context.
- Reconcile approved Atelier projections before an automatic refresh. Fail closed on reconcile races, bound retries after a failed refresh, and hold changes to reviewed document sidecar metadata for review.
- Add a bounded API runtime: one reserved, single-attempt provider call per request with caller cancellation, host absolute deadlines, a launch guard rechecked after reservation, and auth resolved from a scalar option.
- Add hash-pinned bounded PNG visual review with a conservative, dated image token reservation that fails closed after its review window.
- Retain bounded, allowlisted provider failure diagnostics (HTTP status, request and response ids, retry-after, error code and type). These values never authorize a retry.

## v4.4.0-rc.2 - 2026-10-10

- Keep delivery channels from replacing the subject project in desktop routing. Preserve send and execution gates while resolving the registered owner.
- Resolve explicit project/repository headers through reviewed local aliases, including short names. Reject unsupported headers and stale repository hints.
- Version desktop ownership evidence so legacy transport-only hints cannot seed a new route. Private bot resolution remains unchanged.

## v4.4.0-rc.1 - 2026-10-10

- Execute one explicitly approved read-only evidence step inside a larger desktop task, preserving the remaining task and its permissions. Project names accept spaced slug spelling and reject substring ownership.
- Bound default desktop fanout to useful distinct context and verification lanes; avoid duplicate native/background workers and speculative recursive repository scans.
- Clear rejected session project ownership before inheriting hints. Keep exact routes and unsupported requests free of Jev calls.
- Add native parent/child token accounting, per-invocation output/adoption reports, and a reproducible actual-model accepted-work benchmark. Missing API charges remain unknown.
- Controlled exact and ambiguous lookup benchmarks reduced model turns from two to one. This release candidate does not claim verified savings across the representative40 historical tasks and is not approved for broad promotion on that basis.

## Unreleased

- Make fastpath `status: "retired"` real: `matchFastpaths` now skips retired entries. Gated by `MYOS_FASTPATH_SKIP_RETIRED`, default ON; set it to `0` to restore the old behavior (status ignored). Correct wrongly retired entries in the data file before rolling this out. Default policy caps used when a fastpaths file has no policy are raised from 30/20/10 to 120/80/40 (active/stable/probation) and `config/dispatch-fastpaths.example.json` now ships that policy block. `scripts/audit-dispatch-fastpaths.js` prints a WARN summary counting retired entries with no `retired_at`/`retired_reason`.

- Treat a single passing project mention as weak evidence in long prompts. When a prompt is over 60 words and a project has exactly one hit that starts at or after character 200, the project is not selected on that alone (so a long audit brief listing several systems no longer routes to whatsapp). The hit still counts when the project slug is the object of a directive verb in the first sentence. Short prompts and multi-mention prompts score exactly as before.

- Stop repeating the "Mandatory behavior" footer on every UserPromptSubmit. The full block is emitted on the first prompt of a session, when its text hash changes, and every Nth prompt (`MYOS_DISPATCH_FOOTER_EVERY`, default 6, `1` restores the old behavior); other prompts get one short line. State (`lastFooterHash`, `promptsSinceFullFooter`) lives in the existing route-context state file; unreadable or unwritable state fails open to the full footer.

## v4.2.1 - 2026-09-21

- Connect verified Claude subscription CLI execution for foreground, tool-free text tasks. Exact live-verified Sonnet 5 is eligible for cheap routing, default automation and planning as a bounded unsupported-model fallback, or an explicit pin. API routes, writer affinity and private bots are unchanged.
- Strip inherited Desktop session and API credentials, recheck subscription auth per invocation, enforce caller output budgets, disable tools/MCP/hooks and validate reported model participation. Refuse grounding/media/tool requirements instead of silently dropping them.
- Include cache-read and cache-creation input tokens in Claude usage totals. OAuth authentication is not a guarantee against account credit usage.

## v4.2.0 - 2026-09-21

### Added

- OAuth-only model inventory, task-class defaults, exact model identity and explicit bounded read-only fallback. User pins and lane assignments retain priority; API plans are unchanged.
- Failure-triggered, coalesced `myos-oauth-doctor` scans with official Codex model metadata, provider auth provenance, atomic revisions, last-good recovery and model-scoped quarantine. Discovery never claims successful inference or quality validation. No periodic job or automatic login.
- Foreground ChatGPT-only CLI execution with bounded owned-process cleanup, class-appropriate effort, validated success receipts and warm-first local Qwen routing using the existing offline-cache and memory guards.

### Fixed

- OAuth sidecars start with `exec` so the MyOS wrapper cannot mistake them for interactive TUI requests. Explicit IDs are never silently replaced, including unsupported or unknown IDs.
- Recovery rechecks fallback eligibility, preserves deadlines and does not retry quota/auth failures, explicit pins or writable tasks. See `docs/oauth-recovery.md` for operational boundaries.

## v4.0.1 - 2026-09-20

### Fixed

- Hook environment scoping: Claude registration no longer writes a global `env.MYOS_HOME_ROOT`. Explicit `--remove` cleans up the legacy key; backups and exact transaction rollback remain available.
- Settings merge-preserve: re-registration replaces only marker-owned Dispatch hooks, retaining foreign hooks, empty event arrays, custom environment, permissions, and unchanged JSON text across repeated installs.
- Sidecars default off without a provider credential, with one quiet route-context reason. Customer installs also default off with credentials until explicitly opted in. Customer detection uses an All Sorted home path, a `.all-sorted` marker in `MYOS_HOME_ROOT`, or `MYOS_CUSTOMER_INSTALL=1`. Set `MYOS_PARALLELIZATION_AGGRESSION=balanced` or `deep` in the hook's environment configuration to opt in; `off` disables sidecars. Credentialed non-customer installs retain their existing default.
- Central child environment loading: every recipe child launched through the dispatcher loads `<MYOS_HOME_ROOT>/.env`, preserving existing shell and caller variables, including empty values. The dependency-free parser supports comments, quoted values, and `export` assignments without shell expansion. `NODE_DEBUG=myos-dispatch` logs only the path and loaded key count once per path.
- OAuth seat detection trusts same-provider human-interactive callers before credential lookups, checks the macOS Claude Code Keychain with a two-second timeout before falling back to the credentials file, and rejects empty tokens. Unattended callers still require API credentials.

These fixes address a customer install report dated 2026-09-18. No new dependencies.

## v4.0.0 - 2026-09-12

### Breaking

- Background worker callers must explicitly declare a recognized `callerProvider`, including same-provider read-only callers. Missing or unknown callers fail closed; a worker command alone does not establish caller identity. General same-provider affinity remains enforced. The sole cross-provider writer contract is explicit human-interactive Claude-to-Codex code delegation.
- Writable handbacks are patch proposals: success is `needs-review`, and `reviewRequired` stays true. Replay the hash-verified patch at `baseSha` in a separate checkout for independent review. Record SHA256 outside the mutable writer worktree and recheck before integration; self-review and later worktree contents are not approval.
- Windows-native writable execution is refused before worktree allocation. Use WSL for the writer. Native Windows hook installation does not enable native writable workers.

### Added

- `myos-writer` package command for one bounded task with explicit repository, owned paths, caller, provider, and exact model; retained binary/new-file patches, SHA256, and a review manifest. No apply, commit, publish, or model fallback option.
- Claude/Codex setup with hook merge previews for dry review, explicit acceptance, backups, and separate registration/smoke/host-trust evidence. The installer ends with a read-only model report; saving machine setup is explicit.
- Model catalog tools for exact model add/select and hash-guarded catalog-only undo, preserving existing assignments and overrides. Model metadata does not establish account access.
- Cleanup evidence fields: `cleanupScope: "owned-process-group"`, `ownedGroupStopped: true|false|null`, and `treeQuiescence: "unverified"`. Detached processes may survive and retained worktrees may change. The writer instruction forbids background servers, daemons, and detached processes as an execution rule, not enforced containment.

### Fixed

- POSIX cleanup handles both normal exit and timeout, including same-group children with ignored stdio. Failed cleanup blocks normal patch capture. Group termination never establishes worktree deletion safety; every writer worktree is retained.
- Ownership validation accepts repository-root path aliases such as macOS `/var` and `/private/var` while preserving symlink and out-of-repository refusal.

Node.js remains `>=20`; no new dependencies.

## v3.7.0 - 2026-08-24

### Added

- **Intent Fidelity:** every interactive Claude Code and Codex route now carries the same machine-consumable contract: the latest explicit instruction wins, corrections are applied without re-litigation, reversible assumptions replace unnecessary permission loops, and safe action happens before reporting. Exact auth, destructive, external-send, live-production, protected-surface, and material-ambiguity gates remain enforced. Route logs capture the policy and health classifiers flag intent mismatch, needless resistance, unnecessary clarification, and deferred actionable work.
- **Intent Horizon:** actionable interactive Goal Scale 3 and 4 routes now carry a provider-neutral, machine-bounded completion contract. After the requested outcome verifies, Claude Code and Codex run one exploratory sweep, score a finite candidate set, and implement the strongest safe upgrades within ownership, reversibility, authority, causal-depth, and binary-verification gates. The contract has a kill switch, explicit budgets and stop reasons, route-log evidence, and health classifications for diagnosis-only completion, skipped qualified upgrades, and exhaustion.

## v3.6.0 - 2026-08-23

### Added

- **Capability adoption telemetry.** Every task-dispatcher outcome now persists the compact branch, lane, and capability ID supplied by its precomputed Dispatch plan in `outcome.dispatchPlan`. Direct callers without a precomputed plan remain explicitly unattributed. This closes the gap between capability selection and the append-only event ledger, so downstream usefulness loops can measure actual adoption without changing route scoring, health classification, quarantine, or promotion behavior.

## v3.5.3 - 2026-08-22

### Added

- **FastPath hit telemetry.** Hook route records include the matched FastPath IDs needed by the lifecycle loop.
- **Goal policy single source of truth.** Goal-scale defaults load from the canonical policy file instead of drifting across callers.

### Fixed

- **Route-context deduplication.** Repeated hook context is emitted once per turn and suppressed when the block is unchanged.

## v3.5.2 - 2026-08-21

### Fixed

- **Background provider mismatch (reported by Nicola Harvey).** The fan-out availability gate checked one command while the sidecar spawned another: on a Claude Code surface the gate ran `which claude` and the sidecar defaulted to `codex`, so a machine with `claude` and no `codex` passed the gate and every lane failed with `spawn codex ENOENT`. Both now use one resolver that returns the first installed provider (`codex`, `claude`, `antigravity`, `gemini`), and the hook passes it to the sidecar explicitly. With no provider installed, lanes are advised only, as before background execution existed.

### Added

- **`docs/BACKGROUND-WORKERS.md`** documenting what background scouts run on, the preference order, how to pin a provider, how to disable fan-out, and that scouts are read-only and capped.

## v3.5.1 - 2026-08-20

### Fixed

- **Sidecar summaries are sanitized.** The first live auto-fanout run injected worker terminal escape sequences into a prompt as lane findings. OSC/CSI sequences and control bytes are stripped, with a `result ready (see file)` fallback when nothing legible remains.
- **`GITNEXUS_VERSION` pins the gitnexus check.** The installer verified an unpinned `npx gitnexus` while the All Sorted lockfile pins a version.

## v3.5.0 - 2026-08-20

### Added

- **Fan-out now executes.** For Goal Scale 3+ routes, up to three read-only lanes are spawned in the background through `bin/myos-sidecar.js` at prompt time; their results are injected into the next prompt's route context with one-line summaries. Previously every lane was advisory text: 5,243 routes had advised 22,572 lanes with zero executed. Safety: read-only lanes only, six per session-hour, `MYOS_AUTO_FANOUT=0` opts out, `MYOS_BACKGROUND_AGENTS_ENABLED=0` still disables everything, and any failure degrades silently to the previous advice-only behaviour.
- **Compliance measurement.** Each route records how many lanes were auto-dispatched and how many Agent tool calls the transcript actually shows, so advised-versus-executed is continuously logged.

## v3.4.3 - 2026-08-20

### Fixed

- **Trivial-goal fanout clamp:** Goal Scale 1 and 2 no longer emit a sidecar fanout plan. The parallelization plan was built before the goal scale was resolved, so a status question such as "is everything ok" still produced five read-only lanes. Scales 3 and 4 are unchanged, and an explicit `MYOS_PARALLELIZATION_AGGRESSION` override still wins.
- **Fresh-clone test fixture:** `register-hook`'s durable-settings fixture was created under `__dirname`, which is ephemeral when the repository itself is cloned into a temp path. Two guard tests failed from such a clone while passing from a home checkout.

## v3.4.2 - 2026-08-20

### Fixed

- **RTK grep rewrite safety:** Reject the `grep` -> `rtk grep` rewrite when grep reads stdin or sits in a pipeline. The rewrite is only applied when a real path operand exists, with correct handling of option-taking flags, quoted operands, and the `--` terminator.

## v3.4.1 - 2026-08-16

### Fixed

- **External Git repository routing:** Propagate index `scan_dir` through candidates and resolve relative `source_path` against it.
- **YAML block scalar parsing:** Parse exact YAML block scalars `|` (literal) and `>` (folded) with CRLF, common indentation, folding, and paragraph breaks.
- **Goal Scale 4 fan-out posture:** Do not let planner-generated fanout independently promote simple actionable work to Goal Scale 4; replay "draft a bug report" as Scale 3 and "is everything ok" at most Scale 2.
- **Alumni project capture:** Suppress generic single-word alumni project capture while preserving explicit Alumni Circle matches.

## v3.4.0 — 2026-07-22

### Added

- **Optional rabbit-hole self-check hook (`--with-rabbit-hole`).** Registers
  a new `UserPromptSubmit` hook (`bin/myos-rabbithole-hook` +
  `scripts/register-rabbithole-hook.js`, same safety contract as the other
  two hook registrars — idempotent by marker, backed up, atomic write,
  `--dry-run`/`--remove`) that closes a real gap: Rabbit Hole-style focus/
  fatigue guidance is advisory-only, so nothing was ever forcing the
  assistant to actually pause and run that self-check during a long
  session — in practice it can simply never come up. The hook never
  messages the user directly; it only injects private `additionalContext`
  reminding the assistant to re-run its own judgment, on two independent,
  cheap, deterministic cooldowns: a drift check (at most once per
  `MYOS_RABBITHOLE_DRIFT_INTERVAL_MIN`, default 45 minutes) and a lateness
  check (once per session, first prompt inside the configured late-hour
  window, default 23:00–05:00 local system time). Coexists cleanly with the
  dispatch hook on the same `UserPromptSubmit` event. Disable with
  `MYOS_RABBITHOLE_DISABLE=1`.

## v3.3.0 — 2026-07-22

### Added

- **Optional shell-title hook (`--with-shell-title`).** Registers two new
  Claude Code hooks — `SessionStart` and `Stop` — via a new
  `bin/myos-title-hook` + `scripts/register-title-hook.js`, following the
  same safety contract as the existing dispatch-hook registration (never
  overwrites settings.json, idempotent by marker, backed up, atomic write,
  `--dry-run`/`--remove`). On session start the terminal tab renames to the
  current project (git repo root basename, or the bare cwd basename); after
  every turn it updates to `<name>: <recap>`, prefixed with the session's
  explicit `/rename` name if one was set, else the project name, followed by
  a short cleaned-up excerpt of Claude's last message. macOS/Linux only
  (zsh or bash, whichever `$SHELL` reports); the installer appends one
  marker-wrapped `source` line to `~/.zshrc`/`~/.bashrc` pointing at the new
  `shell/term-title-hook.{zsh,bash}`, and `--uninstall` reverses it the same
  way. The `/rename` lookup reads an empirically-observed, undocumented
  `custom-title` transcript record; on any lookup failure it falls back to
  the project name rather than erroring.

## v3.2.1 — 2026-07-21

### Fixed

- **Test runs no longer pollute live dispatch telemetry.**
  `appendDispatcherEvent` honors a new `MYOS_DISPATCHER_EVENTS_FILE`
  override, and the dispatcher test files pin it (plus the existing
  `MYOS_DISPATCH_HEALTH_STATE_FILE`) to temp paths. Previously a test run
  appended fixture events to the real `dispatcher-events.jsonl` and fed
  them into the dispatcher-health loop.

## v3.2.0 — 2026-07-21

### Added

- **Install-time model detection, local catalog, and task-class assignment.**
  A new step at the end of `install.sh` / `install.ps1` runs
  `scripts/setup-model-catalog.js`, which detects what you actually have
  (provider CLIs such as `codex`, `claude`, and `gemini`; API keys in your
  environment, recorded as booleans only, never values; local runtimes such
  as `ollama` and `mlx_whisper`), writes
  `<MYOS_HOME_ROOT>/config/model-catalog.local.json`, and makes a best-guess
  assignment of the eight canonical task classes to the cheapest suitable
  model you have, preferring signed-in CLIs over API keys.
- **Post-install report.** The installer explains in plain language what
  MyOS Dispatch is, lists the models it identified as available on the
  machine, shows the best-guess task-class assignments with a one-line
  reason each, and closes with an invitation to change any of them. The
  unified install prompt instructs the installing agent to present this
  report and apply requested changes to the `overrides` section.
- **Runtime honoring.** `resolveExecutionPlan()` consults the local catalog:
  `overrides` win outright, auto assignments are preferred ahead of the
  shipped policy, and invalid, unassigned, missing, or corrupt entries fall
  back silently to previous behavior. Re-running the setup script refreshes
  assignments without touching overrides.

### Notes

- Detection stores availability booleans only; no secret values are read
  into the catalog or printed.
- The privacy-trimmed install from v3.1.0 still works, including the new
  setup script, with `src/runtime`, `src/background`, and
  `bin/myos-sidecar.js` deleted.

## v3.1.0 — 2026-07-21

### Fixed

- **`MYOS_BACKGROUND_AGENTS_ENABLED=0` is now enforced in code.** Before this
  release the background-agent kill switch existed in the README and in plan
  metadata (`execution.disableEnv`) but no execution path ever read it: setting
  it to `0` changed nothing. It is now enforced at all three layers:
  - the parallelization planner emits zero background lanes
    (`mode: none`, reason `background_agents_disabled_by_env`,
    `execution.enabledByDefault: false`);
  - the dispatch hook's injected context replaces the fan-out mandate with an
    explicit instruction not to spawn background subagents;
  - the sidecar runner (`startBackgroundTasks` and `runBackgroundTask`)
    refuses to execute tasks regardless of what a caller passes in options.
  The runner's existing propagation of `=0` into sidecar child environments
  now actually blocks nested runs. Regression tests cover the planner and
  runner layers.

  Credit: found by a workshop participant's pre-install audit of `e4d94e4`,
  which correctly reported that the documented switch was not enforced
  anywhere in the code.

### Added

- **Privacy-trimmed install.** The hook's require chain no longer loads
  `src/background/` or `src/runtime/` (the shared env predicates moved to
  `src/env-context.js`). Installs handling confidential data can delete the
  optional capability code entirely and keep a fully working router:

  ```bash
  rm -rf src/runtime src/background bin/myos-sidecar.js
  ```

  This removes the remote-transcription (scp) path, the keychain reader, the
  LLM provider client, and the sidecar runner from disk. Documented in the
  README under Safety.

- `CHANGELOG.md` (this file).

### Changed

- README: the `MYOS_BACKGROUND_AGENTS_ENABLED` row now describes the
  enforced three-layer behavior, and the Safety section documents the
  privacy-trimmed install.

## v3.0.0 — 2026-07-15

- Initial public release, matching the live workspace dispatch generation.
  Routing hook in sync with live (paths genericized for distribution).
