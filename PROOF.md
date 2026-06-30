# Proof

This repo is not an empty placeholder. It contains copied ORCA source for `orca-notion-bridge` and a runnable verification command.

## Source Inventory

- `scripts/orca-notion-sync-adapter.sh`
- `scripts/fixtures/notion`
- `docs/source-of-truth-policy.md`

## Verification

```sh
test -x scripts/orca-notion-sync-adapter.sh && ruby -rjson -e "ARGV.each { |p| JSON.parse(File.read(p)) }" scripts/fixtures/notion/*.json
```

This check validates the extracted files exist and, where practical, parses fixtures or confirms executable scripts.
