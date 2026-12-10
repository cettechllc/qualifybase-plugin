# QualifyBase for Claude

Qualify leads with AI automations. This plugin pairs the QualifyBase connector with eight workflows for onboarding, Instagram setup, agent setup, prompt editing, lead review, conversation and campaign review, appointments, and weekly customer insights.

## Get started

1. Install the plugin, then open its **Connectors** tab and connect QualifyBase.
2. Sign in to QualifyBase as an administrator of the workspace you want to use. Review the permissions on the consent page before approving.
3. Ask Claude a question or use one of the commands below. A QualifyBase account and a configured workspace are required; available data depends on your connected channels, calendars, and account configuration.

| Command | Example request |
| --- | --- |
| `/qualifybase:account-setup` | Help me set up my QualifyBase workspace. |
| `/qualifybase:instagram-setup` | How do I connect Instagram to my agent? |
| `/qualifybase:agent-setup` | Help me configure a receptionist agent. |
| `/qualifybase:prompt-editing` | Review my current agent prompt and make its tone friendlier. |
| `/qualifybase:lead-review` | Which leads need attention, and why? |
| `/qualifybase:conversation-review` | Summarize this lead's conversations and calls. |
| `/qualifybase:appointments` | Find an available appointment tomorrow. |
| `/qualifybase:weekly-insights` | What did my leads struggle with last week? |

You can also describe your request naturally. Setup workflows guide you through the dashboard. The plugin does not connect Instagram or other integrations, create agents, send messages, start calls, or launch campaigns.

## Plans

The connector works on the QualifyBase Growth plan and up, and the workspace's plan is checked on every request, so an upgrade applies to an existing connection at once.

- **Growth:** Claude gets the 24 read tools: account, leads, deals, exact counts, qualification insights, notes, history, activities, calls, conversations, message stats, campaigns, reports, calendars, availability, and appointments.
- **Pro:** also creating and updating leads, booking, rescheduling, and cancelling appointments, and the agent prompt tools. Below Pro these tools are not offered, and one already in a conversation answers that it needs Pro.
- **Starter:** the connection is refused with a message to upgrade.

## Prompt editing

Agent prompt reading and writing are separate optional permissions, on the Pro plan. Connections without them have 29 tools. Approving prompt reads exposes 32 tools, including `list_agents`, `get_agent_prompt`, and `preview_agent_prompt`. Approving both prompt permissions exposes 33 tools, including `apply_agent_prompt`. These permissions apply to the connected workspace. If the tools are absent, reconnect and review the requested permissions; you can still ask Claude to draft changes for the dashboard.

Claude reads the current prompt, previews exact replacements or additions, and shows you the proposed change. It saves only after you explicitly approve that preview. A changed revision, ambiguous replacement, or altered preview is rejected. A save updates the text and voice prompt at once, on a live or a paused agent, keeps the earlier version in History, and preserves the greeting and other settings. Test the affected behavior in a fresh Playground session.

Direct saves need only the two prompt permissions given when connecting. Nothing is switched on per agent and the agent does not have to be paused. Claude does not pause agents or change routes, billing, or integrations.

If a save is refused, Claude says so with the reason and reads the current prompt again before another try.

For dashboard drafts, compare the current text with the draft's original before pasting. A difference requires refreshing the draft. Keep the greeting unchanged and test a fresh session afterward.

## Customer insights

Weekly insights use accessible chat messages and stored call transcripts to identify observed objections, questions, and booking barriers. Claude states the date range, timezone, sources, and coverage. Counts from lead analytics describe leads created in that period, not necessarily every lead who spoke during it.

Conversation and call lists come in pages with a total; message fetches are capped at 200 messages each. A report that did not read every page is explicitly partial. For a complete workspace reporting view, open [AI Reporting](https://www.qualifybase.com/assistant), available to workspace administrators. The plugin does not manufacture reasons from qualification scores or claim missing transcripts were reviewed.

## Permissions and data

- **Read workspace data:** leads, deals, notes, lead history, activities, qualification insights, conversations, calls, campaigns, reports (including team results), calendars, and appointments.
- **Lead and appointment updates:** optional permission for changes the user requests. Booking changes can affect a connected external calendar.
- **Agent prompt reading:** separate optional `qualifybase.prompts.read` permission for reading prompts and previewing edits.
- **Agent prompt saving:** separate optional `qualifybase.prompts.write` permission, requiring prompt reads as well, for explicitly approved guarded saves.

The connector URL is `https://www.qualifybase.com/api/mcp`, the same URL as the QualifyBase directory connector. Use the existing connection where Claude offers it, so you have one set of tools.

The plugin contains instructions, metadata, and a brand icon. It contains no passwords, API keys, executable scripts, hooks, or local MCP servers. Tool calls go to QualifyBase; results become part of the Claude conversation. Read and preview tools make no requests to a voice provider. An approved save updates the eligible agent's voice prompt through QualifyBase. Disconnecting or revoking the OAuth connection removes future access. Never paste integration passwords or access tokens into chat.

## Development and support

The plugin bundle is licensed under MIT. QualifyBase service use is governed by its [Terms](https://www.qualifybase.com/terms) and [Privacy Policy](https://www.qualifybase.com/privacy). For help, use [QualifyBase Support](https://www.qualifybase.com/support).

Validate a local copy with `claude plugin validate --strict .`. Load it in Claude Code with `claude --plugin-dir .`, or zip the bundle and use **Customize → Plugins → Add → Upload plugin** in Claude. Validation checks the package structure; connected tool behavior also needs testing in your own workspace.
