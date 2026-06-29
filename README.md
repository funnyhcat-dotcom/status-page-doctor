# status-page-doctor

[![CI](https://github.com/funnyhcat-dotcom/status-page-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/funnyhcat-dotcom/status-page-doctor/actions/workflows/ci.yml)
[![runtime](https://img.shields.io/badge/runtime-node%2018%2B-brightgreen)](https://nodejs.org/)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`status-page-doctor` is a zero-dependency CLI that audits incident and status page updates before customers read them.

It checks for:

- current status such as investigating, identified, monitoring, or resolved
- clear customer impact and affected components
- start time and latest update time
- concrete next-update time
- mitigation, workaround, failover, rollback, or recovery details
- support/contact channel
- strict-mode timeline, severity, owner/incident commander, and RCA follow-up

## Quick start

```bash
npx status-page-doctor incident-update.md --profile strict --fail-on-warning
```

## CLI

```text
status-page-doctor <update.md> [options]

Options:
  --profile <basic|strict>       Audit profile (default: basic)
  --format <text|json|markdown>  Output format (default: text)
  --fail-on-error                Exit non-zero when errors are found
  --fail-on-warning              Exit non-zero on warnings or errors
```

## Why people use it

During incidents, teams write vague updates like “we are investigating and will update soon.” Customers need concrete impact, timing, affected services, mitigation, and when they will hear from you again. This tool catches weak updates before they go public.

## Exit codes

- `0`: audit completed and passed selected failure mode
- `1`: audit completed but failed `--fail-on-error` or `--fail-on-warning`
- `2`: invalid CLI usage or unreadable file
