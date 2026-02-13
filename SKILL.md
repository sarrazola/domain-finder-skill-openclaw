---
name: domain-finder
description: Check domain name availability using whois. Use this skill when the user asks about domain availability.
user-invocable: true
---

# Domain Finder Skill

Check if a domain name is available for registration using the `whois` command.

## Usage

When the user asks if a domain is available, run:

```bash
whois DOMAIN 2>/dev/null | grep -i "no match\|not found\|available\|no data found\|no entries found" && echo "AVAILABLE" || echo "TAKEN"
```

Replace DOMAIN with the full domain name (e.g., example.com, test.ai).

## Response Format

- If output says AVAILABLE: respond with a checkmark and say the domain is available
- If output says TAKEN: respond with an X and say the domain is already taken

## Rules

- Always include the TLD extension (.com, .ai, .io, etc.)
- If the user does not specify a TLD, check .com by default
- Multiple domains can be checked in a single loop
- Keep responses short and clear
