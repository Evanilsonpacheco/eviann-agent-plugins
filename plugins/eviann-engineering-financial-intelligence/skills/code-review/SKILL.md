---
name: code-review
description: "Rever alterações de código para defeitos, vulnerabilidades, regressões e complexidade desnecessária."
---

# code-review

## Procedimento
1. Identifica diff, comportamento esperado e contexto mínimo.
2. Procura erros de lógica, validação, autorização, condições de corrida, dados nulos e escalabilidade.
3. Prioriza achados por impacto com ficheiro/linha, reprodução e correcção mínima.
4. Verifica testes relevantes e cobertura de casos limite.
5. Distingue achados confirmados de hipóteses; não refactorizes fora do âmbito.

## Validação
Mantém a revisão independente da implementação; não aproves só por lint verde.
