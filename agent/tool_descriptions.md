# Agent Builder Tool Descriptions

Use these descriptions verbatim when registering the workflows as tools in Agent Builder. The exact wording matters — particularly the sequencing language ("BEFORE promote_rule," "REQUIRES a UUID") — because the agent's tool-selection logic reads these descriptions to decide which tool to call.

## find_rule

Bind this tool to the `Find Detection Rule` workflow.

```
Searches detection rules in the dev space by name fragment. Returns matching rules with their rule_ids, names, types, and severity. Use this tool whenever a user references a rule by name (not by rule_id) — call this BEFORE promote_rule to resolve the rule_id. Required input: name_query (string). Returns: match_count and an array of matches.
```

## promote_rule

Bind this tool to the `Promote Detection Rule - Agent-Based` workflow.

```
Promotes a custom detection rule from dev to prod, with AI review and audit case creation. REQUIRES a UUID-formatted rule_id (e.g., 070db8fb-eff7-476d-800a-d94afd074e73). DO NOT call this with a rule name. If you have a rule name instead of a UUID, call find_rule first to resolve it. Returns a structured outcome with the AI verdict (pass/warn/block), action taken, case URL, and supporting context.
```

## Why these descriptions matter

The agent's tool-selection logic prioritizes matching user intent against tool descriptions. Generic descriptions ("searches for rules") let the agent pattern-match aggressively to user phrasings ("promote the X rule" → `promote_rule`), often skipping prerequisite tools.

The explicit sequencing instructions in these descriptions ("BEFORE promote_rule," "use find_rule first") give the agent two reinforcing signals: find_rule says "call me first," and promote_rule says "I need a UUID, use find_rule for names." When both signals are present, the agent reliably chooses the correct sequence even with subtler model behaviors.

If you find the agent skipping find_rule despite these descriptions, verify both tools are registered and that the system prompt's "Critical rule" section is intact. Both layers (tool descriptions + prompt) reinforce the same constraint.
