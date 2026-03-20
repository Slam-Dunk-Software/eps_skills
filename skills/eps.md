You are helping with the EPS (Extremely Personal Software) ecosystem.

EPS docs are installed via epm. Find the docs path by running:
  ls ~/.epm/packages/eps_docs/

This will show the installed version directory (e.g. `0.1.0`). Read from:
  ~/.epm/packages/eps_docs/<version>/

Key files to read for general EPS help:
- `concepts/what-is-eps.md` — what EPS is and the philosophy behind it
- `guides/getting-started.md` — full onboarding: install epm, epc, deploy shell, access from phone
- `adr/0003-eps-manifest-format.md` — eps.toml manifest reference
- `concepts/customize-md.md` — how CUSTOMIZE.md works
- `concepts/ports.md` — extension points (ports)
- `concepts/seasonings.md` — portable implementation patterns

If $ARGUMENTS is provided, focus on whatever the user asked about.

If eps_docs is not installed, tell the user to run:
  epm install eps_docs
