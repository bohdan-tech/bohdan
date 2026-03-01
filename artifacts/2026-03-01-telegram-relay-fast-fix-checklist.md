# Telegram relay fast-fix checklist (2026-03-01)

## Why
Reduce lost time when urgent outbound Telegram sends fail due to relay/token/port mismatch.

## 60-second diagnostic
1. `openclaw status` → gateway must be reachable.
2. Browser Relay extension:
   - Port = `18792` (gateway `18789` + 3)
   - Token = exact `gateway.auth.token`
3. On target tab (`web.telegram.org`) click relay icon until badge shows **ON**.

## Canonical token retrieval (avoid UI copy mistakes)
```bash
python3 - <<'PY'
import json
p='/Users/bohdan_lysyk/.openclaw/openclaw.json'
print(json.load(open(p))['gateway']['auth']['token'])
PY
```

## If `Gateway service not loaded`
```bash
openclaw gateway install
openclaw gateway start
openclaw status
```

## If token keeps rejected
- Re-copy token from command above (no spaces/newlines).
- Re-save extension settings.
- Hard refresh extension options page + Telegram tab.

## Outbound send fallback order
1. `message` tool direct send (preferred)
2. Browser relay + Telegram Web manual send
3. Ask recipient to message bot first (if chat not found)

## Operator note
When asking to send to `@username`, pre-check: if `chat not found`, do not loop retries — switch to fallback immediately.