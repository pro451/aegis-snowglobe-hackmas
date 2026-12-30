# Aegis Snowglobe — personal trust agent on a Sprite

**Fly.io Hack-mas 2026** (built 30 Dec 2026, during Dec 26–Jan 1 window).
By Hanshik Raj Nagula, Founder of Veltrix Solutions (Qatar), with AI assistance.
Inspired by my Aegis trust-firewall work, but this agent is new code written for Hack-mas.

## What it does
My personal agent lives on a Fly Sprite and inspects strangers at the glass:
paste a peer agent's manifest, tool list or message and it checks for prompt
injection, secret exfiltration, safety-control disabling, permission grabs and
**silent drift** against the version I trusted before (remembered on the Sprite's
persistent disk). Verdict: **ALLOW / WARN / BLOCK** with a score, reasons and a
saved consent receipt.

## Connector (zero keys on the Sprite)
Uses the **GitHub Sprites connector** through the gateway
(`http://sprite.internal/v1/gateway` on Sprites 2,
`https://api.sprites.dev/v1/gateway` on Sprites 1). The agent auto-discovers
granted connectors via `GET /list`, calls `GET /user` through the gateway, and
`/api/status` proves no provider API keys exist in the Sprite environment.

## Run
```sh
python3 agent.py            # PORT env, default 8080, stdlib only
python3 -m pytest tests -q  # or: python3 -c "import tests.test_agent"
```
On a Sprite: clone this repo, register as a service so it wakes on HTTP
requests (see Sprites docs, `sprite-env service register`), grant the GitHub
connector to this Sprite (name prefix / label / allow-all in the dashboard),
then open the Sprite URL.

## API
- `GET /` web UI · `GET /api/status` connector proof · `GET /api/github`
- `POST /api/inspect {peer, text}` → verdict + receipt
- `POST /api/trust {peer, text}` → remember this version as the baseline
- `GET /api/receipts`

## Honest notes
Deterministic rules, no model key needed. It is a personal guardrail demo,
not a guarantee of safety.
