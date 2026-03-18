# Agent Readiness Protocol

An open standard for defining and verifying readiness for enterprise rollouts.

## Install

```bash
npx skills add agent-readiness-protocol/spec
```

Then tell your coding agent:

```
draft an onboarding contract for this project and preview rollout for BlackRock
```

## Skills

| Skill | Purpose |
|---|---|
| `interf-draft` | Draft an `interf.yaml` readiness contract |
| `interf-preview` | Preview enterprise rollout — timelines, stakeholders, risks |
| `agent-readiness-protocol` | Protocol specification (loaded automatically) |

## The Readiness Contract

```yaml
name: crm-automation
version: 0.2.0
description: Automates CRM data entry and follow-up scheduling

requirements:
  - what: Read/write access to your CRM (contacts and opportunities)
    ready: We can create a contact and read an opportunity via API from staging

  - what: SSO endpoint for our service to authenticate your users
    ready: A test user can log into our app via your SSO and see their data

  - what: Security review and approval for our integration
    ready: Security review completed and vendor approved

optional:
  - what: Webhook endpoint for real-time update notifications
    ready: We receive a test webhook payload within 5 seconds of a CRM update
```

## Related

| Repo | Purpose |
|---|---|
| [canonical-dependencies](https://github.com/agent-readiness-protocol/canonical-dependencies) | Canonical dependency types for enterprise rollouts |
| [interf-labs/cli](https://github.com/interf-labs/cli) | CLI tooling — validate, publish, preview |
| [interf.com](https://interf.com) | Documentation |

## License

MIT — [Interf, Inc.](https://interf.com)
