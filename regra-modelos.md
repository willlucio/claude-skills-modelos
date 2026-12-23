## Uso de modelos (economia do limite semanal do Fable)

- **Opus** (modelo da sessão, em esforço `medium`): conversa, código e execução do dia a dia.
- **Opus em esforço `high`**: skill `opus-alto`, em execução difícil (cálculo financeiro, SQL que grava dados, contrato de API, bug que não saiu na primeira tentativa). Vale até o fim da resposta; acionar de novo se o trabalho difícil continuar.
- **Sonnet** (agentes auxiliares): varrer repositórios, ler muitos arquivos, rodar baterias de teste.
- **Haiku** (agente com `model: haiku`): busca trivial, como achar um arquivo ou conferir um nome.
- **Fable**: só pelas skills `fable-plano` (planejamento difícil, bug travado) e `fable-revisao` (revisão final antes do PR).
- Ao acionar o Fable, avisar o motivo em uma linha antes; o usuário pode vetar.
- As skills do Fable não veem a conversa: passar nos argumentos a pasta, a branch, o pedido, as decisões tomadas e o que já foi testado.
- Depois do `fable-plano`, fazer ao usuário as perguntas que o plano devolver, uma por vez, antes de executar.
- Se aparecer o aviso de limite do Opus, sugerir `/model sonnet` para continuar.
