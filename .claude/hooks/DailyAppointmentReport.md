# Daily Appointment Report Hook

This hook runs on session start to automatically generate and post the daily appointment report.

## Trigger
SessionStart (runs when a new Claude Code session begins)

## Prerequisites
The following MCP servers must be connected:
- **Google Calendar MCP** - provides `mcp__gcal__list_events` tool
- **Slack MCP** - provides `mcp__slack__send_message` tool

## Instructions

When this hook triggers, perform the following:

### 1. Verify MCP Tool Availability
Search for the required tools:
- `mcp__gcal__list_events` or similar calendar listing tool
- `mcp__slack__send_message` or similar Slack posting tool

If either tool is missing, output:
```
⚠️ Appointment Report: MCP tools not available
   Missing: [list missing tools]
   
To enable: Connect the Google Calendar and Slack MCP servers in your Claude Code configuration.
```
Then stop - do not proceed with the report.

### 2. Read Today's Appointments
- Calendar: asaaracoreach@gmail.com
- Date: Today's date
- Exclude: "Out of Office" events

### 3. Format the Report
Use the format specified in `.claude/hooks/appointment_report_format.md`

### 4. Post to Slack
- Channel: C0AQS3TLGFK
- Post the formatted report

### 5. Confirm Success
Output: `✅ Daily appointment report posted to Slack`
