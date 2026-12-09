# Crewdeck for Claude Code

Crewdeck is a free workspace for product teams: issues, sprints, docs, a helpdesk, time tracking and goals. This
plugin connects Claude Code to your Crewdeck workspace through Crewdeck's hosted MCP server, and adds a skill with
the workflows that work best with it (triage, sprint checks, fixing an issue end to end, answering support tickets).

## Install

```
/plugin marketplace add crewdeck-space/crewdeck-claude-plugin
/plugin install crewdeck@crewdeck
```

Then run `/mcp`, pick **crewdeck** and choose **Authenticate**. Your browser opens Crewdeck: sign in, pick the
workspace and *Read and make changes* or *Read only*, and allow. No API key is stored in the plugin.

## What Claude can do

Everything you can do in that workspace, never with more than Member rights: search and update issues, plan sprints,
read and write docs, handle support tickets (replies are e-mailed to the customer, so Claude shows you the wording
first), log time and check goals. Disconnect any time in Crewdeck under Settings, Security & sessions, Connected
assistants.

## Links

- Setup and tool guide: https://crewdeck.space/developers/mcp
- Privacy policy: https://crewdeck.space/legal/privacy
- Terms: https://crewdeck.space/legal/terms
- Support: https://crewdeck.space/contact?topic=support
