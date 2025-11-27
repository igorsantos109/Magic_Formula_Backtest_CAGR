# PROJECT_DESCRIPTION.md - Magic Formula Backtest CAGR

## Visão Geral do Projeto

Este projeto implementa um sistema completo de backtest para a estratégia Magic Formula de Joel Greenblatt, adaptado para o mercado brasileiro com dados reais obtidos via yfinance. O sistema vai além da implementação básica da Magic Formula, incorporando múltiplos fatores de investimento para criar um modelo de seleção de ações robusto e auditável.

## Objetivos

1. **Implementar a Magic Formula** com dados fundamentalistas reais
2. **Expandir a análise** com fatores adicionais (F-Score, Momentum, Beta)
3. **Simular cenários realistas** com custos de transação
4. **Fornecer métricas completas** para avaliação de performance
5. **Gerar visualizações** para análise e comunicação de resultados

## Arquitetura do Sistema

### Módulos Principais

#### 1. Coleta de Dados (`coletar_dados_fundamentalistas`)
- Conexão com yfinance para obter dados de ações brasileiras
- Extração de indicadores: enterpriseValue, ebit, ebitda, totalAssets, totalLiab, etc.
- Sistema de retry para lidar com falhas de conexão
- Logging de tickers com dados insuficientes

#### 2. Cálculo de Indicadores

##### ROIC (Return on Invested Capital)
```
ROIC = NOPAT / Capital Investido
NOPAT = EBIT × (1 - Taxa de Imposto)
Capital Investido = Total Assets - Current Liabilities (proxy)
```

##### EV/EBIT (Enterprise Value to EBIT)
```
EV/EBIT = Enterprise Value / EBIT
```
Valores menores indicam ações mais baratas em relação aos lucros operacionais.

##### Piotroski F-Score (9 critérios)
**Rentabilidade:**
1. ROA positivo
2. Fluxo de caixa operacional positivo
3. Melhoria no ROA
4. CFO > ROA (qualidade dos lucros)

**Alavancagem e Liquidez:**
5. Redução de dívida de longo prazo
6. Melhoria na liquidez corrente
7. Sem emissão de novas ações

**Eficiência Operacional:**
8. Melhoria na margem bruta
9. Melhoria no giro do ativo

#### 3. Momentum e Beta

##### Momentum 12-1
Retorno acumulado dos últimos 12 meses, excluindo o mês mais recente (metodologia Jegadeesh & Titman).

##### Beta
Coeficiente de regressão dos retornos da ação contra o Ibovespa:
```
Beta = Cov(Ri, Rm) / Var(Rm)
```

#### 4. Sistema de Scoring

##### Normalização
- MinMaxScaler para normalizar fatores entre 0 e 1
- Ranking percentil como alternativa

##### Pesos Padrão
| Fator | Peso |
|-------|------|
| ROIC | 25% |
| EV/EBIT | 20% |
| Volatilidade | 15% |
| Momentum | 15% |
| Dividend Yield | 15% |
| Beta | 10% |

##### Score Final
```
Score = Σ (Peso_i × Fator_Normalizado_i)
```

#### 5. Simulação de Carteira

##### Rebalanceamento
- Frequência configurável: mensal, trimestral, semestral, anual
- Seleção das N melhores ações por score
- Pesos iguais ou proporcionais ao score

##### Custos de Transação
- **Corretagem**: 0.03% (padrão)
- **Emolumentos**: 0.005% (B3)
- **Spread**: 0.1% (estimado)

#### 6. Métricas de Performance

| Métrica | Descrição |
|---------|-----------|
| Retorno Total | Retorno acumulado no período |
| CAGR | Compound Annual Growth Rate |
| Volatilidade | Desvio padrão anualizado dos retornos |
| Sharpe Ratio | (Retorno - Rf) / Volatilidade |
| Sortino Ratio | (Retorno - Rf) / Downside Deviation |
| Calmar Ratio | CAGR / Max Drawdown |
| Max Drawdown | Maior queda do pico ao vale |
| VaR 95% | Value at Risk no nível de 95% |
| Alpha | Retorno excedente ajustado ao risco |
| Beta | Sensibilidade ao mercado |
| Information Ratio | Alpha / Tracking Error |
| Tracking Error | Volatilidade do retorno excedente |
| Win Rate | Percentual de períodos positivos |

### Prevenção de Look-Ahead Bias

O sistema implementa medidas rigorosas para evitar viés de antecipação:

1. **Dados fundamentalistas**: Utilizados apenas se publicados antes da data de rebalanceamento
2. **Preços**: Calculados com fechamento do dia anterior ao rebalanceamento
3. **Indicadores técnicos**: Calculados apenas com dados históricos disponíveis

## Fluxo de Execução

```
1. Configuração de Parâmetros
   ↓
2. Download de Dados (Preços + Fundamentalistas)
   ↓
3. Validação de Tickers (Liquidez, Dias Mínimos)
   ↓
4. Para cada Data de Rebalanceamento:
   4.1. Calcular Indicadores (ROIC, EV/EBIT, F-Score, Momentum, Beta)
   4.2. Normalizar Fatores
   4.3. Calcular Score Final
   4.4. Selecionar Top N Ações
   4.5. Aplicar Custos de Transação
   4.6. Atualizar Carteira
   ↓
5. Calcular Métricas de Performance
   ↓
6. Gerar Visualizações e Exportar Resultados
```

## Outputs Gerados

### Arquivos CSV
- `df_resultados.csv`: Série temporal de valor da carteira e retornos
- `carteiras_hist.csv`: Histórico de composição da carteira em cada rebalanceamento
- `metricas_mf.csv`: Métricas de performance calculadas

### Visualizações
- `evolucao_capital.png`: Gráfico de linha comparando carteira vs Ibovespa
- `drawdown.png`: Série temporal de drawdown
- `distribuicao_retornos.png`: Histograma dos retornos
- `correlacao_fatores.png`: Heatmap de correlação entre fatores

## Limitações Conhecidas

### Fonte de Dados
- yfinance pode ter cobertura limitada para algumas ações brasileiras
- Dados fundamentalistas podem ter atraso ou inconsistências
- Algumas métricas são proxies quando dados exatos não estão disponíveis

### Modelagem
- Custos de transação são estimativas fixas
- Não considera impacto de mercado para grandes posições
- Dividendos podem não estar completamente refletidos

### Execução
- Simulação assume execução no preço de fechamento
- Não considera restrições de liquidez intraday

## Considerações para Uso em Produção

Este sistema é projetado para **fins educacionais e de pesquisa**. Para uso em produção, considere:

1. Validação adicional dos dados fundamentalistas
2. Modelagem mais sofisticada de custos de transação
3. Gestão de risco e limites de concentração
4. Monitoramento contínuo e alertas
5. Integração com sistemas de execução

## Referências Bibliográficas

1. **Greenblatt, J.** (2006). *The Little Book That Beats the Market*. John Wiley & Sons.

2. **Piotroski, J. D.** (2000). Value Investing: The Use of Historical Financial Statement Information to Separate Winners from Losers. *Journal of Accounting Research*, 38, 1-41.

3. **Jegadeesh, N., & Titman, S.** (1993). Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency. *The Journal of Finance*, 48(1), 65-91.

4. **Fama, E. F., & French, K. R.** (1993). Common Risk Factors in the Returns on Stocks and Bonds. *Journal of Financial Economics*, 33(1), 3-56.

5. **Carhart, M. M.** (1997). On Persistence in Mutual Fund Performance. *The Journal of Finance*, 52(1), 57-82.

## Changelog

### v1.0.0 (2024)
- Implementação inicial com Magic Formula
- Piotroski F-Score
- Momentum e Beta
- Scoring multifatorial
- Custos de transação
- Métricas avançadas
- Visualizações
