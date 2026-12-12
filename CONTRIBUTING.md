# Contributing to Piano Tiles 2 Hub

Thank you for helping build an open, reliable and community-driven resource for Piano Tiles 2. Contributions from players, developers, researchers, modders, writers, designers and community organizers are welcome, regardless of experience or competitive skill.

These guidelines apply across the organization unless a repository provides more specific instructions. Please also follow the project's Code of Conduct, applicable repository license and competitive rules.

## Ways to contribute

| Area | Examples |
| --- | --- |
| Development | Fix bugs, implement features, improve accessibility, write tests and maintain infrastructure. |
| Technical research | Investigate game mechanics, timing, acceleration, frame-rate behavior and device differences. |
| Game data | Correct song metadata, chart revisions, score mapping and version compatibility. |
| Documentation | Write or improve Wiki articles, guides, technical documentation and community history. |
| Competitive systems | Propose and evaluate rating models, rankings, eligibility rules and competition formats. |
| Community | Collect evidence, test features, provide feedback and help organize activities. |

You do not need programming experience to make a meaningful contribution.

## Before starting

1. Read the relevant repository README and any local contribution or development instructions.
2. Search existing issues, pull requests and discussions to avoid duplicating work.
3. For small, obvious fixes, feel free to open a pull request directly. For substantial changes, open or comment on an issue first and agree on the scope with a maintainer.
4. Use the appropriate issue template. If you are new to the project, look for `good first issue` or `help wanted` labels where available.
5. Do not post security vulnerabilities, credentials, private player information or cheating allegations in public issues. See [SECURITY.md](SECURITY.md) and [SUPPORT.md](SUPPORT.md) in the organization’s `.github` repository.

An assignment or discussion does not guarantee that a proposed implementation will be accepted. If a task is already being worked on, coordinate with the contributor before duplicating their effort.

## Development workflow

1. Fork the relevant repository, or create a branch if you have write access.
2. Create a focused branch from the default branch, for example `feat/speed-calculator`, `fix/score-mapping`, `docs/tile-types` or `research/device-timing`.
3. Follow the repository's setup instructions, coding conventions and existing architecture.
4. Make small, coherent commits with descriptive messages. Conventional Commit prefixes (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`) are encouraged, not mandatory unless the repository requires them.
5. Run the relevant tests, linters and build checks. Add regression tests for bug fixes and tests for new behavior where practical.
6. Update documentation, schemas, fixtures and migration instructions as needed.
7. Open a pull request using the provided template. Link related issues, describe the rationale, and explain how the changes were validated. Use `Closes #123` only if merging the pull request should close that issue.
8. Respond constructively to feedback and update the same pull request. Maintainers are responsible for approving and merging changes.

Keep unrelated changes in separate pull requests. Avoid unnecessary dependency additions, broad formatting changes or architecture rewrites in narrowly scoped contributions. Do not commit generated build output unless the repository explicitly requires it.

## Research and experimental contributions

Research must be transparent, attributable and reproducible wherever possible. Distinguish observations from interpretations, and hypotheses from confirmed findings.

A research proposal should identify the question, existing evidence, hypothesis (if applicable), experimental method and criteria for evaluating the result.

For gameplay measurements, provide the following when relevant and available:

- Song identifier, chart revision, mode, score or progression interval, game version/build and mod version.
- Device model, operating system, display refresh rate, actual gameplay FPS if measured, and relevant performance settings.
- Recording method, original timestamps or frame-rate information, and any known dropped or duplicated frames.
- Measurement procedure, units, controls, repetitions, results, uncertainty and limitations.
- Sources, reproducible scripts, sanitized evidence or links to permitted datasets, and contributor attribution.

Mark missing information as unknown instead of guessing. Distinguish intended gameplay speed, measured visual speed and input frequency; do not treat them as interchangeable. Document contradictory or negative results as well as successful experiments.

Do not present a formula or a device correction factor as a general fact without sufficient validation. Changes to a published calculation should include reference cases and, where possible, independent reproduction. Preserve the provenance of findings so future contributors can reevaluate them.

Keep large or restricted recordings and proprietary working files outside Git. Publish only material you have permission to share, with appropriate attribution and privacy protections.

## Game data and performance calculations

- Use stable identifiers and distinguish songs, chart revisions, game builds and mods.
- Preserve source references, units and the methodology used to derive values.
- Validate changes against the relevant schema and known reference cases.
- Do not silently overwrite historical data or alter the meaning of existing identifiers.
- Version changes to calculation logic that affect reproducibility, speed estimates or performance ratings.
- For competitive algorithm changes, provide before-and-after examples, potential biases and relevant validation results. Do not present an experimental model as an official competitive standard before approval.

## Documentation and community history

Write clearly and accurately for both casual and competitive players. Follow existing terminology and formatting; explain unfamiliar abbreviations and cite credible sources. Label version-specific mechanics and unconfirmed findings. Attribute community discoveries and historical achievements fairly, and obtain permission before sharing private communications or personal information.

## Competitive proposals

Changes affecting rating, rankings, skill divisions, score eligibility, verification or competition rules should be discussed before implementation or adoption. Describe the problem, proposed change, alternatives, likely effects on different players and game versions, migration or recalculation implications, and how the change can be evaluated. See [GOVERNANCE.md](GOVERNANCE.md) for the decision process.

Do not use public issues to accuse individual players of misconduct. Use the confidential reporting procedure described in SUPPORT.md.

## Review expectations

Contributions are evaluated on correctness, maintainability, reproducibility, accessibility, security, licensing, project scope and community impact as applicable. A maintainer may request changes, defer a proposal or decline it with an explanation. Disagreement should focus on evidence and trade-offs, not individuals.

AI-assisted contributions are welcome when the contributor understands, verifies and takes responsibility for the submitted work. Disclose material AI assistance when it affects research provenance, generated data or confidence in the results. Never submit invented citations, experiments or test results, and do not send confidential project or player information to unauthorized services.

## Licensing and privacy

By submitting a contribution, you agree to make it available under the applicable license of the repository or component receiving it, unless a different arrangement is explicitly agreed in advance. Submit only material you have the right to contribute and retain required third-party notices and attribution.

The project's open-source license does not grant permission to redistribute proprietary game binaries, extracted assets, copyrighted recordings or other third-party material. Do not include secrets, access tokens, personal data or confidential evidence in commits, issues, pull requests or logs.

## Questions

Use the support channels described in [SUPPORT.md](SUPPORT.md). If you are unsure where to begin, ask a maintainer about a suitable first contribution.
