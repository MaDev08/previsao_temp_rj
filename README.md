Salve o conteúdo abaixo como `README.md` na pasta do projeto:

```markdown
<div align="center">

  <h1>🌡️ Previsão de Temperatura no Rio de Janeiro</h1>
  <p>Estudo de Machine Learning para prever a temperatura mensal no Rio de Janeiro</p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.x">
    <img src="https://img.shields.io/badge/Pandas-Dados-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas para análise de dados">
    <img src="https://img.shields.io/badge/Scikit--learn-M%C3%A9tricas-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn para métricas">
    <img src="https://img.shields.io/badge/XGBoost-Regress%C3%A3o-EC6B23?style=for-the-badge" alt="XGBoost para regressão">
    <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook">
    <img src="https://img.shields.io/badge/Status-Em%20estudo-6C5CE7?style=for-the-badge" alt="Projeto em estudo">
  </p>

</div>

---

## Visão geral

Este projeto explora um conjunto de dados mensais de temperatura do Rio de Janeiro e treina um modelo de regressão com **XGBoost**. A base já está pré-processada; o foco do estudo é entender as variáveis, treinar o modelo e avaliar como ele se comporta em um período posterior.

> **Escopo atual:** o notebook testa previsões em dados históricos. A criação de uma previsão para meses futuros, após o fim da série, fica como próxima etapa.

| 406 observações | 7 features | Série mensal | Divisão temporal |
|:---:|:---:|:---:|:---:|
| dez/1991–set/2025 | + 1 target | Rio de Janeiro | 71% treino · 29% teste |

## Tecnologias

| Tecnologia | Como aparece no projeto |
|---|---|
| **Python** | Linguagem do notebook |
| **Pandas** | Leitura, seleção e organização dos dados |
| **Matplotlib** | Gráfico da série temporal |
| **Seaborn** | Histograma e exploração visual |
| **Scikit-learn** | Métricas R² e MAPE |
| **XGBoost** | Modelo de regressão baseado em árvores e gradient boosting |
| **Jupyter Notebook** | Ambiente de análise e documentação |

## O problema

A proposta é estimar a temperatura do mês seguinte a partir das informações disponíveis até o mês atual. Antes do treinamento, o notebook observa a série ao longo do tempo e a distribuição dos valores. Essa etapa ajuda a reconhecer a sazonalidade e entender o contexto dos dados.

A origem da base e a unidade da temperatura não estão informadas nos arquivos recebidos. Inclua esses dados quando estiverem disponíveis.

## Dados e variáveis

O CSV tem **406 linhas mensais**, sete variáveis de entrada e uma variável alvo. A coluna **time** é usada como índice temporal.

| Variável | Papel | Significado |
|---|---|---|
| time | Índice | Data da observação |
| TAMB | Feature | Temperatura observada no mês |
| seno_mes | Feature | Componente seno do ciclo anual |
| cos_mes | Feature | Componente cosseno do ciclo anual |
| media_movel_3m | Feature | Média móvel de 3 meses |
| media_movel_12m | Feature | Média móvel de 12 meses |
| std_movel_3m | Feature | Desvio padrão móvel de 3 meses |
| std_movel_12m | Feature | Desvio padrão móvel de 12 meses |
| TARGET | Target | Valor a prever; na amostra, corresponde à temperatura do mês seguinte |

Por exemplo, o TARGET da linha de dezembro de 1991 coincide com TAMB de janeiro de 1992. Essa relação indica uma previsão de um passo à frente; confirme-a novamente se a base for refeita.

### Resumo de TARGET

| Média | Mediana | Desvio padrão | Mínimo | Máximo |
|---:|---:|---:|---:|---:|
| 23,79 | 23,81 | 2,24 | 19,28 | 28,86 |

Os valores são apresentados na unidade original do arquivo, que não foi especificada. Média e mediana próximas podem sugerir uma distribuição mais simétrica, mas não comprovam normalidade nem garantem previsibilidade. O histograma e outras análises ajudam a avaliar a forma da distribuição.

## Método

1. **Carregar a base** com a coluna de tempo interpretada como data.
2. **Explorar os dados** com estatísticas descritivas, gráfico temporal e histograma.
3. **Separar X e y:** features de entrada e target.
4. **Dividir cronologicamente:** treinar no período mais antigo e testar no período mais recente.
5. **Treinar o XGBoost** e comparar previsões com os valores observados.
6. **Avaliar a generalização** com R² e MAPE.

O notebook lê a base assim:

    df = pd.read_csv(
        "dados_preprocessados_temp_rj.csv",
        index_col="time",
        parse_dates=True
    )

O parâmetro **parse_dates** pede ao pandas para interpretar o índice de tempo como datas. Isso permite selecionar e ordenar os registros pela data.

### Treino e teste

| Conjunto | Período do índice | Registros | Proporção |
|---|---|---:|---:|
| Treino | 1991–2015 | 289 | 71,18% |
| Teste | 2016–set/2025 | 117 | 28,82% |

A separação preserva a ordem temporal. Assim, os anos do teste vêm depois dos anos usados no treino, aproximando a avaliação de uma previsão feita com dados futuros. O teste deve continuar separado enquanto os parâmetros são escolhidos; validações temporais adicionais ajudam a comparar configurações sem reutilizar repetidamente o mesmo teste.

## O que aprendi

| Conceito | Aprendizado |
|---|---|
| **Contexto antes do modelo** | Investigar sazonalidade, período, distribuição e qualidade dos dados antes de prever. |
| **Feature e target** | Features são as entradas X; target é a variável y que o modelo aprende a estimar. |
| **Cópia de dados** | df.copy() permite trabalhar em uma cópia do DataFrame e manter o objeto original como referência. |
| **Treino e teste** | O modelo aprende com X e y de treino; o conjunto de teste simula dados ainda não vistos. |
| **Gradient boosting** | Árvores são adicionadas em sequência para reduzir o erro do modelo. O gradiente orienta a otimização da função de erro. |
| **Fine-tuning** | Hiperparâmetros devem ser ajustados e comparados em validação, gerando novas previsões para cada configuração. |
| **Generalização** | O objetivo é manter bom desempenho em dados não usados no treino, sem uma diferença excessiva entre treino e teste. |
| **Overfitting e underfitting** | Overfitting ocorre quando o modelo se ajusta demais ao treino; underfitting, quando não aprende padrões suficientes nem no treino. |
| **Correlação e covariância** | Descrevem como variáveis variam juntas; associação não demonstra causa e efeito. |
| **Inferência estatística** | Usa dados observados para estimar ou testar afirmações, considerando a incerteza. É diferente de prever valores futuros. |

### Algumas distinções importantes

- **R² não é a variância dos dados.** É o coeficiente de determinação; pode chegar a 1 e também pode ser negativo.
- **Viés** é um erro sistemático, como prever consistentemente acima ou abaixo do valor real. R² e MAPE são métricas de desempenho, não medidas diretas de viés.
- **MAPE** expressa o erro absoluto médio como proporção dos valores reais. No notebook, o resultado é multiplicado por 100 para aparecer como porcentagem.
- **Deep Learning** usa redes neurais com múltiplas camadas. É uma abordagem para problemas mais complexos, mas não é automaticamente melhor para qualquer conjunto de dados.
- **NumPy** fornece estruturas e operações numéricas usadas no ecossistema Python de ciência de dados. Não é importado diretamente no notebook enviado.
- **Kaggle** é uma opção para praticar com datasets e materiais de ciência de dados.

## Modelo e configuração

O **XGBRegressor** é um modelo de regressão com árvores combinadas por gradient boosting. O notebook registra esta configuração:

| Parâmetro | Valor | Efeito geral |
|---|---:|---|
| random_state | 42 | Controla componentes aleatórios |
| n_estimators | 100 | Número de árvores |
| learning_rate | 0,1 | Tamanho da contribuição de cada etapa |
| max_depth | 3 | Profundidade máxima das árvores |
| colsample_bytree | 0,8 | Fração de features por árvore |
| subsample | 0,8 | Fração de linhas usada por árvore |
| reg_alpha | 0,1 | Regularização L1 |
| reg_lambda | 0,1 | Regularização L2 |

Valores padrão não são necessariamente inadequados, mas precisam ser avaliados para o problema. Ajustar parâmetros sem uma validação separada pode fazer o modelo se adaptar demais aos dados usados na escolha.

## Resultados registrados

As saídas salvas no notebook mostram:

| Avaliação identificada no notebook | R² treino | R² teste | MAPE treino | MAPE teste |
|---|---:|---:|---:|---:|
| Sem ajuste | 1,00 | 0,83 | 0,01% | 3,06% |
| Fine-tuning | 0,96 | 0,84 | 1,51% | 2,99% |

> **Reprodutibilidade:** a célula chamada “COM AJUSTE DE PARÂMETROS” recalcula as métricas usando pred_train e pred_test já existentes; ela não treina novamente o modelo nem gera novas previsões. Por isso, os números acima são as saídas salvas no notebook, mas a segunda linha ainda não comprova o efeito do fine-tuning. Para validar essa comparação, ajuste o modelo, execute fit e predict novamente e depois recalcule as métricas.

A diferença entre treino e teste pode indicar overfitting, mas precisa ser interpretada junto ao período avaliado e ao contexto. Um único intervalo de teste não garante o mesmo desempenho em todos os períodos futuros.

## Próximos passos

- Reexecutar o notebook do início ao fim e deixar cada configuração de modelo explícita.
- Usar validação temporal com janelas progressivas para avaliar a estabilidade.
- Comparar o resultado com uma previsão de referência sazonal.
- Acrescentar MAE e RMSE e analisar os resíduos.
- Conferir se as médias e os desvios móveis usam apenas informações disponíveis até o mês previsto, evitando vazamento de dados futuros.
- Registrar a fonte e a unidade da temperatura.
- Depois de validar o modelo, gerar a previsão do próximo mês.
- Continuar estudando inferência causal, experimentação, storytelling executivo e estimativa de ROI.

## Como executar

Mantenha o notebook e o CSV na mesma pasta. Instale as dependências:

    python -m pip install pandas matplotlib seaborn scikit-learn xgboost jupyter

Abra o notebook:

    jupyter notebook modelo_previsao.ipynb

## Estrutura do projeto

    previsao_temperatura_rj/
    ├── README.md
    ├── modelo_previsao.ipynb
    └── dados_preprocessados_temp_rj.csv

## Referências

- [Pandas: read_csv e parse_dates](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
- [Scikit-learn: R²](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html)
- [Scikit-learn: MAPE](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.mean_absolute_percentage_error.html)
- [Scikit-learn: validação temporal](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)
- [XGBoost: parâmetros](https://xgboost.readthedocs.io/en/stable/parameter.html)

---

<p align="center">
  <sub>Projeto de estudo · análise, treinamento e validação de um modelo de previsão</sub>
</p>
```
