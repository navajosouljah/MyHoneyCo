# Appointment Confirmation Report — Reference Data

> Source: ASAAR Medical Automation Playbook (Viktor AI, April 2026)

## Google Calendars

| Calendar | ID |
|----------|----|
| Primary | `asaaracoreach@gmail.com` |
| Secondary | `31ca7cfac80e274...cefe6ea@group.calendar.google.com` |

> Note: Secondary calendar ID is truncated in the playbook. Full ID needed for API access.

## Setter Email → Slack Mapping

| Name | Email | Slack ID |
|------|-------|----------|
| Kenneth Wagner | kenneth.wagner@asaarmedical.com | U0A8GPZSQ6B |
| Robert Jones | robert@asaarmedical.com | U0783UD2DLY |
| Joaquin Bello | joaquin@asaarmedical.com | U077350K4BU |
| Alek Gilmore | alek.gilmore@asaarmedical.com | U095XDF9MTP |
| Maria Lopez | maria@asaarmedical.com | U077067H3FF |
| Tatiana Jaramillo | tatiana@asaarmedical.com | U0A826WPZM1 |
| Natasha Erica Ellis | natasha@asaarmedical.com | U0AH53N438Q |

## Non-Setter ASAAR Emails (exclude from setter detection)

willie@, jjgilmore@, jj.gilmore@, jj@, acoreach@asaarmedical.info,
asaaracoreach@gmail.com, mreed@, sandra.montes@, maria.repuelo@,
jackie.duong@, kayla@, tushar@, tiana@, yuliya.gaidai@, bhuvana.satla@

## Key People

| Person | Role | Slack ID |
|--------|------|----------|
| JJ Gilmore | Sales Director (always in setter DMs) | U06MSBTR737 |
| Willie Taula | Sales Manager/Closer (always in setter DMs) | U075GPA0456 |
| Sandra Montes | VA Admin | U0A6E20HUCD |
| Apple Maria Repuelo | VA Admin | U0ADXV56B4Y |
| Alek Gilmore | Setter / Team | U095XDF9MTP |

## Slack Channels

| Channel | ID | Purpose |
|---------|----|---------|
| #victor-automations | `C0AQS3TLGFK` | Bot posts daily report here for team review |
| #confirmed-appointments | `C07810AUVJ5` | Team copies finalized report here |
| #va-admin | `C0AA1CRC4QK` | Nudge messages for missing outcomes |
| #closer-chat | `C0AQXQ3RLKB` | Post-call outcomes & follow-up reminders |

## Calendar Event Title Format

```
(N-CLIENT) Status // Provider Name - ASAAR Medical's ACO REACH
```

### Parsing Rules

- **N** = Meeting number (1 = 1st, 2 = 2nd, etc.)
- **CLIENT** = Client partner code after the dash:
  - `LEAD` — General lead
  - `SMD` — Signature MD
  - `CCNC` — CCNC
  - `Atlas` — Atlas
  - `Target` — Target Health
- **Status** = Keywords between `)` and `//`:
  - `FPQL` — Full Presentation Qualified Lead (showed + completed)
  - `FPQL-FAB` — FPQL + First Appointment Bonus (showed within 2 weeks)
  - `SHOW` — Showed, full presentation
  - `FP` — Full presentation
  - `Resched` — Rescheduled
  - `Cancel` / `Canceled` — Cancelled (exclude from count)
  - `Demo Complete` / `Done` — Demo completed
  - `Contract Review` / `Complete` — Contract review
  - `Follow Up` — Follow-up meeting
  - `No Show` — Provider didn't show up
  - `NI` — Not Interested
  - `DQ` — Disqualified (e.g., sold practice)
  - `PP` — Partial Presentation

### Outcome Keywords & Sentiment

| Keyword | Meaning | Tone |
|---------|---------|------|
| FPQL | Full Presentation Qualified Lead | Positive |
| FPQL-FAB | FPQL + First Appointment Bonus | Very Positive |
| SHOW | Provider showed, full presentation | Positive |
| FP | Full Presentation | Positive |
| Demo Done | Demo was completed | Positive |
| Contract Review | Contract review meeting | Positive |
| No Show | Provider didn't show up | Negative |
| Cancel | Meeting was cancelled | Negative |
| Reschedule | Meeting was rescheduled | Neutral |
| NI | Not Interested | Negative |
| DQ | Disqualified | Neutral |
| PP | Partial Presentation | Neutral |

### Meeting Type Derivation

| Status/Context | Type Label |
|----------------|------------|
| Meeting #1, no special status | Initial Presentation |
| Meeting #2+, no special status | Follow-up |
| Status contains "Demo" | Demo |
| Status contains "Contract" | Contract Review |
| Status contains "Follow Up" | Follow-up |

## Filter Rules

- **Exclude**: "Out of Office", "Busy" blocks, cancelled/canceled events
- **Deduplicate**: LEAD-prefix tracking events (same appointment, same start time)
- **Flag**: Same provider appearing at different times (potential duplicate)
- **Calendar filters**: Must have "ASAAR" in title, must have dateTime (not all-day), default color

## Report Format

Post to `C0AQS3TLGFK`, grouped by setter:

```
:calendar: *Appointment Report — {Day}, {Month} {Date}, {Year}*
---

:bust_in_silhouette: *Setter Name — N appointments*

:one: *TIME EST — Provider Name*
• *Meeting #:* Nth | *Client:* [LEAD/SMD/CCNC/Atlas/Target]
• *Type:* [Initial Presentation / Follow-up / Demo / Contract Review]
• *History:* (if 2nd+) Brief note — e.g. "1st meeting 3/26 — FPQL (showed, full presentation)"
• *Purpose:* What to expect in this meeting

---
:bar_chart: *Total: N appointments* | Please review and post in <#C07810AUVJ5>
```

## Automation Schedules (All 7 from Viktor Playbook)

| # | Automation | Schedule | Cron | Channel |
|---|-----------|----------|------|---------|
| 1 | Same-Day Appointment Report | 7 AM ET Mon-Fri | `0 11 * * 1-5` (UTC) | C0AQS3TLGFK |
| 2 | Next-Day Appointment Report | 1 PM ET Mon-Fri | `0 17 * * 1-5` (UTC) | C0AQS3TLGFK |
| 3 | Close Outcome Tracker | Every 20 min 9-5 ET | `*/20 13-21 * * 1-5` (UTC) | C0AA1CRC4QK |
| 4 | Post-Call Form Notifications | Every 3 min 9-7 ET | `*/3 13-23 * * 1-5` (UTC) | Group DMs + C0AQXQ3RLKB |
| 5 | Follow-Up Reminders | 8 AM & 3 PM ET | `0 12,19 * * 1-5` (UTC) | C0AQXQ3RLKB |
| 6 | Setter Morning Report | 8 AM ET Mon-Fri | `0 12 * * 1-5` (UTC) | Group DMs |
| 7 | Heartbeat | 4x daily | `13 15,18,21,0 * * *` (UTC) | Various |
