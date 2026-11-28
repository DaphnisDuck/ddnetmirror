# Contributing

Thanks for your interest. ddnetmirror is a small hobby project, so please keep changes small.

- **Open an issue first** and describe the problem or idea before writing code.
- **Stay within scope.** See the project principles below.
- **Small, focused pull requests**, one change each, from a branch (never directly on `main`), referencing the issue, with proportional tests.
- **Never post real configs, tokens or device data** in issues, PRs or tests. Use synthetic data (documentation addresses like `192.0.2.0/24`, made-up hostnames and serials).

## Project principles

Philosophy: **lean, mean, and pretty good.** Practical, understandable and maintainable beats theoretically perfect, but never at the cost of broken core functionality, careless data handling or unreliable output.

ddnetmirror is an offline-first utility that builds Containerlab representations of selected Arista networks:

1. Query CloudVision (CVP or CVaaS) and select devices by tag or other operator-defined criteria.
2. Collect running configs, EOS versions and LLDP neighbors, and discover device-to-device links from them.
3. Preserve running configs substantially unchanged, applying only simple, externally defined, text-based fixup rules (remove / replace / insert) for lab suitability.
4. Generate a standard Containerlab topology and per-device startup configs, which the operator deploys and runs directly.

After collection, local processing and generation need no CloudVision connectivity.

**Architectural boundary:** ddnetmirror is a configuration-preserving copier, text-fixup utility and topology generator. It is **not** an EOS configuration interpretation or reconstruction engine. No semantic EOS parsers, config classification, automated config repair, transactional regeneration frameworks or network-design intelligence. Lab-specific adjustments belong in operator-controlled fixup rules; the tool never tries to understand why an EOS command is valid or invalid for a given cEOS version.

Every change should directly support querying CloudVision, applying fixups, discovering connections or generating a working topology. Solve the problem at hand only; raise worthwhile extras as separate issues. Test important behavior, representative failures and demonstrated regressions, without giant matrices or test infrastructure more complex than what it protects.

Older issue and PR comments may describe a retired development process (named agent roles, review budgets, handoff rules). Those records are historical and non-authoritative; this file and the code are the current reference.

## Development

Run the tests:

```sh
python3 -m venv .venv && .venv/bin/pip install -e ".[test]"
.venv/bin/pytest
```

If you change command-line options, regenerate the man pages with `man/generate.sh` (see [man/README.md](man/README.md)).
