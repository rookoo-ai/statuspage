---
name: upptime-maintenance
description: >-
  Schedule Upptime maintenance windows via GitHub Issues with the maintenance
  label on rookoo-ai/statuspage. Use when the user asks for scheduled
  maintenance, a planned outage, maintenance window, expectedDown, or to
  announce upcoming downtime on the status page.
---

# Upptime scheduled maintenance

Scheduled maintenance on [status.rookoo.ai](https://status.rookoo.ai) is a GitHub Issue in `rookoo-ai/statuspage` with the `maintenance` label and a mandatory HTML metadata comment. Docs: https://upptime.js.org/docs/scheduled-maintenance

## Repo context

| Field | Value |
| --- | --- |
| Repo | `rookoo-ai/statuspage` |
| Status site | https://status.rookoo.ai |
| Label | `maintenance` (required) |
| Template | `.github/ISSUE_TEMPLATE/maintainance-event.md` |

### Monitored services → slugs

Use these **slugs** (not display names) in `expectedDown` / `expectedDegraded`:

| Name | Slug | URL |
| --- | --- | --- |
| Application | `application` | https://app.rookoo.ai/api |
| API | `api` | https://app.rookoo.ai/api |
| Corporate Website | `corporate-website` | https://rookoo.ai/ |

## Required metadata

Put this HTML comment at the **top** of the issue body:

```html
<!--
start: 2026-12-03T13:00:00Z
end: 2026-12-03T14:00:00Z
expectedDown: application, api
-->
```

| Key | Required | Notes |
| --- | --- | --- |
| `start` | Yes | ISO-8601 datetime (prefer UTC with `Z`) |
| `end` | Yes | ISO-8601 datetime; Upptime auto-closes the issue at `end` |
| `expectedDown` | No | Comma-separated slugs; Upptime will **not** open incident issues if those endpoints go down during the window |
| `expectedDegraded` | No | Comma-separated slugs; same suppression for degraded checks |

Omit `expectedDown` / `expectedDegraded` only when monitors should still page/incident during the window.

## Create maintenance

Confirm with the user before creating:

1. Public title
2. `start` / `end` (timezone → convert to UTC)
3. Which services may go down or degrade (map to slugs)
4. Customer-facing description

```bash
gh issue create \
  --repo rookoo-ai/statuspage \
  --title "[Scheduled Maintenance] <short public title>" \
  --label "maintenance" \
  --body "$(cat <<'EOF'
<!--
start: <ISO-START>
end: <ISO-END>
expectedDown: <slug, slug>
-->

**Scheduled maintenance**

<Who/what/when/where/why — public wording>

**Impact**: <what customers may notice>
**Window**: <human-readable local time + UTC>
EOF
)"
```

After create, optionally pin for visibility:

```bash
gh issue pin <number> --repo rookoo-ai/statuspage
```

## Update or cancel

```bash
# Progress update (shows on the status page)
gh issue comment <number> --repo rookoo-ai/statuspage --body "Maintenance started. <status>."

# Cancel before end: close the issue (and unpin if pinned)
gh issue close <number> --repo rookoo-ai/statuspage --comment "Cancelled: <reason>."
```

To change `start`/`end`/`expectedDown`, edit the issue body (metadata must stay at the top):

```bash
gh issue view <number> --repo rookoo-ai/statuspage --json body
gh issue edit <number> --repo rookoo-ai/statuspage --body "$(cat <<'EOF'
<!--
start: <NEW-START>
end: <NEW-END>
expectedDown: <slugs>
-->

...rest of public description...
EOF
)"
```

## Checklist

```
- [ ] start and end are ISO-8601 UTC
- [ ] end is after start
- [ ] Label is exactly `maintenance`
- [ ] expectedDown / expectedDegraded use repo slugs (application, api, corporate-website)
- [ ] HTML comment is the first content in the body
- [ ] Returned issue URL to the user
```

## Notes

- Ongoing and past maintenance both appear on the status website; closing early removes it from active maintenance.
- For unplanned outages, use the `upptime-incident` skill — do not misuse `maintenance`.
