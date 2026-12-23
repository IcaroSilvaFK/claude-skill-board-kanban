# Board de acompanhamento: skill para Claude Code

Skill que mantém um kanban de acompanhamento de cards (bugs e PBIs) publicado como artifact do Claude. A página lê os cards ao vivo de um banco e mostra:

- **Kanban por etapa:** Na fila, Desenvolvimento, Revisão, Testes, Push, PR e card, Aguardando merge, No QA, Concluído e Bloqueado.
- **Marcação de trabalho:** card animado quando está "trabalhando agora" e etiqueta "aguarda PO".
- **Progresso:** porcentagem de cards concluídos (aprovados pelo QA) e das etapas feitas, com barra no topo e o percentual de cada card na lista; no BI, a proporção de bugs x features e quanto de cada tipo já foi concluído.
- **Navegação:** busca, filtros, visão em lista, aba BI e painel de detalhes com as sete etapas.
- **Feedback por card:** ficou bom, precisa ajustar ou problema, guardado para revisar o trabalho depois.
- **Rastro do agente:** cada card mostra o que o agente está fazendo agora, os passos executados (recolhíveis) e o custo estimado em tokens e US$; no BI, o ranking das atividades que mais consumiram tokens.

## Prints

**Kanban por etapa.** O card em trabalho fica animado, e os 7 traços mostram as etapas.

![Kanban](docs/kanban.png)

**Detalhes do card.** Mostra as etapas, os PRs, o responsável e o feedback.

![Detalhes do card](docs/detalhes.png)

**Backlog em lista**

![Lista](docs/lista.png)

**Relatórios (BI).** Funil de entrega, onde estão os cards, o que está travando e o feedback.

![BI](docs/bi.png)

## Instalação

Dentro do Claude Code (2.1.275 ou superior), em um passo:

```
/plugin install board-de-acompanhamento --marketplace IcaroSilvaFK/claude-skill-board-kanban
```

Ou em dois passos, adicionando o marketplace e instalando o plugin:

```
/plugin marketplace add IcaroSilvaFK/claude-skill-board-kanban
/plugin install board-de-acompanhamento@icarosilvafk
```

Pelo terminal:

```bash
claude plugin marketplace add IcaroSilvaFK/claude-skill-board-kanban
claude plugin install board-de-acompanhamento@icarosilvafk
```

Para atualizar: `claude plugin marketplace update icarosilvafk && claude plugin update board-de-acompanhamento`.

Sem plugin, copie a pasta da skill:

```bash
git clone https://github.com/IcaroSilvaFK/claude-skill-board-kanban
cp -r claude-skill-board-kanban/skills/board-de-acompanhamento ~/.claude/skills/
```

## Conteúdo

```
.claude-plugin/
  plugin.json             # manifesto do plugin
  marketplace.json        # este repositório também é o marketplace
skills/board-de-acompanhamento/
  SKILL.md                # instruções para o agente: esquema dos cards, etapas, como atualizar
  template/
    index.html            # página do board (dados de exemplo no bloco <script id="dados">)
    logo.svg              # logo genérico, troque pelo seu
```

## Uso

1. Personalize `template/index.html`:
   - `ORG`: link do seu quadro;
   - `RESPONSAVEL`;
   - títulos da barra e do projeto;
   - logo e cores, se quiser (variáveis CSS do `:root`).
2. Peça ao Claude: "cria um board novo para a sprint X". Ele publica o artifact e popula os cards a partir do seu quadro.
3. Durante o trabalho, o agente atualiza os cards a cada mudança de etapa: dev, revisão, testes, push, PR, merge e QA.
