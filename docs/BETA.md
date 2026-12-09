# Lehraz Atlas Free Public Beta

**Lehraz Atlas Free** (formerly **RepoMind**) is an Apache-2.0 open-source local-first repository intelligence engine. The current published public beta is [`v2.0.0b14`](https://github.com/raazlehra/lehraz-atlas/releases/tag/v2.0.0b14), a prerelease hardening beta.

Lehraz Atlas Free is available directly from the public GitHub Release. Download the release wheel and follow the canonical [installation guide](https://github.com/raazlehra/lehraz-atlas/blob/main/docs/INSTALLATION.md).

- **Primary interfaces (`v2.0.0b14`+):** `lehraz-atlas` CLI and `lehraz-atlas mcp` (`12` `atlas_*` tools).
- **Preserved compatibility:** Legacy `repomind` / `python -m repomind` commands, `12` `repomind_*` MCP tools, `.repomind` index/config, and `repomind.test-impact.v1` schemas remain compatible (and historical `v2.0.0b13` remains preserved on GitHub Releases).
- **New in `v2.0.0b14`:** Stage A bounded local Go package intelligence (`go.mod`, `go.work`, local Go packages, same-package and `_test` selection, data-only `go test` plans) and Stage B bounded configuration intelligence (`JSON`, `JSONL`, `YAML`, `YML`, `TOML`, `XML`).

Verify the downloaded `repomind-2.0.0b14-py3-none-any.whl` before installing. Its SHA-256 is `78543f62ca09604fa09e6ca833f94c40e4cbba5241ee0f2f612fbd7e775ea83e`; the release also includes `repomind-2.0.0b14.tar.gz` (`84e1c064381db56958d83a5858e105a10e3aea322f3979b27503d7ee3f8870f3`) and `SHA256SUMS.txt`.

Do not use plain `pip install repomind`; the package with that name on PyPI is a different project.

Use the [product repository](https://github.com/raazlehra/lehraz-atlas) for source, technical documentation, releases, and sanitized product feedback. Report security issues through [GitHub private vulnerability reporting](https://github.com/raazlehra/lehraz-atlas/security/advisories/new), not a public issue.
