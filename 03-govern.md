# 3. Govern API access

The master key is for administrators. Consumers get **virtual keys** scoped to a team, with their own budget and limits. All of this lives in LiteLLM's database, so it changes at runtime without touching the blueprint.

## Create two teams

```bash
# Team A: production app, larger budget and limits
curl -s ${BASE}/team/new -H "Authorization: Bearer $MASTER_KEY" \
  -H 'Content-Type: application/json' -d '{
  "team_alias": "support-chatbot", "models": ["qwen3-8b"],
  "max_budget": 100, "budget_duration": "30d",
  "tpm_limit": 2000000, "rpm_limit": 600
}' | tee team-a.json | jq '.team_id'

# Team B: experimentation, small budget, strict limits
curl -s ${BASE}/team/new -H "Authorization: Bearer $MASTER_KEY" \
  -H 'Content-Type: application/json' -d '{
  "team_alias": "data-science-sandbox", "models": ["qwen3-8b"],
  "max_budget": 5, "budget_duration": "30d",
  "tpm_limit": 20000, "rpm_limit": 10
}' | tee team-b.json | jq '.team_id'
```

## Issue a virtual key to each team

```bash
KEY_A=$(curl -s ${BASE}/key/generate -H "Authorization: Bearer $MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"team_id\": \"$(jq -r .team_id team-a.json)\", \"key_alias\": \"chatbot-prod\"}" | jq -r .key)

KEY_B=$(curl -s ${BASE}/key/generate -H "Authorization: Bearer $MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"team_id\": \"$(jq -r .team_id team-b.json)\", \"key_alias\": \"ds-notebook\"}" | jq -r .key)

echo "A=$KEY_A"; echo "B=$KEY_B"
```

## Hit the rate limit

Send 20 quick requests with Team B's key (limit: 10 per minute):

```bash
for i in $(seq 1 20); do
  curl -s -o /dev/null -w '%{http_code} ' ${BASE}/v1/chat/completions \
    -H "Authorization: Bearer $KEY_B" -H 'Content-Type: application/json' \
    -d '{"model":"qwen3-8b","messages":[{"role":"user","content":"/no_think hi"}],"max_tokens":5}'
done; echo
```

Expect about ten `200` responses, then `429` (Too Many Requests). One noisy tenant cannot take the shared GPUs.

## Read the meter

```bash
# Spend per key
curl -s "${BASE}/key/info?key=$KEY_B" -H "Authorization: Bearer $MASTER_KEY" \
  | jq '.info | {key_alias, spend, max_budget, tpm_limit, rpm_limit}'

# Spend per team
curl -s "${BASE}/team/info?team_id=$(jq -r .team_id team-b.json)" \
  -H "Authorization: Bearer $MASTER_KEY" | jq '.team_info | {team_alias, spend, max_budget}'

# Per-request log: tokens and cost
curl -s "${BASE}/spend/logs" -H "Authorization: Bearer $MASTER_KEY" \
  | jq '.[0:5][] | {model, prompt_tokens, completion_tokens, spend}'
```

The LiteLLM Admin UI at `https://<id>-in-k8s-litellm.apps.launchpad.nvidia.com/ui` (sign in to LaunchPad first, then log in with `UI_USERNAME` / `UI_PASSWORD`) shows the same data as dashboards: your chargeback report.

**Checkpoint:** Team B shows a non-zero `spend` from the internal price list, and a `429` once it passes its RPM limit.

Continue to [Measure and compare](04-measure.md).
