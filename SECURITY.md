# Security Policy

Piano Tiles 2 Hub takes the security of its software, infrastructure, player accounts, competitive data and community information seriously. We welcome responsible vulnerability reports and aim to handle them confidentially and constructively.

## Supported versions and scope

During early development, security support is focused on the actively maintained default branch and current deployed services. If a repository publishes a more specific supported-version policy, that policy takes precedence. Historical releases, experimental branches and discontinued deployments are not guaranteed ongoing security fixes.

This policy covers vulnerabilities in organization-maintained repositories and services, including, where applicable:

- Authentication, authorization, account takeover and session handling.
- Exposure of credentials, private player data or restricted evidence.
- Injection, cross-site scripting, request forgery and unsafe file handling.
- Unauthorized modification of scores, ratings, rankings or verification decisions through a platform vulnerability.
- API, bot, dependency, deployment and software supply-chain vulnerabilities.

Vulnerabilities in the original Piano Tiles 2 game, third-party mods or unrelated services should be reported to their respective maintainers. Ordinary gameplay bugs, inaccurate calculations without a security impact and competitive disputes belong in the appropriate support or issue process.

## Reporting a vulnerability

**Do not open a public issue or pull request containing vulnerability details, exploit code, credentials or sensitive data.**

1. Open the affected repository on GitHub.
2. Select **Security**, then **Advisories** if shown, and choose **Report a vulnerability**, if available.
3. Submit the report privately using GitHub's vulnerability reporting form.

If private vulnerability reporting is unavailable, contact a repository maintainer through an established private channel. If you have no such contact, open a public issue asking for a private security contact **without revealing the nature, location or details of the vulnerability**. Do not send sensitive evidence until a suitable private channel has been confirmed.

Please include, where relevant:

- The affected repository, service, version, commit or endpoint.
- A description of the vulnerability and its potential impact.
- Minimal, reproducible steps and the prerequisites for reproduction.
- Sanitized evidence, relevant logs or screenshots.
- Any known mitigation or suggested fix.
- Whether the vulnerability is already public or believed to be actively exploited.

Do not include real credentials, session tokens or unnecessary personal information. If a secret has been exposed, notify maintainers promptly through the private process so it can be revoked or rotated.

## Responsible research and disclosure

Use systems and accounts you are authorized to test. Prefer local installations and synthetic data; keep testing proportionate and avoid unnecessary interaction with production services. Do not access or modify other players' accounts or scores, exfiltrate data, disrupt services, perform social engineering or persist access. Stop testing if you encounter sensitive information and report the minimum evidence required to demonstrate the issue.

Allow maintainers a reasonable opportunity to investigate and remediate a vulnerability before public disclosure. Coordinate the publication of technical details and credit where possible. This policy does not grant authorization to test third-party infrastructure, override applicable law or promise immunity from legal action.

## How reports are handled

Maintainers aim to acknowledge valid reports as soon as reasonably practical, assess severity and scope, and coordinate remediation. The response may include clarification requests, temporary mitigation, patches, affected-version identification, credential rotation and a security advisory where appropriate.

The project is volunteer-driven; fixed response or remediation deadlines are not guaranteed. Severe or actively exploited issues should be prioritized. Reporter identity and sensitive evidence should be shared only with people who need access to resolve the issue. Public advisories should avoid unnecessary personal information and credit reporters only with their consent.

No bug bounty or financial reward is promised under this policy.

## Maintainer responsibilities

- Enable GitHub private vulnerability reporting on eligible public repositories.
- Restrict access to security reports, production secrets and deployment permissions.
- Keep dependencies and credentials maintained, and use appropriate secret scanning and automated checks.
- Record remediation decisions and publish advisories when appropriate.
- Review this policy as new services and release channels are introduced.

For GitHub's reporting instructions, see [Privately reporting a security vulnerability](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/privately-reporting-a-security-vulnerability).
