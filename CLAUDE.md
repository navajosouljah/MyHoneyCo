# ASAAR Medical Appointment Reporter

This project replicates Viktor.ai's appointment reporting functionality using Claude.

## Available Automations

### 1. Daily Appointment Report
Reads Google Calendar appointments and posts a formatted report to Slack.

**Triggers:**
- 7:00 AM ET (Mon-Fri) → Today's appointments
- 1:00 PM ET (Mon-Fri) → Tomorrow's appointments

**Slack Channel:** C0AQS3TLGFK (#victor-automations)

---

## How to Run the Appointment Report

### Command for Today's Appointments:
```
Read today's appointments from Google Calendar (asaaracoreach@gmail.com) and post to Slack channel C0AQS3TLGFK following the exact format in appointment_report_reference.md. Look up meeting history in Google Sheets (15q4NlaRrLBv-ks4fr5zHmKOp0h5SgVfDKhJcQjYJnRc).
```

### Command for Tomorrow's Appointments:
```
Read tomorrow's appointments from Google Calendar (asaaracoreach@gmail.com) and post to Slack channel C0AQS3TLGFK following the exact format in appointment_report_reference.md. Look up meeting history in Google Sheets (15q4NlaRrLBv-ks4fr5zHmKOp0h5SgVfDKhJcQjYJnRc).
```

---

## Processing Steps

### Step 1: Read Calendar Events
- Fetch events from asaaracoreach@gmail.com for the target date
- Filter out "Out of Office" events
- Extract: time, title, attendees, description, Zoom link

### Step 2: Identify Setter from Attendees
Match attendee emails to setters:

| Email | Setter Name |
|-------|-------------|
| maria@asaarmedical.com | Maria Lopez |
| Kenneth.Wagner@asaarmedical.com | Kenneth Wagner |
| joaquin@asaarmedical.com | Joaquin Bello |
| natasha.ellis@asaarmedical.com | Natasha Erica Ellis |
| Tatiana.Jaramillo@asaarmedical.com | Tatiana Jaramillo |
| Robert@asaarmedical.com | Robert Jones |
| willie@asaarmedical.com | Willie Taula |
| alek.gilmore@asaarmedical.com | Alek |
| jjgilmore@asaarmedical.com | JJ Gilmore |

If no setter found → "No setter identified"

### Step 3: Extract Provider Name
- Parse from calendar event title
- Usually format: "(N-CLIENT) Dr. Name - Type - ASAAR Medical's ACO REACH"
- Or: "Dr. Name - Meeting Type - ASAAR Medical's ACO REACH"

### Step 4: Look Up Meeting History
- Search Google Sheets for provider name
- Find previous meeting dates and outcomes
- Determine meeting number (1st, 2nd, 3rd, etc.)

### Step 5: Determine Meeting Type
Based on title and history:
- **Initial Presentation** - 1st meeting, no prior history
- **Follow-Up** - After initial presentation
- **Demo** - Product demonstration
- **Contract Review** - Reviewing/signing contract

### Step 6: Format Report
Follow exact format in `appointment_report_reference.md`:
- Group by setter
- Number each appointment per setter (:one: :two: :three:)
- Include Meeting #, Type, History, Purpose
- Add warnings for conflicts/issues

### Step 7: Post to Slack
- Channel: C0AQS3TLGFK
- Tag <@U0A6E20HUCD> (Sandra Montes) and <@U0ADXV56B4Y> (Apple Maria Repuelo)

---

## Important Rules

1. **NO "Client:" field** - Removed from format
2. **Always use ET timezone**
3. **Flag issues:**
   - Duplicate times for same setter
   - Missing setter on invite
   - Discrepancies in history
4. **Org meetings** (CCNC, partner meetings) → separate section
5. **Empty days** → Still post "No appointments scheduled" message

---

## Data Sources

| Source | ID/Email | Purpose |
|--------|----------|---------|
| Google Calendar | asaaracoreach@gmail.com | Appointments |
| Google Sheets | 15q4NlaRrLBv-ks4fr5zHmKOp0h5SgVfDKhJcQjYJnRc | Meeting history |
| Slack | C0AQS3TLGFK | Post reports |

---

## Slack User IDs

| Name | Slack ID |
|------|----------|
| Sandra Montes | U0A6E20HUCD |
| Apple Maria Repuelo | U0ADXV56B4Y |

---

## Future Automations (To Build)

1. **Close Outcome Tracker** - Every 20 min, check for new entries
2. **Post-Call Form Notifications** - Alert when forms submitted
3. **Follow-Up Reminders** - Remind setters of pending follow-ups
4. **Setter Morning Report** - Daily summary per setter
5. **Heartbeat** - System health check
