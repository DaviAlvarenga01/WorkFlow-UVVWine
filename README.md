# UWine — Clube de Vinhos da UVV

**Trabalho de Conclusão de Curso — Ciência de Dados · Universidade Vila Velha (UVV)**
**Autor:** Davi da Silva Alvarenga

Consultoria de Ciência de Dados para o UWine, um clube de vinhos universitário fictício. A base simulada tem **1.120.000 notas fiscais** e 23 variáveis: perfil do cliente (região, sexo, estado civil, dependentes, renda), tipo de conta (ESSENTIAL, VIP ou PRIME), opinião do cliente, 13 características físico-químicas do vinho (inspiradas no *Wine Dataset* da UCI) e o valor da nota, TOTAL (R\$).

O projeto segue um workflow em cinco etapas — ETL, exploração, avaliação (testes de hipóteses), modelagem (machine learning) e apresentação — dividido em duas partes.

## Estrutura do repositório

```text
WorkFlow-UVVWine/
├── README.md
├── requirements.txt
├── parte1/   Estatística, amostragem e testes de hipóteses (notebook executado + PDF)
└── parte2/   Machine learning: regressão, clusterização e classificação (notebook executado + PDF)
```

Os notebooks estão salvos **com as saídas**: tabelas e gráficos podem ser vistos direto no GitHub, sem executar nada.

## Parte 1 — Estatística e amostragem

- **Tamanho ideal da amostra:** amostragem estratificada por tipo de conta, com 95% de confiança e erro máximo de 2% da média do TOTAL em cada conta: **8.750 notas** (4.474 ESSENTIAL, 2.224 VIP e 2.052 PRIME), apenas 0,78% da base.
- **Validação do desenho:** curvas de estabilização da média e comparação com a alocação de Neyman, que reduziria pouco o erro da média geral, mas deixaria ESSENTIAL (2,28%) e VIP (2,14%) acima da meta de 2%.
- **Testes de hipóteses com duas amostras independentes (SAMPLE 1 e SAMPLE 2):** normalidade (Shapiro-Wilk, D'Agostino, Anderson-Darling), independência (Pearson, Spearman, Kendall, qui-quadrado), distribuição (Mann-Whitney, Kolmogorov-Smirnov) e médias (t de Welch), todos com bootstrap. Uma simulação com 1.000 repetições do sorteio confirma que o desenho entrega erro ≤ 2% em cerca de 95% das amostras.
- **Estatística descritiva:** o PRIME tem só 15,6% das notas, mas 44,2% do faturamento.
- **Pesquisa de satisfação:** as 25 frases de opinião foram classificadas em notas de 1 a 5. CSAT de 80%, sem diferença entre homens e mulheres.

## Parte 2 — Machine learning

Os conjuntos **train, validation e test** são as amostras estratificadas da Parte 1 (8.750 notas cada, sem notas em comum). Cada modelo também é testado numa amostra aleatória da população.

| Atividade | O que foi feito | Resultado principal |
|---|---|---|
| **Regressão** — prever o TOTAL (R\$) | 14 regressores × 8 métricas | Regressão Linear, com R² ≈ 0,73. Em cada compra o cliente gasta entre 4% e 18% da renda (média de 11%), uma fração aleatória; por isso o R² máximo possível é 0,745, e o modelo atinge 99,9% desse teto |
| **Clusterização** — segmentar clientes | 5 algoritmos × 8 scores; método do cotovelo e silhueta | 3 segmentos de valor (renda ≈ R\$ 3,3 mil, R\$ 8,1 mil e R\$ 21 mil), que reencontram os tipos de conta sem usá-los (ARI = 0,87) |
| **Classificação** — prever o tipo de conta | 14 classificadores × 10 métricas | AdaBoost, com 95,6% de acurácia na validação e 95,4% na população. A seleção de variáveis eleva o KNN de 72% para 95,6% |

Ao todo, a Parte 2 calcula **1.753 scores** em 33 modelos e 26 métricas, com validação cruzada, intervalos de confiança (t de Student e bootstrap) e testes estatísticos, resumidos num placar geral.

## Principais conclusões

1. A **renda** é o motor do negócio: explica o gasto, define os segmentos de clientes e determina o tipo de conta.
2. O ticket esperado de um cliente é de **cerca de 11% da renda bruta** — uma regra útil para projetar o faturamento de carteiras e campanhas.
3. Cerca de 4% dos clientes têm renda típica da conta acima da sua: são candidatos naturais a *upgrade* de conta.
4. A satisfação não altera o valor gasto; deve ser acompanhada como indicador de retenção.

## Base de dados

O arquivo `table6.csv` (≈ 390 MB) ultrapassa o limite de tamanho do GitHub e está disponível no Google Drive: **[table6.csv no Google Drive](https://drive.google.com/file/d/1QVnUz8GYeZ28BIjUuqXNSEl46ra_ENcl/view?usp=sharing)**.

## Como executar

**No Google Colab:** abra o notebook, faça upload do CSV e confira o nome do arquivo na variável `ARQUIVO_CSV` (por padrão, `table6 (1).csv`). Depois, use *Ambiente de execução → Executar tudo*.

**Localmente** (testado com Python 3.12):

```bash
pip install -r requirements.txt
jupyter notebook
```

Coloque o `table6.csv` na mesma pasta do notebook e ajuste `ARQUIVO_CSV`. Num computador comum, a Parte 1 roda em menos de 1 minuto e a Parte 2, em cerca de 6 minutos.

## Links

- Notebook da Parte 2 no Google Colab: [abrir no Colab](https://colab.research.google.com/drive/1aIgzH9hVLG7A3Hhenjq9Pu0lXfMCq1h_?usp=sharing)
- Vídeo de apresentação no YouTube: [assistir](LINK_DO_VIDEO_NO_YOUTUBE)

## Tecnologias

Python · pandas · NumPy · SciPy · scikit-learn · Matplotlib · Seaborn · Google Colab
