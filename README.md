# Skills de uso de modelos para o Claude Code

Duas skills e uma regra curta para gastar o limite semanal do **Fable** só onde ele faz diferença, deixando o **Opus** como modelo principal e o **Sonnet**/**Haiku** nos agentes auxiliares.

| Modelo | Quando entra |
|---|---|
| **Opus** | Conversa, código e execução do dia a dia (modelo padrão) |
| **Sonnet** | Agentes auxiliares: buscas em repositório, leitura de muitos arquivos, testes |
| **Haiku** | Buscas triviais |
| **Fable** | Só pelas skills abaixo |

## As skills

- **`fable-plano`**: planejamento difícil antes de escrever código (funcionalidade nova, migração de legado, arquitetura cara de desfazer, bug que o modelo principal não resolveu em duas tentativas). Entrega só o plano.
- **`fable-revisao`**: revisão final do diff antes do pull request. Só relata os achados; não altera arquivos.

As duas usam `model: fable` no cabeçalho: o Fable vale só naquela resposta e, na mensagem seguinte, o Claude Code volta ao modelo da sessão, com todo o contexto da conversa.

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
4. Reinicie o Claude Code.

## Uso

- O Claude aciona as skills sozinho nos casos descritos e avisa antes: "Usando o Fable…".
- Para chamar manualmente: `/fable-plano` ou `/fable-revisao`.
- `/status` mostra o modelo atual; `/usage` mostra o consumo (tecla `w` para os últimos 7 dias).

## Observações

- O acesso ao Fable depende do seu plano; em alguns, ele aparece como "Requires usage credits".
- O fallback automático do Claude Code não troca de modelo por limite de uso, só por sobrecarga. Ao bater o limite de um modelo, troque com `/model`.
- As skills são só instruções (Markdown); não executam código.
