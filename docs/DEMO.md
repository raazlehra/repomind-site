# Lehraz Atlas Free Demo Commands

Use a disposable clone of a public repository or another repository that is safe to show. Let the tool report real repository-specific output; do not invent benchmark numbers.

On the published `v2.0.0b13` wheel, run `repomind` (the `lehraz-atlas` CLI arrives in upcoming `2.0.0b14`):

```bash
repomind init
repomind status
repomind context "trace the authentication flow" --explain
repomind stats
repomind test-impact --base main --format markdown
repomind memory list --limit 3
```

Test-impact returns recommended commands as data and does not execute repository tests.

For maintained product instructions, see the canonical [demo guide](https://github.com/raazlehra/Repomind/blob/main/docs/DEMO.md) and [sanitized sample test-impact report](https://github.com/raazlehra/Repomind/blob/main/docs/SAMPLE_TEST_IMPACT_REPORT.md).

Do not show private source, private repository URLs, secrets, credentials, customer information, local user paths, or sensitive architecture details in public demos.
