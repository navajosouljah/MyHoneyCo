# Appointment Report Format

## Header
```
:clipboard: Appointments for [Day], [Date]

Hi <@U0A6E20HUCD> and <@U0ADXV56B4Y>! Here are [today's/tomorrow's] appointments.
Please review and post in #confirmed-appointments asking setters to confirm.
```

## Group by Setter (use @ mentions)
```
:bust_in_silhouette: @[Setter Name] — [X] appointment(s)
```

## Each Appointment
```
:[number]: [Time] ET — [Provider Name]
• Meeting #: [1st/2nd/3rd/Multiple prior meetings] Meeting
• Type: [Initial Presentation / Follow-Up / Demo / Contract Review]
• History: [Detailed history with dates and outcomes, or "No prior meetings on record"]
• Purpose: [Description of meeting purpose]
```

### Number Emojis
- :one: :two: :three: :four: :five: :six: :seven: :eight: :nine: :keycap_ten:

### Meeting Types
- **Initial Presentation** - First meeting, introducing ACO REACH program
- **Follow-Up** - After initial presentation, continuing discussion
- **Demo** - Product demonstration after successful first presentation
- **Contract Review** - Reviewing contract terms, moving toward signing

### History Format Examples
- "No prior meetings on record — first contact"
- "1st meeting 3/25 — FPQL (showed, full presentation completed)"
- "1st meeting 2/18 — FP Show; 2nd meeting 2/20 — Demo Done; Contract Review rescheduled 3/5"
- "Originally scheduled 3/4 — rescheduled, then no-show. Today is the first actual meeting."

## Special Sections

### Org Meetings (non-provider)
```
:office: Org Meeting (not a provider appointment):
• [Time] ET — [Organization Name] — [Description]. No setter; not a standard provider appointment.
```

### No Setter Identified
```
:bust_in_silhouette: No setter identified — [X] appointment(s)
```

## Footer
```
:pushpin: [X] appointments total ([Setter1]: X, [Setter2]: X, ...)

:warning: Note: [Any issues - duplicates, conflicts, missing setters, verification needed]
```

## Warning Notes Examples
- "Alek has two meetings at 12:30 PM simultaneously — confirm which is correct"
- "Dr. [Name] has no setter on the invite — tag the right person if needed"
- "LEAD tracking event has kenneth.wagner@asaarmedical.com; main event does not include his email — verify setter"

## No Appointments
```
:clipboard: Appointments for [Day], [Date]

Hi <@U0A6E20HUCD> and <@U0ADXV56B4Y>! Here are [today's/tomorrow's] appointments.

:mailbox_with_no_mail: No appointments scheduled for [Day], [Date].

[Optional: Note about filtered events like "The only calendar entry was an Out of Office block, which was filtered out."]
```

---

## Setters (email → name mapping)

| Email | Name | Role |
|-------|------|------|
| maria@asaarmedical.com | Maria Lopez | Setter |
| Kenneth.Wagner@asaarmedical.com | Kenneth Wagner | Setter |
| joaquin@asaarmedical.com | Joaquin Bello | Setter |
| natasha.ellis@asaarmedical.com | Natasha Erica Ellis | Setter |
| Tatiana.Jaramillo@asaarmedical.com | Tatiana Jaramillo | Setter |
| Robert@asaarmedical.com | Robert Jones | Setter |
| willie@asaarmedical.com | Willie Taula | Closer + Setter |
| alek.gilmore@asaarmedical.com | Alek | Closer + Setter |
| jjgilmore@asaarmedical.com | JJ Gilmore | Closer + Setter |

---

## Data Sources

1. **Google Calendar** (asaaracoreach@gmail.com) - Get appointments
2. **Google Sheets** (15q4NlaRrLBv-ks4fr5zHmKOp0h5SgVfDKhJcQjYJnRc) - Meeting history tracking
3. **Slack** (C0AQS3TLGFK) - Post report to #victor-automations

---

## Rules

1. Exclude "Out of Office" events
2. Group appointments by setter (identified by attendee email)
3. Look up meeting history in Google Sheets by provider name
4. Determine meeting number and type from history
5. Flag any issues:
   - Simultaneous meetings for same setter
   - Missing setter on invite
   - Discrepancies between calendar and tracking sheet
6. Use ET timezone for all times
7. Tag <@U0A6E20HUCD> (Sandra) and <@U0ADXV56B4Y> (Apple) in header
8. Do NOT include "Client:" field
