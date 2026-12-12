# Contrato WebMCP (`sorteio.html`)

`sorteio.html` registra ferramentas WebMCP via `document.modelContext` / `navigator.modelContext` e formulário declarativo (`<form toolname>`), permitindo que agentes de navegador executem o sorteio diretamente na aba aberta.

| Ferramenta | Entrada principal | Comportamento |
| :--- | :--- | :--- |
| `draw_from_whatsapp` | `ata_text`, `mode` (`poll` \| `direct`), `players_per_team` (`5` \| `6`) | Extrai confirmados (`✅`), aplica perfis salvos no `localStorage` e executa o sorteio em um passo. |
| `parse_whatsapp_list` | `ata_text` | Retorna confirmados detectados e lista quais atletas novos precisam de nível e posição. |
| `draw_teams` | `players: [{ name, skill, pos }]`, `mode`, `players_per_team` | Executa o sorteio equilibrado (300 simulações × 1.000 trocas) e retorna os times + `SEED`. |
| `export_draw_image` | — | Gera e baixa a imagem PNG otimizada para celular do último sorteio exibido na tela. |

## Manutenção

Ao alterar a assinatura ou o nome de qualquer ferramenta em `sorteio.html`, atualizar esta tabela no mesmo commit.
