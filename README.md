# Skills de uso de modelos para o Claude Code

Três skills e uma regra curta para gastar o limite semanal do **Fable** só onde ele faz diferença, deixando o **Opus** como modelo principal e o **Sonnet**/**Haiku** nos agentes auxiliares.

| Modelo | Quando entra |
|---|---|
| **Opus**, esforço `medium` | Conversa, código e execução do dia a dia (modelo padrão) |
| **Opus**, esforço `high` | Execução difícil, pela skill `opus-alto` |
| **Sonnet** | Agentes auxiliares: buscas em repositório, leitura de muitos arquivos, testes |
| **Haiku** | Buscas triviais |
| **Fable**, esforço `high` | Só pelas skills `fable-plano` e `fable-revisao` |

## As skills

- **`fable-plano`**: planejamento difícil antes de escrever código (funcionalidade nova, migração de legado, arquitetura cara de desfazer, bug que o modelo principal não resolveu em duas tentativas). Entrega só o plano.
- **`fable-revisao`**: revisão final do diff antes do pull request. Só relata os achados; não altera arquivos.

- **`opus-alto`**: sobe o esforço do Opus para `high` até o fim da resposta, sem trocar de modelo.

As duas skills do Fable usam `model: fable` com `context: fork`: rodam em um subagente próprio, que não vê a conversa, e devolvem o resultado para a sessão. Por isso o Claude passa o contexto nos argumentos, e as perguntas do plano voltam para a sessão principal fazer.

### Correção de 23/12/2026

A primeira versão usava só `model: fable`. Esse campo troca o modelo apenas quando **você** digita `/fable-plano`; quando o **Claude** aciona a skill, a sessão continua no modelo dela ([documentação](https://code.claude.com/docs/en/skills)). Na prática, o Fable quase nunca rodava. Se você instalou a versão antiga, copie as pastas de novo.

## Instalação

1. Copie as pastas de `skills/` para a pasta de skills do usuário:
   - Windows: `C:\Users\<usuário>\.claude\skills\`
   - macOS/Linux: `~/.claude/skills/`
2. Acrescente ao `~/.claude/settings.json`, sem apagar o que já existe:

   ```json
   "model": "opus",
   "env": { "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet" }
   ```

   Ou peça ao próprio Claude Code: *"Use a skill update-config e adicione ao meu settings.json de usuário `"model": "opus"` e, em `env`, `"CLAUDE_CODE_SUBAGENT_MODEL": "sonnet"`, mantendo o que já existe."*
3. Cole o conteúdo de [`regra-modelos.md`](regra-modelos.md) no seu `~/.claude/CLAUDE.md` (crie o arquivo se não existir).
4. Confira o esforço do Opus com `/effort`. `medium` é o padrão do Opus 5.5 em diante; se você salvou outro nível, a `opus-alto` pode não fazer diferença.
5. Reinicie o Claude Code.

## Uso

- O Claude aciona as skills sozinho nos casos descritos e avisa o motivo em uma linha.
- Para chamar manualmente: `/fable-plano`, `/fable-revisao` ou `/opus-alto`, com o contexto depois do nome.
- `/status` mostra o modelo atual; `/usage` mostra o consumo (tecla `w` para os últimos 7 dias).

## Observações

- Para conferir qual modelo respondeu, procure o campo `"model"` nos arquivos `.jsonl` de `~/.claude/projects/` (os subagentes ficam na subpasta `subagents`), em vez de confiar na frase da resposta.
- O acesso ao Fable depende do seu plano; em alguns, ele aparece como "Requires usage credits".
- O fallback automático do Claude Code não troca de modelo por limite de uso, só por sobrecarga. Ao bater o limite de um modelo, troque com `/model`.
- As skills são só instruções (Markdown); não executam código.
