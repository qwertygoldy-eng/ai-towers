---
name: ai-towers
description: Generate a 3D tower of AI-run companies where each floor is a startup run by its AI agents working in real time. Use when the user wants a visual simulation of an AI company building, wants to "run a tower of AI businesses", or asks for creative multi-agent scenarios.
---

# AI Towers

A browser-based 3D tower where **every floor is one business run by one person and
their AI agents**. The agents do the daily work (research, outreach, reports) on
Pollinations models and bring finished jobs to the owner for decisions that need a
human. Visitors rotate the tower, ride between floors, step into any office and
watch the agent deliver its work.

## Workflow (agents)

### 1. Generate the building

```
POST https://gen.pollinations.ai/v1/chat/completions
{"model":"openai/gpt-5.4-nano","messages":[
 {"role":"system","content":"Output ONLY JSON: {\"companies\":[{\"name\":\"...\",\"desc\":\"one sentence\",\"agent_job\":\"today's agent task\"}]}"},
 {"role":"user","content":"Generate N companies. Theme: <theme>"}],"max_tokens":400}
```

Keyless fallback: same request to `text.pollinations.ai/openai?referrer=ai-towers`
with `model=openai-fast`.

### 2. Skyline backdrop

```
GET https://image.pollinations.ai/prompt/{skyline prompt}?model=flux&width=640&height=400&nologo=true
```

### 3. Agent work on demand

For any floor, generate today's finished work item (≤60 words) with the text
model. The web app shows it as an "agent delivered job" card. Optional leasing
bot writes a 2-sentence confirmation for renting the next office.

## Safety model

Model output is **config, not code**: company list is a whitelisted JSON array
(names/descriptions length-capped and HTML-escaped before render). No eval, no
injected scripts. The 3D renderer is fixed and treats the model data as plain
strings.

## Billing

- Building generation: ~0.004 Pollen (text model)
- Backdrop: ~0.002 Pollen (Flux)
- Each "agent work" call: ~0.001 Pollen
- All billed to the signed-in user via `<polli-connect>` (Pollinations Pay);
  keyless fallback for demos.

## Example session

"Build a tower of 6 city startups" → floors: DronePost (logistics), NeuraNoodle
(food), SkyLedger (fintech), MoodMosaic (media), CloverCare (health), Orbital
Tutor (edu). Clicking SkyLedger shows its agent delivering "Q3 exposure report:
flagged 3 anomalies, drafted client notes…" in real time.
