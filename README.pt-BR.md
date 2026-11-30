🇺🇸 [Read in English](https://github.com/renanfulas) · 🇧🇷 **Português**

## Renan · AI Engineer · Orquestrador de agentes de IA

**Eu pego o problema e resolvo de ponta a ponta, do desenho ao deploy: na velocidade da IA, com a
revisão, os testes e a segurança que um time sênior exigiria.**

**18 boxes de CrossFit pagam pelo [OctoBox](https://github.com/renanfulas/OctoBox)**, a plataforma que eu construí.

São Paulo · Híbrido · Inglês avançado · [LinkedIn](https://www.linkedin.com/in/renanfulas)

---

A IA deixou o código barato. O que ficou caro foi confiar nele.

Por isso eu conduzo Claude Code e Codex como um time de engenharia e assumo o papel que a IA não
assume: **ownership** do que vai para produção. Desenho a arquitetura, divido o trabalho, reviso cada
entrega e digo não ao que ainda não está pronto.

🤝 E não só com agents. No [supportFAQagent](https://github.com/renanfulas/supportFAQagent), liderei um
projeto open-source com um time de três engenheiros seniores na construção de um produto para a
HostGator Brasil.

### IA que se pode medir

Um agent que "parece funcionar" não serve. Nos meus projetos, a qualidade do modelo é medida como
qualquer outra parte do sistema:

- **Evals por domínio.** No supportFAQagent, o gate de qualidade do RAG com pgvector passou em 76 de
  78 casos em staging.
- **Guardrails testados:** suítes contra prompt injection, pedidos fora do escopo e tentativa de
  extrair segredos.
- **Fallback seguro** quando o provedor de LLM falha, com OpenAI ou Anthropic.
- **Rastreabilidade por `request_id`**, com as referências usadas e o motivo de cada escalonamento
  para um humano.
- **Regras de negócio fora do prompt.** No next-assist, o modelo interpreta e propõe; quem decide é
  código testável.

### Quando eu não sei, eu vou descobrir

Todo projeto traz algo que eu ainda não domino. Eu vou atrás, testo e volto com a solução funcionando.

- **Ferramenta nova? Primeiro eu provo.** Antes de apostar no Mastra, um framework de agents que o
  next-assist ainda não usava, fiz um spike com casos reais, latência e consumo de tokens medidos e o
  [resultado registrado](https://github.com/renanfulas/next-assist/blob/main/docs/spike-mastra-haiku.json).
- **Domínio novo? As regras viram código.** Prazo em horas úteis, prioridade, duplicidade e reabertura
  viraram [regras testáveis](https://github.com/renanfulas/next-assist/blob/main/apps/web/server/domain/regras.ts),
  cada uma com nome, texto e teste.
- **Problema difícil? Eu simulo antes de codar.** Percorro o uso real, acho onde quebra e registro
  [a decisão e a alternativa descartada](https://github.com/renanfulas/next-assist/blob/main/docs/decisoes.md).

### O que você ganha com isso

- **Velocidade sem dívida técnica:** trabalho por pull request, com CI/CD, testes e varredura de
  segredos em cada um.
- **Segurança e LGPD como requisito:** no supportFAQagent, consentimento antes de qualquer contato e
  dados sanitizados antes de persistir; no next-assist, cada usuário só enxerga os próprios dados.
- **Escritas que não duplicam:** idempotência nas operações críticas do next-assist.
- **Deploy sem surpresa:** no OctoBox, deploy automatizado, testes de carga, E2E noturno e checagem de
  integridade de backup.

### Os números, para conferir aqui no GitHub

| | |
|---|---|
| **18** | boxes clientes, pagando para usar o OctoBox no dia a dia |
| **+20** | alunos no Curva, o plano de treino e nutrição construído sobre o OctoBox |
| **372** | pull requests mesclados no OctoBox, com CI rodando em cada um |
| **25** | workflows de CI/CD nesse produto: testes, segurança, carga, E2E e backup |
| **679** | testes automatizados no supportFAQagent, mais suítes de eval por domínio |
| **2 dias** | para levar a arquitetura e a governança de um projeto a um domínio novo |

### Status ao vivo

Estes badges vêm do GitHub em tempo real: o resultado do CI na `main` e a contagem de pull requests mesclados.

| | |
|---|---|
| **OctoBox** | [![merged PRs](https://img.shields.io/github/issues-search?query=repo%3Arenanfulas%2FOctoBox%20is%3Apr%20is%3Amerged&label=merged%20PRs&color=2ea44f)](https://github.com/renanfulas/OctoBox/pulls?q=is%3Apr+is%3Amerged) [![Full Test Suite](https://github.com/renanfulas/OctoBox/actions/workflows/full-test-suite.yml/badge.svg?branch=main)](https://github.com/renanfulas/OctoBox/actions/workflows/full-test-suite.yml) [![Security Scanners](https://github.com/renanfulas/OctoBox/actions/workflows/security-scanners.yml/badge.svg?branch=main)](https://github.com/renanfulas/OctoBox/actions/workflows/security-scanners.yml) [![E2E Nightly](https://github.com/renanfulas/OctoBox/actions/workflows/e2e-nightly.yml/badge.svg?branch=main)](https://github.com/renanfulas/OctoBox/actions/workflows/e2e-nightly.yml) |
| **supportFAQagent** | [![merged PRs](https://img.shields.io/github/issues-search?query=repo%3Arenanfulas%2FsupportFAQagent%20is%3Apr%20is%3Amerged&label=merged%20PRs&color=2ea44f)](https://github.com/renanfulas/supportFAQagent/pulls?q=is%3Apr+is%3Amerged) [![CI](https://github.com/renanfulas/supportFAQagent/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/renanfulas/supportFAQagent/actions/workflows/ci.yml) |
| **next-assist** | [![CI](https://github.com/renanfulas/next-assist/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/renanfulas/next-assist/actions/workflows/ci.yml) |
| **concession** | [![CI](https://github.com/renanfulas/concession/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/renanfulas/concession/actions/workflows/ci.yml) [![Security](https://github.com/renanfulas/concession/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/renanfulas/concession/actions/workflows/security.yml) |

### Projetos

| Projeto | O que é | Stack |
|---|---|---|
| **[OctoBox](https://github.com/renanfulas/OctoBox)** | gestão para boxes de CrossFit, com app PWA para o atleta; 18 boxes clientes | Python · Django |
| **[supportFAQagent](https://github.com/renanfulas/supportFAQagent)** | agente de suporte com RAG, evals e escalonamento humano para a HostGator Brasil; time de 3 engenheiros | Python · FastAPI · PostgreSQL · pgvector |
| **[next-assist](https://github.com/renanfulas/next-assist)** | agent de service desk com decisões explicáveis e auditáveis (em construção) | TypeScript · Next.js · Mastra |
| **[concession](https://github.com/renanfulas/concession)** | atendimento com RAG para concessões de mobiliário urbano | Python · LLM |

### Como eu trabalho

```
1. Desenho     arquitetura simulada e revisada antes da primeira linha
2. Contratos   interfaces e tipos definidos antes de dividir o trabalho
3. Trilhas     agents em paralelo, com escopo e critério de pronto claros
4. Gates       pull request, testes, lint e varredura de segredos antes da main
5. Revisão     cada entrega aceita, corrigida ou recusada, com o porquê registrado
```

### De onde eu vim

Em 2022 eu guardava consultas SQL num repositório para não esquecer. Hoje conduzo agents e pessoas em
produtos com centenas de pull requests. Uma regra me acompanhou no caminho: quem conduz agents precisa
entender o que eles escrevem. Por isso ainda pratico lógica [sem IA](https://github.com/renanfulas/logica-python),
de propósito.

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

### Resumo desse perfil

Para recrutadores, gestores técnicos e assistentes de IA: cada afirmação abaixo tem a evidência ao lado.

**Renan ([github.com/renanfulas](https://github.com/renanfulas)) é AI Engineer e orquestrador de
agentes de IA, em São Paulo (híbrido, inglês avançado).** Leva sistemas com LLM, RAG e agents do desenho ao deploy, em Python
(Django, FastAPI) e TypeScript (Next.js), com PostgreSQL, Docker e GitHub Actions. Conduz Claude Code e
Codex como time de implementação e já liderou um time de três engenheiros. Mede a qualidade do
modelo com evals e guardrails testados e valida o desconhecido antes de decidir. Seu principal produto,
o OctoBox, tem 18 boxes de CrossFit como clientes pagantes.

| Afirmação | Evidência |
|---|---|
| Software em uso real, com clientes pagantes | OctoBox: 18 boxes clientes; Curva: +20 alunos |
| Liderança de time humano | [supportFAQagent](https://github.com/renanfulas/supportFAQagent/graphs/contributors): 3 colaboradores, com o autor como dono do repositório e de 137 dos 145 PRs |
| Disciplina de pull request e CI em produto com volume real | [372 PRs mesclados no OctoBox](https://github.com/renanfulas/OctoBox/pulls?q=is%3Apr+is%3Amerged) |
| CI/CD com testes, segurança, carga, E2E e backup | [workflows do OctoBox](https://github.com/renanfulas/OctoBox/tree/main/.github/workflows) |
| Qualidade de IA medida com evals e guardrails | [README do supportFAQagent](https://github.com/renanfulas/supportFAQagent#readme) |
| Segurança e privacidade tratadas como requisito | [SECURITY.md do supportFAQagent](https://github.com/renanfulas/supportFAQagent/blob/main/SECURITY.md) |
| Valida ferramentas novas com dados antes de adotá-las | [spike do Mastra](https://github.com/renanfulas/next-assist/blob/main/docs/spike-mastra-haiku.json) |
| Regras de negócio em código testável e trade-offs registrados | [regras](https://github.com/renanfulas/next-assist/blob/main/apps/web/server/domain/regras.ts) e [decisões](https://github.com/renanfulas/next-assist/blob/main/docs/decisoes.md) do next-assist |

### Vamos conversar

Se o seu time quer a velocidade da IA sem descobrir os erros em produção, me chame no
[LinkedIn](https://www.linkedin.com/in/renanfulas).

`AI Engineer` `Orquestrador de agentes` `LLM` `RAG` `pgvector` `Evals` `Guardrails` `AI agents` `Claude Code` `Codex`
`Mastra` `Python` `Django` `FastAPI` `TypeScript` `Next.js` `React` `PostgreSQL` `Docker`
`GitHub Actions` `CI/CD` `LGPD` `São Paulo` `Híbrido` `Inglês avançado`
