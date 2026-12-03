# ⚽ Pelada do Faraó — Sorteio Oficial de Times

Ferramenta pública, aberta e auditável para sorteio equilibrado de times da **Pelada do Faraó** (powered by JogaData).

🔗 **Acesse a ferramenta online:** [https://brenofcrds1993.github.io/pelada-do-farao-sorteio/](https://brenofcrds1993.github.io/pelada-do-farao-sorteio/)

---

## Como usar (Fluxo rápido direto do WhatsApp)

1. **Colar a Ata Oficial do WhatsApp:** cole a mensagem inteira do grupo — o site lê automaticamente **Mensalistas**, **Lista de Prioridade** e **Diaristas**, separa quem tem `✅` (confirmado) de quem tem `❌` (não vai), e ignora regras, preços e cabeçalhos.
2. **Confirmar os atletas:** revise a lista de confirmados com 1 toque (marcar/desmarcar, editar nome ou adicionar alguém de última hora).
3. **Coleta rápida de Posição e Nível:** toque em `ZAG / MEI / ATA` e no nível `1–7` sem precisar digitar nada. As escolhas ficam salvas no seu aparelho (`localStorage`) para agilizar os próximos sorteios.
4. **Escolher a modalidade e sortear:**
   - **Enquete (4 Opções — A, B, C, D):** gera 4 cenários equilibrados para votação no grupo, com trava anti-repetição (mesma dupla em no máximo 2 opções).
   - **Sorteio Direto (1 Opção):** gera uma única combinação oficial considerando apenas **posição e nível**.
5. **Enviar no WhatsApp:** baixe ou compartilhe a **imagem otimizada para tela de celular** (fontes grandes, cores distintas por time e nível/posição ocultos) ou copie o texto formatado.

> Também há a aba **Lista Pronta (CSV)** para colar diretamente no formato `Nome, Nível, Posição`.

---

## Por que você pode confiar no sorteio?

- **100% no navegador (sem servidor):** todo o código está neste único arquivo [`index.html`](./index.html) e roda localmente no celular ou computador de qualquer membro.
- **Algoritmo transparente:** pergunta na página quantos atletas jogam na linha (**5 ou 6 na linha**), cria vagas de `CORINGA` com nível calculado automaticamente quando necessário e executa **300 simulações** com **1.000 trocas** cada, equilibrando soma de níveis (peso 10x) e formação ideal (**2-2-1** para 5 na linha ou **2-2-2** para 6 na linha; peso 2x).
- **Seed verificável:** cada sorteio exibe um código `SEED` no print e no texto copiado. Qualquer pessoa com a mesma lista e o mesmo `SEED` obtém exatamente os mesmos times.

---

## Suporte a WebMCP (Gemini / Modo Tarefa no navegador)

A página expõe ferramentas **WebMCP** nativamente (`document.modelContext` / `navigator.modelContext` + `<form toolname>` declarativo), permitindo pedir direto ao Gemini com a aba aberta:

- `draw_from_whatsapp` — recebe a Ata Oficial copiada do WhatsApp, extrai confirmados (`✅`), usa perfis salvos no navegador e gera o sorteio (`poll` ou `direct`) em um passo.
- `parse_whatsapp_list` — extrai os confirmados e informa quais atletas novos precisam de nível e posição.
- `draw_teams` — executa o sorteio a partir de lista estruturada `{ name, skill, pos }`.
- `export_draw_image` — baixa a imagem PNG otimizada para celular do sorteio gerado.

