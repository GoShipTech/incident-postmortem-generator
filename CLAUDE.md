# Incident Postmortem Generator

## Goal
After an outage, someone has to write the postmortem. It takes 2 hours of collecting Slack messages, PagerDuty alerts, and deployment logs. Nobody wants to do it.

## Requirements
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

## Approach
1. Read all requirements
2. Pick tech stack
3. Set up project
4. Build core feature first
5. Add supporting features
6. Polish UI/UX
7. Test edge cases

## When Done
Ask if the user wants to call `goship_complete` to submit.
