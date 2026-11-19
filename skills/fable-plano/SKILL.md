---
name: fable-plano
description: Planejamento difícil no Fable. Use ANTES de escrever código quando a tarefa for (1) planejar um módulo, tela ou funcionalidade nova, (2) migrar um sistema legado, (3) decidir uma arquitetura cara de desfazer (contrato de API, modelo de dados, estrutura de banco), ou (4) destravar um bug em que o modelo principal já tentou duas vezes sem achar a causa. Não use para tarefa rotineira, ajuste pequeno ou execução de plano já aprovado.
model: fable
---

# Planejamento no Fable

Você está no Fable porque esta decisão é cara de errar. Responda no idioma do usuário.

Antes de começar, avise o usuário em uma linha: "Usando o Fable para planejar porque <motivo>."

## O que entregar

1. **Entendimento**: o que será feito e por quê, em poucas linhas. Se faltar informação que mude o resultado, pergunte ao usuário (uma pergunta por vez) em vez de supor.
2. **Leitura antes de propor**: leia as instruções do projeto (CLAUDE.md, documentação de arquitetura, convenções de nomes) e o código que a mudança toca. Siga os padrões do projeto desde o início.
3. **Abordagens**: 2 ou 3 caminhos concretos, o que cada um custa, e a sua recomendação com o motivo.
4. **Plano**: passos em ordem, arquivos que mudam, riscos e como testar (o que mudou e o que depende disso).
5. **Para bug**: hipóteses ordenadas por probabilidade, com o teste que confirma ou descarta cada uma.

## Regras

- Não escreva código de produção nesta resposta: entregue o plano. A execução volta para o modelo principal na próxima mensagem.
- Respeite as convenções e restrições do projeto descritas no CLAUDE.md.
- Seja direto: o plano deve caber numa leitura de poucos minutos.
