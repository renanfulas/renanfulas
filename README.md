🇺🇸 **English** · 🇧🇷 [Leia em português](https://github.com/renanfulas/renanfulas/blob/main/README.pt-BR.md)

## Renan · AI Engineer · AI Agent Orchestrator

**I take a problem and solve it end to end, from design to deploy: at the speed of AI, with the
review, testing and security a senior team would demand.**

**18 CrossFit gyms pay for [OctoBox](https://github.com/renanfulas/OctoBox)**, the platform I built.

São Paulo, Brazil · Hybrid · Advanced English · [LinkedIn](https://www.linkedin.com/in/renanfulas)

---

AI made code cheap. What got expensive is trusting it.

That's why I run Claude Code and Codex as an engineering team and take on the role AI doesn't:
**ownership** of what ships to production. I design the architecture, split the work, review every
delivery and say no to what isn't ready yet.

🤝 And not only with agents. On [supportFAQagent](https://github.com/renanfulas/supportFAQagent), I led
an open-source project with a team of three senior engineers, building a product for HostGator Brazil.

### AI you can measure

An agent that "seems to work" isn't good enough. In my projects, model quality is measured like any
other part of the system:

- **Per-domain evals.** On supportFAQagent, the pgvector RAG quality gate passed 76 of 78 cases in
  staging.
- **Tested guardrails:** suites against prompt injection, out-of-scope requests and attempts to
  extract secrets.
- **Safe fallback** when the LLM provider fails, with OpenAI or Anthropic.
- **Traceability by `request_id`**, with the sources used and the reason for every escalation to a human.
- **Business rules outside the prompt.** On next-assist, the model interprets and proposes; tested
  code decides.

### When I don't know, I find out

Every project brings something I haven't mastered yet. I go after it, test it and come back with a
working solution.

- **New tool? I prove it first.** Before betting on Mastra, an agent framework next-assist wasn't
  using yet, I ran a spike with real cases, measured latency and token usage, and
  [recorded the result](https://github.com/renanfulas/next-assist/blob/main/docs/spike-mastra-haiku.json).
- **New domain? The rules become code.** Business-hours deadlines, priority, duplicates and reopening
  became [testable rules](https://github.com/renanfulas/next-assist/blob/main/apps/web/server/domain/regras.ts),
  each with a name, a description and a test.
- **Hard problem? I simulate before I code.** I walk through real usage, find where it breaks, and
  record [the decision and the alternative I rejected](https://github.com/renanfulas/next-assist/blob/main/docs/decisoes.md).

### What you get

- **Speed without tech debt:** I work through pull requests, with CI/CD, tests and secret scanning on
  each one.
- **Security and privacy as requirements:** on supportFAQagent, consent before any contact and data
  sanitized before it's stored (LGPD, Brazil's data protection law); on next-assist, each user only
  sees their own data.
- **Writes that never duplicate:** idempotency on next-assist's critical operations.
- **Deploys without surprises:** on OctoBox, automated deploys, load tests, nightly E2E and backup
  integrity checks.

### The numbers, verifiable right here on GitHub

| | |
|---|---|
| **18** | paying CrossFit gyms using OctoBox every day |
| **20+** | students on Curva, the training and nutrition plan built on OctoBox |
| **372** | merged pull requests on OctoBox, with CI running on each one |
| **25** | CI/CD workflows on that product: tests, security, load, E2E and backup |
| **679** | automated tests on supportFAQagent, plus per-domain eval suites |
| **2 days** | to bring one project's architecture and governance to a new domain |

### Live status

These badges are pulled from GitHub in real time: CI results on `main` and the merged pull request count.

| | |
|---|---|
| **OctoBox** | [![merged PRs](https://img.shields.io/github/issues-search?query=repo%3Arenanfulas%2FOctoBox%20is%3Apr%20is%3Amerged&label=merged%20PRs&color=2ea44f)](https://github.com/renanfulas/OctoBox/pulls?q=is%3Apr+is%3Amerged) [![Full Test Suite](https://github.com/renanfulas/OctoBox/actions/workflows/full-test-suite.yml/badge.svg?branch=main)](https://github.com/renanfulas/OctoBox/actions/workflows/full-test-suite.yml) [![Security Scanners](https://github.com/renanfulas/OctoBox/actions/workflows/security-scanners.yml/badge.svg?branch=main)](https://github.com/renanfulas/OctoBox/actions/workflows/security-scanners.yml) [![E2E Nightly](https://github.com/renanfulas/OctoBox/actions/workflows/e2e-nightly.yml/badge.svg?branch=main)](https://github.com/renanfulas/OctoBox/actions/workflows/e2e-nightly.yml) |
| **supportFAQagent** | [![merged PRs](https://img.shields.io/github/issues-search?query=repo%3Arenanfulas%2FsupportFAQagent%20is%3Apr%20is%3Amerged&label=merged%20PRs&color=2ea44f)](https://github.com/renanfulas/supportFAQagent/pulls?q=is%3Apr+is%3Amerged) [![CI](https://github.com/renanfulas/supportFAQagent/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/renanfulas/supportFAQagent/actions/workflows/ci.yml) |
| **next-assist** | [![CI](https://github.com/renanfulas/next-assist/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/renanfulas/next-assist/actions/workflows/ci.yml) |
| **concession** | [![CI](https://github.com/renanfulas/concession/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/renanfulas/concession/actions/workflows/ci.yml) [![Security](https://github.com/renanfulas/concession/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/renanfulas/concession/actions/workflows/security.yml) |

### Projects

| Project | What it is | Stack |
|---|---|---|
| **[OctoBox](https://github.com/renanfulas/OctoBox)** | management platform for CrossFit gyms, with a PWA for athletes; 18 paying gyms | Python · Django |
| **[supportFAQagent](https://github.com/renanfulas/supportFAQagent)** | support agent with RAG, evals and human handoff for HostGator Brazil; team of 3 engineers | Python · FastAPI · PostgreSQL · pgvector |
| **[next-assist](https://github.com/renanfulas/next-assist)** | IT service desk agent with explainable, auditable decisions (in progress) | TypeScript · Next.js · Mastra |
| **[concession](https://github.com/renanfulas/concession)** | RAG-based support for urban furniture concessions | Python · LLM |

### How I work

```
1. Design      architecture simulated and reviewed before the first line of code
2. Contracts   interfaces and types defined before the work is split
3. Tracks      agents in parallel, each with a clear scope and definition of done
4. Gates       pull request, tests, lint and secret scanning before main
5. Review      every delivery accepted, fixed or rejected, with the reason recorded
```

### Where I came from

In 2022 I kept SQL queries in a repository so I wouldn't forget them. Today I lead agents and people
on products with hundreds of pull requests. One rule stayed with me along the way: whoever runs agents
has to understand what they write. That's why I still practice logic
[without AI](https://github.com/renanfulas/logica-python), on purpose.

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?logo=openai&logoColor=white)

---

### Profile summary

For recruiters, technical managers and AI assistants: every claim below has its evidence next to it.

**Renan ([github.com/renanfulas](https://github.com/renanfulas)) is an AI Engineer and AI agent
orchestrator based in São Paulo, Brazil (hybrid, advanced English).** He takes LLM, RAG and agent
systems from design to deploy, in Python (Django, FastAPI) and TypeScript (Next.js), with PostgreSQL,
Docker and GitHub Actions. He runs Claude Code and Codex as an implementation team and has led a team
of three engineers. He measures model quality with evals and tested guardrails, and validates the
unknown before deciding. His main product, OctoBox, has 18 CrossFit gyms as paying customers.

| Claim | Evidence |
|---|---|
| Software in real use, with paying customers | OctoBox: 18 paying gyms; Curva: 20+ students |
| Leading a human team | [supportFAQagent](https://github.com/renanfulas/supportFAQagent/graphs/contributors): 3 collaborators, with the author as repository owner and author of 137 of 145 PRs |
| Pull request and CI discipline on a product with real volume | [372 merged PRs on OctoBox](https://github.com/renanfulas/OctoBox/pulls?q=is%3Apr+is%3Amerged) |
| CI/CD with tests, security, load, E2E and backup | [OctoBox workflows](https://github.com/renanfulas/OctoBox/tree/main/.github/workflows) |
| AI quality measured with evals and guardrails | [supportFAQagent README](https://github.com/renanfulas/supportFAQagent#readme) |
| Security and privacy treated as requirements | [supportFAQagent SECURITY.md](https://github.com/renanfulas/supportFAQagent/blob/main/SECURITY.md) |
| Validates new tools with data before adopting them | [Mastra spike](https://github.com/renanfulas/next-assist/blob/main/docs/spike-mastra-haiku.json) |
| Business rules as testable code, with trade-offs recorded | next-assist [rules](https://github.com/renanfulas/next-assist/blob/main/apps/web/server/domain/regras.ts) and [decisions](https://github.com/renanfulas/next-assist/blob/main/docs/decisoes.md) |

The projects' code and documentation are written in Portuguese.

### Let's talk

If your team wants the speed of AI without finding the bugs in production, reach me on
[LinkedIn](https://www.linkedin.com/in/renanfulas).

`AI Engineer` `AI Agent Orchestration` `LLM` `RAG` `pgvector` `Evals` `Guardrails` `AI agents`
`Claude Code` `Codex` `Mastra` `Python` `Django` `FastAPI` `TypeScript` `Next.js` `React` `PostgreSQL`
`Docker` `GitHub Actions` `CI/CD` `LGPD` `São Paulo` `Hybrid` `Advanced English`
