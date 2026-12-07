# Instruções para os agentes

## Escopo das alterações

Cada integrante é responsável pela própria parte do trabalho. Limite as edições às seções solicitadas pelo usuário. Antes de modificar outra seção ou a parte de outro integrante, explique a necessidade da alteração e obtenha autorização explícita do usuário.

## Template original

Antes de atender a qualquer pedido neste repositório, consulte `terminal-theme/main.tex`. Use esse exemplo como referência para a estrutura dos slides e para os comandos e ambientes do tema Beamer. O arquivo principal da apresentação é `seminario.tex`.

## Duração da apresentação

A apresentação deve durar entre 25 e 35 minutos. Ao planejar ou revisar os slides e o roteiro, estime o tempo de cada seção e ajuste o conteúdo para manter a duração total nessa faixa.

## Compilação LaTeX

Na raiz do repositório, compile a apresentação com XeLaTeX.

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error seminario.tex
```

O comando gera `seminario.pdf`. O `latexmk` executa as passadas necessárias para estabilizar a numeração dos slides e as referências. Ao chamar `xelatex` diretamente, execute pelo menos duas passadas e confira se o log pede outra.

O tema é carregado de `terminal-theme/beamerthemeterminal.sty` e usa `fontspec`, que requer XeLaTeX ou LuaLaTeX. A fonte preferencial é IBM Plex Mono, com Latin Modern Mono como alternativa automática. No Overleaf, selecione `seminario.tex` como documento principal e XeLaTeX como compilador.
