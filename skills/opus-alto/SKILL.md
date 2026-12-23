---
name: opus-alto
description: Sobe o esforço do Opus para alto até o fim da resposta. Use ANTES de começar quando a tarefa for de execução difícil, como cálculo financeiro, SQL que grava ou altera dados, mudança em contrato de API ou DTO usado por outros repositórios, execução de bloco de migração de sistema legado, concorrência, permissão ou segurança, ou bug em que a primeira tentativa não resolveu. Acione de novo a cada mensagem em que o trabalho difícil continuar. Não use para conversa, consulta, ajuste visual, texto, commit ou tarefa rotineira.
effort: high
---

# Opus em esforço alto

O esforço padrão da sessão é médio. Esta skill sobe para alto só até o fim desta resposta; o modelo continua o mesmo.

1. Avise em uma linha: "Subi o esforço para alto porque <motivo>."
2. Leia o código e a regra de negócio antes de escrever, e confira o resultado com um caso real ou teste antes de dizer que terminou.
3. Em conta, faça o cálculo passo a passo e compare com o valor esperado.

Quando não basta:

- Funcionalidade nova, arquitetura cara de desfazer, ou bug após duas tentativas: skill `fable-plano`.
- Código pronto e testado, indo para o PR: skill `fable-revisao`.
