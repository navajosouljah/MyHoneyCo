# MCP Server Setup for Appointment Report

## Required MCP Servers

### 1. Google Calendar MCP Server

Provides access to read calendar events.

**Configuration** (add to your MCP settings):
```json
{
  "mcpServers": {
    "gcal": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-gcal"],
      "env": {
        "GOOGLE_CALENDAR_ID": "asaaracoreach@gmail.com"
      }
    }
  }
}
```

**Authentication**: 
- Requires Google OAuth credentials
- First run will prompt for authorization

**Required Tools**:
- `mcp__gcal__list_events` - Lists calendar events for a date range

---

### 2. Slack MCP Server

Provides access to post messages to Slack channels.

**Configuration** (add to your MCP settings):
```json
{
  "mcpServers": {
    "slack": {
      "command": "npx", 
      "args": ["-y", "@anthropic/mcp-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-bot-token",
        "SLACK_WORKSPACE": "asaarmedicalworkspace"
      }
    }
  }
}
```

**Authentication**:
- Requires Slack Bot Token with permissions:
  - `chat:write` - Post messages
  - `channels:read` - Read channel info

**Required Tools**:
- `mcp__slack__send_message` - Posts messages to channels

**Target Channel**: `C0AQS3TLGFK`

---

## Verification

To verify MCP servers are connected, ask Claude Code:
```
Search for tools: mcp__gcal and mcp__slack
```

Both should return matching tools if properly configured.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Tool not found" | MCP server not connected - check config |
| Authentication error | Re-run OAuth flow or refresh tokens |
| Permission denied | Verify Slack bot has channel access |
| No events returned | Check calendar ID and date range |
