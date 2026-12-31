# Error Codes

Every failure prints a message to stderr beginning `Error:` (one line, except
exit 5, whose message adds the install command on a second line), then exits
with the code below. Progress lines (`[INFO]`) also go to stderr; match on the
`Error:` line's text, where `<...>` marks the variable part.

## Exit 1 — invalid arguments

| stderr message | Remediation |
|----------------|-------------|
| `Error: Python 3.10+ required. Detected: <version>` | Run with Python 3.10 or later (see SKILL.md Step 0). |
| `Error: <argparse message>` (after a usage line) | A flag is missing, misspelled or has an invalid value. Run `assess.py assess --help`. |
| `Error: Output directory '<path>' is not an absolute path.` | Pass an absolute path, or one that starts with `~`. |
| `Error: Could not find the home folder that <flag> '<value>' names.` | The value starts with `~name` for a user that does not exist. Use `~/` or an absolute path. |
| `Error: Could not create output directory '<path>': <reason>.` | Check the path and its parent's permissions. The directory and its parents are created automatically. |
| `Error: Output directory '<path>' is not a directory.` | The path names an existing file. Choose another `--output-dir`. |
| `Error: Output directory '<path>' is not writable.` | Choose a directory the current user can write to. |
| `Error: Output directory '<path>' is writable by other users. ...` | Another user could rename or replace the reports there. Choose a directory only you can write to, such as `~/graviton-assessment`. |
| `Error: --log-file must sit inside --output-dir (<dir>); got <path>` | Give `--log-file` a bare name, or a path directly in `--output-dir` (not a subfolder of it), or omit it. |
| `Error: --log-file must end in .log; got <name>` | Use a name that ends in `.log`, or omit `--log-file`. |
| `Error: Cannot create the log file <path>: <reason>. An existing file is never replaced: ...` | Pass a `--log-file` name that does not exist yet, or omit it. |
| `Error: Invalid --start-date: '<value>'. Expected format: YYYY-MM-DD` (or `--end-date`) | Use `YYYY-MM-DD`. |
| `Error: Invalid date range: --start-date (<start>) must be before --end-date (<end>) — <detail>.` | The range is start-inclusive and end-exclusive, so the dates cannot be equal or reversed. |
| `Error: Invalid date range: --end-date (<end>) is after today (<today>) — Cost Explorer has no usage after today, so the monthly averages would be understated. ...` | Cost Explorer has no data after today, and the period's length divides every monthly figure. Use today or an earlier date. |
| `Error: Invalid --customer: value exceeds 128 characters (got <n>).` | Shorten the name. |
| `Error: Invalid --customer: control characters and line breaks are not allowed.` | Pass the name on one line, in single quotes (see SKILL.md Step 2). |
| `Error: Invalid --services: '<value>'. Allowed values: ec2, rds, elasticache, opensearch` | Use a comma-separated subset of the allowed values. |
| `Error: Unable to classify instance type: '<type>'` (`classify` subcommand) | The string is not an instance type the classifier recognises, e.g. `u-6tb1.metal`. Check the spelling; hyphenated high-memory types are not parsed. |

Running `assess.py` with no subcommand prints the help to stderr and also exits 1.

## Exit 2 — credentials

| stderr message | Remediation |
|----------------|-------------|
| `Error: No AWS credentials found. Run ...` | Run `cd ~; aws sso login` (`aws configure sso` to create a profile first), or set `AWS_PROFILE` to a profile that assumes a read-only role. |
| `Error: AWS credentials expired. Run ...` | Run `cd ~; aws sso login` or refresh the session. |
| `Error: AWS credentials invalid. Run ...` | Sign in again with `cd ~; aws sso login`, or check that `AWS_PROFILE` names the intended profile. |
| `Error: AWS access denied. Check IAM permissions.` | STS `GetCallerIdentity` was denied. Use credentials whose policy allows it (see the README's IAM section). |
| `Error: AWS credential check failed: <error code>` | STS returned another error; the code names it. |
| `Error: Credential verification failed: <details>` | An unexpected error during the STS check; account ids and ARNs are redacted from the details. |

## Exit 3 — network

| stderr message | Remediation |
|----------------|-------------|
| `Error: Network error: unable to reach AWS. Check internet connectivity and proxy settings.` | Check connectivity, proxy settings and any firewall rule for the AWS endpoints listed in the README. |

## Exit 4 — pipeline

| stderr message | Remediation |
|----------------|-------------|
| `Error: Assessment failed: No reservation coverage data. First failures: <errors>` | Reservation coverage, which supplies each row's engine and tenancy, returned nothing because Cost Explorer requests failed. The first errors name the cause; the run log lists every failure. An `AccessDeniedException` naming a `ce:` action is a missing permission (see the README's IAM section). An error saying the user or account is not enabled for Cost Explorer is not an IAM problem: Cost Explorer has never been enabled for the account (open it once in the Billing and Cost Management console, then wait up to 24 hours for data), or the management account has not allowed member accounts to use it. |
| `Error: Assessment failed: No usage for <start>..<end> (end date exclusive): the Cost Explorer requests succeeded but returned nothing. Check the date range.` | The requests succeeded but the period had no instance usage. Check the date range (the end date is exclusive) and that the account had compute usage. |
| `Error: Assessment failed: No classifiable instances in data.` | Usage exists but none of it is an instance type the skill assesses. |
| `Error: Assessment failed: CE data pull failed: <error>` | A Cost Explorer call failed outright; the error names it. `AccessDeniedException` for a `ce:*` action is a missing permission; "not enabled for Cost Explorer" means Cost Explorer is off for the account, or member access is off in the management account (see the row above). |
| `Error: Assessment failed: <details>` | Any other pipeline failure; check the run's `assessment-<timestamp>.log` in `--output-dir`. |
| `Error: Failed to write assessment result: <details>` | Check free space and permissions in `--output-dir`. In a shared directory, a file of the same name that another user created, or a hard link, is refused: choose a directory only you can write to. |
| `Error: Report generation failed: <details>` | The JSON result was written; the reports were not. Check `assessment-<timestamp>.log`. |

## Exit 5 — missing dependency

| stderr message | Remediation |
|----------------|-------------|
| `Error: boto3 is required but not installed. Install it into this interpreter with: <command>` | Run the printed command as is, including the change of folder at its start. If pip answers `externally-managed-environment` or `Permission denied`, use the virtual environment in SKILL.md, Step 0. Not a credential problem — a bare `pip install` may target a different interpreter. |

## Warnings (exit 0)

A run that succeeds can still print these to stderr. They mean the figures are
over- or understated or less accurate, so read them before quoting a result.

| stderr text | Meaning |
|-------------|---------|
| `Warning: --start-date <date> is about <n> months back. ...` | Cost Explorer shows the current month and the last 13 months by default; the run may return partial usage. |
| `Warning: output directory '<path>' is owned by another user, ...` | That user can read and replace the reports. Choose a directory you own, such as `~/graviton-assessment`. |
| `WARNING — incomplete Cost Explorer data; spend may be understated, savings over- or understated` | One or more Cost Explorer pulls failed: spend from the failed pull is missing, RDS rows that lost their engine are left unpriced, EC2 rows that lost their tenancy are priced at shared rates, and EC2 RI spend whose class was not read is treated as movable. The stdout summary has `data_complete: false` and lists them in `failed_pulls`. Re-run. |
| `PRICING WARNING — results may be inaccurate (pricing_source=<source>)` | Live Pricing API rates were unavailable; unpriced instance types are excluded from the savings. Allow the Pricing API's `GetProducts` call (see the README's IAM section) and re-run. |

## Parameters

### `assess` Subcommand

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `--start-date` | string (YYYY-MM-DD) | First of last month | Start of the analysis period (inclusive) |
| `--end-date` | string (YYYY-MM-DD) | First of current month | End of the analysis period (exclusive) |
| `--services` | string (comma-separated) | All services | Filter: `ec2`, `rds`, `elasticache`, `opensearch` |
| `--output-dir` | string (path) | **Required** | Directory for assessment JSON and reports. Created if absent, including parent directories; must be absolute, and a leading `~` is expanded |
| `--customer` | string | Empty | Customer name for the report header: at most 128 characters, no line breaks or control characters. Pass it in single quotes |
| `--log-file` | string (path) | `<output-dir>/assessment-<timestamp>.log` | Log destination; must sit directly in `--output-dir`, not in a subfolder, end in `.log`, and not exist yet |
| `--graviton-generation` | string | `next-gen` | Generation the savings are computed for and the HTML opens on: `next-gen` (n+1 from current) or `graviton2`–`graviton5` for the whole fleet |
| `--nih-reduction` | float | `10` | Where the HTML performance-uplift slider opens, clamped to [0, 40]; 10 is the Graviton Savings Dashboard's `EC2EfficiencyGain` default. Applied flat to the HTML headline only, so by default the HTML headline is higher than stdout and Markdown, which stay price-only. `0` makes all three match |

### `classify` Subcommand

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `instance_type` | string (positional) | **Required** | Instance type to classify (e.g., `m5.xlarge`) |
| `--service` | string | `ec2` | Service context: `ec2`, `rds`, `elasticache`, or `opensearch` |

## IAM Permissions

The required and optional actions, and a ready-made policy, are in the README's
[Minimum IAM Policy](../README.md#minimum-iam-policy) section. All of them are
read-only.
