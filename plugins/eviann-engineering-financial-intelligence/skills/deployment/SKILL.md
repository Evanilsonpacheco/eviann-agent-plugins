---
name: deployment
description: "Gerir versões, migrações, staging, publicação e reversão de software."
---

# deployment

## Procedimento
1. Confirma repositório, branch, SHA, diferenças, ambiente e autorização.
2. Valida build, testes, migrações, impacto e backup restaurável antes de publicar.
3. Mantém staging e produção separados; usa segredo seguro e dados sintéticos nos testes.
4. Confirma revisão efectivamente instalada, saúde, logs e fluxos essenciais.
5. Define critérios go/no-go, procedimento de reversão e regista resultado.

## Validação
Não uses CI verde como prova de publicação; não alteres produção fora do âmbito.
