# PRE_PUBLISH_CHECKLIST.md

Run this before any repo goes public, and again before the first push. If a stranger cloning this repo would learn your infrastructure or your business model, it is not ready.

## 1. Secrets scan (automated, first)

```
gitleaks detect --source . --verbose
gitleaks detect --source . --log-opts="--all"   # scan full history
git log --all -S "sk-" --oneline                 # also whsec_ AKIA xoxb ghp_ gsk_
```
All empty. If anything was ever committed, rotate it; removal from history is not enough.

## 2. Endpoints and hosts

```
grep -rInE "https?://[a-z0-9.-]+" . | grep -viE "example\.com|localhost|127\.0\.0\.1|github\.com"
```
Every real host is now `example.com`, `localhost`, or an environment variable.

## 3. Tokens and keys

```
grep -rInE "(api[_-]?key|secret|token|bearer|password|webhook)" . --include=*.{js,ts,py,kt,json,xml,yml,md}
```
No literal values. Everything reads from the environment. `.env.example` has names with empty values only.

## 4. Personal and private information

Search for: your name, email, home address, device names, internal server IPs, internal file paths, customer names, pricing, revenue figures, and any codename for a private product. None belong in code or docs bodies. Your name belongs in `LICENSE` and the profile only.

## 5. Business logic and edge

Read every file asking: does this reveal a monetization strategy, a data-source edge, a live threshold, or a customer identity? If yes, cut it or abstract it.

## 6. Dependencies and license

```
npx license-checker --summary    # node, watch for GPL/AGPL in an MIT repo
```
The `LICENSE` file matches what the README claims.

## 7. Config hygiene

`.gitignore` covers `.env`, `*.enc`, `*_secret.*`, `keys.json`, `data/`, `*.db`. Only `.env.example` ships.

## 8. History

Prefer a fresh git history for an extracted repo: new folder, copy sanitized files, first commit. This sidesteps history archaeology entirely.

## 9. Screenshots and media

Every image is from a clean demo or sample data. No real product captures. Strip EXIF. No URL bars, device names, or notifications visible.

## 10. README wording

No invented metrics, no filler adjectives, no em dashes. Describe real systems honestly and abstract the private ones. No fake star counts or "used by" claims.

## Final gate

Fresh clone on a machine with no environment set. It builds or renders, and it reveals nothing about your infrastructure or your business.
