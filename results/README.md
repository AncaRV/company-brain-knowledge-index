# Results

| File | What it shows |
| --- | --- |
| `before-after-taxonomy.csv` | The same documents classified three times: with no taxonomy, with definitions and disambiguation rules, and with a confidence check. The old onboarding draft moves from "People" (wrong) to "Customer Success" with an "AI unsure" flag. |
| `run-1-before-contract-rules.csv` | All 12 documents before the taxonomy had a Contract type and a Legal & Finance team |
| `run-2-after-contract-rules.csv` | All 12 documents after the contract rules were added (final knowledge index) |
| `duplicates.csv` | Duplicates found by the duplicate check |
| `agent-safe-index.csv` | The only data the AI agent can read: 7 non-confidential documents with their full content. The 5 confidential documents (salaries, contracts, apartment agreements) never reach it. |
| `owners-example.csv` | Owner-to-email mapping used for the weekly reminders (example addresses) |
