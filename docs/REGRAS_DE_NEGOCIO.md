# Regras de Negócio — Pelada do Faraó

Invariantes de domínio aplicados às ferramentas deste repositório.

## Sorteio de Times (`sorteio.html`)

- **Formato de linha:** oferecer exclusivamente **5 na linha** (formação alvo `2-2-1`) ou **6 na linha** (formação alvo `2-2-2`). Perguntar na página antes de sortear; manter 4 times fixos.
- **Coringas:** preencher vagas faltantes com `CORINGA` (nível calculado pela média da pelada) e distribuir no máximo **1 coringa por time** sempre que houver coringas suficientes para isso.
- **Leitor de Ata do WhatsApp:** extrair confirmados (`✅`) das seções *Mensalistas*, *Lista de Prioridade* e *Diaristas*, descartando ausentes (`❌`), cabeçalhos, regras e valores.
- **Sigilo na saída pública:** a imagem PNG e o texto copiado para o WhatsApp exibem apenas os times, nomes e o código `SEED` auditável — omitir notas de nível (`1–7`) e posições internas.
- **Reprodutibilidade:** mesma lista + mesmo `SEED` devem produzir os mesmos times.

## Estúdio Time da Rodada (`estudio.html`)

- **Identidade visual:** paleta estritamente **Preto (`#0A0D12` / `#0A0C10`) e Amarelo (`#FFD400`)** com 4 variações de tema para variar o feed do Instagram.
- **Marcas obrigatórias:** exibir o escudo transparente da Pelada do Faraó (`assets/escudo-farao.png`) e o logo do JogaData (`assets/logo-jogadata.png`) tanto no **Card 1 (Foto)** quanto no **Card 2 (Campinho)**.
- **Formação do campinho:** suportar `5 na linha + Goleiro` e `6 na linha + Goleiro`, com recorte circular do rosto direto da foto do time campeão.
- **Chave de IA:** a chave da API do Gemini fica apenas em `sessionStorage` da aba atual e é enviada via header `x-goog-api-key`; nunca comitar chaves no repositório.

## Portal & Linguagem (`index.html`)

- **Destino oficial:** redirecionar para `https://d1ljzzh2juvgmi.cloudfront.net/p/farao`, suportando `?go=1` (redirecionamento imediato) e `?pause=1` (abre pausado).
- **Tom de voz:** português simples, direto e natural do futebol amador (*números*, *assistências*, *resenha*, *ranking*, *campinho*).
- **Números do ano:** manter o resumo da temporada sincronizado com o portal oficial (`brenofcrds1993/jogadata`).
