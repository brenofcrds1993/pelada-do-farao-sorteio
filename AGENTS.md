# AGENTS.md — Pelada do Faraó (Hub Público)

Hub estático publicado via **GitHub Pages** (`https://brenofcrds1993.github.io/pelada-do-farao/`), sem build step e sem backend. Cada ferramenta vive em um único arquivo HTML autocontido.

## Context Pointers (carregue sob demanda)

- **Alterar sorteio, leitor de ata do WhatsApp ou regras de coringa/sigilo:** leia [`docs/REGRAS_DE_NEGOCIO.md`](docs/REGRAS_DE_NEGOCIO.md) e [`docs/WEBMCP.md`](docs/WEBMCP.md) antes de editar `sorteio.html`.
- **Alterar o Estúdio Time da Rodada (temas, cards 1080×1350, recorte facial ou legenda Gemini):** leia [`docs/REGRAS_DE_NEGOCIO.md`](docs/REGRAS_DE_NEGOCIO.md) e [`docs/MANUAL_DIRETORES.md`](docs/MANUAL_DIRETORES.md) antes de editar `estudio.html`.
- **Alterar dados das rodadas, banco analítico ou infraestrutura AWS do Portal:** este repo é apenas a vitrine estática; o ledger, DuckDB, SPA React e deploy AWS vivem no repositório privado `brenofcrds1993/jogadata`.

## Invariantes do Repositório

- **Zero build step:** mantenha `index.html`, `sorteio.html` e `estudio.html` autocontidos (HTML + CSS + JS inline) com caminhos relativos `./assets/...` para funcionar direto no GitHub Pages.
- **URLs estáveis:** preserve `index.html` (Home/Portal), `sorteio.html`, `estudio.html` e `portal/index.html` (redirect para `../`) para que links compartilhados no WhatsApp permaneçam válidos.
- **Identidade e tom:** use a paleta JogaData × Faraó (`#0A0D12` + `#FFD400`) e linguagem direta de futebol amador (*números*, *assistências*, *resenha*, *ranking*).
- **Segurança:** mantenha chaves de API (Gemini) exclusivamente em `sessionStorage` e envie via header `x-goog-api-key`; o repositório é público.

## Critério de Conclusão antes do Push

1. Todos os caminhos relativos (`./assets/`, `./sorteio.html`, `./estudio.html`, `./`) apontam para arquivos existentes.
2. Nenhuma chave, token ou nota técnica privada foi incluída no diff.
3. Mudanças de regras de negócio ou contrato WebMCP refletidas nos respectivos arquivos em `docs/`.
4. Push em `main` publica automaticamente no GitHub Pages.
