# Workflows

Export each workflow from n8n (**...** → **Export JSON**) and put the files here:

| File | Workflow | What it does |
| --- | --- | --- |
| `company-brain-knowledge-index.json` | Company Brain – Knowledge Index | Ingest, classify, flag for review, deduplicate, write the agent-safe index |
| `weekly-review-reminders.json` | Weekly review reminders | Every Monday, emails each owner their documents to review |
| `company-brain-mcp.json` | Company Brain MCP | MCP server that exposes only the agent-safe index to AI agents |

**Before committing `company-brain-mcp.json`:** open it in a text editor, find the `"path"` value of the MCP Server Trigger node and replace it with `"REPLACE_WITH_YOUR_OWN_PATH"`. Together with the n8n domain, that path is the server URL.

## Google Sheet setup

One spreadsheet, **Knowledge Index**, with four tabs:

| Tab | Columns |
| --- | --- |
| Sheet1 | File name, Team, Doc type, Owner, Sensitivity, Last reviewed, Needs review, Review reason, Summary |
| Duplicates | File, Duplicate of, Reason, Suggested action |
| Owners | Owner, Email |
| Agent-safe index | File name, Team, Doc type, Owner, Last reviewed, Summary, Content |

After importing, reconnect your own Google Drive, Google Sheets, Gmail and OpenAI credentials and select your own folder and spreadsheet in each node.
