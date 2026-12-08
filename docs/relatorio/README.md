[Voltar ao README do projeto](../../README.md)

# Relatório final · MAE0552

[PDF para leitura](relatorio.pdf) · [Documento principal](main.tex) · [Seções](secoes/) · [Referências](referencias.bib)

## Compilação

Use XeLaTeX com BibTeX. Com TeX Live e Latexmk instalados, rode na pasta `docs/relatorio/`:

```bash
latexmk -xelatex main.tex
```

No Overleaf, envie um ZIP com `main.tex`, `referencias.bib`, `secoes/` e `figuras/` no nível da raiz. Selecione XeLaTeX e `main.tex` nas configurações do projeto. As figuras PDF já estão incluídas e a compilação dispensa scripts externos.

## Geração das figuras

A partir da raiz do repositório, com Matplotlib instalado:

```bash
python3 docs/relatorio/gerar_figuras.py
```

O script lê os resultados versionados e os pontos suplementares registrados em [dados da apresentação](../dados/apresentacao_ngram.json). A versão pública da capa apresenta os nomes dos integrantes. A diagramação aceita um arquivo local opcional `matriculas.tex` para as matrículas na versão de entrega da disciplina.
