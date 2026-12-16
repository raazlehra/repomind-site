# Lehraz Atlas Free v2.0.0b15 Demo Commands

Use a disposable polyglot repository or shallow public checkout that is safe to show. Let the tool report real repository-specific output; do not invent benchmark numbers.

On the published `v2.0.0b15` wheel, run `lehraz-atlas` (`repomind` remains compatible):

```bash
lehraz-atlas init
lehraz-atlas context "LedgerController balance and tests" --budget 1500 --format json
lehraz-atlas symbol LedgerController --format json
lehraz-atlas dependencies java/src/main/java/com/demo/LedgerController.java --format json
lehraz-atlas impact java/src/main/java/com/demo/LedgerService.java --format json
lehraz-atlas test-impact java/src/main/java/com/demo/LedgerService.java --format json
python -m repomind.worker_discovery --help
```

The `v2.0.0b15` demo (`assets/demo/lehraz-atlas-demo.mp4`) uses a controlled synthetic polyglot fixture containing Python, TypeScript, Go, Kotlin, Java (`LedgerService.java`, `LedgerController.java`, `LedgerControllerTest.java`), and C# source and test files.

`test-impact` returns recommended commands (`mvn test`, `dotnet test`, `python -m pytest`) as data and does not execute repository tests.

For maintained product instructions, see the canonical [demo guide](https://github.com/raazlehra/lehraz-atlas/blob/main/docs/DEMO.md) and [sanitized sample test-impact report](https://github.com/raazlehra/lehraz-atlas/blob/main/docs/SAMPLE_TEST_IMPACT_REPORT.md).

Do not show private source, private repository URLs, secrets, credentials, customer information, local user paths, or sensitive architecture details in public demos.
