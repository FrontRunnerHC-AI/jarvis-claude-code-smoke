# jarvis-claude-code-smoke

Sandbox repository for the JARV-1308 claude_code runtime end-to-end smoke
test. The Jarvis dev environment opens PRs against this repo to verify
the full path: dispatch to langgraph-worker-cli → clone → modify → push
→ open PR.

**Branch protection is intentionally off on `main`.** CI may force-push
or open PRs without review gates. Do not put anything here you care
about losing.

## Files

* `JARVIS_SMOKE.txt` — sentinel file the smoke prompt appends to.

## Related

* Linear: [JARV-1308](https://linear.app/frhc/issue/JARV-1308)
