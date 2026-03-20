Help with EPC (Extremely Personal Cloud) — the process supervisor that runs EPS services.

Find the docs: run `ls ~/.epm/packages/eps_docs/` to get the version directory.

Read relevant EPC docs from:
  ~/.epm/packages/eps_docs/<version>/epc/

Key files:
- `introduction.md` — what EPC is
- `users/quickstart.md` — getting started with epc serve, epc ps, epc logs
- `users/startup.md` — auto-start on login (LaunchAgent / systemd)
- `developers/architecture.md` — internals
- `developers/writing-a-service-eps.md` — how to write a service EPS

If $ARGUMENTS is provided, focus on that specific topic.

If eps_docs is not installed, tell the user to run:
  epm install eps_docs
