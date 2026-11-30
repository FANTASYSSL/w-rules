# Repository Guidelines

## Project Structure

This repository holds standalone Clash/Mihomo classical rule-provider payloads at the root. Each file is consumed by an external Clash config via `rule-providers`:

- `w-ai.yaml` — AI application traffic: client processes, core domains, CDN/auth endpoints, telemetry, and IP/ASN fallbacks.
- `w-free.yaml` — manually curated domains routed through the custom free-proxy policy (exchanges, crypto stores, tools).
- `w-direct.yaml` — processes and domains routed directly, bypassing the proxy.
- `.gitignore` excludes macOS `.DS_Store` files.

There is no build system or generated output. Keep each change scoped to one ruleset; add a new root-level YAML file only when it represents a distinct provider.

## Validation & Development Commands

No build or local server is required. Validate every edit from the repository root:

```sh
ruby -e 'require "yaml"; ARGV.each { |f| p=YAML.load_file(f).fetch("payload"); abort "#{f}: invalid" unless p.is_a?(Array) && p.all?(String) && p.uniq == p; puts "#{f}: #{p.size} rules" }' w-*.yaml
git diff --check
git diff -- 'w-*.yaml'
```

The Ruby check verifies valid YAML, a top-level `payload` array, string entries, and no exact duplicates. The Git commands catch whitespace errors and support a final semantic review.

## Style & Naming Conventions

- Two-space YAML indentation; one rule per list item; no trailing whitespace.
- Matcher types in uppercase, followed by comma-separated values, for example `DOMAIN-SUFFIX,example.com` or `IP-CIDR,192.0.2.0/24,no-resolve`.
- Prefer a registrable base domain with `DOMAIN-SUFFIX` when all subdomains should match; use exact `DOMAIN` for single hosts.
- Within a file, order rules: process matchers first, then domains, then IP-CIDR/ASN fallbacks last (see `w-ai.yaml`).
- Group related rules under short comments and keep nearby entries logically ordered. Match the comment language already used in the file (Chinese in `w-ai.yaml`/`w-free.yaml`, English in `w-direct.yaml`).
- Preserve the file's existing matcher style; do not broaden entries to wildcard or keyword matches without a clear need.

## Testing Guidelines

There is no automated test framework or coverage target. The validation command above is the required baseline. Before committing, confirm that new domains:

- are in the intended payload (AI vs free vs direct),
- are not already covered by an existing suffix in the same file,
- use the narrowest appropriate matcher.

## Commit & Pull Request Guidelines

Use short imperative subjects, such as `Add direct routing rules` or `Move OUP domain to direct rules`. Keep commits focused on one ruleset or domain group. Pull requests should explain the routing purpose, list notable domains or processes, identify the target file, and include validation output. Screenshots are unnecessary for data-only changes; link an issue or authoritative domain reference when available.

## Security & Configuration Tips

Commit only public routing matchers. Never add subscription URLs, proxy credentials, API tokens, or local Clash profile data. Review broad `DOMAIN-KEYWORD`, process regex, IP, and ASN rules carefully because they can redirect unrelated traffic.
