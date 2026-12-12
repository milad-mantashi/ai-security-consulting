# AI Security Consulting Skill

[راهنمای فارسی](README.fa.md) · [Releases](../../releases)

An evidence-based Agent Skill for defensive security consulting on LLM applications, AI vendors, and agents. It turns discovery into a scoped risk register, control acceptance criteria, and a go-live decision. It does not scan systems, change controls, or certify compliance. Examples contain synthetic data only.

## Use cases

| Scenario | Expected deliverable |
| --- | --- |
| Review an agent before launch | Map tools, permissions and data; identify launch blockers |
| Review an AI vendor | Ask for evidence of processing destinations, retention, deletion and access |
| Review an existing control | Separate a written policy from enforcement; define an acceptance criterion |
| Run a discovery meeting with incomplete evidence | List missing evidence, who will obtain it, and which decision remains conditional |

## How to use

1. Download a pinned archive from [Releases](../../releases) or clone the matching Git tag.
2. Place the whole `ai-security-consulting` folder, including `references/`, in the skills path documented by your host. If the host does not support skills, pass [SKILL.md](ai-security-consulting/SKILL.md) and its relevant references explicitly. The current skill instructions and detailed examples are in Persian; this English guide covers setup and use.
3. State the scope, decision, permitted evidence and prohibited actions. Start with synthetic or properly redacted inputs.
4. Review the report before relying on it: observations, claims and hypotheses must be separate, and each finding needs evidence, an owner and an acceptance criterion.

```text
Use ai-security-consulting to review a synthetic internal assistant before launch.
It reads a mock knowledge base and drafts tickets; it must not submit them.
No live access, config changes, or external transfer is authorized.
Give me an evidence ledger, prioritized risk register, and a go-live recommendation.
State what you could not verify.
```

[Walkthrough in Persian](examples/synthetic-assistant.md) · [Evidence and acceptance criteria](ai-security-consulting/references/assessment.md)

For release and operational-readiness reviews, use the [Supply Chain and Incident Readiness checklist](ai-security-consulting/references/readiness.md) to link evidence to an owner and an acceptance criterion.

## Sources and limitations

- [Cyber Security Services](https://cybersecurityservices.com/ai-security/): inspiration for service scope, not evidence of effectiveness or compliance. Promotional claims were excluded.
- [NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1) and [Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1): risk classification and management references.
- [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html): AI management-system reference; no audit or certification claim.
- [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/): technical risk terminology, not a coverage claim.
- [Agent Skills specification](https://agentskills.io/specification): packaging format. [Book-to-Skill](https://github.com/virgiliojr94/book-to-skill): extraction of curated source notes.

The package structure, relative links and archive have been checked. Independent multi-host behavior has not been evaluated. Outputs are advisory, not authorization to run tests or legal advice.

## Versioning

Releases follow [SemVer 2.0.0](https://semver.org/). The release tag, skill metadata and [changelog](CHANGELOG.md) use the same version. See [the release checklist](RELEASING.md) for documentation parity, source review, tagging and integrity checks.
