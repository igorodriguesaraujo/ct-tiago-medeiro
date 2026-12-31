# CT Tiago Medeiros · Metodologia Kids

Planejamento das aulas kids do CT: metodologia, estrutura da aula, módulos e cronogramas.

A home com todos os links fica em [`docs/index.html`](docs/index.html) e é publicada pelo GitHub Pages.

## Links principais

| O quê | Onde |
|---|---|
| Metodologia Kids 2027 | [Google Doc](https://docs.google.com/document/d/18yrCNaNTNijR6qF8z6s6-0Tx8x44LKvvnSqnLzchXhw/edit) |
| Estrutura da aula kids | [`docs/aulas/estrutura-aula-kids/`](docs/aulas/estrutura-aula-kids/index.html) |
| Currículo de faixa branca (conteúdo do exame) | [`docs/curriculos/faixa-branca/`](docs/curriculos/faixa-branca/index.html) |
| Exame prático de faixa branca (sugestão) | [`docs/curriculos/faixa-branca/exame/`](docs/curriculos/faixa-branca/exame/index.html) |
| Módulo 1 · Guarda fechada: cronograma dia a dia | [`docs/modulos/guarda-fechada/cronograma/`](docs/modulos/guarda-fechada/cronograma/index.html) |
| Módulo 1 · Guarda fechada: os três pilares | [`docs/modulos/guarda-fechada/plano/`](docs/modulos/guarda-fechada/plano/index.html) |
| Módulo 1 · Guarda fechada: plano aula a aula | [Google Doc](https://docs.google.com/document/d/14hDQUhl6LTqN9rJzYMiat3vXqjNkY4IPd8kagLJumRM/edit) |

## Organização

```
docs/                      site (GitHub Pages)
  index.html               home com os links
  aulas/<tema>/            lições sobre a metodologia
  curriculos/<faixa>/      conteúdo obrigatório do exame por faixa
  modulos/<modulo>/<peca>/ lições de cada módulo (plano, cronograma)
skills/lesson/             skill que gera as lições (SKILL.md e STYLE.md)
```

Cada lição é um `index.html` sozinho, sem dependências além das fontes do Google Fonts.

## Novo módulo

1. Crie `docs/modulos/<nome-do-modulo>/` com uma pasta por peça (`plano/`, `cronograma/`).
2. Adicione um link no início de cada lição para a home (`../../../`).
3. Coloque o módulo na home (`docs/index.html`) e na tabela acima.
