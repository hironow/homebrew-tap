# Handover

**Last updated:** 2026-12-23 14:59 JST
**Updated by:** Codex

## Current State

The tap distributes four cask-installable tools: amadeus, paintress,
phonewave, sightjack (`Casks/*.rb`), plus `tap_migrations.json` mapping the
old formula names. `Formula/` is empty. CI is a
single `audit.yaml` workflow plus dependabot config under `.github/`.

## In Progress

On `ci/trust-audited-casks`, the workflow trusts each audited name in the
runner's temporary directory. Homebrew 7 refused the first cask before
the change. All four audits passed locally with isolated trust entries.

## Next Actions

1. Verify the Audit run on macOS. The formula path has no input yet.
2. requester による docs/intent.md ドラフトのレビューと確定

## Known Risks / Blockers

- `brew style Casks/` reports 60 existing findings in the four generated
  files. Keep the workflow's warning visible and fix the upstream templates.

- Casks are overwritten by GoReleaser on each upstream release — manual cask edits will not survive; change the GoReleaser config in the tool repos instead

## Context the Next Actor Needs

- This repo is almost entirely machine-managed; human changes normally touch only README, `.github/`, or `tap_migrations.json`
- The four distributed tools live in their own repos: hironow/phonewave, hironow/sightjack, hironow/amadeus, hironow/paintress
- Users can also install via `go install github.com/hironow/<tool>@latest` (README)

## Relevant Files and Commands

- `Casks/{amadeus,paintress,phonewave,sightjack}.rb` — GoReleaser-managed cask definitions
- `tap_migrations.json` — formula-to-cask migration mapping
- `.github/workflows/audit.yaml` — CI audit workflow
- `brew tap hironow/tap && brew install --cask hironow/tap/<tool>` — user-facing install path
