# alert-rule-audit

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check alert-rule-audit`. This repository is archived.

Audit alert rules for noise, missing runbooks, and weak severity.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-runbook` | high | Paging alert has no runbook | Attach a runbook with diagnosis and rollback steps |
| `short-window` | medium | Alert window may be too short | Use a longer window or burn-rate style condition |
| `weak-severity` | low | Alert severity may be too weak for paging | Check that severity matches user impact |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/alert-rule-audit.git
cd alert-rule-audit
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
alert HighErrors severity warning for 1m runbook missing threshold any
```

```bash
alert-rule-audit examples/sample.txt
```

```text
# alert-rule-audit report

Risk level: **high**
Risk score: `8`
Records scanned: `1`

## Findings

- **high** `missing-runbook` in `line:1`: paging alert has no runbook
  Recommendation: Attach a runbook with diagnosis and rollback steps.
- **medium** `short-window` in `line:1`: alert window may be too short
  Recommendation: Use a longer window or burn-rate style condition.
```

A record that passes every check looks like this:

```text
alert CheckoutErrors severity page for 10m runbook https://runbooks/checkout
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/alert_rule_audit/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
