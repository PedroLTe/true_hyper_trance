# Contexto do projeto TR-01 :: hypertrance

Resumo para continuar o trabalho em outro chat. Cole ou anexe este arquivo na primeira mensagem.

## Quem sou e como gosto de trabalhar

- Falo português (BR). Responda em PT-BR.
- Se tiver dúvida, **pergunte antes de construir**, com poucas perguntas objetivas e opções. Depois execute por completo.
- Uso **Firefox** no Linux (Pop!_OS, PipeWire). Teste pensando nele: o Firefox bloqueia o autoplay do YouTube em iframe.
- O **Virtual Self** (Porter Robinson, 2017) é o projeto que mais amo; é a referência central do site.
- Cada experimento vai num **branch separado**. Commit e push só quando eu pedir.

## O projeto

Site de fã sobre **hypertrance** (uplifting trance / revival do trance Y2K): o selo hypertrance, a discografia do nuphory e o Virtual Self como origem.

- Pasta: `~/Documentos/Development/true_hyper_trance`
- GitHub (privado): https://github.com/PedroLTe/true_hyper_trance
- Estático, sem build: `index.html`, `style.css`, `app.js` (player e fileiras), `albums.js` (dados), `bg3d.js` (fundo 3D, three.js 0.187.0 via importmap), `viz.js` (visualizer)
- Rodar: `python3 -m http.server 8421` e abrir http://localhost:8421 (o YouTube não toca em `file://`)
- Pesquisas: `reports/Estética visual do hypertrance.md` e `reports/Cromo líquido 3D para web.md`

## Branches

| Branch | O que é |
|---|---|
| `main` | Original: player cromado TR·AMP na coluna esquerda fixa, fundo 3D de cacos de cristal |
| `player-circulo` | Player dentro do círculo mágico do Virtual Self (vídeo numa lente redonda + anel de progresso clicável), playlist à direita em vidro escuro com moldura, chip "now playing" flutuante |
| `cromo-liquido` | Tudo do anterior + fundo 3D de fitas de cromo líquido, **tema claro** (fundo branco e textos/círculo/visualizer em "neon escuro") ao tocar a fileira do nuphory, visualizer espelhado simulado em cima do player |
| `sem-3d` | `cromo-liquido` sem o 3D; o fundo é a capa "exoplanet '02" desfocada (gostei muito desse visual). Não tem tema claro |

Cada branch tem um README com o que ela tem e as limitações conhecidas.

## Decisões

- Nome: **TR-01 :: hypertrance**. Paleta medida nas capas (navy → cobalto → azul-gelo → branco, violeta do cristal), não o turquesa.
- Estética: hypertrance (cristal/cromo, micro-HUD, códigos de catálogo, encarte de CD 2002) + Virtual Self (círculo mágico, Fraktur, itálico flutuante).
- Fundo claro só para a discografia do nuphory (campo `bg: "day"` em `albums.js`); ao descer a página no claro, o fundo fica branco uniforme (não azul).

## O que já testei e NÃO quero

- **Estrela de cromo em SDF (raymarching):** ficou muito travada no meu navegador. Apagada.
- **Visualizer com áudio real** (capturando o "Monitor" do sistema pelo microfone): não curti. Removido; o visualizer é só simulado (140 BPM).
- Turquesa `#7fe9e6` como cor base.

## Limitações conhecidas (não são bugs a consertar)

- O embed do **Bandcamp** não aceita controle externo: play/pausa, progresso e volume do TR·AMP não funcionam nele.
- Firefox bloqueia o autoplay do YouTube: um clique na tela do vídeo libera.
- Notas do RYM são aproximadas (o RYM bloqueia acesso automatizado).

## Ideias que ficaram em aberto

- Versão clara do fundo em CSS para o `sem-3d` (para a troca de tema continuar existindo).
- "Modo local": tocar arquivos de áudio baixados (Bandcamp grátis) num `<audio>` do próprio site.
- Gerar formas de cromo no Blender por script (precisaria instalar o Blender 5.2).
