Read an EPS Architecture Decision Record.

Find the docs: run `ls ~/.epm/packages/eps_docs/` to get the version directory.

If $ARGUMENTS is a number (e.g. `5` or `05`), find and read:
  ~/.epm/packages/eps_docs/<version>/adr/<padded-number>-*.md

If no argument is given, list all ADRs in:
  ~/.epm/packages/eps_docs/<version>/adr/

EPC-specific ADRs live in:
  ~/.epm/packages/eps_docs/<version>/epc/adr/

If eps_docs is not installed, tell the user to run:
  epm install eps_docs
