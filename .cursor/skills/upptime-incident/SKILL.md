---
name: upptime-incident
description: >-
  Create and update Upptime status-page incidents via GitHub Issues on
  rookoo-ai/statuspage. Use when the user asks to open an incident, report an
  outage, post an incident update, investigate downtime, write a postmortem, or
  resolve/close a status incident.
---

# Upptime incidents

Incidents on [status.rookoo.ai](https://status.rookoo.ai) are GitHub Issues in `rookoo-ai/statuspage` with the `status` label. Updates are issue comments. Docs: https://upptime.js.org/docs/

## Repo context

| Field | Value |
| --- | --- |
| Repo | `rookoo-ai/statuspage` |
| Status site | https://status.rookoo.ai |
| Incident label | `status` |
| Auto-created labels | site slug (`application`, `api`, `corporate-website`) plus `status` |

### Monitored services → slugs

| Name | Slug | URL |
| --- | --- | --- |
| Application | `application` | https://app.rookoo.ai/api |
| API | `api` | https://app.rookoo.ai/api |
| Corporate Website | `corporate-website` | https://rookoo.ai/ |

Slugs match `.upptimerc.yml` site names (kebab-case). Read that file if services change.

## When to create vs update

| Situation | Action |
| --- | --- |
| Uptime CI already opened an issue (site down) | Find it and **comment** — do not open a duplicate |
| Partial outage, degraded UX, or anything monitors miss | **Create** a manual incident with label `status` |
| Incident is over and auto-close did not run | Comment a resolution, then **close** the issue |

Short downtime (< ~15 min) may be **deleted** by Upptime instead of closed — that is expected.

## Create a manual incident

Confirm with the user: affected service(s), title, and first update text.

```bash
gh issue create \
  --repo rookoo-ai/statuspage \
  --title "🛑 <short public title>" \
  --label "status" \
  --body "$(cat <<'EOF'
**<Investigating|Identified|Monitoring>**: <one-sentence public summary>

Affected: <Application | API | Corporate Website>
EOF
)"
```

Optional: add the site slug label(s) (`application`, `api`, `corporate-website`) when the incident is scoped to specific monitors.

Title tips:
- Prefer a clear public title (customers see it on the status page).
- Auto issues often look like `🛑 <Site> is down` — keep manual titles in the same voice.

## Update an existing incident

1. Find open incidents:

```bash
gh issue list --repo rookoo-ai/statuspage --label status --state open
```

2. Comment with a status prefix (Upptime best practice):

```bash
gh issue comment <number> --repo rookoo-ai/statuspage --body "$(cat <<'EOF'
**Investigating**: We're looking into <symptom>. Updates will follow here.
EOF
)"
```

Use these prefixes in order as the incident progresses:

| Phase | Comment pattern |
| --- | --- |
| Start | `**Investigating**: …` |
| Root cause known | `**Identified**: …` |
| Fix rolling out | `**Monitoring**: …` |
| Done (before/when closing) | `**Resolved**: …` + brief postmortem |

You may also rename the issue title once the cause is clear:

```bash
gh issue edit <number> --repo rookoo-ai/statuspage --title "🛑 <clearer public title>"
```

## Resolve / close

Auto-created downtime issues usually close when the endpoint recovers. For manual incidents (or stuck open issues):

```bash
gh issue comment <number> --repo rookoo-ai/statuspage --body "$(cat <<'EOF'
**Resolved**: <what was wrong and what fixed it>. Service is operating normally.
EOF
)"

gh issue close <number> --repo rookoo-ai/statuspage
```

## Checklist

```
- [ ] Confirmed create vs update (no duplicate open status issues for same outage)
- [ ] Label `status` present
- [ ] Public-safe wording (no secrets, no internal-only jargon)
- [ ] Posted comment with Investigating / Identified / Monitoring / Resolved
- [ ] Returned issue URL to the user
```

## Notes

- Issues may be locked to collaborators; use `gh` authenticated as a repo member.
- Do not invent root causes — ask if unknown and post **Investigating** first.
- For planned downtime, use the `upptime-maintenance` skill instead of an incident.
