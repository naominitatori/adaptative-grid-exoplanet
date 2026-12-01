Trabalho final da disciplina de Estatística Bayesiana.

Autora: Naomi N. Toribio

Neste trabalho implementamos o método de grid adaptativo descrito por Kurchin, Romano & Buonassisi (2018), usado no código bayesim, e o comparamos com o grid regular. Como aplicação, usamos curvas de luz de trânsitos planetários do Kepler, seguindo a abordagem bayesiana de Defaÿ, Deleuil & Barge (2001) e Aigrain & Favata (2002).

A análise tem três partes:

1. Busca do período: o período de cada planeta é estimado com o modelo de caixa de Aigrain & Favata, usando um grid regular e o grid adaptativo.
2. Caracterização: os parâmetros de forma do trânsito (razão entre os raios k, duração T14 e parâmetro de impacto b) são estimados com o modelo de Mandel & Agol, comparando o grid adaptativo, grids regulares e uma referência obtida com MCMC (emcee).
3. Dimensionalidade: para o Kepler-8 b, medimos como o custo do grid adaptativo cresce de 1 a 5 parâmetros e o comparamos com o custo estimado de um grid regular com a mesma resolução.

```
projetoFinal.ipynb   notebook com toda a análise
data/fits/           curvas de luz do Kepler (arquivos FITS)
resultados/          resultados salvos dos cálculos mais demorados
```
