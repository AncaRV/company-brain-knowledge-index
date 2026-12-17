# Duplicate check (system prompt)

Used in the **Find duplicates** node (n8n Information Extractor, gpt-4o-mini, temperature 0). All classified documents are collected into one list first, so the model can compare them with each other.

## Input text

```
{{ $json.docs.map(d => d['File name'] + ' | ' + d['Team'] + ' | ' + d['Doc type'] + ' | ' + d['Summary']).join('\n') }}
```

## Output fields (JSON example given to the node)

```json
{
  "duplicates": [
    {
      "file": "02 onboarding guide OLD v1.txt",
      "duplicate_of": "01 Customer Onboarding Guide.txt",
      "reason": "Both describe customer onboarding; 02 is an older draft.",
      "suggested_action": "Archive"
    }
  ]
}
```

## System prompt

```
You review a company's document index for duplication. Each line is: file name | team | doc type | summary.
Find pairs of documents that cover the same topic for the same audience, where one is an older, draft or overlapping version of the other.
Do NOT flag documents that only look similar but cover different things, for example a rental contract and a purchase contract, or a customer contract and a partner contract. Those are related, not duplicates.
For each duplicate pair give:
- file: the document to archive or merge
- duplicate_of: the document to keep
- reason: one short sentence
- suggested_action: "Archive", "Merge into the other" or "Check with owner"
If there are no duplicates, return an empty list.
```

## Result

The check found one duplicate (02 onboarding guide OLD → 01 Customer Onboarding Guide, action: Archive) and correctly left the similar contracts and apartment agreements alone.
