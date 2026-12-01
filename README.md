# AI Towers

Your own **Towers**: a 3D building of AI-run companies, each floor one startup
run by a person and their Pollinations agents — agents do the daily work,
owners make the human calls. Built for [Pollinations quest #17999](https://github.com/pollinations/pollinations/issues/17999).

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## What it does

1. **Generates the building** — text model writes 6 companies (name, one-line business, agent job).
2. **Renders 3D** — canvas tower with perspective rotation, lit windows, clickable floors.
3. **Agents work in real time** — open any office, press "Ask the agent for today's work": the Pollinations model delivers the finished job as a report card.
4. **Directory** — right-hand panel lists all companies; click to jump to that floor.
5. **Leasing bot** — "Apply to rent the next office" writes a 2-sentence confirmation.

## Files

| Path | What it is |
|---|---|
| `tower.html` | Frontend-only 3D web app. `<polli-connect>` sign-in (Pollinations Pay) — each visitor spends their own Pollen. No server, no build step. |
| `SKILL.md` | Agent skill ([Agent Skills format](https://agentskills.io/)) describing the generate→render→agent-work loop for coding agents. |

## Safety model

Model output is treated strictly as **data**: company fields are whitelisted,
length-capped and HTML-escaped before rendering. The 3D engine is fixed code;
nothing the model returns is ever executed.

## Billing

Typical visitor session (6-floor tower + 2 agent reports):

| Call | Cost |
|---|---|
| Tower generation (text) | ~0.004 Pollen |
| Skyline backdrop (Flux) | ~0.002 Pollen |
| Agent work ×2 (text) | ~0.002 Pollen |
| **Total** | **~0.008 Pollen** |

Billed to the signed-in user via [Pollinations Pay](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md); keyless fallback for a quick look.

## License

MIT.
