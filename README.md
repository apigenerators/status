# Jundago Platform Status

Public status page for Jundago Command Center Suite.

**Live:** https://status.jundago.com

## How It Works

- Static HTML page reads `status.json` and renders component status + incidents
- Hosted on GitHub Pages (independent from AWS infrastructure)
- `status.json` is updated automatically by a Lambda webhook when CloudWatch alarms fire
- Auto-refreshes every 60 seconds
- Supports dark mode

## Manual Incident

Edit `status.json` directly or use the GitHub API:

```bash
# Create incident
cat status.json | jq '.overall = "degraded" | .incidents += [{"id":"inc-'$(date +%Y%m%d-%H%M)'","title":"API Gateway: Elevated Error Rates","status":"investigating","component":"API Gateway","updates":[{"status":"investigating","message":"We are investigating elevated error rates.","timestamp":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'"}]}]' | jq '.updatedAt = "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'"' > /tmp/status-update.json
mv /tmp/status-update.json status.json
git add status.json && git commit -m "Incident: API Gateway elevated errors" && git push

# Resolve incident
cat status.json | jq '.overall = "operational" | .incidents[0].status = "resolved" | .incidents[0].updates += [{"status":"resolved","message":"Issue resolved. Error rates back to normal.","timestamp":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'"}]' | jq '.updatedAt = "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'"' > /tmp/status-update.json
mv /tmp/status-update.json status.json
git add status.json && git commit -m "Resolved: API Gateway elevated errors" && git push
```

## Setup

1. GitHub Pages enabled on `main` branch (Settings → Pages)
2. Custom domain: `status.jundago.com` (CNAME file in repo)
3. GoDaddy DNS: CNAME `status` → `apigenerators.github.io`
4. Lambda webhook in main repo updates `status.json` via GitHub API

## SOC 2 Compliance

- Every status change is an immutable git commit (audit trail)
- Timestamps and authors tracked in git history
- Incident timeline preserved permanently
- Public status page satisfies CC7.4 (incident communication)
