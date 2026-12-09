# Lehraz Atlas Free Demo Commands

Use a disposable clone of a public repository or another repository that is safe to show. Let the tool report real repository-specific output; do not invent benchmark numbers.

On the published `v2.0.0b14` wheel, run `lehraz-atlas` (`repomind` remains compatible):

```bash
lehraz-atlas init
lehraz-atlas status
lehraz-atlas context "trace the authentication flow" --explain
lehraz-atlas stats
lehraz-atlas dependencies pyproject.toml
lehraz-atlas test-impact --base main --format markdown
lehraz-atlas memory list --limit 3
```

Test-impact returns recommended commands as data and does not execute repository tests.

For maintained product instructions, see the canonical [demo guide](https://github.com/raazlehra/lehraz-atlas/blob/main/docs/DEMO.md) and [sanitized sample test-impact report](https://github.com/raazlehra/lehraz-atlas/blob/main/docs/SAMPLE_TEST_IMPACT_REPORT.md).

Do not show private source, private repository URLs, secrets, credentials, customer information, local user paths, or sensitive architecture details in public demos.
