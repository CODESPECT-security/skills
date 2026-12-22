# Door 13 · The Leaked-Key Drill

From Door 13: Commit ("Git never forgets"). https://www.codespect.net/advent/door-13

Scan now:
- [ ] `trufflehog git file://. --results=verified`
- [ ] `trufflehog github --org=YOUR_ORG --results=verified`
- [ ] `gitleaks git -v .`
- [ ] Also Slack, Notion, CI logs, Docker images
When you find one:
1. Rotate first. New key, revoke the old one at the provider.
2. Wallet keys: move roles, ownership and funds to a new address.
3. Check logs for use by anyone else.
4. Then clean up (remove, optionally rewrite history). Hygiene, not the fix.
Never again:
- [ ] .env and key files in .gitignore from the first commit
- [ ] Gitleaks or TruffleHog as pre-commit hook
- [ ] GitHub secret scanning and push protection on for the org
- [ ] Deployer and treasury keys never in a file
- [ ] Scan full history before making any repo public