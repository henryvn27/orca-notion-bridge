# ORCA Notion Bridge

Notion payloads, outbox sync, adapter contract, and local fallback handoffs.

This repo is one standalone tool extracted from [ORCA](https://github.com/henryvn27/orca-framework). ORCA should reference and install this tool; it should not keep this tool bundled forever.

## What It Provides

- `notion-sync`
- `notion-outbox`
- `tracker-handoff`

## Install

```sh
git clone https://github.com/henryvn27/orca-notion-bridge.git
cd orca-notion-bridge
```

## Verify

```sh
test -x scripts/orca-notion-sync-adapter.sh && ruby -rjson -e "ARGV.each { |p| JSON.parse(File.read(p)) }" scripts/fixtures/notion/*.json
```

## ORCA Catalog

Machine-readable metadata lives in [orca-tool.json](orca-tool.json).

## Source

Initial extraction paths from ORCA:

- `scripts/orca-notion-sync-adapter.sh`
- `scripts/fixtures/notion`
- `docs/source-of-truth-policy.md`

## Proof

See [PROOF.md](PROOF.md).

## Progress HTML

This repo has a root [progress.html](progress.html) status surface.

Agent rule: if `progress.html` exists, update it after meaningful lifecycle changes and before final response. Keep the current goal, Do next, progress bar, latest update, slice/chunk states, timestamps, next actions, and verification evidence current. Do not install hooks, watchers, daemons, or wrappers.
