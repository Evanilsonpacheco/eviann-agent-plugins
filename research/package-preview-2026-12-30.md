# Protótipos de empacotamento — 30/12/2026

Foram preparados dois arquivos privados com o mesmo núcleo `accounting-journal-audit`:

- OpenAI Agent Plugins: `plugin.json` na raiz, `skills/accounting-journal-audit/SKILL.md` e `skills/accounting-journal-audit/scripts/audit_journal.py`.
- Claude Code: `accounting-journal-audit/SKILL.md` e `accounting-journal-audit/scripts/audit_journal.py`.

Ambos passaram `ZipFile.testzip()`; o auditor passou seis testes unitários locais. Não houve instalação nem execução em ChatGPT, Codex, claude.ai ou Claude Code. Os arquivos contêm código experimental e permanecem fora do ramo público principal.

Fontes de formato: https://developers.openai.com/plugins/build/plugins e https://code.claude.com/docs/en/skills.

Próxima prova: instalar num ambiente de teste para cada plataforma, invocar a competência com um CSV sintético, confirmar que o script é executável e comparar o relatório com os resultados esperados.