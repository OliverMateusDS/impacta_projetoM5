# M5 Forecasting (Walmart) - Sales Forecast com Séries Temporais (LSTM)

Projeto de forecast de vendas usando o dataset **M5 (Walmart)** com validação temporal **rolling backtest (3 folds)** e comparação contra baselines.
O objetivo é produzir previsões **28 dias à frente** no nível **id (item-loja)** e entregar artefatos prontos para consumo (tabelas, métricas e forecast em CSV).

## 1) Problema de negócio (contexto)
Prever vendas no varejo é essencial para reduzir:
- **Ruptura** (perda de venda por falta de produto)
- **Excesso de estoque** (capital parado, perdas e vencimento)
- **Planejamento ineficiente de compras e reposição**

Neste MVP, usamos o M5 como proxy de um cenário real: múltiplas séries (item-loja), sazonalidade e variações ao longo do tempo.

## 2) Dataset
- Competição: **M5 Forecasting - Accuracy**
- Arquivos usados:
  - `sales_train_validation.csv` (vendas diárias por id)
  - `calendar.csv` (datas, eventos e variáveis SNAP)
  - `sell_prices.csv` (preço por semana, item e loja)

## 3) Abordagem
### Baselines
- **Seasonal Naive (7)**: repete o padrão semanal (últimos 7 dias)
- **MA(7)**: média móvel de 7 dias

### Modelo avançado
- **LSTM multi-step**: entrada com janela (lookback) e saída com **vetor de 28 previsões** (horizonte 28 dias).

### Validação (credibilidade)
- **Rolling backtest (3 folds)**:
  - Define 3 datas de corte (cutoffs)
  - Para cada fold: treina no passado e valida nos próximos 28 dias
  - Reporta métricas por fold e agregadas

## 4) Resultados (MVP)
Resumo (média dos 3 folds) - *valores do seu experimento*:

| Métrica | LSTM | Seasonal Naive (7) | MA(7) | Ganho vs SNaive7 | Ganho vs MA7 |
|---|---:|---:|---:|---:|---:|
| WAPE | 0.0903 | 0.0994 | 0.1442 | +9.11% | +37.35% |
| MAE | 1.2291 | 1.3525 | 1.9822 | +9.12% | +37.36% |
| sMAPE | 9.4753 | 11.3889 | 14.9949 | +14.93% | +36.81% |

> Interpretação executiva: o modelo LSTM foi consistentemente melhor que os baselines no rolling backtest, mantendo ganho estável entre folds.

## 5) Artefatos gerados (outputs)
Na pasta `outputs/`:
- `results_by_fold.csv` - métricas por fold (LSTM vs baselines)
- `metrics_summary.json` - resumo agregado (médias e ganhos)
- `executive_summary.csv` - tabela executiva para slide
- `wape_by_fold.png` - gráfico comparativo por fold
- `forecast_28d.csv` - forecast 28 dias no nível id (formato longo)

## 6) Como rodar (Colab)
1. Baixar os dados do M5 e extrair para a pasta `m5/`.
2. Executar as células do notebook na ordem:
   - download/unzip
   - construção do `long_df` (id, date, demand)
   - rolling backtest (3 folds)
   - export do `forecast_28d.csv`
   - geração da pasta `outputs/`

> Dica: para evitar estouro de RAM, use `TOP_N` (top séries por volume) durante o MVP.

## 7) Estrutura sugerida do repositório
```
m5-forecast/
  notebooks/
    m5_forecast_final.ipynb
  outputs/
    (artefatos gerados)
  README.md
```

## 8) Próximos passos (evolução)
- Escalar `TOP_N` e/ou rodar em níveis hierárquicos (dept, cat, store, total).
- Incluir features exógenas (eventos, SNAP, preço) de forma explícita no modelo.
- Comparar LSTM com um modelo tabular forte (ex.: LightGBM) e selecionar campeão.
- Adicionar pipeline “1 comando” e rastreio de experimentos (MLflow).

---
**Autor:** Mateus RamosDS  
**Data:** 23/02/2026
