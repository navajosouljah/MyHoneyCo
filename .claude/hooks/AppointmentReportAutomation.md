# Appointment Report Automation Architecture

## The Problem
Daily appointment reports from Google Calendar → Slack fail due to:
- MCP server disconnections between sessions
- Environment/directory mismatches
- Manual triggering required

## Recommended Architecture

### Option 1: SessionStart Hook (Claude Code Native)
```
Location: ~/.claude/settings.json or project .claude/settings.json

{
  "hooks": {
    "SessionStart": [
      {
        "command": "claude --print 'Check MCP server status and run appointment report if tools available'",
        "matcher": "ASAAR-Automations"
      }
    ]
  }
}
```

**Pros**: Runs automatically when you start a Claude session in the right directory
**Cons**: Requires session start; won't run if you don't open Claude

### Option 2: Cron + Claude CLI (Most Reliable)
```bash
# Add to crontab -e
0 7 * * 1-5 cd ~/ASAAR-Automations && claude --print "Read today's appointments from Google Calendar (asaaracoreach@gmail.com) and post to Slack channel C0AQS3TLGFK. Exclude Out of Office events." >> ~/logs/appointment-report.log 2>&1
```

**Pros**: Runs daily at 7am on weekdays regardless of whether you open Claude
**Cons**: Requires MCP servers configured globally in ~/.claude/settings.json

### Option 3: GitHub Action (If calendar data can be accessed via API)
```yaml
# .github/workflows/daily-report.yml
name: Daily Appointment Report
on:
  schedule:
    - cron: '0 14 * * 1-5'  # 7am PT = 14:00 UTC
jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          prompt: "Read appointments and post to Slack"
        env:
          GOOGLE_CALENDAR_TOKEN: ${{ secrets.GOOGLE_CALENDAR_TOKEN }}
          SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

**Pros**: Fully automated, no local machine dependency
**Cons**: Requires API tokens stored in GitHub secrets; more setup

## Required MCP Server Configuration

For any option, ensure these are in `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "google-calendar": {
      "command": "npx",
      "args": ["@anthropic/mcp-google-calendar"],
      "env": {
        "GOOGLE_CREDENTIALS_PATH": "~/.config/google/credentials.json"
      }
    },
    "slack": {
      "command": "npx", 
      "args": ["@anthropic/mcp-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-token"
      }
    }
  }
}
```

## Fallback Behavior

Add to your hook/script:
```
If Google Calendar MCP unavailable:
  → Post to Slack: "⚠️ Appointment report failed - Calendar connection unavailable"
  
If Slack MCP unavailable:
  → Write report to ~/ASAAR-Automations/reports/YYYY-MM-DD.md
  → Send desktop notification
```

## Next Steps
1. Verify MCP servers are configured in ~/.claude/settings.json
2. Choose architecture (recommend: Cron + CLI for reliability)
3. Test with manual run first
4. Set up monitoring/alerting for failures
