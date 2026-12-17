# ZEPHYR

**Your AI. Without boundaries.**

ZEPHYR is an open-source, model-agnostic desktop AI agent that can understand your screen, listen and respond to your voice, and help you operate your computer with clear safety controls. It currently builds on an inherited cross-platform codebase; platform maturity and availability are documented in the platform notes below.

> **Project status:** ZEPHYR is an independent rebrand and continuation of the MIT-licensed Freefall project. The original upstream project and its contributors retain their copyright and attribution. See [NOTICE](NOTICE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## What ZEPHYR does

- **Voice and screen interaction:** Work with an AI agent using natural language and visual context.
- **Computer use:** Execute supported actions through the native clients and agent runtime.
- **Model choice:** Connect supported hosted providers or local model endpoints.
- **Safety controls:** User disclosure, private capture mode, action confirmations, interruption controls and local logs.
- **Extensible tools:** A local MCP interface exposes selected capabilities to trusted clients.

## Platform status

Platform support is inherited from the upstream implementation and must not be interpreted as equal production readiness on every operating system. Consult the release notes and platform-specific installation guides before use. Windows and Linux support may be preview quality depending on the release.

## Getting started

The project currently retains upstream build targets and package layouts during the transition. Use the installation and build instructions in this repository, and check the latest release notes before installing.

For a source build:

```bash
make test
```

Refer to [CONTRIBUTING.md](CONTRIBUTING.md) for development setup and the CI gate.

## Privacy and safety

A screen agent can process sensitive information. Before enabling it, understand which screen, audio, accessibility text and prompts are sent to the model and decision providers you configure. Use private capture mode or a local provider when appropriate. Keep local run logs private; they may contain prompts, typed text and model output.

Read [SECURITY.md](SECURITY.md) before use. Report vulnerabilities privately rather than opening a public issue.

## Roadmap

The independent ZEPHYR roadmap includes:
- Complete product identity and platform packaging migration.
- Persistent user memory and contextual preferences.
- Personal workflows, reminders and scheduled routines.
- First-party integrations and a richer MCP tool ecosystem.
- Account, subscription and usage controls for hosted services.
- Platform signing, release automation and parity validation.

These are product goals, not claims that every capability is currently implemented.

## License and attribution

ZEPHYR is distributed under the MIT License. The inherited upstream copyright notice is retained in [LICENSE](LICENSE). This project is an independent derivative; see [NOTICE](NOTICE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and third-party licensing context.
