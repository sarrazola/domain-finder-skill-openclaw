# domain-finder (openclaw skill)
<img width="1024" height="585" alt="image" src="https://github.com/user-attachments/assets/97338058-c4d1-4624-92b1-18f0f26af9f0" />

check domain availability via `whois`, without opening registrar sites.

## what it does

this skill teaches an openclaw agent to:

- run a `whois` query for a domain
- detect common "available" signals in whois output
- reply with a simple `available` / `taken` result

the `SKILL.md` in this repo is intentionally simple and can be forked/copied as-is.

## install

copy this folder into one of openclaw's skill locations:

- workspace skills (per-agent): `<workspace>/skills/domain-finder/SKILL.md`
- managed/local skills (shared): `~/.openclaw/skills/domain-finder/SKILL.md`

restart your openclaw gateway (or start a new session) so the agent refreshes the skills snapshot.

## usage

ask your clawdbot something like:

- "is example.com available?"
- "check if mybrand.ai is taken"
- "domain availability for foo.io"

## how it works

the skill's check is:

```bash
whois DOMAIN 2>/dev/null | grep -i "no match\|not found\|available\|no data found\|no entries found" && echo "AVAILABLE" || echo "TAKEN"
```

## sandbox + security notes

- `whois` must exist on the machine running the agent.
- if you run openclaw in a sandbox/container: `whois` must be installed inside the container too.
  - example (linux sandbox): add `whois` to your sandbox setup command, e.g. `apt-get update && apt-get install -y whois`
- whois servers can rate-limit or block high-volume automation. this skill is meant for low-volume checks.
- whois output is not standardized across tlds/registries. expect occasional false positives/negatives.
- this skill is implemented as a shell command. only pass domain names (not arbitrary strings) to avoid command-injection risks.

## license

mit, see `LICENSE.md`.
