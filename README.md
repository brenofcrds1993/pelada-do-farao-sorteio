# ⚽ Pelada do Faraó — Hub Oficial (JogaData)

Hub público da **Pelada do Faraó** publicado via GitHub Pages: reúne a página de entrada do **Portal Oficial**, o **Sorteio Transparente de Times** e o **Estúdio Time da Rodada**.

> **Para agentes de IA:** comece por [`AGENTS.md`](./AGENTS.md).

---

## 🔗 Links Públicos

| Funcionalidade | URL | O que faz |
| :--- | :--- | :--- |
| **Portal Oficial (Home)** | https://brenofcrds1993.github.io/pelada-do-farao/ | Vitrine JogaData com resumo da Temporada 2026 e redirecionamento automático para o portal na AWS (`?go=1` entra direto; `?pause=1` abre pausado). |
| **Sorteio de Times** | https://brenofcrds1993.github.io/pelada-do-farao/sorteio.html | Lê a Ata Oficial colada do WhatsApp (`✅`), equilibra 4 times (5 ou 6 na linha) com `SEED` auditável e gera a imagem pronta pro grupo. |
| **Estúdio Time da Rodada** | https://brenofcrds1993.github.io/pelada-do-farao/estudio.html | Gera o Card 1 (Foto do time campeão), o Card 2 (Campinho com recorte de rosto) e a legenda do Instagram via API do Gemini. |

---

## 📁 Estrutura do Repositório

```text
pelada-do-farao/
├── index.html                  # Home / redirecionador JogaData → Portal Oficial + acesso às ferramentas
├── sorteio.html                # Sorteio de Times (100% no navegador + WebMCP)
├── estudio.html                # Estúdio Time da Rodada (Canvas 1080×1350 + Gemini API)
├── portal/
│   └── index.html              # Redirecionamento de compatibilidade para a Home (../)
├── assets/
│   ├── escudo-farao.png        # Escudo transparente da Pelada do Faraó
│   ├── escudo-farao-dark.png   # Variante escura do escudo
│   └── logo-jogadata.png       # Marca oficial JogaData
├── docs/
│   ├── MANUAL_DIRETORES.md             # Passo a passo para os diretores gerarem o Time da Rodada
│   ├── MANUAL_PRESIDENTE_FINANCEIRO.md # Guia ilustrado do Controle Financeiro da Diretoria
│   ├── REGRAS_DE_NEGOCIO.md            # Invariantes de domínio (5/6 na linha, coringa, sigilo, identidade)
│   └── WEBMCP.md                       # Contrato das ferramentas WebMCP em sorteio.html
├── AGENTS.md                   # Guia enxuto e ponteiros de contexto para agentes de IA
├── CLAUDE.md                   # Ponteiro para AGENTS.md
└── README.md                   # Este arquivo
```

---

## ⚡ Como funciona cada ferramenta

### 1. Portal Oficial (`index.html`)
Apresenta os números da temporada e as 6 telas do portal (**Visão Geral**, **Classificação**, **Rodadas**, **Seleção do Mês**, **BID do Atleta** e **Stories**) e redireciona para o portal oficial do JogaData na AWS.

### 2. Sorteio de Times (`sorteio.html`)
- **Direto do WhatsApp:** cola a Ata Oficial inteira, identifica automaticamente os confirmados (`✅`) e salva nível/posição no aparelho (`localStorage`).
- **2 modalidades:** **Enquete (4 opções A–D)** com trava anti-repetição ou **Sorteio Direto (1 opção)**.
- **Transparente e auditável:** 100% client-side, 5 ou 6 na linha, no máximo 1 coringa por time, código `SEED` verificável e suporte nativo a **WebMCP** ([ver contrato](./docs/WEBMCP.md)).

### 3. Estúdio Time da Rodada (`estudio.html`)
- 4 temas oficiais Preto & Amarelo com o escudo da Faraó e o logo do JogaData nos 2 cards.
- Recorte circular dos rostos direto da foto do time campeão (5+G ou 6+G).
- Geração opcional de legenda e pôster via chave própria da API do Gemini (ver [Manual dos Diretores](./docs/MANUAL_DIRETORES.md)).
