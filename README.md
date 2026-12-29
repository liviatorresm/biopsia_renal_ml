# Detetar rejeição de transplante renal a partir da expressão genética

**Pergunta:** a expressão genética de uma biópsia de rim transplantado permite
identificar rejeição?

**Resposta curta:** há um sinal biológico claro e o modelo discrimina bem melhor do
que o acaso (AUC 0,79 no teste), mas não o suficiente para uso clínico.

## Dados

[GSE36059](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE36059) (NCBI GEO),
microarray GPL570, pré-processado pelos autores com RMA (escala log2).

- 411 amostras, das quais 8 nefrectomias foram excluídas
- 403 biópsias: 122 com rejeição (ABMR, TCMR ou mista) e 281 sem rejeição
- 54 675 sondas

## Métodos

1. **Exploração:** boxplots por amostra e PCA.
2. **Expressão diferencial:** teste t de Welch por sonda, correção de
   Benjamini-Hochberg (FDR 5%) e limiar de |log2 fold change| ≥ 1.
3. **Enriquecimento funcional:** g:Profiler.
4. **Modelação:** divisão estratificada em treino (70%) e teste (30%); seleção de
   sondas dentro de cada partição da validação cruzada; comparação de regressão
   logística, floresta aleatória e k-NN.

## Resultados

### Expressão diferencial

20 671 sondas significativas, das quais 96 com pelo menos o dobro da expressão na
rejeição (nenhuma com redução para metade). Destacam-se as quimiocinas CXCL9, CXCL10
e CXCL11, que atraem linfócitos, e os genes IDO1 e GBP1, induzidos pelo
interferão-gama. Os processos enriquecidos estão ligados à resposta imunitária.

![Volcano plot](img/volcanoplot.png)

![Heatmap das 30 sondas com maior aumento](img/heatmap.png)

O heatmap é descritivo: as sondas foram escolhidas usando o diagnóstico.

### Modelação

| Modelo (validação cruzada no treino) | AUC (média ± DP) |
| --- | --- |
| Regressão logística | 0,841 ± 0,050 |
| Floresta aleatória | 0,835 ± 0,054 |
| k-NN | 0,831 ± 0,045 |

Modelo final: regressão logística, 300 sondas, C = 0,1 (AUC 0,868 na validação
cruzada).

| Métrica no teste (n = 121) | Valor |
| --- | --- |
| AUC | 0,791 |
| Sensibilidade | 67,6% |
| Especificidade | 76,2% |
| Precisão | 55,6% |
| Valor preditivo negativo | 84,2% |

![Curva ROC](img/roc.png)

## Limitações

- Um único estudo, sem validação externa.
- Sem identificador do doente: pode haver biópsias do mesmo doente no treino e no
  teste.
- O RMA foi aplicado a todas as amostras antes da divisão.
- Os diagnósticos seguem critérios de 2013, entretanto atualizados.
- O diagnóstico usado como referência também tem margem de erro.

## Como reproduzir

```bash
pip install -r requirements.txt
```

`requirements.txt`:

```text
GEOparse
pandas
numpy
scipy
statsmodels
scikit-learn
matplotlib
seaborn
gprofiler-official
```

Os dados são descarregados do GEO para a pasta `dados/`, que não é versionada.

## Referências

- Reeve J. et al. (2013). Molecular diagnosis of T cell-mediated rejection in human
  kidney transplant biopsies. *American Journal of Transplantation*, 13(3).
- Sellarés J. et al. (2013). Molecular diagnosis of antibody-mediated rejection in
  human kidney transplants. *American Journal of Transplantation*, 13(4).