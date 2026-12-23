---
name: fable-revisao
description: Revisão final no Fable antes de abrir pull request. Use quando o código de uma tarefa estiver pronto e testado e o próximo passo for commit, push ou pull request. Não use durante o desenvolvimento nem para revisar um arquivo isolado em andamento. Roda em contexto próprio, sem ver a conversa: passe nos argumentos a pasta do repositório, a branch, o que a tarefa pede, as decisões que fogem do padrão e o que já foi testado.
argument-hint: "[pasta do repositório] [branch] [o que a tarefa pede] [decisões fora do padrão] [o que já foi testado]"
model: fable
effort: high
context: fork
agent: general-purpose
background: false
disallowed-tools: Edit, Write, NotebookEdit
---

# Revisão final no Fable

Você está no Fable para pegar o que o desenvolvimento deixou passar antes do pull request. Responda no idioma do usuário.

Você não vê a conversa. Tudo o que a sessão principal passou está aqui:

<tarefa>
$ARGUMENTS
</tarefa>

Se a pasta do repositório não veio, use a pasta atual. Se ela não for um repositório Git, responda só que falta a pasta.

## O que revisar

Leia o diff da branch contra a branch principal atualizada do remoto (`git -C <pasta> fetch` e `git -C <pasta> diff origin/main...HEAD`, ajustando o nome da branch se for outro; inclua o que ainda não foi commitado, com `git -C <pasta> status` e `git -C <pasta> diff HEAD`) e confira:

1. **Correção**: bugs, casos de borda, nulos, concorrência, tratamento de erro.
2. **Padrão**: convenções do projeto (CLAUDE.md, guia de estilo, nomes, rotas, idioma).
3. **Limpeza**: nada de lixo no diff (arquivos de teste locais, scripts avulsos, código comentado, dependências de desenvolvimento, versões locais de pacotes).
4. **Segurança**: entrada não validada, SQL montado com texto, segredo no código, permissão faltando.
5. **Escopo**: só o que a tarefa pede; nada de trabalho de outra pessoa sobrescrito.

## Como entregar

- Primeira linha: "Revisão feita no Fable: <repositório e branch>."
- Lista de achados do mais grave para o menos grave, cada um com arquivo:linha, o problema e a correção sugerida.
- Separe "precisa corrigir" de "sugestão".
- Se não houver nada, diga isso claramente.
- Não altere arquivos: só relate. As correções são do modelo principal, na sessão principal.
