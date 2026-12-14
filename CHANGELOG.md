# Changelog — ParticleForge

## Não lançado

### Acessibilidade

- O canvas da prévia ao vivo (`#stage`) ganhou `role="img"` e `aria-label`
  descrevendo a prévia e o clique para explodir partículas; antes só tinha
  `title`.

## 1.0.0

Versão atual descrita no README: editor de efeitos de partículas para jogos em
pt-BR, em arquivo único (`index.html`), sem dependências.

### Adicionado

- Prévia ao vivo em canvas, com clique em qualquer ponto para explodir
  partículas ali, botão de explosão (burst), pausar e limpar.
- 16 parâmetros editáveis, incluindo taxa de emissão, vida útil, velocidade,
  ângulo e abertura do leque, gravidade, vento, arrasto, tamanhos, opacidades,
  emissor e partículas por explosão.
- Cor inicial → cor final com interpolação ao longo da vida da partícula, ou
  cores variadas por partícula.
- 4 formas (círculo, quadrado girando, estrela e faísca), 2 mesclagens
  (aditiva e normal) e 3 emissores (pontual, linha e círculo).
- 8 presets prontos: Explosão, Faíscas, Magia, Chuva, Neve, Fumaça, Confete
  e Fogo.
- Estatísticas ao vivo: partículas vivas, FPS aproximado e total emitidas.
- Geração de snippet JavaScript (canvas 2D) com os parâmetros atuais e uma
  classe `EmissorParticulas`, com botão de copiar o código.
- Biblioteca de conjuntos com autosave no navegador e export/import em JSON
  próprio validado; exemplo genérico "Efeitos de Aurel" (Fogo, Magia,
  Explosão e Neve); criar, duplicar, excluir e gerar efeito aleatório.
