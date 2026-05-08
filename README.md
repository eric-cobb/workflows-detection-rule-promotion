# Detection Rule Promotion

Promote custom Elastic SIEM detection rules from a development space to a production space, with AI-driven gating, audit cases, and natural-language agent invocation.

## What it does

When a detection engineer asks the agent to "promote the X rule," this system:

1. Searches the dev space for rules matching the name and disambiguates if multiple match
2. Fetches the rule definition
3. Validates that the rule's index pattern resolves against destination indices
4. Simulates the rule against production data (24 invocations) for volume estimation
5. Runs an AI classifier (Claude Haiku) that evaluates production-readiness and returns `pass`, `warn`, or `block`
6. Creates an audit case in Kibana Cases with the full review context
7. Branches on the verdict:
   - **Pass** — auto-promotes the rule (disabled, awaiting prod owner enable), comments the outcome on the case, closes the case
   - **Warn** — halts promotion, escalates the case to medium severity for analyst review
   - **Block** — halts promotion, escalates the case to high severity for analyst review
8. Returns a structured response that the agent translates into a conversational summary with a clickable case URL

## Why this pattern

Most detection rule promotions are routine. A small fraction need analyst judgment. This system filters the routine ones out of the analyst queue automatically, while ensuring every promotion — clean or not — is logged in a case for audit.

The architectural pitch: AI as the gate, not the bottleneck. Senior analysts don't need to approve every rule promotion; they need to be able to oversee, intervene, and audit. This pattern satisfies the human-in-the-loop requirement without bottlenecking on analyst availability.

## Quick start

1. Verify [prerequisites](docs/setup.md#prerequisites)
2. Import the [workflow YAMLs](workflows/) into Kibana
3. Update `consts` in both YAMLs to match your environment (space IDs, Kibana URL)
4. Configure an AI connector (Anthropic Claude Haiku 4.5 recommended)
5. Register both workflows as tools in Agent Builder using [the provided descriptions](agent/tool_descriptions.md)
6. Create an agent and configure with the [provided system prompt](agent/system_prompt.md)
7. Test end-to-end (see [verification checklist](docs/setup.md#verification-checklist))

Detailed instructions in [setup.md](docs/setup.md).

## Repository structure

```
detection-rule-promotion/
├── workflows/
│   ├── find_rule.yaml              Searches detection rules by name fragment
│   └── promote_rule_agent.yaml     Full promotion pipeline with AI gating
├── agent/
│   ├── system_prompt.md            Agent system prompt
│   └── tool_descriptions.md        Tool descriptions for Agent Builder
└── docs/
    └── setup.md                    Detailed setup instructions
```

## Architecture

Two workflows, registered as tools to an Agent Builder agent:

- **`find_rule`** — Searches the dev space for detection rules by name. Returns matches with rule_ids for disambiguation.
- **`promote_rule_agent`** — Runs the full promotion pipeline: fetch, validate, simulate, AI-review, branch on verdict, create audit case, auto-promote or escalate.

The agent acts as a thin natural-language layer: it translates user intent ("promote the X rule") into structured tool calls, handles disambiguation when multiple rules match, and reports outcomes conversationally with case URLs for audit.

The AI verdict is the gate. Routine promotions (`pass`) auto-complete in ~30 seconds with full audit logging. Problematic promotions (`warn` / `block`) halt and surface in the analyst case queue for review.

## Requirements

- Kibana 9.4+ (Workflows GA)
- AI connector configured for Anthropic Claude or compatible LLM provider
- Two Kibana spaces: one for development, one for production
- Permissions: workflow author, cases read/write, detection rules read/write across both spaces

## Known limitations

This is a v1 implementation with deliberate scope:

- **Rule type coverage:** `query` and `eql` only. Other rule types (`new_terms`, `threshold`, `threat_match`, `esql`, `machine_learning`) will fail at the preview step due to type-specific field requirements.
- **Multi-index rules:** Only the first index in a rule's index array is used in the preview/push body. Rules with multiple index patterns will lose all but the first.
- **risk_score hardcoded:** The preview/push API call uses `risk_score: 47` due to a Liquid/YAML type coercion limitation in Workflows. The original rule's risk_score is preserved in the audit case description for reference.

These are known constraints of the current Workflows engine and the field-by-field templating approach. The architectural workaround for production use is a pre-processing step (MCP server or similar) that builds the API request body programmatically rather than via Liquid templating — out of scope for v1.

## License

[Add a license file appropriate for your organization. Apache 2.0 is a strong default for security automation patterns.]
