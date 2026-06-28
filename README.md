# codex-academic-skills-v1.3

## Scope

This repository contains a locally maintained Codex academic research orchestration chain.

The bundled core chain includes:

- `cs-paper-orchestrator`
- `paper-reproduction-pipeline`
- `paper-improvement-pipeline`
- `research-novelty-checker`
- `experiment-validation-pipeline`
- `claim-evidence-mapper`
- `cs-paper-pipeline`

These components are maintained by the local user with Codex assistance.

## External Dependencies

Some routing modes reference external skills or agents that are not authored by this repository maintainer and are not bundled unless their licenses explicitly permit redistribution:

- `academic-research-skills`
- `academic-paper/agents/literature_strategist_agent`
- `agent-reach`
- `nature-skills`
- `PaperSpine`
- `paperjury`

Users must install or provide compatible equivalents for these dependencies.

## Redistribution Boundary

This release intentionally bundles only the locally maintained core-chain skills listed above. External dependencies are referenced for interoperability but are not claimed as original work by this repository maintainer.

Do not add backups, `.bak` files, local environment files, API keys, tokens, sqlite databases, logs, PDFs, Word documents, PowerPoint files, or external dependency source trees to this repository.

## License

The bundled core-chain skills in this repository are released under the MIT License. See `LICENSE`.

This license applies only to the bundled skills listed in this repository. External dependencies referenced in `ATTRIBUTION.md` are not bundled and remain subject to their own licenses.
