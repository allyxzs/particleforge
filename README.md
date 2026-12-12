# ✨ ParticleForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/particleforge/actions/workflows/ci.yml/badge.svg)

**Editor de efeitos de partículas para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É o brilho visual da família Forge — o CharForge cria os personagens, o BossForge os inimigos, o SkillForge as habilidades, e o ParticleForge faz tudo isso **explodir, faiscar e nevar** na tela.

![Demo](assets/demo.gif)

## ✨ O que ele faz

- **Prévia ao vivo em canvas** — as partículas animam em tempo real enquanto você mexe nos parâmetros; clique em qualquer ponto da prévia para explodir partículas ali, ou use o botão **💥 Explosão (burst)**. Tem pausar e limpar.
- **16 parâmetros editáveis** — taxa de emissão, vida útil, velocidade inicial + variação, ângulo/direção + abertura do leque, gravidade, vento, arrasto (freio no ar), tamanho inicial/final, opacidade inicial/final, tamanho e posição vertical do emissor e partículas por explosão.
- **Cor inicial → cor final** com interpolação suave ao longo da vida da partícula, ou **cores variadas 🌈** (cada partícula nasce com uma cor).
- **4 formas** (círculo, quadrado girando, estrela, faísca alongada na direção do movimento), **2 mesclagens** (aditiva com brilho, ideal para fogo/magia, ou normal, para fumaça/neve) e **3 emissores** (pontual, linha, círculo).
- **8 presets prontos** — 💥 Explosão, ✨ Faíscas, 🔮 Magia, 🌧️ Chuva, ❄️ Neve, 💨 Fumaça, 🎉 Confete e 🔥 Fogo. Um clique aplica os parâmetros e já dispara uma explosão de amostra.
- **Estatísticas ao vivo** — partículas vivas, FPS aproximado e total emitidas.
- **Código para o seu jogo** — gera um snippet JavaScript (canvas 2D) com os parâmetros atuais e uma classe `EmissorParticulas` pronta para colar, com botão **📋 Copiar código**.
- **Biblioteca + autosave** — vários conjuntos de efeitos salvos no `localStorage`, exemplo genérico **“Efeitos de Aurel”** (Fogo, Magia, Explosão e Neve — não é cânone de Lia Adventure) e exportar/importar **JSON** próprio com validação (`{app:"particleforge", version, name, effects}`; JSON de outro app ou quebrado é recusado).
- Criar, duplicar, excluir e gerar efeito **aleatório**. Mascote Lia no cabeçalho, no mesmo mapa 16×16 dos outros Forges. Responsivo, sem rolagem horizontal no celular.

![Editor](assets/print-editor.png)
![Preset Explosão](assets/print-preset.png)
![Código gerado](assets/print-codigo.png)

## ▶️ Como usar

Abra o `index.html` no navegador ou use a versão publicada: **https://allyxzs.github.io/particleforge/**. Não precisa instalar nada. Comece por um preset, ajuste os sliders vendo a prévia reagir, clique na prévia para testar explosões e copie o snippet para o seu jogo — ou exporte o JSON do conjunto para guardar/compartilhar.

## ⚠️ Limites honestos

- O JSON é o formato **próprio do ParticleForge** — não é formato de Godot, Unity ou RPG Maker.
- Os dados vivem só no `localStorage` **daquele navegador**; limpar os dados do navegador apaga os conjuntos (exporte o JSON para guardar).
- A prévia e o snippet são **canvas 2D** simples: sem texturas/sprites nas partículas, sem colisão com o cenário e com teto de 4.000 partículas vivas para não travar a página.
- O snippet gerado desenha círculos (a forma escolhida vai nos parâmetros, mas o desenho de quadrado/estrela/faísca fica por conta do seu jogo) e a cor troca no meio da vida em vez de interpolar como na prévia.
- Cada efeito tem **um único emissor**; efeitos compostos (fogo + fumaça + faíscas juntos) são vários efeitos do conjunto tocando ao mesmo tempo no seu jogo.
- O exemplo “Efeitos de Aurel” é genérico, **não é cânone** de Lia Adventure.

## 🛠️ Família Forge

PixelForge (sprites) · PaletteForge (paletas) · TileForge (mapas em tiles) · CharForge (personagens) · AnimForge (animação) · SfxForge/BeatForge (som) · StoryForge (diálogos) · QuestForge (missões) · ItemForge (itens) · MapForge (mundo) · BossForge (inimigos e chefes) · SkillForge (habilidades) · **ParticleForge (partículas)**

Feito com 💙 no Brasil 🇧🇷
