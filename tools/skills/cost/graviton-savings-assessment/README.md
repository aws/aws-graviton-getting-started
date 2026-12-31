# Graviton Savings Assessment Skill

An agent skill that assesses AWS compute fleets for AWS Graviton (ARM64) migration opportunities. It classifies instance types across the four instance-based services it assesses (EC2, RDS, ElastiCache and OpenSearch; Graviton also runs Lambda, Fargate, EMR, MSK and more, which this skill does not cover), estimates cost savings using real AWS pricing, and produces shareable migration reports.

> **Note:** This is sample code, for non-production usage. You should work with your security and legal teams to meet your organizational security, regulatory and compliance requirements before deployment.

## Before you run it

The skill is provided as is, for savings assessment, without warranty, under the licenses of the [aws-graviton-getting-started](https://github.com/aws/aws-graviton-getting-started) repository (see [LICENSE-SUMMARY](https://github.com/aws/aws-graviton-getting-started/blob/main/LICENSE-SUMMARY)). Check its figures before you rely on them. Your AI assistant runs its script in your shell, with your AWS credentials and network access:

- Every AWS call it makes is read-only: Cost Explorer, Savings Plans, the Price List API, STS, and the EC2, RDS, ElastiCache and OpenSearch describe APIs. It changes nothing in the account.
- Cost Explorer bills each request: a run costs about $0.25 (see [Cost of Running](#cost-of-running)), billed to the account whose credentials run it.
- It writes its reports, its result JSON and its run log to the `--output-dir` you choose, readable only by you, and caches public AWS price files in `~/.cache/graviton-savings-assessment/` (or under `$XDG_CACHE_HOME`).
- It needs no project: it reads your AWS account, not your code. Start your assistant in a folder of your own, not in a repository you did not write or do not trust, such as a fork or someone else's pull request. The skill's commands run from a neutral folder so that files in the current one do not affect them, but your assistant still reads those files. Install the skill in your user-level skills folder: a copy inside a repository is only as trustworthy as that repository.

## How It Works

When activated, the skill:
1. Pulls fleet usage data from AWS Cost Explorer (last full month by default; every figure is a monthly average over the period)
2. Classifies every instance type by architecture, generation, and Graviton eligibility
3. Identifies upgrade targets (current-gen → next-gen Graviton) per instance, checked against the instance families AWS sells
4. Fetches real On-Demand, Reserved Instance and Savings Plans pricing; instance types that cannot be priced are excluded from the savings, never estimated into them
5. Optionally queries engine versions (RDS, ElastiCache, OpenSearch) for readiness checks
6. Generates a scored assessment with phased migration plan and detailed reports

Savings are estimates: amortized spend (usage charges only, before credits,
refunds and other billing adjustments), compared with public Graviton rates at
the same purchase terms where a matching rate exists. stdout and the Markdown
report are price-only, assuming a same-size Graviton instance does the same
work. The HTML headline also applies an assumed 10% performance uplift by
default, the same default as the Graviton Savings Dashboard's
[`EC2EfficiencyGain`](https://github.com/aws-solutions-library-samples/cloud-intelligence-dashboards-framework/blob/main/dashboards/graviton-savings-dashboard/graviton_savings_dashboard-definition.yaml) parameter (`--nih-reduction 0` turns it off). Validate the figures with workload benchmarks before quoting them.

The agent invokes a Python CLI under the hood — no user interaction with the CLI is required.

## Quick Start

Install the skill into your assistant's skills folder. See the
[Agent Skills catalogue](https://github.com/aws/aws-graviton-getting-started/blob/main/tools/skills/README.md#how-to-install) for every platform
(set `CATEGORY=cost` and `SKILL=graviton-savings-assessment`). For Claude Code:

```bash
(
  CATEGORY=cost
  SKILL=graviton-savings-assessment
  SRC="tools/skills/$CATEGORY/$SKILL"
  DEST=~/.claude/skills
  TMP="$(mktemp -d)" && trap 'rm -rf "$TMP"' EXIT || exit 1
  git clone --quiet --depth 1 --filter=blob:none --sparse \
      https://github.com/aws/aws-graviton-getting-started.git "$TMP" &&
    git -C "$TMP" sparse-checkout set "$SRC" &&
    [ -f "$TMP/$SRC/SKILL.md" ] ||
    { echo "Could not fetch $SRC; nothing was installed or removed." >&2; exit 1; }
  echo "installing $SKILL from commit $(git -C "$TMP" rev-parse HEAD)"
  mkdir -p "$DEST" && rm -rf "$DEST/$SKILL" && cp -R "$TMP/$SRC" "$DEST/"
)
```

Then install the Python dependency through the interpreter that will run the skill:

```bash
(cd / && python3 -I -m pip install -r ~/.claude/skills/graviton-savings-assessment/scripts/requirements.txt)
```

```powershell
# Windows
Push-Location $HOME -ErrorAction Stop; py -3 -I -m pip install -r "$HOME\.claude\skills\graviton-savings-assessment\scripts\requirements.txt"; Pop-Location
```

Keep the `cd /` and the full path: pip also reads files in the folder it is started from.

Use `<python> -I -m pip`, not a bare `pip`: on a machine with several Pythons, `pip` often
installs into a different one. The skill's first step also checks this and tells the agent
how to fix it.

If pip refuses with `externally-managed-environment` (PEP 668: recent Homebrew and Linux
distribution Pythons) or `Permission denied`, use a virtual environment and run the skill with its Python:

```bash
(cd / && python3 -I -m venv ~/.venvs/graviton-assessment &&
  ~/.venvs/graviton-assessment/bin/python -I -m pip install -r ~/.claude/skills/graviton-savings-assessment/scripts/requirements.txt)
```

```powershell
# Windows
Push-Location $HOME -ErrorAction Stop; py -3 -I -m venv "$HOME\.venvs\graviton-assessment"; & "$HOME\.venvs\graviton-assessment\Scripts\python.exe" -I -m pip install -r "$HOME\.claude\skills\graviton-savings-assessment\scripts\requirements.txt"; Pop-Location
```

If you ran an earlier version of this skill inside a repository you do not trust, delete
`~/.venvs/graviton-assessment` and create it again with the commands above. If boto3 went into
another interpreter, reinstall it there.

Sign in with temporary AWS credentials (`(cd / && aws sso login)`, or an `AWS_PROFILE` that assumes a
read-only role with the [permissions below](#iam-permissions-required)), then ask your AI assistant:

> Estimate my Graviton savings

## Skill Files

[summaries.md](https://github.com/aws/aws-graviton-getting-started/blob/main/tools/skills/cost/graviton-savings-assessment/summaries.md) is the canonical index of every file in this skill, with its
purpose and when it is read. Start at [SKILL.md](https://github.com/aws/aws-graviton-getting-started/blob/main/tools/skills/cost/graviton-savings-assessment/SKILL.md): it routes to everything else at
the step that needs it.

## Compatibility

- **Operating systems:** macOS, Linux, Windows (anywhere Python 3.10+ and boto3 run)
- **AI assistants:** Any agent supporting the agentskills.io spec (Kiro, Claude Code, Cursor, Windsurf, Copilot, Gemini CLI, OpenAI Codex)
- **AWS regions:** Works with any account in the commercial AWS partition (`aws`); Cost Explorer data is global, pricing is resolved per-region based on the customer's fleet. AWS GovCloud (US) and the China regions are not supported: the Cost Explorer, Pricing and Savings Plans clients use the commercial `us-east-1` endpoints, so every request fails there
- **No MCP server required** — The skill runs a local Python script directly, no server process needed

## What It Produces

| Output | Description |
|--------|-------------|
| **Markdown report** | Price-only summary: executive summary, service breakdown, top opportunities, migration waves, engine readiness. No per-type inventory or Not Eligible list: see the HTML report and the CSV |
| **HTML report** | Everything in the Markdown plus the full fleet inventory, the Not Eligible list, Data Quality notes and the performance-adjusted headline (10% uplift by default, `--nih-reduction`), as a self-contained shareable page with collapsible sections |
| **JSON assessment** | Complete structured data — classified fleet, scoring, migration plan, engine readiness, pricing metadata. For programmatic consumption or custom reporting |
| **Validation CSV** | Flat file with one row per instance type — cost, pricing, savings by generation, purchase type breakdown. For spreadsheet analysis |
| **Compact JSON summary** | Key KPIs returned to the agent: total cost, Graviton %, estimated savings, pricing source, output paths |

## Prerequisites

- **Python 3.10+**
- **boto3** (the only external dependency)
- **Valid AWS credentials** with the permissions listed below
- **Cost Explorer enabled** for the account. It is off until someone opens Cost
  Explorer in the Billing and Cost Management console once, and data can take up
  to 24 hours to appear after that. In an organization, the management account
  must also allow member accounts to use Cost Explorer (Cost Management
  preferences) before a member account can run the assessment.

## Cost of Running

Cost Explorer API requests are billed at $0.01 each
([Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)),
to the account whose credentials run the assessment. A run makes about 25
requests (8 usage summary, 4 reservation coverage, 4 reservation utilization,
4 Savings Plans, 4 Spot, and 1 Savings Plans utilization when EC2 rows have
Savings Plan spend; fewer with `--services`), plus one per extra page of results on large fleets, so it
costs about $0.25 plus $0.01 per extra page. The Pricing, Savings Plans and describe APIs
it also calls are free.

## IAM Permissions Required

The skill performs exclusively **read-only** operations. Required actions:

| Action | Purpose |
|--------|---------|
| `ce:GetReservationCoverage` | Instance usage data from Cost Explorer |
| `ce:GetCostAndUsage` | Cost and usage metrics for fleet classification |
| `ce:GetReservationUtilization` | RI utilization for purchase-type attribution |
| `pricing:GetProducts` | On-Demand pricing for savings calculations |
| `savingsplans:DescribeSavingsPlansOfferingRates` | SP rates for SP-covered instances |
| `ce:GetSavingsPlansUtilizationDetails` | Finds EC2 Instance Savings Plans, whose spend stays on its family until the plan expires (every plan in the organization when run from the management account) |
| `savingsplans:DescribeSavingsPlans` | Fallback for the same check if the call above fails (lists only the caller's own plans; without either, the report says the check was not done) |
| `sts:GetCallerIdentity` | Credential verification (fail-fast) |

**Optional** (enables precise engine readiness checks and region-accurate targets):

| Action | Purpose |
|--------|---------|
| `ec2:DescribeInstanceTypeOfferings` | Verifies Graviton targets are actually offered in each region (one cached call per region). Without it, availability is inferred from whether a price is returned, which cannot distinguish "not launched here" from "pricing lookup failed" |
| `rds:DescribeOrderableDBInstanceOptions` | Verifies RDS Graviton instance classes actually exist for each engine/region, so string-built targets that AWS does not offer (e.g. `db.r7g.32xlarge`) are replaced with the nearest real size instead of shown as phantom targets |
| `rds:DescribeDBEngineVersions` | Lists engine versions so the orderable-class lookup can be pinned to the newest few majors instead of paging every version. Without it, the lookup still runs unpinned — same result, minutes slower on engines with many versions |
| `elasticache:DescribeReservedCacheNodesOfferings` | Same real-catalog validation for ElastiCache node types |
| `rds:DescribeDBInstances` | RDS engine versions |
| `elasticache:DescribeCacheClusters` | ElastiCache engine versions |
| `es:ListDomainNames` | OpenSearch domain enumeration |
| `es:DescribeDomains` | OpenSearch engine versions |

Without the optional permissions, engine readiness checks fall back to "verify_version" (manual verification needed).

**Optional, used by the agent rather than the script:** `organizations:DescribeOrganization`
tells the agent whether the credentials belong to the management (payer) account, whose
Cost Explorer data covers the whole organization (SKILL.md, Step 1b). Without it, the agent
asks the user instead.

### Minimum IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GravitonAssessmentReadOnly",
      "Effect": "Allow",
      "Action": [
        "ce:GetReservationCoverage",
        "ce:GetCostAndUsage",
        "ce:GetReservationUtilization",
        "pricing:GetProducts",
        "savingsplans:DescribeSavingsPlansOfferingRates",
        "savingsplans:DescribeSavingsPlans",
        "ce:GetSavingsPlansUtilizationDetails",
        "sts:GetCallerIdentity"
      ],
      "Resource": "*"
    },
    {
      "Sid": "OptionalEngineVersionLookup",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstanceTypeOfferings",
        "rds:DescribeOrderableDBInstanceOptions",
        "rds:DescribeDBEngineVersions",
        "elasticache:DescribeReservedCacheNodesOfferings",
        "rds:DescribeDBInstances",
        "elasticache:DescribeCacheClusters",
        "es:ListDomainNames",
        "es:DescribeDomains"
      ],
      "Resource": "*"
    },
    {
      "Sid": "OptionalPayerAccountCheck",
      "Effect": "Allow",
      "Action": [
        "organizations:DescribeOrganization"
      ],
      "Resource": "*"
    }
  ]
}
```

> Cost Explorer, Pricing, Savings Plans and Organizations describe actions require `Resource: "*"` — they do not support resource-level permissions. This policy grants no write access to any AWS service.

## Security Posture

- **Read-only operations only** — No write, delete, or modify API calls exist in the source code
- **Fail-fast credential verification** — Validates credentials via STS before making any data calls
- **No raw stack traces exposed** — Errors are categorized and sanitized
- **One dependency** — `boto3`, the AWS SDK for Python, with its version range in `scripts/requirements.txt`; everything else is the Python standard library

## Data Privacy

- **No telemetry or phone-home behavior** — No usage metrics, analytics, update checks, or registration calls
- **Local processing only** — All classification, scoring, and report generation happens on the machine running the skill
- **No outbound calls to non-AWS endpoints** — Network traffic limited to:
  - AWS Cost Explorer (`ce.us-east-1.amazonaws.com`)
  - AWS Price List Query API (`api.pricing.us-east-1.amazonaws.com`), and the public
    price-list files (`pricing.us-east-1.amazonaws.com`) for the bulk fallback
  - AWS Savings Plans (`savingsplans.amazonaws.com`)
  - AWS STS (the regional endpoint for your configured region,
    `sts.<region>.amazonaws.com`, with current boto3)
  - AWS EC2 (`DescribeInstanceTypeOfferings`, optional target validation)
  - AWS RDS, ElastiCache, OpenSearch APIs (optional engine lookups)
  - Whatever your AWS credential source uses, such as IAM Identity Center or the EC2 instance metadata service
- **No credentials stored or logged** — Uses the existing credential chain; never writes, caches, or echoes credentials
- **No customer data retained between runs** — The local pricing cache contains only public AWS price-list data, and is kept in the user cache directory (`$XDG_CACHE_HOME/graviton-savings-assessment/`, by default `~/.cache/graviton-savings-assessment/`) rather than inside the skill folder

