# Aprofundando Vetores em R

Experimento didático em **R** focado em vetores, indexação e operações básicas.

## Problema resolvido

Consolidar conceitos de estrutura vetorial, seleção por índice e uso de vetores lógicos.

## Abordagem

- exemplos progressivos com vetores numéricos e textuais;
- operações aritméticas e lógicas;
- indexação e nomeação.

## Stack

- R (>= 4.0)
- R Markdown, rmdformats

O `packages.R` instala automaticamente o que faltar.

## Estrutura

```text
aprofundando-vetores-em-r/
├── README.md
├── packages.R
├── outputs/
└── src/
    ├── aprofundando_vetores_em_r.Rmd
    ├── logo.png
    └── style.css
```

## Como executar

A partir da **raiz do projeto**:

```r
source("packages.R")
rmarkdown::render("src/aprofundando_vetores_em_r.Rmd")
```

## Resultado esperado

- relatório HTML com os exemplos de vetores em R.
