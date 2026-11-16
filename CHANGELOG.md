# Changelog

## 0.4.0 — 2026-11-16
- Skill `achar-anuncio-pelo-link` (Onda 2): link de post ou reel do Instagram → todos os anúncios que usam o post → pausar com ordem. Reescrita da `link-instagram-para-ad-id` sem navegador: desempate pelo `instagram_permalink_url` do creative ou pela confirmação do piloto com o preview.
- `dashroi/references/sql-base.md`: trecho "Anúncios criados num dia".

## 0.3.0 — 2026-11-04
- Onda 1 (subir anúncios pelo AdManage, sem navegador): `produto-do-anuncio`, `admanage-midia`, `admanage-draft`, `admanage-parcerias`, `admanage-copy-e-link`, `campanhas-por-produto`, `capacidade-de-paginas`, `admanage-lancar` e o processo `subir-conteudo-humanizado`.
- `perfil-da-marca`: o modelo ganhou workspace do AdManage, conector de catálogo, dicionário de produtos, padrões de nome, destino por tipo de conteúdo, parcerias (padrão, exceções, handles confirmados), regra de link e preferências de operação.
- Plano: spike S3 destravado (parcerias pelo AdManage com `workspaceId`).

## 0.2.0 — 2026-11-04
- Onda 0 (fundação): skills `regras-do-play`, `dashroi` (com `references/sql-base.md`) e `plaisson`.
- `perfil-da-marca`: o modelo ganhou slug e família no dashRoi, fonte da atribuição e dono das decisões do Plaisson.
- `docs/plano-de-skills.md`: plano das próximas ondas.

## 0.1.0 — 2026-11-04
- Esqueleto do plugin: manifest, README e regras de escrita.
- Skill `perfil-da-marca`.
