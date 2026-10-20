# Scanning

`baryovm scan` runs the [OWASP ZAP](https://www.zaproxy.org/) baseline against a deployed site and
lists what it finds, worst first.

The baseline is passive. ZAP crawls the target and reports what it sees: missing headers, weak
cookies, information leaks. It sends no attack payloads. Scan only sites you are authorised to reach.

## Run it

```sh
baryovm scan --url https://staging.example.com
baryovm scan --url https://staging.example.com --fail-on medium
```

It needs Docker on the machine that runs it, because ZAP runs in the `zaproxy/zap-stable:2.17.0`
image there. This is the one BaryoVM command that uses local Docker. It does not use a VM or SSH.

| Flag | Default | |
| --- | --- | --- |
| `--url` | required | the target to scan |
| `--fail-on` | `high` | exit non-zero when a finding is at or above this severity: `high`, `medium`, `low` or `informational` |
| `--timeout` | `600` | seconds before the scan is killed inside its container |

An unknown `--fail-on` value is an error, so a typo does not turn the gate off. Without `--fail-on`
the gate is `high`, not off.

## Read the result

Each finding has a name, a severity, a count and, when ZAP gives them, the CWE, the solution and the
URLs. Under `-o json` the report is in `data`:

```json
{
  "ok": false,
  "action": "scan",
  "message": "3 findings (1 medium, 2 low)",
  "data": {
    "target": "https://staging.example.com",
    "findings": [ { "name": "...", "severity": "medium", "count": 4 } ],
    "counts": { "medium": 1, "low": 2 }
  },
  "error": "..."
}
```

`ok` is false when a finding is at or above `--fail-on`, and the exit code is 1. A scan that could
not run, for example because Docker is not available, also exits 1, with `ok` false and no report.

## In CI

Deploy to staging, scan it, and promote only if the scan passes. BaryoVM ships a composite GitHub
Action that downloads a release, checks its checksum and runs one command:

```yaml
- uses: BaryoDev/BaryoVM@v0.5.0
  with:
    command: scan --url https://staging.example.com --fail-on medium
```

- `command` is the baryovm command and its flags. It is split on whitespace and not evaluated by a
  shell, so quotes and `$vars` in it are literal.
- `version` picks the release to install. It defaults to the latest release.
- `scan` needs Docker on the runner. Check that your runner image has it.

The action runs on Linux runners. For another CI system, install the binary from a release archive
(see [Installation](Installation)) and run the same command.

The action runs any baryovm command, not only `scan`. A deploy or release from CI also needs the
host key pinned first. See [Concepts](Concepts) and [Troubleshooting](Troubleshooting).
