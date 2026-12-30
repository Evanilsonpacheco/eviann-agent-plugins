---
name: database-security
description: "Validar isolamento de dados, controlo de acessos, integridade referencial e credenciais em bases de dados."
---

# database-security

## Procedimento
1. Identifica modelo de ameaça, tenants, papéis, dados sensíveis e operações autorizadas.
2. Confirma isolamento de leitura e escrita, permissões mínimas, constraints e transacções.
3. Testa acessos cruzados, falhas parciais, idempotência e operações concorrentes em dados fictícios.
4. Mantém segredos fora de chats, logs e repositórios; usa mecanismos autorizados.
5. Antes de alterações, cria backup e verifica a reversão; não desactives protecções para obter testes verdes.

## Validação
Se não houver ambiente isolado ou autorização, limita-te ao diagnóstico.
