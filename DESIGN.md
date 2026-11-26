# TR-01 :: hypertrance — escolhas de design e tudo o que foi implementado

Documento de referência do site de fã **TR-01 :: hypertrance**: o que foi decidido, por quê, como cada peça funciona e o que foi testado e descartado. Serve de base para o próximo projeto (um site de dubstep, mais sombrio), então no fim há uma seção sobre o que reaproveitar e o que trocar.

- Site estático, sem build: `index.html`, `style.css`, `app.js`, `albums.js`, `viz.js` (+ `bg3d.js` nas branches com fundo animado)
- Repositório privado: https://github.com/PedroLTe/true_hyper_trance
- Rodar: `python3 -m http.server 8421` → http://localhost:8421 (o YouTube não toca em `file://`)

---

## 1. Histórico do projeto

### 1.1 Linha do tempo

```mermaid
timeline
    title TR-01 :: hypertrance (nov/2026)
    Briefing : Mesma estrutura do site anterior (HexD), estética nova
             : Perguntas antes de construir - nome, álbuns, fileiras
    Pesquisa : Estética da cena hypertrance, linhagem Y2K, Virtual Self
             : IDs de Bandcamp e YouTube conferidos no navegador
    Decisões : Nome TR-01 hypertrance
             : Paleta medida nas capas, não o turquesa do briefing
             : Fileiras - selo hypertrance, nuphory e Virtual Self
    v1 : Player cromado na coluna esquerda, playlist, carrosséis, ficha
       : Seção de origem do Virtual Self com círculo mágico
    Firefox : Autoplay bloqueado no iframe do YouTube
            : Aviso "clique na tela" + avanço automático que pula o Bandcamp
    Redesign : Abertura em tela cheia, foco na estética hypertrance
             : Seções "o que é hypertrance" e linha do tempo
    Git : main publicado no GitHub
    Experimentos : player-circulo, cromo-liquido, sem-3d
                 : Tema claro com "neon escuro"
    Fechamento : README e limitações documentados em cada branch
```

### 1.2 Gráfico das branches (commits reais)

```mermaid
gitGraph
  commit id: "b351418 site v1 + redesign"
  branch player-circulo
  commit id: "2677dac player no círculo"
  commit id: "19a218e playlist com moldura"
  branch cromo-liquido
  commit id: "a248e8d visualizer + novo fundo"
  commit id: "ce69dd8 áudio real (removido depois)" type: REVERSE
  commit id: "848e086 FFT 2048"
  commit id: "21f0fc6 FFT 1024"
  commit id: "46aa6ea tema claro"
  commit id: "0847fed pesquisa"
  commit id: "5310825 volta ao simulado"
  commit id: "e1ca554 neon escuro"
  commit id: "9da12d5 branco ao descer"
  branch sem-3d
  commit id: "23fa551 fundo = capa desfocada"
  commit id: "e4d552a docs sem-3d" type: HIGHLIGHT
  checkout cromo-liquido
  commit id: "5357d39 círculo em neon escuro"
  commit id: "fe8685b docs cromo" type: HIGHLIGHT
  checkout player-circulo
  commit id: "340a62e docs círculo" type: HIGHLIGHT
  checkout main
  commit id: "bb5eb5f docs main" type: HIGHLIGHT
```

| Branch | O que é |
|---|---|
| `main` | Versão original: player cromado na coluna esquerda fixa |
| `player-circulo` | Player dentro do círculo do Virtual Self, playlist à direita com moldura, chip "now playing" |
| `cromo-liquido` | + tema claro para o nuphory, visualizer simulado em cima do player |
| `sem-3d` | `cromo-liquido` com fundo fixo da capa "exoplanet '02" desfocada (sem tema claro) |

Um commit chegou a existir e foi apagado antes do push (ver seção 12).

---

## 2. Princípios de design

A regra que organizou tudo foi dividir o site em três camadas, cada uma com uma fonte de inspiração:

| Camada | Vem de | Onde aparece |
|---|---|---|
| **Alma / voz** | Virtual Self (Porter Robinson, 2017) | Círculo mágico, glifos em Fraktur, frases em serifa itálica, os dois matizes technic-Angel / Pathselector |
| **Sistema / interface** | Capas do selo hypertrance e o site hypertrance.eu | Micro-HUD, colchetes `[ ]`, separadores `::` `//` `>>`, códigos de catálogo falsos, títulos com `>`, cards gelo em paralelogramo |
| **Superfície** | Software e encartes Y2K (WMP 9, Sonique, CDs de trance de 2001–2003) | Cromo gelo, botões de gel, LCD, cantoneiras, códigos de barras, scanlines, retícula de impressão |

Outras decisões de fundo:

- **A cor vem do ambiente, não dos objetos.** O site é quase monocromático (escada de azuis); o destaque é uma única cor de acento.
- **Texto decorativo é minúsculo e espaçado** (9–10px, `letter-spacing` .14–.3em, caixa alta) e fica nas bordas, como nos encartes. O texto que precisa ser lido continua legível.
- **Nada de vermelho** como acento: o "vermelho do Virtual Self" era só o tema padrão do fórum phpBB dele, não a identidade.
- **Página vertical sem medo**: abertura em tela cheia, depois player, depois conteúdo.

---

## 3. Paleta

A paleta foi **medida nas próprias capas**, não inventada. O turquesa `#7fe9e6` do briefing original foi descartado porque não batia com o que as capas e o Virtual Self usam.

### 3.1 Tokens

| Token | Valor | Uso |
|---|---|---|
| `--void` | `#050718` | Fundo base |
| `--navy` | `#0B1040` | Fundo de seções, embed do Bandcamp |
| `--abyss` | `#070A26` | Escurecimento ao rolar |
| `--white` | `#FFFFFF` | Títulos |
| `--silver` | `#C9D6E4` | Texto corrido |
| `--ice` | `#C9D2FF` | Linhas de HUD, contornos, cantoneiras |
| `--cyan` | `#22C8FF` | Acento technic-Angel (padrão) |
| `--gold-hi` / `--gold` | `#E6C17A` / `#8C6A2E` | Acento Pathselector |
| `--violet` | `#6B6CFF` | Brilho do cristal, halos |
| `--crystal` | `#E8E6FF` | Frases poéticas |
| `--haze` | `rgba(245,230,255,.4)` | Névoa |
| `--ht-0 … --ht-4` | `#121725 #1F2F55 #3E609A #6398C6 #ACCFE6` | Escada medida nas capas do hypertrance |
| `--ht-panel` | `#CAE1EE` | Card gelo (hypertrance.eu) |
| `--ht-royal` | `#223EB4` | Barra utilitária |
| `--lilac` / `--periwinkle` / `--cobalt` | `#B9C2FF` / `#7C86F0` / `#2A33A8` | Cromo lilás das capas claras |
| `--line` | `rgba(185,194,255,.3)` | Divisórias |
| `--muted` | `#96A0CF` | Metadados |

Proporção aproximada: 70% preto/navy, 20% branco/prata/gelo, 10% acento.

### 3.2 Os dois matizes (technic-Angel / Pathselector)

Reproduz a lógica do site do Virtual Self, em que cada personagem tem um matiz (~202° azul e ~40° dourado):

- `<html data-char="angel">` → `--accent: var(--cyan)`
- `<html data-char="path">` → `--accent: var(--gold-hi)`
- Botões na seção do Virtual Self trocam o tema; clicar na capa do EP também alterna. A troca dispara um glitch curto (`hue-rotate` + `contrast` em 3 passos).
- A escolha fica salva em `localStorage` (`tr01-char`), sempre dentro de `try/catch`.

### 3.3 Tema noite / tema dia ("neon escuro")

Na branch `cromo-liquido`, tocar algo da fileira **nuphory :: discografia** troca o site para um tema claro (céu branco-lavanda, como as capas claras do nuphory). O resto usa o tema noturno.

- A fileira marca isso nos dados: `bg: "day"` em `HT_SHELVES`. O `app.js` monta um `Set` com os ids dessas fileiras e chama `setTheme("day"|"night")` quando algo começa a tocar.
- O tema é exposto como `<html data-bg="day">`, e o CSS reage a isso.
- **"Neon escuro"**: o inverso do neon branco da noite. Texto índigo quase preto (`--ink-neon: #0d1150`) com brilho azul-elétrico em camadas:
  `0 0 1px rgba(13,17,80,.9), 0 0 6px rgba(47,60,230,.55), 0 0 16px rgba(47,60,230,.35)`.
  Vale para tudo que fica direto sobre o fundo: logo em contorno, HUD, letreiro, títulos e notas das fileiras, metadados dos cards, rodapé, anéis e Fraktur do círculo, visualizer.
- Ao descer a página no tema claro, um véu branco-lavanda (`#eef1fb`, até 72%) deixa o fundo **branco uniforme**. A primeira versão usava um véu azul-marinho e azulava a página; foi trocada a pedido.
- Os painéis escuros (playlist, deck do player, seções de texto) continuam escuros nos dois temas.

---

## 4. Tipografia

Todas do Google Fonts, numa URL só:

| Função | Fonte | Por quê |
|---|---|---|
| Micro-HUD, títulos de seção, botões | **Michroma** | É a fonte principal do hypertrance.eu e um remodel livre da linhagem Eurostile/Microgramma |
| Logo e títulos finos e largos | **Saira** (eixo `wdth` 125, peso 200) | A única opção livre ao mesmo tempo fina e estendida |
| Frases poéticas, tagline | **Cormorant Garamond** itálico 300 | O Virtual Self usa serifa itálica tipo Times |
| Logs, códigos, tags | **Share Tech Mono** | Monoespaçada de HUD |
| LCD do player | **Doto** | Matriz de pontos, ecoa o logo pontilhado do selo |

O logo **não usa uma fonte do Virtual Self**: é o nome do próprio site desenhado na mesma linguagem (contorno de 1,4px, sem preenchimento, inclinado com `skewX(-10deg)`, brilho por `drop-shadow`). O pedaço "TR-01 ::" recebe `skewX(10deg)` para cancelar a inclinação e ficar reto, como texto de HUD.

---

## 5. Motivos gráficos (o "vocabulário")

- **Colchetes e separadores**: `[ TR-01 :: COMP. SITE`, `QUD.0 // PAL`, `2026 // 140–160 BPM ]`
- **Códigos de catálogo falsos**: `TR-00 … TR-12` por lançamento, `SEL-01`, `NPH-02`, `PLS-00 // QUEUE`, `SCPH-90001`, `REL_DATE`
- **Títulos com prompt**: `> hypertrance :: selo`
- **Cantoneiras de 1px** feitas com `linear-gradient` posicionados nos cantos (sem imagens)
- **Chanfro** num canto via `clip-path: polygon(...)`
- **Cruzes de mira** (`::before`/`::after` de 1px) nas molduras das capas
- **Código de barras** com `repeating-linear-gradient`
- **Linhas em degrau** em SVG (como os encartes), `>>`, marca `—^—™`, `'26`
- **Retícula de impressão** (pontos com `radial-gradient` + máscara) num canto do fundo
- **Scanlines** com `repeating-linear-gradient` + vinheta
- **Glifos Unicode** em Fraktur (`𝔳𝔦𝔯𝔱𝔲𝔞𝔩 𝔰𝔢𝔩𝔣 ፨ …`) sempre em elementos `aria-hidden`
- **Badges 88×31** no rodapé, no estilo dos anos 2000
- Comentário em arte ASCII no topo do `index.html`

---

## 6. Estrutura da página

```mermaid
flowchart TD
    A["Abertura (100vh)<br/>logo + tagline + letreiro now playing<br/>bloco técnico no canto + 'dive in'"] --> B
    B["Palco<br/>player no círculo (esq.) + playlist (dir.)"] --> C
    C["Origem :: Virtual Self<br/>capa do EP, texto, faixas, troca de matiz"] --> D
    D["Fileiras (carrosséis)<br/>hypertrance :: selo<br/>nuphory :: discografia"] --> E
    E["O que é hypertrance<br/>3 cards gelo + paleta medida"] --> F
    F["Linha do tempo 2017 → 2026"] --> G
    G["Rodapé com badges 88×31"]
    H["Chip 'now playing' flutuante<br/>(aparece quando o palco sai da tela)"] -.-> B
    I["Ficha release_info.sys (modal)"] -.-> D
```

Na `main`, em vez do palco, o player e a playlist ficam numa **coluna esquerda fixa** (sticky) ao lado do conteúdo.

---

## 7. O carrossel de álbuns (inspirado no RYM)

O formato das fileiras veio do **Rate Your Music**: uma lista temática de lançamentos que você rola na horizontal e abre a ficha de cada um. A ideia foi juntar a organização do RYM com a estética de encarte Y2K.

### 7.1 Como funciona

- Cada fileira é um `<section class="shelf">` com cabeçalho `> título :: subtítulo`, uma tag de código (`SEL-01`) e uma nota em itálico ("the ultimate in y2k music and art").
- A trilha é um `grid` com `grid-auto-flow: column`, colunas de 196px (158px no celular), `overflow-x: auto` e **`scroll-snap-type: x mandatory`**: a rolagem sempre para alinhada numa capa.
- **Setas cromadas redondas** (gradiente radial gelo → cobalto) rolam 80% da largura visível. Elas somem sozinhas no começo e no fim da trilha (calculado no evento `scroll`). No celular, ficam escondidas e a rolagem é por toque.
- Fileiras com `ranked: true` mostram **#1, #2…** sobre as capas, como as listas do RYM.
- As fileiras e os dados vêm de `albums.js`; o HTML é gerado no `app.js`.

### 7.2 O "porta-frame" de cada capa

Cada capa fica dentro de um botão `.frame`:

- fundo de vidro azulado em degradê + **cantoneiras** em três cantos + **chanfro** no quarto, com uma linha diagonal;
- **cruzes de mira** em dois cantos e uma **etiqueta branca** com o código (`TR-02`), como a etiqueta da capa do EP do Virtual Self;
- **brilho especular diagonal** por cima da capa (`mix-blend-mode: screen`);
- rodapé técnico: `2023 // FREE` (ou `PAL`), código de barras e um **LED**;
- **hover**: a moldura sobe e inclina (`translateY(-6px) perspective(600px) rotateY(-6deg)`) e aparece um botão de play de gel;
- a capa que está tocando ganha moldura na cor de acento, brilho e o **LED piscando**.

Embaixo da moldura: título (que abre a ficha), artista e linha de gênero + ano + tag **FREE**.

### 7.3 A ficha `release_info.sys` (o "estilo RYM")

Clicar no título abre um modal em forma de janela, com barra cromada gelo e botão de fechar de gel:

- **Esquerda**: a capa grande no mesmo porta-frame, botão "▶ tocar no TR·AMP" e links (Bandcamp, YouTube, Spotify…).
- **Direita**: título largo e fino, código `[ TR-02 :: HYPERTRANCE ]` e a lista de campos no formato do RYM:
  **Artista · Lançamento · Selo · RYM Rating · Gêneros (+ subgêneros) · Preço**.
- Nota explicativa com borda de acento (contexto do lançamento).
- **Tracklist**: o embed do Bandcamp (altura menor quando é faixa única) ou, para o Virtual Self (fora do Bandcamp), uma tracklist clicável que toca cada faixa no player.
- Fecha com Esc, com clique fora ou no ×; o foco volta para o elemento que abriu. Fechar remove o embed, o que para o áudio do Bandcamp junto.
- As notas do RYM são aproximadas e marcadas "(aprox.)": o RYM bloqueia acesso automatizado.

### 7.4 Os dados (`albums.js`)

```js
{
  id: "hypertrance-2", title: "hypertrance 2", artist: "Various Artists",
  year: 2023, released: "17 mar 2023", label: "hypertrance",
  genres: ["Uplifting Trance", "Trance"], subgenres: ["Hypertrance", "Neo-Y2K"],
  rym: { rating: 3.75, count: "~80", rank: null },
  art: "0810603410",                 // capa no CDN do Bandcamp
  bandcampId: 747432886, bcType: "album",
  youtube: "3sCu-zjVa5c",            // um ID ou uma lista tocada em sequência
  tracks: [["Faixa", "youtubeId"]],  // opcional: tracklist clicável
  price: "name your price (€0+)", free: true,
  note: "…", code: "TR-02"
}
```

- Capas: `https://f4.bcbits.com/img/a<art>_<tamanho>.jpg` (3 = 100px na playlist, 2 = 350px no carrossel, 16 = 700px na ficha). Um campo `cover` permite capa local (usado no Virtual Self).
- Fileiras: `HT_SHELVES = [{ title, code, note, ranked?, bg?, ids: [...] }]`.
- IDs do Bandcamp lidos no navegador (`data-tralbum` e `og:image`), porque o Bandcamp bloqueia curl. IDs do YouTube conferidos com o oEmbed (todos permitem embed).

Catálogo final: 13 lançamentos. Virtual Self EP; selo hypertrance (hypertrance 1 e 2, HYPERTRANCE THEME, samplepack); nuphory (HYPERTRANCE, FINAL GATE / ETHEREAL REALITY, HYPERTRANCE RE:vision, NVISION EP, ditherdream1, gravity breaker, digital dreams 1 e 2 como VOLANT).

---

## 8. O player TR·AMP

### 8.1 Versão 1 (`main`): skin cromada na coluna fixa

Inspirada nas skins do Windows Media Player 9 e do Sonique, puxada para vidro escuro:

- corpo de vidro escuro com **chanfros** em dois cantos, borda gelo, **aro cromado** no topo e um **reflexo diagonal** que passa a cada 7s;
- marca "TR·AMP v9.0" em **texto cromado** (degradê com paradas duras + `background-clip: text`) e **3 LEDs** que piscam tocando;
- **tela** 16:9 com o vídeo, vidro + scanlines por cima;
- **LCD** em Doto ciano com letreiro rolando (artista — faixa · álbum n/5 · ano), tempo, **equalizador** de 8 barras e a fonte ("YOUTUBE"/"BANDCAMP");
- **barra de progresso** clicável com régua de ticks, operável pelo teclado (setas ±10s);
- linha de **log de terminal** (`/load TR-02`, `/stream youtube :: ok`, `/autoplay bloqueado`);
- **botão de play de gel** redondo (gradiente radial + brilho superior) e **botões pill cromados**: anterior, próximo, YT/BC, ficha "i"; volume.

### 8.2 Versão 2 (`player-circulo` e seguintes): o player dentro do círculo

O círculo mágico do Virtual Self (anéis girando, hexagrama, anel de glifos em Fraktur) **virou o player**:

- o vídeo do YouTube aparece numa **lente redonda** no centro: o iframe 16:9 fica 177,8% mais largo que o círculo e é recortado por `border-radius: 50%` + `overflow: hidden`. A lente tem reflexo de vidro, vinheta, scanlines e **pulsa** enquanto toca;
- em volta da lente, um **anel de progresso** em SVG (`pathLength="100"`, `stroke-dashoffset`): começa no topo e corre no sentido horário; **clicar em qualquer ponto do anel** leva àquela posição (o ângulo do clique vira a fração);
- embaixo do círculo, um **deck de vidro** chanfrado com LCD, log e controles centralizados;
- no modo Bandcamp, a lente mostra a capa e o embed aparece embaixo do deck;
- o **visualizer** fica em cima do círculo.

### 8.3 Playlist

- **v1**: painel gelo no estilo hypertrance.eu / Wikplayer: cabeçalho azul royal, linhas alternadas, item atual destacado, miniatura da capa.
- **v2**: vidro escuro cobalto com chanfro, cantoneiras, reflexo passando e cabeçalho cromado gelo (`PLS-00 // QUEUE`). Cada linha tem a capa numa moldurinha com cantoneiras e o artista em caixa alta minúscula. A linha atual ganha brilho na cor de acento, moldura acesa e um **equalizador animado** de 3 barras. Fica **parada** (sem sticky, sem rolagem interna).

### 8.4 Chip "now playing"

Pílula fixa no canto inferior direito, que aparece **só depois do primeiro play** e só quando o palco sai da tela (`IntersectionObserver`):

- mesma moldura de vidro chanfrado com cantoneiras e reflexo;
- a capa fica redonda (como a lente), com anel tracejado girando; tocando, a capa gira devagar como um disco;
- "NOW PLAYING" com mini equalizador, título, botão play/pause e botão ↑ que volta ao player;
- uma barra de progresso de 2px embaixo acompanha o vídeo.

### 8.5 Visualizer espelhado

Canvas 2D em cima do player, com linhas finas **espelhadas em cima e embaixo** de uma linha central:

- degradê vertical simétrico: pontas lilás, cor de acento no meio, branco junto da linha (no tema claro: índigo no centro e azul-elétrico nas pontas, desenhado sem somar luz);
- a silhueta é suavizada com as barras vizinhas e vira uma onda contínua; as barras sobem rápido e descem devagar;
- **é simulado**: ruído suave por barra + um "kick" a **140 BPM** quando o player está tocando, e uma respiração lenta quando está parado. O iframe do YouTube não deixa ler o áudio;
- pausa quando sai da tela ou a aba fica oculta.

---

## 9. Comportamento do player

```mermaid
flowchart TD
    L["load(lançamento)"] --> Q{"tem YouTube?"}
    Q -- sim --> Y["YouTube IFrame API<br/>controls:0, origin"]
    Q -- não --> B["embed do Bandcamp"]
    Y --> W{"tocando em 2,5 s?"}
    W -- sim --> P["tocando<br/>LEDs, eq, LCD, título da aba"]
    W -- não --> G["aviso 'clique na tela'<br/>(autoplay bloqueado, ex. Firefox)"]
    G -- clique no vídeo --> P
    Y -- erro de embed --> B
    P -- fim do vídeo --> N{"próxima faixa da fila?"}
    N -- sim --> Y
    N -- não --> S["próximo lançamento COM YouTube<br/>(pula os só-Bandcamp)"]
    S --> L
```

- **YouTube IFrame API** com `controls: 0`: os botões cromados controlam play/pausa, busca, volume e fila.
- **Fila**: o campo `youtube` pode ser uma lista (o EP do Virtual Self toca os 5 vídeos oficiais em sequência). O LCD mostra "faixa n/5"; anterior/próximo andam dentro da fila antes de trocar de lançamento.
- **Autoplay no Firefox**: o Firefox bloqueia o play com som quando ele vem de um botão da página. Um *watchdog* confere o estado depois de 2,5s; se não estiver tocando, aparece o aviso "▶ clique aqui na tela" (com `pointer-events: none`, para o clique atravessar até o vídeo). Depois do primeiro clique, o iframe fica liberado.
- **Fallback**: erro de embed → Bandcamp; se não houver Bandcamp, pula.
- **Avanço automático** pula os lançamentos que só existem no Bandcamp, porque o embed dele não aceita controle e a reprodução pararia.
- Ao começar a tocar: o letreiro vira "❯ now playing ❯ …", o título da aba vira "▶ …", o card atual acende e o fundo faz um "mergulho" (zoom rápido).
- O site abre com o EP do Virtual Self carregado, sem tocar.

---

## 10. Abertura, seções e fundo

- **Abertura (hero)** em tela cheia: HUD no topo (`[ TR-01 :: COMP. SITE` / `QUD.0 // PAL`), logo em contorno, tagline "dive in. take flight." em itálico, letreiro "now playing" entre linhas finas, um bloco técnico no canto inferior esquerdo (logo `[hyper]trance`, `—^—™`, `'26`, specs, linhas em degrau), coordenadas no canto direito e o indicador "dive in" com uma linha animada.
- **Marca vertical** fixa na borda esquerda: `𝔳𝔦𝔯𝔱𝔲𝔞𝔩 𝔰𝔢𝔩𝔣 ፨ TR-01 :: HYPERTRANCE ፨ NEO-Y2K ፨ 140 BPM`.
- **Origem :: Virtual Self**: capa do EP, frase em itálico, texto curto, as 5 faixas + o single Angel Voices clicáveis, botões "▶ tocar o EP", "ficha" e a troca de matiz.
- **O que é hypertrance**: três **cards gelo em paralelogramo** (`skewX(-8deg)` no card e `skewX(8deg)` no conteúdo) — som, visual, cena — e uma faixa com a **paleta medida** nas capas.
- **Linha do tempo**: 2017 → 2026 com marcadores em losango.
- **Painéis** de texto: vidro escuro chanfrado, sem `backdrop-filter` (para não pesar sobre o fundo animado).
- **Fundo**: camadas fixas atrás de tudo — a imagem/animação de fundo, retícula, scanlines + vinheta, e um véu que escurece (ou clareia, no tema dia) conforme a página desce (`--sp` = progresso da rolagem). Na branch `sem-3d`, o fundo é só a capa "exoplanet '02" desfocada com essas camadas por cima.

---

## 11. Responsivo, acessibilidade e desempenho

- **Celular**: tudo empilha, sem rolagem horizontal (testado em 375px). Nos grids que contêm o letreiro rolando foi preciso `minmax(0, 1fr)` e `min-width: 0`, senão o letreiro alargava a coluna.
- **`prefers-reduced-motion`**: animações desligadas, letreiros parados, visualizer e fundo em quadro estático.
- **Animações pausam** fora da tela (`IntersectionObserver`) e com a aba oculta (`visibilitychange`).
- **Acessibilidade**: texto decorativo e glifos Unicode com `aria-hidden`; barra de progresso como `role="slider"` operável pelo teclado; modal com `role="dialog"`, `aria-modal`, Esc e foco devolvido; `aria-pressed` na troca de matiz; `aria-live` no aviso de autoplay.
- **Cache**: os arquivos são carregados com `?v=N`, incrementado a cada mudança, para o navegador não mostrar versões velhas.
- `localStorage` só para conveniências (matiz escolhido), sempre com `try/catch`.

---

## 12. Testado e descartado

| O que | Por que saiu |
|---|---|
| Paleta turquesa `#7fe9e6` | Não batia com as capas nem com o Virtual Self |
| Vermelho como acento do Virtual Self | Era só o tema padrão do fórum dele |
| Faixa "swoosh" ondulada no cabeçalho | Substituída pelo visualizer |
| Visualizer com **áudio real** (capturando o "Monitor" da saída de som pelo microfone; FFT 4096 → 2048 → 1024 para reduzir atraso) | Funcionava, mas o usuário não curtiu pedir permissão de microfone; voltou ao simulado |
| Fundo com a estrela de cromo em raymarching | Travou demais no navegador do usuário; o commit foi apagado antes do push |
| Playlist sticky com rolagem interna | Pedido para ficar parada e inteira |
| Player do Bandcamp integrado aos controles | Impossível: iframe de outro domínio (ver seção 13) |
| Véu azul ao descer no tema claro | Pedido de branco uniforme |

---

## 13. Limitações conhecidas

- **Bandcamp**: o embed é um iframe de outro domínio e **não aceita controle externo**. Play/pausa, anterior/próximo, progresso e **volume** do TR·AMP não chegam nele; use os controles do próprio embed e o volume da aba/sistema. O LCD mostra "use o player" e o botão de play fica desativado.
- **Firefox**: bloqueia o autoplay do YouTube em iframe; um clique no vídeo libera. Para liberar de vez: cadeado → Permissões → Reprodução automática → Permitir áudio e vídeo.
- **YouTube**: vídeos podem sumir ou ter o embed bloqueado; o player cai para o Bandcamp.
- **RYM**: notas aproximadas.
- **Lente redonda**: corta as laterais do vídeo 16:9.

---

## 14. Para o próximo projeto (dubstep, mais sombrio)

### O que reaproveitar quase igual

- A **estrutura**: abertura em tela cheia → palco com player + playlist → fileiras → seções → rodapé.
- O **carrossel estilo RYM** com porta-frame, setas, `scroll-snap`, ranking e a ficha `release_info.sys`.
- O **formato de dados** (`albums.js` + `HT_SHELVES`, com `bg` por fileira para trocar o clima).
- A **lógica do player**: YouTube com fallback para Bandcamp, fila de vídeos, *watchdog* de autoplay do Firefox, avanço que pula os só-Bandcamp.
- O **chip "now playing"**, o **visualizer** (dá para trocar o BPM, ex. 140 → 140/70 de dubstep, e o formato das barras) e a troca de tema por fileira.
- Os **motivos de HUD** (colchetes, códigos, cantoneiras, chanfros, scanlines, retícula) — funcionam em qualquer estética "técnica".
- Responsivo, `reduced-motion`, `?v=N` no cache, `aria-hidden` no decorativo.

### O que trocar

- **Paleta**: medir nas capas da cena nova (o método funcionou melhor que inventar). Os tokens estão centralizados no `:root`; trocar ali muda o site inteiro.
- **Fontes e voz**: o par Michroma + serifa itálica é muito "eufórico/etéreo"; uma cena mais sombria pede outra combinação.
- **A camada "alma"**: aqui era o Virtual Self (círculo mágico, Fraktur); o projeto novo precisa da sua própria referência central.
- **O tema claro** perde sentido num site sombrio; o mesmo mecanismo (`bg` por fileira + `data-bg`) pode alternar entre dois tons escuros.

### Lições do processo

- Perguntar nome, lista de álbuns e fileiras **antes** de codar evitou retrabalho.
- Pegar IDs pelo navegador (Bandcamp bloqueia curl) e conferir os vídeos com oEmbed antes de usar.
- Testar no **Firefox** desde o começo (autoplay).
- Um experimento por **branch**, com README próprio.
