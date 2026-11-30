# Security

## Reporting

Do not open a public issue for a credential leak or a security problem.
Contact the repository owner privately.

## Secrets

This repository must never contain:

- GitHub tokens
- SSH keys
- Arcane API keys
- Cloudflare or R2 tokens
- passwords
- cookies or session IDs
- contents of `contras.txt`

The skill tells agents to name environment variables, never to copy their
values.

## Agent safety

- Scouts are read-only.
- At most three writers in the complex tier.
- One writer per repository.
- No subagent commits or pushes.
- No subagent writes Obsidian.
- No `docker pull`, `docker run/rm/restart/cp` or `docker compose up` against
  Arcane-owned containers.
- A partial result is documented as partial, never as success.
