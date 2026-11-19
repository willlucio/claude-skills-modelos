## Uso de modelos (economia do limite semanal do Fable)

- **Opus** (modelo da sessão): conversa, código e execução do dia a dia.
- **Sonnet** (agentes auxiliares): varrer repositórios, ler muitos arquivos, rodar baterias de teste.
- **Haiku** (agente com `model: haiku`): busca trivial, como achar um arquivo ou conferir um nome.
- **Fable**: só pelas skills `fable-plano` (planejamento difícil, bug travado) e `fable-revisao` (revisão final antes do PR).
- Ao acionar o Fable, avisar o motivo em uma linha antes; o usuário pode vetar.
- Preferir acionar o Fable no começo da tarefa ou em conversa enxuta: trocar de modelo faz o novo modelo reler a conversa inteira.
- Se aparecer o aviso de limite do Opus, sugerir `/model sonnet` para continuar.
