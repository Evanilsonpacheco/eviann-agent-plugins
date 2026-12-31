# Protótipos de empacotamento — 30/12/2026

Foram preparados dois arquivos privados com o mesmo núcleo `accounting-journal-audit`:

- OpenAI Agent Plugins: `plugin.json` na raiz, `skills/accounting-journal-audit/SKILL.md` e `skills/accounting-journal-audit/scripts/audit_journal.py`.
- Claude Code: `.claude-plugin/plugin.json` e `skills/accounting-journal-audit/` na raiz.

Ambos passaram `ZipFile.testzip()`; o auditor passou seis testes unitários locais. Não houve instalação nem execução em ChatGPT, Codex, claude.ai ou Claude Code. Os arquivos contêm código experimental e permanecem fora do ramo público principal.

Fontes de formato: https://developers.openai.com/plugins/build/plugins e https://code.claude.com/docs/en/skills.

Próxima prova: instalar num ambiente de teste para cada plataforma, invocar a competência com um CSV sintético, confirmar que o script é executável e comparar o relatório com os resultados esperados.
## Ensaio de execução após extracção — 31/12/2026

Cada ZIP foi extraído separadamente para um directório temporário. O script interno foi invocado sobre um CSV sintético de duas linhas (débito e crédito de 10,25 AOA). Em ambos os pacotes o processo devolveu código 0, `status=pass`, duas linhas válidas e diferença `0.00`. A prova confirma a localização do script e a execução local depois da extracção. Não confirma reconhecimento automático da competência pelo ChatGPT, Codex ou Claude.

## Correcção de segurança de ficheiros — 31/12/2026

O argumento `--output` podia apontar para o próprio CSV de origem e substituí-lo por JSON. Foi adicionado bloqueio explícito quando os caminhos resolvidos coincidem. O teste de regressão confirmou código de saída 2 e preservação integral do ficheiro original. A bateria local passou com sete testes. Os dois ZIPs privados foram reconstruídos e passaram a verificação de integridade.

## Integridade das partidas — 31/12/2026

Partidas com uma ou mais linhas excluídas são agora assinaladas como `complete=false` e listadas em `incomplete_journals`. Mesmo quando a diferença das linhas válidas é zero, a partida original não é apresentada como integralmente verificada. Sete testes locais passaram; os dois ZIPs privados foram reconstruídos.

## Limites de entrada — 31/12/2026

O auditor lê as linhas em memória para detectar duplicações. Foram impostos limites explícitos de 10 000 000 bytes e 100 000 linhas por CSV. O oitavo teste cobre a rejeição de excesso de linhas; a bateria passou com oito testes. Os dois pacotes privados foram reconstruídos.

## Correcção do formato Claude — 31/12/2026

A primeira prévia para Claude era um directório de competência, e não um plugin Claude Code. A nova prévia contém `.claude-plugin/plugin.json` e `skills/accounting-journal-audit/` na raiz do ZIP. A verificação de integridade do arquivo passou; instalação efectiva no Claude Code continua por testar. Documentação: https://code.claude.com/docs/en/skills e https://code.claude.com/docs/en/plugins/install.

## Disponibilidade de ensaio de plataforma — 31/12/2026

O ambiente de execução disponibiliza `codex` com comandos `plugin add/list/marketplace/remove`; não disponibiliza o executável `claude`. A bateria Python local continua com oito testes aprovados. A ausência do Claude CLI impede um teste de instalação nessa plataforma neste ambiente; nenhuma instalação foi afirmada. O próximo ensaio deve usar uma configuração isolada do Codex e verificar que a competência aparece após importação, sem alterar a instalação pessoal.

## Validação de entradas ambíguas — 31/12/2026

A revisão do CSV identificou que cabeçalhos duplicados eram aceites por `csv.DictReader` e podiam substituir silenciosamente valores de uma coluna. O auditor agora rejeita cabeçalhos duplicados. O relatório JSON passou a expor `unidentified_journal_lines=true` quando existe linha inválida sem `journal_id`; nesse caso, a linha não pode ser atribuída a uma partida e os totais por partida não comprovam integralidade global. Erros de codificação UTF-8 e de escrita do relatório devolvem código 2 com erro JSON em stderr.

A bateria local passou com 11 testes (`python -m unittest discover -s tests -v`). Os dois ZIPs privados foram reconstruídos com o script actualizado; ambos passaram `ZipFile.testzip()` e comparação byte a byte do script empacotado com a fonte. Esta prova continua limitada à execução local: reconhecimento e invocação por ChatGPT/Codex ou Claude/Claude Code ainda não foram demonstrados. O comando `codex plugin add` exige um marketplace configurado; a prévia privada não foi instalada no perfil pessoal.
