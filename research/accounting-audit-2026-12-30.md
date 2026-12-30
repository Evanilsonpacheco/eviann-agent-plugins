# Estudo e construção: auditoria de lançamentos contabilísticos

**Estado em 30/12/2026:** protótipo privado; nenhuma edição comercial publicada. Esta ramificação regista a investigação e os testes sem expor o código experimental.

## Ponto de partida

Os dois plugins da versão 1.0.0 são conjuntos de instruções. A competência `accounting-validation` descreve verificações, mas não calcula excepções a partir de exportações contabilísticas.

## Trabalho efectuado

Foi construído, em área privada, um protótipo `accounting-journal-audit` com `SKILL.md`, auditor Python de CSV, documentação e testes. O ficheiro exige `journal_id,line_id,account,debit,credit`. Usa aritmética decimal exacta; identifica campos inválidos, montantes negativos, linhas com ambos os lados positivos ou ambos a zero, identificadores duplicados e partidas desequilibradas. Não altera o CSV. O resultado distingue linhas válidas e excluídas.

Durante a revisão, detectou-se que a primeira ocorrência de um identificador duplicado era inicialmente contada. A lógica foi corrigida para excluir todas as ocorrências de qualquer identificador duplicado.

**Prova local:** `python3 -m unittest discover -s tests -v` — seis testes aprovados em 30/12/2026. Casos: precisão decimal, duplicados e desequilíbrio, exclusão simétrica de duplicados, montantes inválidos, cabeçalho em falta, isolamento entre partidas e preservação do CSV de origem. A prova não demonstra execução em ChatGPT, Codex ou Claude.

## Compatibilidade a verificar

- OpenAI: o formato portátil usa `plugin.json` na raiz e `skills/<nome>/SKILL.md`; instruções podem existir sem servidor MCP. https://developers.openai.com/plugins/build/plugins
- Claude Code: competências usam `SKILL.md` e frontmatter; distribuição e comportamento exigem teste específico. https://code.claude.com/docs/en/skills
- O script requer ambiente Python autorizado. Não se deve prometer execução na interface sem essa capacidade.

## Procura e limites

O quadro público da Agensi existe em https://www.agensi.io/requests, mas a página textual consultada devolve “Loading requests…”, sem pedidos individuais verificáveis. A escolha comercial não está validada por dados de vendas. Ainda falta confirmação escrita de pagamentos a residentes em Angola.

## Próxima etapa

1. Obter pedidos concretos ou outro sinal verificável de procura.
2. Auditar exportações CSV anonimizadas, privacidade e limites de volume.
3. Empacotar e testar por plataforma, com registo de resultados.
4. Definir edição comercial distinta, após revisão de licenças e condições de recebimento.
