---
name: achar-anuncio-pelo-link
description: Acha no gerenciador da Meta todos os anúncios que usam um post ou reel do Instagram a partir do link (instagram.com/p/... ou /reel/...) e, só com ordem do piloto, pausa. Use quando o piloto mandar um link de anúncio do Instagram e pedir "qual é o ad_id disso?", "acha esse anúncio", "o CX pediu para desligar esse anúncio", "pausa o anúncio desse link". Não use para varrer anúncios por promoção que mudou (isso é a varredura de promoção) nem para achar anúncio pelo nome ou pelo ID.
---

# Achar anúncio pelo link do Instagram

Leia antes o perfil da marca (contas de anúncio, Instagram da marca, slug no dashRoi) e siga a skill `regras-do-play`.

Entrada: um link `instagram.com/p/<SHORTCODE>/` ou `/reel/<SHORTCODE>/`. Parâmetros como `?igsh=`, `?exln=` e `utm_` são rastreio de compartilhamento: ignore.
Saída: **todos** os anúncios que usam aquele post (o mesmo creative pode estar em vários anúncios, conjuntos e campanhas).

Caso comum: o CX pede para desligar um anúncio que fala de promoção, cupom ou brinde que saiu do site. Isso pega o que escapou da varredura de promoção.

## Por que não é direto

- O shortcode vira o media_id **legado** do Instagram (ex.: `3947898016308042410`).
- A API de anúncios mostra o post no formato da Graph API (`effective_instagram_media_id`, ex.: `18102525398143007`). Não há conversão entre os dois.
- Por isso o caminho é: hora de criação do post → anúncios criados naquele momento → desempate.

## 1. Hora do post a partir do shortcode

O media_id legado guarda a hora exata (em ms) em que o post foi criado:

1. Converta o shortcode de base 64 para inteiro com o alfabeto `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_` (cada caractere: `n = n * 64 + posição`).
2. `ms = (n >> 23) + 1314220021721` → data e hora em UTC; converta para Brasília.

Faça a conta com a execução de código da própria conversa, se houver. Sem ela, peça ao piloto a data que aparece no post e siga com o dia inteiro como janela (o desempate do passo 4 fica mais importante).

Em dark post, a hora do post fica de ~10 a 60 s **depois** do `created_time` do anúncio (mesmo lote de criação).

## 2. Orgânico ou dark post?

Meta Ads: `ads_get_ig_accounts` (na conta de anúncio da marca) → `ads_get_ig_media` do Instagram da marca com `date_range` no dia do post.

- **Achou o permalink com o mesmo shortcode:** é orgânico. Guarde o `id` (Graph) e vá ao passo 4, opção B.
- **Não achou:** é dark post, criado pelo gerenciador junto com o anúncio. Siga o passo 3.

## 3. Candidatos pela data de criação

Não filtre anúncios por `created_time` na Meta nem liste os creatives da conta inteira: dá 502.

1. No dashRoi (skill `dashroi`), liste os anúncios da marca criados no dia do post, com o trecho "Anúncios criados num dia" de `dashroi/references/sql-base.md`. Se o post for perto da meia-noite, inclua o dia vizinho.
2. Meta Ads: `ads_get_ad_entities` com `object_ids` = esses ad_ids e `fields` = id, name, creative_id, created_time, account_id.
3. Fique com os que têm `created_time` de ~10 a 60 s **antes** da hora do post.

Conta: a do perfil. Se não achar lá, tente as outras contas da marca no perfil ou pergunte ao piloto.

## 4. Desempatar

Anúncios do mesmo lote costumam ter a mesma legenda e a mesma duração. **Não escolha pelo nome nem pelo gasto.**

- **A. Pelo creative (dark post).** Meta Ads: `ads_get_creatives` com `creative_ids` dos candidatos e os campos `instagram_permalink_url` e `effective_instagram_media_id`. Se o permalink trouxer o shortcode do link, é prova direta. (Caminho ainda não validado num caso real em 16/11/2026: se o campo vier vazio, vá para C.)
- **B. Post orgânico.** O creative cujo `effective_instagram_media_id` é igual ao `id` Graph do passo 2.
- **C. Sem prova pelos campos.** Mostre ao piloto os candidatos com o preview de cada um (Meta Ads: `ads_get_ad_preview` com `ad_format` `INSTAGRAM_STANDARD`, ou `ads_get_ad_preview_screenshot`) e peça que ele confirme qual é o do link. O método antigo comparava o `xpv_asset_id` do vídeo, mas ele só sai com navegador.

## 5. Todos os anúncios do post

Meta Ads: `ads_get_creative_ads` com o creative vencedor → todos os ad_ids. Depois `ads_get_ad_entities` por `object_ids` com nome, campanha, conjunto, created_time, `effective_status` e gasto total (`date_preset: maximum`).

## 6. Pausar (só com ordem)

Pausar é decisão do piloto: o pedido do CX não é a ordem. Com a ordem:

1. Mostre a tabela dos anúncios que vão ser pausados.
2. Meta Ads: `ads_update_entity` com `{"status": "PAUSED"}` em cada um. **Pause, não arquive nem apague.**
3. Confira com `ads_get_ad_entities` depois de ~30 s (o status passa por `IN_PROCESS` antes de `PAUSED`).

## Entrega

Tabela: ad_id, anúncio, campanha, conjunto, criado em, status e gasto total. Mais uma linha de evidência: "post criado às HH:MM:SS, anúncio criado às HH:MM:SS, desempate por <campo / confirmação do piloto>". Se foi pedido do CX, deixe pronta a resposta com os ad_ids pausados, o nome e a campanha.

## Armadilhas

- O conector da Meta dá 502 em listagens grandes. Consulte por `object_ids` e `creative_ids` e espere ~60 s antes de tentar de novo.
- Não pare no primeiro anúncio achado: o mesmo post pode estar em outros conjuntos e campanhas.
- Não descubra a conta pelo final do ad_id: use o `account_id`.
