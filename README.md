# SIEGE·LAB — companion multi-season de R6 (multi-perfil)

App single-file (por jogador) com interface de produto, **seletor de season** e
comparação season-a-season (deltas ▲▼). Rank derivado do RP, split ataque/defesa
por mapa, uma aba **Coach** com plano, meta e diagnóstico round a round e uma aba **Squad**
(resultado sozinho × com cada amigo).
Funciona offline. Base pra infoproduto/assinatura.

No ar: https://thebsilva.github.io/siege-lab/ (Pages publica `docs/` a cada push, via `deploy-pages.yml`).

## Estrutura (multi-perfil)
```
players/
  <slug>/
    profile.json               # { name, platform, slug, goal? }
    AAAA-MM-DD_<season>.json   # 1 snapshot por season (com seasonOrder) — é o que o app lê
    raw/AAAA-MM-DD_*.json(l)   # coleta crua do tracker (o build não lê; o ingest sim)
playbook.json                  # COMPARTILHADO: motivo por operador + picks por mapa
pros.json                      # COMPARTILHADO: FaZe (papel, pool, jeito de cada pro, fontes) + função de cada operador
ingest.py                      # raw/ → snapshots (KPIs, mapas, ops, estilo, fila, tilt, coach)
build.py                       # snapshots → docs/<slug>.html + index.html + media.html + ban.html
docs/                          # o que o GitHub Pages serve
```
`profile.json` aceita `"goal": {"rp": 3000, "label": "Platina", "set": "AAAA-MM-DD"}`: a aba Coach
usa essa meta; sem ela, mostra a próxima cor de rank.

## playbook.json — "quem pegar e por quê"
```
{ "operators": { "Bandit": {"side":"def","why":"Eletrifica as reforçadas…"} , … },
  "default":   { "def":[3 nomes], "atk":[3 nomes] },
  "maps":      { "Oregon": {"def":[3],"atk":[3]}, … } }
```
### Como a recomendação é calculada (merge amostra × vitória × K/D)
A ordem dos picks **não** é meta/opinião: é score em `scoreOp()` (e `score()` no ingest, igual).
```
adjWR = (wr*n + baseWR*10) / (n+10)      # encolhe p/ a média do jogador
adjKD = (kd*n + baseKD*25) / (n+25)      # K/D varia mais -> encolhe mais
score = (adjWR - baseWR) + (adjKD - baseKD) * 12
```
- `n` = rounds jogados com o op (naquele mapa, senão na season); base = win% e K/D da season do jogador.
- Amostra pequena é puxada pra média → 100% em 2 rounds não fura a fila; 67% em 30 rounds passa na frente de 52% em 370.
- Nas listas de mains (aba Operadores e Início), operador com **15+ rounds vem antes** e só ele ganha ★; abaixo de 8 rounds não entra (°).
- **Fonte, em ordem:** dado do op naquele mapa → dado da season → playbook (só se não houver dado). O card rotula qual foi usada.
- O **motivo cita os números** (`"67% em 30 rounds · K/D 1.38 — bem acima da sua média"`) e abaixo vem a função do op como contexto.
- Limiares: score ≥10 "bem acima" · ≥3 "acima" · ≤-5 "abaixo — cuidado" · <8 rounds "amostra curta".
- O **motivo de função do operador** vale em qualquer mapa, então não há risco de callout errado. Deliberado: não inventamos nome de bomb site/parede.
- A **dica de estratégia por mapa é gerada no app** a partir do atk×def do próprio jogador (`mapTip()`).
- Mapa sem entrada no playbook cai no `default`.
- **Pendente/upgrade:** callouts específicos por site exigem uma rodada de pesquisa por mapa antes de entrar.

## Jogadores carregados (coleta de 16/12/2026, os três completos: kill feed + mapas por operador)
- **superallfa** — Y11S4 (em andamento, Platina IV, 3.132 RP; pico 3.162 = Platina IV) · Y11S3 (fechada, Ouro I, 2.970 RP; pico 3.008 = Platina V) · Y11S2 · Y11S1 · Y10S4. Meta: Platina.
- **laprufer** — Y11S4 (em andamento, Platina III, 3.259 RP; pico 3.290 = Platina III) · Y11S3 (fechada, Platina III, 3.208 RP; pico 3.658 = Esmeralda IV) · Y11S2 · Y11S1.
- **brunoprufer** — Y11S4 (em andamento, Esmeralda V, 3.522 RP; pico 3.720 = Esmeralda III) · Y11S3 (fechada, Esmeralda II, 3.870 RP; pico 3.936 = Esmeralda I) · Y11S2 · Y11S1.
- Os três têm, na Y11S3 e na Y11S4, o kill feed das partidas (diagnóstico round a round no Coach) e o mapa de cada um dos
  10 operadores mais jogados (card do mapa com o histórico real do jogador). Y11S2 segue só com os números do tracker.
- **Y11S4 = só o Flex.** Desde a Y11S4 o ranqueado tem duas filas, Solo/Duo e Flex, cada uma com seu rank. O filtro
  `playlist=ranked` do tracker devolve o Flex (a fila do trio); as partidas de Solo/Duo não entram no app.
  A lista de partidas ainda traz algumas marcadas só "Ranked", sem RP, que o tracker não conta em nenhuma das duas.

## Telas / features
Início (KPIs + rank + deltas, falta pro próximo rank, forma recente, "o que mudou desde {season}", plano de jogo) ·
**Coach**, na ordem do que se decide *durante* a partida pro que é contexto: plano pra próxima sessão →
meta (cenário de RP + quantas derrotas cabem numa janela de 5 e de 4 partidas) → **seu papel no time** (entry /
flex / suporte pelo kill feed × o pro do FaZe com o mesmo papel: como ele joga no ataque e na defesa, como jogar o papel
nos dois lados, o seu pool pra ele, e uma leitura de ataque e outra de defesa com os seus números; entra também como 1ª
regra do plano) → **o que os rounds mostram**
(placar de vivos · sob pressão · último vivo no ataque · hard breach · trocas · quando suas kills acontecem ·
round depois do clutch · round sem abate · clutch por 1vX · duelo repetido *(experimental)* · placar da
partida · nível dos times) → tendência (últimas 15 × o resto da season) → fila → estilo em números → tilt ·
Mapas (busca pelo nome + ordem A–Z / Vitórias / Partidas, tier auto + card por mapa com barras atk/def e top-3 de operador) ·
Operadores (mains def/atk + corte, card de hard breach "plano B", tabela completa ordenável com HS% e 1º duelo, e ficha por operador: stats, season a season, por mapa, kill feed e função do playbook) · **Squad** (vitórias sozinho × com cada amigo, uma tabela por season) ·
Evolução (sparklines season a season) · seletor de season no topo · botão ? (legenda) · card de compartilhar.

**Média do grupo** (`media.html`, estática, sem JS): a média hoje · cada um contra a média · **papéis do squad** (papel e
pro de cada um + "o ritmo de vocês" no ataque e na defesa: quem faz roam, quem leva a câmera, quem segura o site) · juntos e em dupla · a fila
do grupo · mapas do squad · operadores do squad · **operadores por mapa** (toque no mapa → os 5 operadores que cada um
mais joga naquele mapa, por lado, com rounds e % de vitória; borda dourada = disputado entre o grupo; vem do `mapOps`) ·
season a season.

**Ban de mapa** (`ban.html`, um toque por mapa, feito pros 15–20 s do pick): toca nos mapas que apareceram e a barra de
baixo diz qual banir. Mapas com o nome do jogo em português e em ordem alfabética (`MAPA_PT` no build.py, tirado das
páginas oficiais da Ubisoft BR; mapa novo sem tradução aparece em inglês e o build avisa). Conta só a season atual, com partidas e vitórias de quem está jogando somadas (os mesmos números de
"Mapas do squad"); antes de comparar, cada mapa ganha `MIN_MAP` (6) partidas na média do grupo, pra mapa com 1 ou 2 jogos
não virar ban sozinho. Os chips "Jogando agora" tiram quem não está na party (fica lembrado em `localStorage`
`siegelab.ban.who`); a seleção de mapas não fica salva. Lista abaixo: do pior pro melhor, por jogador, e a season anterior
só como contexto. Atalhos na home (abaixo da média) e na Média (embaixo da tabela de mapas).

Na aba Coach as setas têm cor por direção: verde melhorou, vermelho piorou, **cinza = estilo** (nem bom nem ruim).
Meta e plano só aparecem na season mais nova; season antiga mostra só o diagnóstico daquela época.

## Design (revisão de 11/10/2026)
Tudo sai do `build.py`: um HTML estático por jogador, sem biblioteca e sem requisição externa (funciona offline).
Orçamento: ≲ 250 KB por página de jogador, ≲ 20 KB a landing. Larguras de 320 a 1100 px sem rolagem lateral na página;
botão com alvo de toque ≥ 40 px; texto de leitura ≥ 11 px (10 px só em rótulo curto em caixa-alta); contraste ≥ 4,5:1.

- **Tokens** (`TOKENS_CSS`, compartilhado entre player e landing): superfícies `--bg/--panel/--chip/--line…`, texto
  `--txt/--txt-2/--muted`, escala `--fs-1…7` (10 · 11,5 · 13 · 15 · 18 · 24 · 32 px), raios `--r-1…3`, `--nav-h`.
- **Cor é significado, não enfeite:** verde `--play` = bom · amarelo `--neu` = neutro · vermelho `--ban` = ruim ·
  azul `--atk` = ataque · laranja `--def` = defesa · dourado `--gold` = marca e seleção. Seta de contagem (nº de
  partidas, rounds) não é verde nem vermelha.
- **Tipografia:** pilha de sistema (nada de fonte externa). Fonte embutida (subset em base64, ~18 KB) fica pra
  decisão do Bruno: exige baixar o arquivo da fonte.
- **Logo e imagens:** `brand.py` é a única fonte da geometria (símbolo, emblema de rank, favicon). O `build.py` gera
  `docs/apple-touch-icon.png` e `docs/og.png` com ele (precisa do Pillow; sem Pillow só esses dois PNG não são refeitos).
- **Card de compartilhar:** SVG 1080×1350 (4:5) desenhado no navegador e convertido em PNG por `canvas`;
  "Compartilhar imagem" usa a folha de compartilhar do celular (`navigator.share` com arquivo) e, onde não houver,
  baixa o PNG.
- **Mapas — achar rápido:** campo "Buscar mapa" no topo (ignora acento e maiúscula, qualquer pedaço do nome; também
  filtra os chips de "Jogar vs banir"; sobrando um só, o card abre sozinho) + "Ordenar por" A–Z (padrão) · Vitórias
  (com o grupo "Poucas partidas") · Partidas. A ordem escolhida fica em `localStorage["siegelab.mapsort"]`
  (com `try/catch`: sem armazenamento a página funciona do mesmo jeito).
- **Convenções de texto:** vírgula decimal (`1,31`) · "K/D" · "N de M" (`4 de 10 rounds`) · `10V-10D` · `°` = amostra
  pequena (mapa < 4 partidas, operador < 8 rounds) · "cenário, não promessa" · ▲▼ pra variação.
- **Não renomear:** `#scr-inicio|coach|mapas|ops|squad|evo`, `go('id')`, `renderAll()`, `openSheet/closeSheet/openHelp/
  openSeasons/openShare/openOpSheet`, `SEASONS`, `active`, `TABS`, nem as funções de corte (`tierOf`, `wrClass`).
  Cortes e fórmulas são regra de negócio: mexer em visual não muda número.

## Modelo de dados (snapshot)
```
{ date, season, seasonOrder, seasonLabel, basis,
  kpis:{matches,wins,losses,winRate,kd,peakRP,latestRP?},
  operatorsDef[], operatorsAtk[], operatorsCut[],   # {name,wr,kd,rounds,tag,star?,small?}
  maps:[ {name,matches,seasonWR,kd,atkWR,defWR, def?[], atk?[], avoid?, note?} ],
  recentMatches:[ {map,w,kd,rp} ],                  # últimas 20, mais nova primeiro
  style:{rounds,roundWR,fb,fd,openPct,esr,kpr,hs,clutchW,clutchL,clutchPct,clutchBy[[w,n]×5],multiPct,atkRoundWR,defRoundWR,…},
  rpRate:{win,loss,n}, tilt:{afterLoss[w,n],afterWin[w,n],sessions,matches},
  squad:{solo[w,n,k,d,rp], together[…], with{slug:n}, perFriend{slug:[w,n]}, trio[w,n], n},
  opsAll:[ {n,s,r,w,k,d,a,hs,fb,fd,cw,cl,m,mw} ],   # todos os ops da season (tracker)
  opsMaps:{op:[[mapa,rounds,won,k,d]]},              # só com opmaps coletado (os 10 ops do tracker)
  mapOps?:{rounds,skip,maps:{mapa:{d:{op:[r,w,k,d]},a:{…}}}},  # do kill feed, TODOS os ops (um por round); media.html "Operadores por mapa"
  coach?:{lastAlive,lastAliveRef,firstDeath,alone,hardBreach,opening,teams,trades,kills,
          pressure{mine,theirs}, postClutch{afterLost,afterWon,afterAnyLost}, noKill{alive,died,diedWithKill},
          rival{with,without}, trend{last,rest},
          opsRole{op:[r,w,vivoFim,1ªmorteTime,killAbre,killFecha,kills]},
          role{tag,pro,alt,overlap,me{atk,def},ref{atk,def},mix{atk,def:{função:[r,w]}},pool{atk,def:[[op,r,w,k]]}}, …} }   # só com rounds.jsonl
```
- **Papel (`coach.role`, `role_of()` no ingest):** cada round de cada um dos 10 jogadores, pelo kill feed, comparado com a
  média dos outros 9 das mesmas partidas (papel é estilo, não nível). `me`/`ref` por lado: `n`, `ok`/`od` = abate/morte de
  abertura do round, `tfd` = 1º do time a morrer, `surv` = vivo no fim, `close` = abate entre os 2 últimos, `kills`,
  `deaths`, `traded` = morte trocada nos 2 abates seguintes. Com 100+ rounds de ataque: **entry** = entra no 1º duelo
  ≥ 1,1× o lobby e abre com abate mais que ele; **suporte** = entra ≤ 0,7× e é o 1º do time a cair ≤ 0,75×; **flex** = o
  resto. O pro sai de `pros.json` (`papeis[tag].pros`, na ordem); o 2º só ganha se tiver mais operadores em comum (até 6
  por lado, 20+ rounds cada). Função do operador (entrada · hard breach · utilidade · informação | âncora · roam ·
  informação) = `pros.json → funcoes`, tirada do `why` do playbook; cobre os 77 operadores.
- **Lado do operador:** a coleta (a/d, vem do jogo) manda; o playbook só cobre quem nunca foi jogado e o ingest avisa
  quando os dois divergem (a Denari estava como atacante no playbook até 16/11/2026; é defensora).
- Tier do mapa = auto (win% ≥55 priorize · <40 banir · resto neutro).
- Rank = derivado do RP. Cada faixa COMEÇA no RP indicado e dura 500: Prata 2000–2499 · Ouro 2500–2999 · Platina 3000–3499 · Esmeralda 3500–3999 · Diamante 4000–4499 · Campeão 4500+; dentro dela, divisões de 100 RP (I = topo, V = base). Ex.: 2.436 = Prata I (faltam 64 pra Ouro V), 3.600 = Esmeralda IV. Conferir sempre pelo `rank_parts()` do `build.py`, nunca de cabeça.
- "Squad" = partida no mesmo minuto e mapa de outro perfil daqui. Amigo fora do app conta como sozinho.
  `perFriend` = partidas **só com aquele amigo**; `trio` = com 2+ amigos (não se sobrepõem). A aba Squad lista só as linhas com partida.
- Régua do "último vivo": outros jogadores das mesmas partidas com K/D 1,2+ na partida (`REF_KD` no ingest).
- Chaves novas do `coach` (todas `[vitórias, partidas ou rounds]`, exceto `trend`):
  `pressure` = rounds com match point seu / deles (3 rounds a favor e o outro com até 2; no overtime, 4) ·
  `postClutch` = round seguinte a um clutch perdido, a um vencido e a qualquer round perdido ·
  `noKill` = rounds com 0 abate seu: vivo no fim / morto / morto mesmo levando 1+ ·
  `rival` = partidas em que um mesmo inimigo te matou 3+ vezes × as demais ·
  `trend` = `{last, rest}` das últimas 15 partidas × o resto, cada um `{w,n,kd,esr[fk,fk+fd],rp}` · `opsRole` = papel por operador no feed (ops com 10+ rounds).

## Como atualizar (coleta → ingest → build)
1. **Coletar** no r6.tracker.network (o Claude faz pelo navegador do app; o Cloudflare bloqueia fetch direto).
   Cada página traz os dados em `window.__INITIAL_STATE__`. Esperar 3–5 s entre páginas, senão cai no "Just a moment...".
   Season na URL: Y10S4=40, Y11S1=41, Y11S2=42, Y11S3=43 (abriu em 01/09/2026), Y11S4=44 (abriu em 01/12/2026).
   ```
   /r6siege/profile/psn/<perfil>/overview                                         → raw/<data>_overview.json
   /r6siege/profile/psn/<perfil>/maps?season=NN&gamemode=pvp_ranked&playlist=ranked      → raw/<data>_sNN_maps.json
   /r6siege/profile/psn/<perfil>/operators?season=NN&gamemode=pvp_ranked&playlist=ranked → raw/<data>_sNN_operators.json
   …/maps?season=NN&…&operator=<op>   (1 por operador)                            → raw/<data>_sNN_opmaps.json
   /r6siege/profile/psn/<perfil>/matches?gamemode=pvp_ranked&playlist=ranked      → raw/<data>_matches.json ("Load More" até cobrir a season)
   /r6siege/matches/<id>?tab=match-rounds   (1 por partida)                       → raw/<data>_sNN_rounds.jsonl
   ```
   O formato de cada arquivo está no topo do `ingest.py`. opmaps e rounds são opcionais (sem eles, o card do
   mapa usa os dados da season e a aba Coach mostra só estilo, fila e tilt).
   Conferir antes do ingest: 10 jogadores por partida, um só `is_me`, K/D/A da página = K/D/A da lista, e a soma dos
   mapas de cada operador = total do operador. Round final sem evento (partida que acaba por desistência) é normal:
   fica fora dos cards por evento, mas ainda conta no placar por lado.
   A página do tracker não consegue `fetch` pra `127.0.0.1`: o dado volta por fragmento de URL
   (`location.href = http://127.0.0.1:PORTA/recv.html#name=<arquivo>&d=<dado>`), numa página local que faz POST pra um
   mini-servidor que grava o arquivo. Depois do ingest, `git diff` nos snapshots das seasons fechadas deve vir vazio;
   se mudou, a lista de partidas ganhou ou perdeu datas.
2. `python3 ingest.py AAAA-MM-DD` (gera os snapshots; season nova = acrescentar em `SEASONS`/`CURRENT`/`SEASON_START`).
3. `python3 build.py` (refaz `docs/*.html`, a landing e os dois PNG de `docs/`)
4. Commit + push → o Pages publica sozinho.

Preview local: o macOS bloqueia o servidor de preview dentro de `~/Documents`; copiar `docs/` pra uma pasta temporária e servir de lá.

## Próximos (roadmap do Bruno)
- Pesquisa profunda: resolver a COLETA em escala (tracker é Cloudflare + sem API aberta; hoje via navegador, manual).
  Opções: API paga tracker.gg (USD), coletor headless próprio, login Ubisoft do usuário. → gargalo #1 do SaaS.
- Rodar o Fable pra achar pontos fracos do produto.
- Escada de produto: briefing avulso ↔ assinatura (deep per-map e coach round a round = tier pago).
