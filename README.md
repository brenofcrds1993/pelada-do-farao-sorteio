# ⚽ Pelada do Faraó — Sorteio Oficial de Times

Ferramenta pública, aberta e auditável para sorteio equilibrado de times da **Pelada do Faraó** (powered by JogaData).

🔗 **Acesse a ferramenta online:** [https://brenofcrds1993.github.io/pelada-do-farao-sorteio/](https://brenofcrds1993.github.io/pelada-do-farao-sorteio/)

---

## Modalidades de Sorteio

1. **Enquete (4 Opções — A, B, C, D)**
   - Gera 4 cenários equilibrados para votação no grupo.
   - Aplica trava anti-repetição: a mesma dupla de jogadores não se repete em mais de 2 opções.
2. **Sorteio Direto (1 Opção — Posição e Nível)**
   - Gera uma única combinação oficial, equilibrada apenas por **nível** e **posição** (sem enquete).

---

## Por que você pode confiar no sorteio?

- **100% no navegador (sem servidor):** todo o código está neste único arquivo [`index.html`](./index.html) e roda localmente no celular ou computador de qualquer membro.
- **Algoritmo transparente:**
  - Divide os atletas em times de **5 jogadores** (criando `CORINGA` com nível calculado automaticamente quando necessário).
  - Executa **300 simulações** com **1.000 otimizações por simulação**, minimizando a diferença de soma de níveis entre os times (peso 10x) e buscando a formação ideal de **2 ZAG, 2 MEI, 1 ATA** (peso 2x).
- **Seed verificável (Auditoria):** cada sorteio gera um código `SEED` exibido no print e no texto copiado. Qualquer membro que colar a mesma lista e o mesmo `SEED` obtém exatamente os mesmos times.
- **Privacidade no print e no WhatsApp:** posições e níveis ficam ocultos na imagem salva e no texto copiado para evitar discussões no grupo.

---

## Formato da lista de entrada

Um jogador por linha no formato `Nome, Nível, Posição` (`zag`, `mei` ou `ata`):

```text
Breno, 7, ata
João, 5, zag
Pedro, 6, mei
Lucas, 4, zag
Marcos, 5, mei
```
