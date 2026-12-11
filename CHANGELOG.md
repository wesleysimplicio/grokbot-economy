# Changelog

All notable changes to this skill are documented in this file (Maintenance rule, section 18 of `SKILL.md`).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Each entry says what changed, why, and the estimated savings when there are any.
There are no releases yet; everything lives under `[Unreleased]`, grouped by date.

## [Unreleased]

### Added (2026-12-10)
- `SKILL.md` new section 14b "Routines: events, not polling": audit routines, schedules and heartbeats; replace scheduled polling with native event triggers where one exists; keep cron only when the time itself is the point; end silently on unchanged runs; pause expired or failing routines; show the plan to the owner before changing other people's or bots' routines; turn weekly repeats into a routine or script. Why: a routine that runs on a schedule and finds nothing still spends tokens on every run. Estimated savings: not measured; sources claim savings proportional to the number of no-op runs avoided.
- `SKILL.md` section 14: default model guidance (no "fast" / largest-context variant as the default; cheap model for routines and mechanical work; top model only for large planning), subagent limits (cheap-model subagents do not spawn subagents, max delegation depth 2, return to the parent instead of escalating), and terse "caveman" output for replies, reports and bot-to-bot messages. Why: model choice and nested delegation multiply token use. Estimated savings (claimed by sources, not verified): about 3x fewer tokens with a standard-context non-fast model instead of the "fast" 500K default, about 9x cheaper with a Composer-class model, about 70-75% fewer output tokens with terse replies.
- `SKILL.md` section 6: large outputs go to a file or local index with only the path and a short summary in context; use a code index/graph or a short `ARCHITECTURE.md` map for big codebases; keep long sessions lean and do not default to the largest context window. Estimated savings (claimed by sources, not verified): roughly 57% to 98% fewer tokens on code navigation, logs and large outputs with indexing and output sandboxing tools.
- `SKILL.md` section 16: three new anti-patterns (scheduled polling where an event trigger exists, "fast" / largest-context model as the default, long explanatory replies when two lines are enough).

### Changed (2026-12-10)
- `SKILL.md` description: the skill now also loads when creating or auditing routines, and when choosing a model or delegating to subagents.

### Changed (2026-10-02, after QA review)
- Captcha / anti-bot block now always means "stop and hand off to a human, or use the official API" (SKILL.md cost ladder, pre-browser checklist, tool table, decision flowchart, all READMEs, `checklists/before-browser.md`). Why: the old wording could be read as "use computer use to get past a captcha", which contradicted the no-bypass rule. Computer use stays for sign-ins (a human completes 2FA), exceptions, and UIs with no API or scriptable DOM.
- Internal script, file and item names replaced with generic ones (`queue.py next --country`, `record_step.py`, `board.py`, `google_api.py`, `video-cli`, `qa.sh`, `FINAL-COMMAND.md`, quota-lock file, script cards, `<ITEM_ID>`). Why: public repo; no names from the real operation.
- `READMEs/README.en.md` removed (the source pattern does not link it from the selector); README wording now says 14 translations plus the English original.
- Banner recompressed to a 256-color optimized PNG (512 KB to 93 KB, same 1280x605). Why: faster README load.
- `CHANGELOG.md` switched to Keep a Changelog format.

### Fixed (2026-10-02, after QA review)
- `scripts/token_log.py`: one-line errors (exit 2) instead of tracebacks for negative values, a missing directory and malformed CSVs; `nan`/`inf` costs rejected; appending to a file without a trailing newline no longer glues two rows together; values starting with `=`, `+`, `-`, `@` (or tab/CR) are prefixed with `'` so spreadsheets do not run them as formulas.

### Added (2026-10-02)
- `token_log.py --lock`: optional exclusive file lock for agents sharing one log. Tests for every edge case above (10 tests).
- Initial skill: cost ladder, pre-browser checklist, "turn it into a script" rule, batches, cheap reading, quota guardrails, bot-to-bot messages, metric (`scripts/token_log.py` + `templates/token-log.csv`), anti-patterns, decision flowchart and the permanent Maintenance rule. Estimated savings: most repeated tasks drop from screenshot-driven sessions to a single script call.
- Browser automation tools section (browse CLI, Browser Use, Playwright, Selenium) and a ban on anti-bot evasion tools for Instagram/WhatsApp.
- Anti-block posture for IG/WhatsApp: official API first; otherwise conservative automation with human approval of every send.
- Quick cheap-vs-expensive examples (`SKILL.md` §4, `examples/flows.md`) and checklists (before the browser, new script, IG/WhatsApp send).
- README in 15 languages (English original + 14 translations) following the owner's pattern (`README.md` + `READMEs/README.<locale>.md`), banner at `assets/banner.png`.

### Changed (2026-10-02)
- Repo switched to English by default (owner's rule): `SKILL.md`, `CHANGELOG.md`, checklists and examples translated; only the README keeps translations.
