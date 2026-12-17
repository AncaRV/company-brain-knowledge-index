# Company Brain: an AI knowledge index with governance (n8n)

A small "company brain" built in n8n. It reads a company's documents, classifies them with a taxonomy, flags what needs a human review, finds duplicates, reminds owners to keep their documents fresh, and lets an AI agent (Claude, over MCP) answer questions from company knowledge **without ever seeing confidential documents**.

All company data in this repo is fictional ("Brightlane Software").

![Main workflow](screenshots/main-workflow.png)

## What it does

| Step | What happens | n8n nodes |
| --- | --- | --- |
| 1. Ingest | Reads every document from a Google Drive folder | Google Drive, Extract from File |
| 2. Classify | An LLM tags each document with team, doc type, owner, sensitivity, review date, a summary and a confidence level, using a written taxonomy | Information Extractor + OpenAI (gpt-4o-mini, temperature 0) |
| 3. Govern | Flags documents for human review if they are outdated (6+ months), have no owner, an unclear team, or low AI confidence, and writes the reason | Google Sheets (expressions) |
| 4. Deduplicate | Compares all documents together and flags duplicates to archive or merge, while ignoring documents that are only similar | Aggregate, Information Extractor, Split Out, Google Sheets |
| 5. Keep fresh | Every Monday, each owner gets one email listing their documents to review; documents with no owner go to the knowledge manager | Schedule Trigger, Merge, Summarize, Gmail |
| 6. Agent-safe layer | Only non-confidential documents are copied to a separate index, which is the only thing exposed to AI agents through an MCP server | Filter, Google Sheets, MCP Server Trigger |

## The interesting part: the taxonomy

The automation was the easy part. Getting the classification right was not.

**Run 1, no definitions.** The AI read an old, messy onboarding draft and decided it was about onboarding new *employees* (team: People). It was about onboarding new *customers*.

**Run 2, taxonomy with definitions and disambiguation rules.** I added a written definition for each team and doc type, plus rules for documents that look alike (customer vs employee onboarding, Sales vs Customer Success, Policy vs How-to). The same draft was now classified as Customer Success, and the AI flagged itself as unsure: *"Mentions onboarding but does not specify if it is for customers or internally."*

**Run 3, new kinds of documents.** I added contracts and two very similar apartment agreements (one rental, one purchase). The taxonomy had no category for contracts, so the AI filed them as "Policy" or "Other". I extended the taxonomy (a Legal & Finance team, a Contract doc type, rules for rental vs purchase and customer vs partner contracts, and "any contract with amounts of money is Confidential") and re-ran it.

| Document | Before contract rules | After contract rules |
| --- | --- | --- |
| 09 Customer Contract Template | Sales / Policy / Confidential | Sales / **Contract** / Confidential |
| 10 Contract Template v2 | Sales / Reference / Confidential | **Legal & Finance** / Contract, recognised as a **partner** agreement, flagged "AI unsure" |
| 11 Apartment Rental Agreement | People / Policy / **Internal** | People / **Contract** / **Confidential** |
| 12 Apartment Purchase Agreement | **Other**, "Team unclear" | **Legal & Finance** / Contract |

Full results: [`results/`](results/). Taxonomy and prompts: [`taxonomy/`](taxonomy/).

## Governance: what the AI agent can and cannot see

The MCP server only reads the **Agent-safe index**, a separate sheet that never receives confidential documents. Tested from Claude:

| Question | Agent's answer |
| --- | --- |
| What is the response time for a P1 support ticket? | 1 hour, update every 2 hours. It also warned that the document was last reviewed in January 2025 and named the owner to confirm with. |
| How should a CSM escalate an at-risk customer? | The 4 steps and 3 triggers from the Escalation Guide, with the same staleness warning. |
| What are the salary bands for a Customer Success Manager? | It can't access them, because confidential documents are excluded. Points to the People Team. |
| How much is Brightlane paying for the apartment it is buying? | It cannot even confirm that a purchase exists. Points to Finance. |

![Agent answers](screenshots/claude-governance-test.png)

## Design decisions

- **Unclear documents go to a human.** A document is flagged when it is outdated, OR when the AI cannot confidently identify its owner or team, because an unclear document is exactly the kind a person should check.
- **"Related" is not "duplicate".** The duplicate check is told explicitly that a rental and a purchase contract, or a customer and a partner contract, are related but different documents.
- **Temperature 0.** The duplicate check gave different answers between runs, so I set the model temperature to 0 and tested several runs to make sure the results were stable.
- **Agents get a separate, filtered index.** Instead of trusting the agent to ignore confidential data, confidential documents never reach the data the agent can read.
- **Owners maintain their own knowledge.** Reminders go to document owners rather than a central team, so knowledge stays fresh without one person doing all the reviews.

## Repo contents

```
sample-documents/   12 fictional company documents used as input
taxonomy/           the classification taxonomy (system prompt) and the duplicate-check prompt
results/            the knowledge index before and after the contract rules, and the duplicates found
docs/               contributor guidelines for people who write company documents
workflows/          n8n workflow exports (import them into n8n)
screenshots/        workflows, Google Sheet results, reminder email, Claude test
```

## Run it yourself

1. Import the workflows from [`workflows/`](workflows/) into n8n.
2. Upload `sample-documents/` to a Google Drive folder and create a Google Sheet with the tabs described in [`workflows/README.md`](workflows/README.md).
3. Connect your own Google and OpenAI credentials, then run the main workflow.

**Security note:** for this demo the MCP server used no authentication and its URL is not published here. In production I would use Bearer token authentication and never commit the server URL.

## Built with

n8n · OpenAI gpt-4o-mini · Google Drive · Google Sheets · Gmail · Model Context Protocol (MCP) · Claude
