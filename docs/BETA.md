# Lehraz Atlas Free Public Beta

**Lehraz Atlas Free** (formerly **RepoMind**) is an Apache-2.0 open-source local-first repository intelligence engine. The current published public beta is [`v2.0.0b15`](https://github.com/raazlehra/lehraz-atlas/releases/tag/v2.0.0b15), a public beta prerelease.

Lehraz Atlas Free is available directly from the public GitHub Release. Download the release wheel and follow the canonical [installation guide](https://github.com/raazlehra/lehraz-atlas/blob/main/docs/INSTALLATION.md).

- **Primary interfaces (`v2.0.0b14`+):** `lehraz-atlas` CLI and `lehraz-atlas mcp` (`12` `atlas_*` tools).
- **Preserved compatibility:** Legacy `repomind` / `python -m repomind` commands, `12` `repomind_*` MCP tools, `.repomind` index/config, and `repomind.test-impact.v1` schemas remain compatible (and historical `v2.0.0b13` / `v2.0.0b14` releases remain preserved on GitHub Releases).
- **New in `v2.0.0b15`:** Bounded static Kotlin, Java, and C# intelligence (alongside Python, JS/TS, Go, and JSON/JSONL/YAML/YML/TOML/XML configuration intelligence), plus packaged `repomind.worker_preflight` and `repomind.worker_discovery` modules.

Verify the downloaded `repomind-2.0.0b15-py3-none-any.whl` before installing. Its SHA-256 is `c0f96cf06bd00b38d127f453f30bd7df1890ad5dae621ade7e6bf9d2ab4b40a5`; the release also includes `repomind-2.0.0b15.tar.gz` (`35565fccc8a2a8d77dd6a3fd92da91b4718b8317c28ec412a6c6b57f97b7a31f`) and `SHA256SUMS.txt`.

Do not use plain `pip install repomind`; the package with that name on PyPI is a different project.

Use the [product repository](https://github.com/raazlehra/lehraz-atlas) for source, technical documentation, releases, and sanitized product feedback. Report security issues through [GitHub private vulnerability reporting](https://github.com/raazlehra/lehraz-atlas/security/advisories/new), not a public issue.
