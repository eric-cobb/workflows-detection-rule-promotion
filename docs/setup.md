# Setup Guide

End-to-end instructions for deploying detection rule promotion in your environment.

Estimated time: 30-45 minutes for first-time setup.

## Prerequisites

Before starting, confirm the following:

### Environment

- **Kibana 9.4 or later** (Workflows is generally available starting in 9.4)
- **Elastic Cloud or self-hosted deployment** with admin access
- **Two Kibana spaces** identified for use:
  - One space for rule development (the source where rules are authored)
  - One space for production deployment (the target where rules are pushed)
- The space identifiers (URL slugs), not just display names

### Permissions

The user or service account running this workflow needs:

- Workflow author/editor in Kibana
- Cases read/write in both spaces
- Detection engine rules read in the dev space, read/write in the prod space
- AI connector usage permission (if your org gates AI connector access)

### AI connector

- An Anthropic Claude connector configured in Stack Management → Connectors
- Recommended model: Claude Haiku 4.5 (`claude-haiku-4-5`) for speed and cost
- Note the connector's exact name — you'll need it for the workflow YAML

If you're using a different LLM provider (OpenAI, Bedrock, etc.), the workflow's `ai.classify` step should still work as long as the connector supports classification — but this has only been tested with Anthropic Claude.

### Test data

- At least one custom detection rule in your dev space, ideally of type `query` or `eql` (other rule types aren't supported in this version)
- Production indices that contain data the rule could match against (so the simulation produces meaningful results)
- I have verified that the OOTB detection rule "Sensitive Files Compression" works and it has the added benefit of matching more than one rule when chatting with the agent so you can show off the agent reasoning and asking for clarification

## Step 1: Configure the AI connector

If you don't already have an Anthropic connector:

1. Navigate to **Stack Management → Connectors**
2. Click **Create connector**
3. Select **Anthropic Claude** (or your preferred LLM provider that supports classification)
4. Provide a name (e.g., `Anthropic-Claude-Haiku-4-5`) — note this exact name for the workflow
5. Provide your API key
6. Save and test the connector

## Step 2: Import the workflows

You can either paste the YAML directly into the Workflows editor or use the API to import.

### Option A: UI import

For each YAML file in `workflows/`:

1. Navigate to **Workflows** in Kibana
2. Click **Create new workflow**
3. Switch to YAML view
4. Paste the contents of the YAML file
5. Save (Ctrl/Cmd-S)

### Option B: API import

```bash
for file in workflows/*.yaml; do
  echo "Importing: $file"
  cat "$file" | jq -Rs '{yaml: .}' | \
    curl -s -X POST "https://YOUR_KIBANA_URL/api/workflows" \
      -H "kbn-xsrf: true" \
      -H "x-elastic-internal-origin: Kibana" \
      -H "Content-Type: application/json" \
      -H "Authorization: ApiKey YOUR_API_KEY" \
      -d @-
done
```

## Step 3: Update workflow consts

Both workflows have a `consts` block at the top that needs to be updated for your environment.

### find_rule.yaml

```yaml
consts:
  source_space: <your-dev-space-id>
```

Replace `<your-dev-space-id>` with the URL slug of your dev space. To find this, navigate to **Stack Management → Spaces** and look at the **URL identifier** column (not the **Name** column).

### promote_rule_agent.yaml

```yaml
consts:
  source_space: <your-dev-space-id>
  target_space: <your-prod-space-id>
  kibana_url: https://your-kibana-instance.example.com
```

Update all three values:
- `source_space` — your dev space URL slug
- `target_space` — your prod space URL slug
- `kibana_url` — your Kibana base URL (no trailing slash, no path components)

Also update the AI connector reference in the `ai_review` step:

```yaml
- name: ai_review
  type: ai.classify
  connector-id: Anthropic-Claude-Haiku-4-5  # ← match this to your connector's exact name
```

If your connector has a different name, update this field. The connector name is case-sensitive and must match exactly.

Save both workflows after updating.

## Step 4: Test the workflows manually

Before wiring them up to an agent, verify each workflow runs correctly on its own.

### Test find_rule

1. In Workflows, open `Find Detection Rule`
2. Click **Run**
3. Provide a `name_query` matching a rule you know exists in your dev space (e.g., a partial name fragment)
4. Run and check the execution view

Expected: the `format_results` step output should show `match_count` and a list of matching rules with `rule_id`, `name`, `type`, `severity`, and `enabled` fields.

If you get 0 matches for a query you know should match, the KQL phrase matching may not be working as expected — verify the URL encoding in the workflow path is `%22` for the double-quotes around the name_query value.

### Test promote_rule_agent

Pick a `query` or `eql` type rule in your dev space and note its stable `rule_id` (the UUID, not the per-space `id`). The easiest way to find this:

```
GET kbn:/s/<your-dev-space>/api/detection_engine/rules/_find?per_page=50
```

In Dev Tools, look for the rule's `rule_id` field (a UUID), distinct from the `id` field.

Then in Workflows:

1. Open `Promote Detection Rule - Agent-Based`
2. Click **Run**
3. Provide:
   - `rule_id`: the rule's stable rule_id from above
   - `requested_by`: your name or identifier
4. Run and watch the execution

Expected sequence:
1. `fetch_rule` succeeds (200, returns rule data)
2. `validate_fields` succeeds (returns indices array)
3. `preview_rule` succeeds (returns previewId)
4. `count_preview_alerts` succeeds (returns count)
5. `ai_review` succeeds (returns category and rationale)
6. `create_review_case` succeeds (returns case object with id)
7. One of the three branches runs based on the AI verdict:
   - `auto_promote_pass`: pushes to prod, comments on case, closes case
   - `escalate_warn`: updates case severity to medium, leaves open
   - `escalate_block`: updates case severity to high, leaves open
8. `final_summary` outputs structured fields for agent consumption

If any step fails, click into it and check the error message. See the [troubleshooting](#troubleshooting) section below for common issues.

## Step 5: Register tools in Agent Builder

1. Navigate to **Stack Management → Agent Builder → Tools**
2. Click **Create tool**
3. Select **Workflow** as the tool type
4. Bind to the `Find Detection Rule` workflow
5. Set the tool name to `find_rule`
6. Paste the description from `agent/tool_descriptions.md` (the find_rule section)
7. Save

Repeat for `promote_rule`:

1. Click **Create tool**
2. Bind to the `Promote Detection Rule - Agent-Based` workflow (NOT any other promote workflow you may have)
3. Set the tool name to `promote_rule`
4. Paste the description from `agent/tool_descriptions.md` (the promote_rule section)
5. Save

**Important:** Double-check that each tool is bound to the correct workflow. A common setup error is binding `find_rule` to the wrong workflow, which produces confusing 404 errors that look like rule lookup issues but are actually workflow misrouting.

## Step 6: Create the agent

1. Navigate to **Stack Management → Agent Builder → Agents**
2. Click **Create agent**
3. Provide a name (e.g., `detection-engineering-assistant`)
4. Attach both tools (`find_rule` and `promote_rule`)
5. Paste the system prompt from `agent/system_prompt.md`
6. Save

## Step 7: Test end-to-end

In the Agent Builder chat interface (or wherever your agent is exposed), test the full flow:

### Test 1: Disambiguation flow

Type: "promote the X rule" where X is a partial name that matches multiple rules in your dev space.

Expected: The agent should call `find_rule`, then list the matches and ask which one you meant. After you clarify, it should call `promote_rule` with the correct rule_id.

### Test 2: Single-match flow

Type: "promote the Y rule" where Y is a partial name that matches exactly one rule.

Expected: The agent should call `find_rule`, briefly confirm the match, then call `promote_rule` directly without asking for additional confirmation.

### Test 3: Direct rule_id

Type: "promote rule 070db8fb-eff7-476d-800a-d94afd074e73" (use a real rule_id from your environment).

Expected: The agent should skip `find_rule` and call `promote_rule` directly.

### Test 4: All three verdicts

To test the full outcome handling, try promoting:
- A clean rule (proper severity/risk_score, MITRE mapping, narrow query) — expect `pass` and auto-promotion
- A flawed rule (severity=critical with risk_score<70, OR severity=low with risk_score>40) — expect `warn` with case escalation
- A broken rule (wildcard-only query like `event.action: *`) — expect `block` with high-severity case

For each verdict, verify:
- The agent's response is appropriately calibrated (matter-of-fact for pass, concerned for warn, weighty for block)
- The case URL is rendered as a clickable markdown link
- Clicking the link opens the correct case in Kibana
- For `pass`, the rule actually appears in the prod space (disabled)
- For `warn`/`block`, the rule does NOT appear in the prod space, and the case is open at the appropriate severity

## Verification checklist

After completing setup, you should be able to do all of the following:

- [ ] `find_rule` manual test returns matches for a known rule name
- [ ] `promote_rule_agent` manual test completes with a known query rule
- [ ] AI connector returns a verdict on the test run (check the `ai_review` step output)
- [ ] Audit case is created with full rule details, AI verdict, and simulation results
- [ ] Pass-verdict rules land in the prod space, disabled
- [ ] Warn/block-verdict rules do NOT land in the prod space; their cases stay open
- [ ] Agent responds to natural-language promotion requests
- [ ] Agent disambiguates correctly when multiple rules match the user's name fragment
- [ ] Agent surfaces the case URL as a clickable link in warn/block responses

If any of these fails, see the troubleshooting section below.

## Troubleshooting

### Workflow validation errors on save

**"Property `if` is not allowed"** — `waitForInput` and some other step types don't accept inline `if:` conditions. Wrap them in a flow-control `if` step instead. (Not relevant for the agent-based workflow which has no waitForInput.)

**"Invalid condition syntax"** — `if:` conditions and the flow-control `if` step's `condition:` field both use KQL, not Liquid. KQL has no `!=` operator; use `NOT field: value` for inequality.

### Runtime errors

**`HTTP 400: type: Invalid input`** on `preview_rule` step — The rule type is one not handled by this workflow. Currently only `query` and `eql` are supported. See [Known limitations](../README.md#known-limitations) in the README.

**`HTTP 400: index: Invalid input: expected array`** — The `index` field is being sent as a string instead of an array. Verify the workflow YAML uses the YAML array syntax with `| first`:
```yaml
index:
  - "{{ steps.fetch_rule.output.index | first }}"
```

**`HTTP 404: rule_id: "X" not found`** on `fetch_rule` — The rule_id passed to the workflow doesn't exist in the source space. If the agent is calling this with a rule name instead of a UUID, verify `find_rule` is registered as a tool and bound to the correct workflow.

**Templated values rendering as empty strings** — Output paths for `kibana.request` steps use `output.X`, NOT `output.body.X`. The editor's tooltip suggests `output.body` exists, but the actual runtime path drops the `.body` wrapper.

**`cases.createCase` output access fails** — The case object is wrapped under `output.case`. Use `{{ steps.create_review_case.output.case.id }}` not `{{ steps.create_review_case.output.id }}`.

### Agent behavior issues

**Agent calls `promote_rule` directly with a rule name instead of calling `find_rule` first** — Verify:
1. `find_rule` is registered as a tool on this specific agent
2. `find_rule`'s tool description includes the explicit "BEFORE promote_rule" sequencing language
3. `promote_rule`'s tool description includes the "REQUIRES a UUID, use find_rule first" guidance
4. The system prompt's "Critical rule" section is intact

**Agent reports "the workflow paused pending review"** — The agent is calling the wrong promote workflow. The agent-based version has no `waitForInput` step. Check the tool binding for `promote_rule` and verify it points to `Promote Detection Rule - Agent-Based`.

**Case URL renders as `{case_url}` literal text** — The agent isn't substituting the placeholder. Update the system prompt's outcome examples to use real-URL substitution rather than `{case_url}` placeholders, or add an explicit instruction: "When you reference the case in your response, render it as a clickable markdown link using the case_url field's value."

### Search/find_rule issues

**`find_rule` returns too many irrelevant matches** — The KQL filter is doing token-level matching rather than phrase matching. Verify the workflow path uses `%22` (URL-encoded double-quotes) around the name_query:
```yaml
path: '/s/{{ consts.source_space }}/api/detection_engine/rules/_find?per_page=100&filter=alert.attributes.name:%22{{ inputs.name_query }}%22'
```

**`find_rule` returns 0 matches for a name that should exist** — Test the API call manually in Dev Tools to isolate whether the issue is the workflow or the search itself:
```
GET kbn:/s/<your-dev-space>/api/detection_engine/rules/_find?per_page=100&filter=alert.attributes.name:%22<your-name-fragment>%22
```

If Dev Tools returns matches but the workflow doesn't, the workflow's URL templating may be having issues — check the workflow's execution view to see what URL was actually constructed.
