# Eviann Agent Plugins

[English version](README.en.md)

Dois plugins de **Skills de instruções** para ChatGPT e Codex, concebidos por Evanilson Pacheco para apoiar trabalho em desenvolvimento de software, gestão de contexto, finanças, contabilidade e fiscalidade angolana. A redacção e a preparação técnica tiveram assistência do ChatGPT.

## Plugins

| Plugin | Skills | Ficheiro para importação |
| --- | ---: | --- |
| **Eviann — AI Efficiency** | 8 | [Eviann_AI_Efficiency.zip](dist/Eviann_AI_Efficiency.zip) |
| **Eviann — Engineering & Financial Intelligence** | 8 | [Eviann_Engineering_Financial_Intelligence.zip](dist/Eviann_Engineering_Financial_Intelligence.zip) |

### Eviann — AI Efficiency

`token-efficiency`, `context-management`, `task-execution`, `quality-assurance`, `research-efficiency`, `document-processing`, `project-continuity` e `tool-selection`.

Orienta a selecção de contexto, a execução verificável, a pesquisa, o tratamento de documentos e o controlo de qualidade. Não mede nem garante poupanças de tokens ou de quota.

### Eviann — Engineering & Financial Intelligence

`software-architecture`, `code-review`, `database-security`, `automated-testing`, `deployment`, `financial-logic`, `accounting-validation` e `angola-tax-compliance`.

Orienta análise técnica, segurança, testes e validação financeira e contabilística. A Skill fiscal exige verificação de legislação vigente e não substitui homologação, validação profissional nem provas de conformidade.

## Instalação no ChatGPT web

1. Descarrega cada ZIP da tabela. Confirma que o arquivo contém `plugin.json` e oito pastas `skills/<nome>/SKILL.md` na raiz.
2. Abre **Plugins → Add ZIP file** no ChatGPT web, quando a opção estiver disponível na tua conta, e importa cada ficheiro separadamente.
3. Confirma os dois plugins em **Installed** e testa uma Skill relevante numa conversa. No Codex web, procura-os em **Sources → Use plugins**, quando essa opção estiver disponível.

Os plugins contêm apenas instruções: não incluem MCP, hooks, executáveis, credenciais ou ligações a fornecedores de IA externos. A sua disponibilidade varia conforme o plano e a interface. A importação no navegador não instala programas no computador.

Este repositório público disponibiliza os ficheiros para descarga; não publica os plugins no directório público do ChatGPT.

## Estrutura e manutenção

As fontes editáveis estão em [`plugins/eviann-ai-efficiency/`](plugins/eviann-ai-efficiency/) e [`plugins/eviann-engineering-financial-intelligence/`](plugins/eviann-engineering-financial-intelligence/). Cada ZIP em `dist/` corresponde ao respectivo plugin na versão `1.0.0`. Ao editar uma Skill, actualiza a versão do manifesto, reconstrói o ZIP e confirma os seus nove ficheiros antes de importar uma nova versão.

Para remover, desinstala cada plugin nas definições de Plugins. Nenhuma configuração `AGENTS.md` é alterada pelos ZIPs.

## Estado da validação

Foram confirmados a integridade dos ZIPs, os manifestos, os oito ficheiros `SKILL.md` por pacote e a unicidade dos 16 nomes. A aparição das Skills numa conta não mede ganhos de eficiência. Compara tarefas equivalentes e verifica correcção, omissões, duração e intervenções necessárias.

## Autoria

Direcção do projecto: **Evanilson Pacheco**. Redacção e preparação técnica com assistência do ChatGPT.
