# Incident Postmortem Generator

**Difficulty:** MID | **[GoShip Challenge](https://www.goship.tech/challenges/incident-postmortem-generator)**

## The Problem

After an outage, someone has to write the postmortem. It takes 2 hours of collecting Slack messages, PagerDuty alerts, and deployment logs. Nobody wants to do it.

## What to Build

Build an AI that generates structured postmortems from your incident timeline.

## Requirements
- Paste Slack messages, alerts, or timeline
- AI identifies: what happened, root cause, impact, timeline
- Generate structured postmortem (Summary, Timeline, Root Cause, Impact, Action Items)
- Editable template
- Export as Markdown, PDF, or Notion page
- Action items tracker

## Bonus
- Severity classification
- Similar past incidents detection
- Integration with PagerDuty/OpsGenie

## Quick Start

```bash
git clone https://github.com/GoShipTech/incident-postmortem-generator.git
cd incident-postmortem-generator
claude
```

Then tell Claude: *"Read the CLAUDE.md and help me build this."*

Use any tech stack. AI tools encouraged.

---

*Part of the [GoShip Shipyard](https://www.goship.tech/challenges).*
