# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

Read [CLAUDE.md](CLAUDE.md) for the canonical project question and confirmation workflow.

## Delivery authority

For approved project work, agents make ordinary commits and non-force fast-forward pushes to the existing authorized upstream without a separate human approval, after applicable checks pass. Stage only attributable, scope-owned changes and preserve unrelated work. Inspect the staged diff and resulting commit, keep hooks enabled, and verify actual remote readback. Pending subjective or product review does not delay qualified delivery. Preserve explicit task-specific local-only or no-publication holds and unresolved custody conflicts. This grants no new remote, expanded publication scope, credential/access/security change, history rewrite, destructive operation or bypass of native permission denials.

## What this is

A single-file, stdlib-only Python 3 runtime (`llm-usage`) that displays Anthropic (Claude) and OpenAI (ChatGPT/Codex) subscription rate-limit usage — the same numbers Claude Code's `/usage` and the Codex CLI report. Provider-specific usage credits, spending, reset counts, and scoped model/feature limits are included when present. There is no build system or runtime dependency; `tests/` contains sanitized modern and legacy JSON fixtures plus stdlib `unittest` coverage.

`~/bin/llm-usage` is a symlink into this directory, so edits to the script are live immediately on the PATH.

## Running

```sh
./llm-usage          # renders both provider sections
echo $?              # 0 = both OK, 1 = one provider failed, 2 = both failed
```

```sh
./llm-usage --fresh   # bypass the cache for this run, hit the APIs live
./llm-usage --json     # machine-readable snapshot (also cached)
./llm-usage --tui      # interactive curses view with resize + vertical scroll
./llm-usage --html     # all-interface browser dashboard, opens preferred browser
./llm-usage --html-static <path>  # write one self-contained snapshot page
./llm-usage --version  # print version (`__version__`) and exit 0, no fetch
```

Releases are git tags `vX.Y.Z` on `master`, matching `__version__` in the
script; bump the constant in the commit that the tag points at.

`--tui` requires an interactive terminal and exits 2 when stdout is not a TTY.
`--tui`, `--json`, `--html`, and `--html-static` are mutually exclusive; any
combination exits 2, as does `--html-static` without a path. In TUI mode,
`--fresh` bypasses cache reads only for the initial data load; subsequent
refreshes are cache-aware — `--html` treats `--fresh` the same way (initial
payload only).

`--html` binds the pinned port 17399 on all IPv4 interfaces (`0.0.0.0`; local URL
`http://127.0.0.1:17399/`; 17399 is IANA-unassigned, unclaimed by known
products, and below all OS ephemeral ranges), prints the URL (flushed), opens
it via `webbrowser`, and serves `/` (page with embedded payload) plus
`/data.json` until Ctrl-C (exit 0). `--port <n>` overrides the port for one
run (valid only with `--html`); a failed bind is a hard exit-2 error with a
pointer to `--port`, never a silent fallback port. **Agent/testing runs must
pass `--port 17398`** (also verified unassigned) so they can never collide
with Wolf's live dashboard instance on 17399. Every payload is produced by running
`llm-usage --json` as a subprocess, so the HTML surface shares the exact
source of truth and cache/backoff behavior of the JSON path — never fetch
provider data for HTML any other way. The page re-renders locally every
second and polls `/data.json` every `HTML_POLL_SECONDS` (60); it lays out each
provider's `display` block (the view model, below) and makes no display
decisions of its own, follows
`prefers-color-scheme`, and is display-only (no interactivity). `--html-static <path>` writes the same page with the
payload embedded and polling disabled, prints the absolute path, and exits
with the usual 0/1/2 provider codes. Embedded JSON escapes `</` so provider
strings can never close the script element.

TUI controls: `↑`/`k`, `↓`/`j`, `PageUp`, `PageDown`, `Home`, `End`, mouse wheel
when supported, and `q`/`Esc`/`Ctrl-C` to quit. The TUI refetches data when
cache/backoff deadlines expire, repaints every 60 seconds for countdowns and
cache ages, and redraws without fetching on resize or scroll. OAuth-expiry and
cache-status notices render inline on the provider title line when present.
Public provider-status disruptions render below the corresponding title.

Run `python3 -m unittest discover -s tests -v`, then verify display changes by
running the script directly. Note: the Anthropic endpoint occasionally returns
a transient 429; that renders as an inline section error and exit code 1, not a
bug.

## Caching

To avoid hammering the undocumented (rate-limited) usage endpoints, responses are cached on disk per provider under `$XDG_CACHE_HOME/llm-usage` (default `~/.cache/llm-usage/{anthropic,openai}.json`). Two TTLs apply, keyed off the cached HTTP status (`cache_read` picks the TTL by the stored `code`):

- **Success (HTTP 200)** → cached for `cache_ttl(provider)`, default **600s (10 min) for OpenAI** and **1200s (20 min) for Anthropic** (`ANTHROPIC_CACHE_TTL`; its endpoint rate-limits harder, so we poll it half as often). Any run within the window is served with **no network call**, so the real API is hit at most once per success window per provider.
- **Rate-limit (HTTP 429)** → **negatively** cached for `rate_limit_ttl()`, default **1200s (20 min)**. Once a provider returns 429, `cached_fetch` writes that 429 and *no new call* is made for the backoff window — re-running the tool won't keep poking a limited endpoint. The section reports the backoff and time remaining instead.
- **Any other failure** (401, 5xx, network `None`) is **never** cached (`cached_fetch` only writes on `code in (200, 429)`), so it retries on the very next run.

Display / output:
- TUI/one-shot: optional OAuth-expiry and cache-status notices render inline on each provider title line. Cached 200s use dim `↻ cached Nm ago`; cached or live 429s use orange `● rate limited (429) … retry in Nm`.
- `--json`: each provider object carries `cached` (bool), `cache_age_seconds`, and `rate_limited` (bool, present on the error path). Successful Anthropic objects expose normalized `usage_credits`, generic-limit metadata, and `rate_limit_reset_credits` (banked reset grants; `null` when the response carried no grant block); successful OpenAI objects expose normalized `additional_rate_limits`, `credits`, and `rate_limit_reset_credits`, and every window carries a display `label`. Every provider object also carries a `display` block — the view model described under Architecture. When OpenAI supplies only `reset_after_seconds`, subtract both cache age and time since snapshot load before reporting the remaining countdown.

Overrides:
- `LLM_USAGE_CACHE_TTL=<seconds>` — success window; when set, takes manual control and applies to **both** providers as-is (overriding the per-provider defaults of 600s OpenAI / 1200s Anthropic). `0` (or ≤0) disables **all** caching (success *and* negative).
- `LLM_USAGE_RATE_LIMIT_TTL=<seconds>` — 429 backoff window; independent of the success TTL.
- `--fresh` / `--no-cache` / `LLM_USAGE_NO_CACHE=1` — bypass cache reads for one run (still refreshes the cache on a 200 or 429).

Writes are atomic (`os.replace` of a pid-suffixed temp file) and entirely best-effort — cache I/O errors never break a render. Both the TUI and `--json` paths funnel through `cached_fetch`.

Public status monitoring uses separate `status-{anthropic,openai,antigravity}.json` cache
documents and a 60-second default TTL (`LLM_USAGE_STATUS_TTL`); the Google feed
(`status.cloud.google.com/incidents.json`, ~300 KB) is polled at most every 5 minutes. Refresh failures
preserve the last successful body and establish a persistent jittered backoff:
5 minutes, 15 minutes, then 1 hour. `Retry-After` takes precedence, and
Anthropic `ETag` values are sent back as `If-None-Match`. Never turn a failed
status request into an operational state. Status failures are informational and
must not change the usage-oriented exit code.

## Hard constraints

- **Stdlib only.** No third-party imports, ever. The provider SDKs do not expose these usage endpoints; the script calls them directly with `urllib`, mimicking each vendor CLI's headers (see `fetch_anthropic` / `fetch_codex` — the `User-Agent`, `anthropic-beta`, `Originator`, and `Chatgpt-Account-Id` headers are required by the endpoints, not decoration).
- **Runtime remains one executable.** Tests and sanitized fixtures may live under `tests/`, but `llm-usage` must remain independently copyable/symlinkable and must not import project-local support code.
- **Python 3.8+ compatible.** `from __future__ import annotations` makes the `X | None` annotations safe on older runtimes; don't introduce syntax newer than walrus operators.
- **Inspect a current cached response before defining UI rules for undocumented provider fields.** Sanitized fixtures may omit real account-state enum variants that change whether a status is relevant.

## Architecture

Top-to-bottom pipeline, one section per provider, each failing independently:

1. **Token loaders** (`load_anthropic_token`, `load_codex_token`) — chain of sources: env var → macOS Keychain (`security find-generic-password`, Anthropic only) → credential file (`~/.claude/.credentials.json` / `~/.codex/auth.json`). Codex token expiry comes from locally decoding the access token's JWT `exp` claim (`jwt_claims` — unverified by design, inspection only). OAuth expiry warnings render only when the token is expired or has 4 hours or less remaining.
2. **Fetchers** (`fetch_anthropic`, `fetch_codex`) — GET the undocumented usage endpoints (`api.anthropic.com/api/oauth/usage`, `chatgpt.com/backend-api/wham/usage`) via `http_get_json`, which never raises: it returns `(status_or_None, body)`.
3. **Public status** (`provider_status_snapshot`) — checks the providers'
   anonymous summary feeds independently of OAuth, normalizes their shared
   Statuspage-style shape, and retains last-known state through failures.
4. **Snapshots + views** (`anthropic_snapshot` / `openai_snapshot`, then `provider_view`, rendered by `render_provider_section` in the terminal and by the page's JavaScript) — each provider fetch/load happens once per data refresh. `provider_view` turns a snapshot into the provider's `--json` object: normalized data for consumers plus a `display` block that holds every presentation decision — title and plan label, header notices, service-status line, error text, alerts, `Extras:` parts, and rows with severity and pace verdict (headings interleave for additional-limit groups). Styling is a semantic tone (`good`, `caution`, `warn`, `critical`, `dim`, `sub`, `white`) that the terminal maps through `TONES` and the page maps to `t-<tone>` classes; time-dependent text is a segment with `seconds` and `counting` (`down` countdown or `up` age) so the page keeps it ticking between polls without re-deriving the rule. Add or change a display rule in `provider_view` and its helpers only — never in a renderer. Any failure (no token, 401, API error) degrades to an inline error so the other section still renders; the provider-specific parts (labels, CLI names, plan source, data builder) live in the `PROVIDERS` table rather than in branches. Anthropic's canonical `limits[]` entries describe session, all-model weekly, and model/surface-scoped weekly limits; `anthropic_limit_bands` falls back to stable legacy top-level fields when generic entries are absent. Anthropic `spend` is canonical for usage credits, with `extra_usage` as the cents-based legacy fallback; the spend part of its `Extras:` line stays hidden for the ordinary disabled/zero-spend state. Banked usage-limit resets (e.g. launch-promo grants) arrive only when the fetch adds `?cedar_ember=1`, in the `cedar_ember` block (`eligible`, `ineligible_reason`, `grants[]` with `resets_left`, `starts_at`, `ends_at`, `paused`, `usable_now`, `next_grant_id`, `cooldown_until`); the endpoint answers `ineligible_reason: "cli_version"` unless the User-Agent carries a current Claude Code version, so `claude_cli_version` reads it from the native installer's versioned binary symlink and falls back to `CLAUDE_CLI_VERSION_FALLBACK`. `anthropic_reset_grants` counts a grant only while it has resets left, is unpaused, has started, and has a zoned future `ends_at`. `anthropic_reset_scope` classifies each grant by its `clears` plus its provider label — never the raw `type`, which was observed 2026-11-11 as `"weekly"` on the full reset and `"full"` on the Fable grants: `full` clears `seven_day`, `fable` clears only `seven_day_overage_included` under a label naming Fable, and anything else stays `unknown`. JSON keeps the aggregate counts and adds per-scope `groups` (own count, next grant, usability, expiry); `Extras:` renders one run per scope with resets left ("1 full reset", "3 Fable-specific resets", "N resets of unknown scope"), each with its own next expiry like OpenAI's reset credits. Say "Fable-specific", not that a Fable grant cannot return overall weekly allowance — the provider also reports `gives_back_weekly: true` on them. Only when a Fable-specific reset is available, `anthropic_fable_reset_advice` (first cut of `briefs/fable-reset-timing.md`; weekly limits only) adds `fable_reset_advice` to JSON and one bullet-separated `display.advice` line that every renderer wraps as a single paragraph at one type size: it reads the cap only from `weekly_scoped_shares` linked by `limit_index` to the single Fable `weekly_scoped` limit, cross-checks it against both meters and renewal clocks, and abstains (`insufficient-evidence`) on stale (>1h), missing, inconsistent, or unreported-eligibility input. Actions are `wait` or `reset-if-needed` — never an unconditional reset, because the snapshot has no workload; `fable_reset_simulation` gives deterministic paired scenario outcomes (0×/1×/1.5×/2× observed pace, present or away) with `calibrated: false`, not probabilities. For both providers `usage_valid_until` reports when a cached body's reset allowance lapses: the cache entry expires there and the TUI data deadline stops there (only a future expiry shortens the deadline, so a lapsed one the server still reports cannot force a refetch every tick). OpenAI returns shared `rate_limit.{primary,secondary}_window` data, optional named `additional_rate_limits[]`, purchased-credit status, and an aggregate usage-limit reset count. Additional limits are opt-in allowances OpenAI reports under internal identifiers — the Codex Spark research preview (`GPT-5.3-Codex-Spark` / `codex_bengalfox`) and the Luna Reserve post-limit fallback (`gpt-reserve`, reserve model in `normal_model_slug`) — so `openai_limit_display_name` maps them to "Codex Spark" / "Luna Reserve" and `provider_view` adds a group's rows to the display only when `openai_limit_in_use` finds a window above 0%. `--json` always emits every group with `display_name` and `in_use` so consumers can apply or ignore that rule. Keep credit purchase/toggle/reset redemption in the vendor apps; this dashboard is read-only.
5. **Row renderer** (`row`) — the core visual idea: each band is a 2-line block where line 0 places the elapsed-window percentage plus `▼` at the percent-of-window-elapsed position above a usage bar (line 1), so bar-end vs. `▼` position *is* the over/under-pace signal. The pace verdict and reset countdown sit to the right of the marker when they fit, or just before the marker when the right side is tight, without moving the marker column; adjacent auxiliary segments are separated with a bullet, and the marker is padded from the surrounding labels. Provider sections compute a compact shared label/usage-percent layout from the visible rows, so all bars in that section align to the longest visible label with a small gap. Pace verdict (±5pp threshold) colors the elapsed label, marker, and pace label together.

The render path now uses provider snapshots: data fetch/load happens once, then
`render_dashboard_snapshot` can repaint the same snapshot at a new width or a
later time without another provider/cache read; it rebuilds the views from the
snapshot on every repaint so clocks stay current. Preserve that boundary for TUI
resize, scroll, and 60-second repaint behavior. The four loads in
`load_dashboard_snapshot` (two status feeds, two usage snapshots) run
concurrently; they share no mutable state beyond separate cache files.

**Google Antigravity** (optional third section, `antigravity_snapshot` / `antigravity_view`): present only when `agy` is on `PATH` (`load_dashboard_snapshot` skips both its loads otherwise, and `--json` omits the key). Its only input is the CLI's documented read-only print-mode `agy -p "/usage"` and `agy -p "/credits"` with `--output-format json` (no agent turn, no quota spent); `fetch_antigravity` keeps only `command.data`, never stderr or the conversation id, and never reads Antigravity credentials. Exit code 2 means a `GEMINI_API_KEY` login with no account quota. Buckets carry `remaining_fraction` (0–1) and UTC `reset_time`; a missing or out-of-range fraction stays `null` in JSON and renders as an explicit unreadable row under its group/window (plus a named warning alert), never treated as 0%. It is cached under `antigravity.json` with the generic success TTL and does not change the 0/1/2 exit code. Its status line comes from Google Cloud Service Health's documented public incident feed, filtered by the stable product id `GEMINI_CLOUD_PRODUCT_ID` (Vertex Gemini API, now "Gemini on Agent Platform") and always labelled "Gemini on Google Cloud". Google AI Studio's status page uses a private RPC, so do not scrape it, and do not present this line as Antigravity or Claude/GPT-pool health. Its header is `GOOGLE ANTIGRAVITY` with an empty plan label, which both renderers omit: agy 1.5.16 exposes no tier in any print-mode payload (only the interactive banner beside the e-mail, and an undocumented boolean in ACP `initialize`), so never infer one. The legend and version line is the first terminal/TUI line and sits directly below the HTML header.

**Browser disclosures:** each provider card header is itself one native `<button>` disclosure (`aria-expanded`, `aria-controls`, `:focus-visible` outline) containing the triangle, provider name, plan and text-only header notices, so a click anywhere on the header toggles it. Keep links and other controls out of the header, in the card body. The page-level `collapsed` map keeps each card's state across the one-second redraw and the minute poll, and is saved in `localStorage` under `llm-usage.collapsed` as `{provider id: true}` for closed cards only. On load, missing, invalid or unknown entries mean open, and if storage is unavailable the state lasts for the page only, and `render()` returns focus to the same disclosure after rebuilding. A closed card shows its header, then `display.service` when there is one (it is null while service is normal), any active `display.alerts`, then `display.summary`, the row `summary_row` picks: the quota most likely to exhaust before reset (or the first explicit unreadable row when no row has numeric usage). It ranks by usage projected to the end of the window at the pace so far, or by current usage when under `SUMMARY_MIN_ELAPSED_PCT` of the window has elapsed or the window is unknown. Ties go to higher usage, then the sooner reset, then display order, and the row keeps its group heading in its label. The terminal and TUI are unchanged.

The trailing `__main__` block deliberately handles `BrokenPipeError` (exit 141) including the interpreter's exit-time stdout flush — preserve that if touching `main()`.
