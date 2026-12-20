# GuardAI — Especialização de Agente em Análise de Vulnerabilidades

Repositório: [https://github.com/123Mirandinha123/GuardAI](https://github.com/123Mirandinha123/GuardAI)

Este projeto apresenta a evolução e especialização do **DIO Agent** para atuar como **GuardAI**, um agente focado em **Segurança da Informação e Análise Defensiva de Vulnerabilidades**, mantendo a abordagem didática de mentor que faz perguntas de contexto antes de agir.

---

## 1. Especialização do Agente e Motivação

O agente original era um mentor generalista de tecnologia. Para transformá-lo em um especialista capaz de conduzir análises de segurança como um profissional, foi adicionada uma especialização em **Análise de Vulnerabilidades (Abordagem Defensiva)**.

**Por quê?**
- Em segurança da informação, apontar uma falha sem entender o contexto (ambiente, arquitetura, superfície de ataque, impacto) gera falsos positivos ou correções incompletas.
- O objetivo do **GuardAI** é ensinar o estudante a pensar como um analista de segurança: investigar o cenário primeiro, identificar vulnerabilidades, avaliar riscos (probabilidade × impacto) e propor mitigações práticas e seguras (como no exemplo de hashing de senhas com `PBKDF2-HMAC-SHA256` e salt por usuário no lugar de `SHA-256` puro).

---

## 2. Arquivos Criados e Alterados

A especialização foi construída utilizando apenas arquivos de configuração, conhecimento, persona e skills:

| Tipo | Caminho | Descrição da Mudança |
| :--- | :--- | :--- |
| **Skill (Criado)** | `skills/vulnerability-analysis/SKILL.MD` | Define a skill `vulnerability-analysis` com metadados (`name` e `description`), gatilhos de uso (CVEs, falhas de segurança, avaliação de servidores, riscos) e o processo passo a passo de análise defensiva. |
| **Skill Docs (Criado)** | `skills/vulnerability-analysis/README.MD` | Documentação complementar explicando o propósito e o uso da skill de análise de vulnerabilidades. |
| **Conhecimento (Criado)** | `agent/knowledge/security-basics.md` | Base de conhecimento com fundamentos essenciais de Segurança da Informação: **Vulnerabilidade**, **Ameaça**, **Risco** e princípios de segurança (**Confidencialidade**, **Integridade**, etc.). |
| **Persona (Alterado)** | `agent/persona.md` | Adicionada a seção `# Especialização em Segurança`, orientando o agente a formar profissionais capazes de pensar como analistas de segurança. |
| **Orquestração (Alterado)** | `AGENTS.md` | Adicionada a seção `## Security Skills` listando a skill `vulnerability-analysis` e os cenários em que ela deve ser acionada (vulnerabilidades, riscos, falhas de segurança, boas práticas e análise defensiva). |

> **Nota:** Este repositório documenta exclusivamente as adições e alterações realizadas na especialização do agente, sem incluir os arquivos originais da base.

---

## 3. Como Rodar o Agente no Harness e Melhoria Escolhida

### Como executar
1. Clone ou abra a pasta do projeto em qualquer **harness compatível com o padrão `AGENTS.md`** (como Antigravity, Claude Code via `CLAUDE.md`, Codex ou Gemini CLI).
2. O harness lerá automaticamente o arquivo `AGENTS.md` na raiz do projeto, carregando a persona (`agent/persona.md`), a base de conhecimento (`agent/knowledge/security-basics.md`) e as skills (`skills/vulnerability-analysis/SKILL.MD`).
3. Para testar em ambiente de laboratório, utilize o código local de `agent/app.py` e interaja com o agente pedindo uma análise de segurança ou revisão de código.

### Melhoria Escolhida
A melhoria central foi estruturar o fluxo de **análise defensiva guiada por contexto**:
- Antes de entregar uma correção pronta, o agente faz perguntas para entender o cenário e o nível do estudante.
- Ao analisar código (como o `app.py` de laboratório), o agente identifica não apenas a falha imediata (ex.: SQL Injection), mas também problemas estruturais de segurança (ex.: uso de `SHA-256` puro sem salt para senhas), explicando o *porquê* do risco e guiando para a solução robusta (`PBKDF2-HMAC-SHA256` com salt único por usuário e comparação em tempo constante com `hmac.compare_digest`).

---

## 4. Evidências e Prints

> Espaço reservado para incluir os prints que comprovam o funcionamento do agente:
> - **Análise do `app.py`:** captura da revisão de segurança identificando vulnerabilidades e propondo correções.
> - **Perguntas de contexto:** captura mostrando o agente investigando o cenário antes de agir.
> - **Comparação:** resposta do GuardAI versus um chat genérico para a mesma pergunta.
